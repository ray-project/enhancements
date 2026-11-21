# REP: Reclaim Physical Backing from Free Pages in the Plasma Object Store

## Summary

This REP proposes an opt-in, Linux-only mechanism that returns the physical
backing of free pages in the Plasma object store's primary shared-memory arena.
Today, deleting or evicting a Plasma object calls `dlfree()`. The allocation
becomes logically reusable, but any pages that were touched generally stay
backed by tmpfs and keep consuming `/dev/shm` blocks until the arena is
destroyed.

The proposal treats reclamation and safe reuse as a single protocol:

- The raylet keeps a fixed 2-bit state for every page in the primary arena.
- After dlmalloc finishes coalescing a freed chunk, a narrow hook certifies the
  page interiors of that chunk that hold no allocator metadata.
- A persistent page-index cursor claims those candidate pages and releases their
  backing with `madvise(..., MADV_REMOVE)` in bounded quantums.
- Before dlmalloc mutates or returns any range that may be sparse, a second hook
  synchronously admits backing for every possibly sparse page that the
  allocation will write, using `fallocate(FALLOC_FL_KEEP_SIZE)`.

The central invariant is:

> Once this protocol is enabled for an arena, no page may be written by
> dlmalloc or exposed to a Plasma client while its backing is absent or
> uncertain.

If backing preparation fails, the allocation stops before it mutates allocator
topology, inserts an object-table entry, or gives a client a writable buffer.
The virtual mapping, file size, and non-moving object layout remain intact.

The feature is disabled by default. This proposal covers a single normal-page,
tmpfs-backed primary arena on Linux; fallback allocations, hugetlb arenas,
non-tmpfs mappings, and `preallocate_plasma_memory=true` are out of scope. The
feature does not move live objects, replace spilling or eviction, or increase
the object store's logical capacity.

### General Motivation

#### Current behavior

The Plasma primary arena is a large, unlinked, `MAP_SHARED` file, normally in
`/dev/shm`. Creating an object allocates a chunk from the arena, and deleting
the object returns that chunk to dlmalloc. In upstream Ray commit
[`71df155`](https://github.com/ray-project/ray/commit/71df1551d91571a5fef508b8330f401e90f86170),
the [allocator free path](https://github.com/ray-project/ray/blob/71df1551d91571a5fef508b8330f401e90f86170/src/ray/object_manager/plasma/plasma_allocator.cc#L122-L129)
is:

```cpp
dlfree(allocation.address_);
allocated_ -= allocation.size_;
```

This makes the address range available to a future Plasma allocation, but it
does not punch a hole in the tmpfs file. Ray also deliberately rejects partial
`munmap` requests from dlmalloc so that the long-lived primary mapping is not
trimmed piecemeal
([source](https://github.com/ray-project/ray/blob/71df1551d91571a5fef508b8330f401e90f86170/src/ray/object_manager/plasma/dlmalloc.cc#L279-L307)).

As a result, three quantities can diverge substantially in a long-lived,
churn-heavy raylet:

- **Logical live bytes:** payload currently owned by Plasma objects.
- **Process RSS:** pages mapped into a particular process's page tables.
- **Allocated inode backing:** blocks allocated to the primary tmpfs inode,
  measured by `st_blocks * 512`.

Allocated inode backing is not the same as resident DRAM, but it is what
consumes `/dev/shm` capacity, and it is what `MADV_REMOVE` can release. For
example, a 400 GiB arena may hold only 1 GiB of live objects while nearly
400 GiB of tmpfs blocks remain allocated. Plasma can reuse the free chunks, but
unrelated processes and other tmpfs files cannot use that capacity.

Sparse backing raises two distinct correctness problems:

1. **Startup.** `ftruncate` sets the arena's file length without reserving its
   blocks. During arena initialization, dlmalloc may write to sparse pages
   before the steady-state allocation hooks are active. If tmpfs, quota, or
   cgroup capacity is exhausted at that point, the write can trigger the
   pre-existing `SIGBUS` failure mode. [Sparse bootstrap](#sparse-bootstrap)
   closes this startup window.
2. **Reuse.** `MADV_REMOVE` deliberately makes selected pages sparse again.
   Before such a page is reused, steady-state backing admission must
   synchronously restore its backing, before the allocator mutates the page or
   a client can see it. Relying on a lazy first-write fault is not acceptable.

[ray-project/ray#53261](https://github.com/ray-project/ray/issues/53261) reports
a closely related problem with long-lived Plasma mappings. Configurable jemalloc
for workers ([ray-project/ray#47243](https://github.com/ray-project/ray/pull/47243))
addresses fragmentation in anonymous worker heaps, but not Plasma's shared tmpfs
backing. A later, unmerged experiment
([ray-project/ray#62854](https://github.com/ray-project/ray/pull/62854)) used
worker-side `MADV_DONTNEED` to reduce a releasing worker's RSS. That can remove
the worker's page-table entries, but it intentionally leaves the shared tmpfs
data, and its backing, available to other Plasma clients.

This REP works at a different layer. Once Plasma has actually deleted an object
and dlmalloc considers its chunk free, the REP releases the inode backing of
allocator-certified pages and safely readmits that backing before the pages are
reused.

#### Motivating use case

The proposal is motivated by a reinforcement-learning (RL) training system
operated by the proposal author's organization. In that system, a training job
typically has exclusive use of a Ray cluster and can be restarted independently,
without restarting the cluster. A job consists of multiple roles, and some of
those roles consume large amounts of memory during training without using Ray's
object store. Memory that the object store touched earlier but no longer needs
is unavailable to those roles in two situations:

- **Across job restarts.** A job can fill a node's object store up to its
  default limit of 30% of the node's memory. If the job is then restarted,
  memory-intensive role processes may be scheduled onto that node, and the node
  can run out of memory.
- **Across training steps.** Within a step, one role consumes a large amount of
  memory without using the object store, while another role on the same node
  later fills the object store. After another node fetches the data and the
  objects are released, the memory-intensive role still cannot use that unused
  memory in the next step.

The author reports that the proposed changes have been tested in both scenarios
and delivered the expected improvements. Measurements from those runs are not
part of this REP, and the criteria in
[Test Plan and Acceptance Criteria](#test-plan-and-acceptance-criteria) apply
independently of them.

#### Target workloads

More generally, the primary beneficiaries are long-lived Ray nodes that have all
of the following:

- large object stores, commonly tens or hundreds of GiB;
- repeated creation, eviction, deletion, and reuse of large immutable objects;
- working sets that can fall far below the arena's historical high-water mark;
  and
- other workloads on the node that can make productive use of the released
  memory or `/dev/shm` capacity.

The proposal is not intended to let a logically full object store accept more
objects; spilling and eviction remain responsible for logical capacity. Nor is
it live-object compaction: live objects never move, and free regions separated
by live chunks do not become contiguous.

### Should this change be within `ray` or outside?

This change should be within `ray`.

Only Ray can place hooks at dlmalloc's final-coalesce and pre-metadata-write
commit points and order them relative to Plasma Create, Free, eviction,
shutdown, and error replies. An external process can observe a tmpfs file, RSS,
or `st_blocks`, but it cannot prove page ownership, exclude allocator metadata,
or prevent a sparse page from being mutated before its backing is admitted.

## Stewardship

### Required Reviewers

- [@Kunchd](https://github.com/Kunchd) - Ray Core, raylet, and memory-management
  review.

Additional focused review from Plasma/object-spilling and Linux memory-management
owners is welcome before the proposal leaves draft.

### Shepherd of the Proposal (should be a senior committer)

[@Kunchd](https://github.com/Kunchd) - Ray Core shepherd for this proposal.

## Design and Architecture

### Terminology

| Term | Meaning in this REP |
|---|---|
| Primary arena | The long-lived shared tmpfs mapping from which Plasma normally allocates objects. Fallback files are outside this arena. |
| Chunk | A dlmalloc allocation unit, including allocator bookkeeping. A chunk can span multiple pages, and a page can contain parts of multiple chunks. |
| Logical bytes (`L`) | Bytes currently allocated from the primary arena: `Allocated() - FallbackAllocated()`. Freeing an object reduces this quantity. |
| Backing bytes (`P`) | Blocks allocated to the primary tmpfs file, measured by `fstat(primary_fd).st_blocks * 512`. This is distinct from both logical allocation and process RSS. |
| RSS / PTE | RSS measures resident mappings in one process; a page-table entry (PTE) maps a virtual page in that process. Dropping a mapping does not necessarily release shared file backing. |
| Candidate | A backed, complete page inside an allocator-certified free interior that is eligible for physical reclaim. |
| Recommit / backing admission | Synchronously reserving backing with `fallocate(FALLOC_FL_KEEP_SIZE)` before dlmalloc or a client may write to a potentially sparse page. |
| Allocation envelope | The page-aligned range covering the selected allocation plus the source-local metadata writes needed to allocate or split its chunk. |
| Quantum / Store turn | One synchronous, budgeted trim callback. It returns control to the Store event loop before any successor callback runs. |
| Primary allocation pressure | A pending primary-arena Create or an observed primary allocator OOM, including an OOM followed by successful eviction or fallback recovery. |

### Goals and non-goals

The design has the following goals:

- release allocated tmpfs backing, not just one process's RSS;
- never remove a page that contains live object data or required dlmalloc
  metadata;
- admit backing before every possible write to a sparse or uncertain page;
- preserve the arena's virtual mapping and the normal non-moving allocation
  model;
- base scan progress on fixed page indices rather than on mutable chunk
  topology;
- bound the work done per Plasma Store turn, and give Create and OOM handling
  priority; and
- fail closed whenever page state or backing is uncertain.

The proposed implementation does **not**:

- move live objects or compact the address space;
- replace spilling, eviction, or logical allocation limits;
- reclaim fallback allocations, hugetlb arenas, or non-tmpfs mappings;
- support non-Linux platforms;
- preserve the eager reservation contract of
  `preallocate_plasma_memory=true`;
- pre-fault every admitted page, or protect against unrelated truncation,
  foreign hole punching, hardware faults, or every other source of `SIGBUS`;
  or
- guarantee a hard wall-clock bound on a kernel `MADV_REMOVE` or `fallocate`
  syscall.

If a capability check fails before any hole has been created, the experiment
may be disabled and existing behavior left unchanged. Once a page may be
sparse, however, the allocation path stays fail-closed: it must either
successfully prepare the page or reject the allocation.

### Architecture overview

```mermaid
flowchart LR
  D[Delete or evict] --> F[dlfree]
  F --> H1[post-coalesce hook]
  H1 --> C[mark safe full pages CANDIDATE]

  T[Store trim timer] --> Q[bounded page-index scan]
  Q --> BR[claim CANDIDATE or RETRY_PENDING range]
  BR --> M[MADV_REMOVE]
  M -->|success| NR[NEEDS_RECOMMIT]
  M -->|EAGAIN| RP[RETRY_PENDING]
  RP --> Q

  CR[Create] --> DL[dlmalloc selects source]
  DL --> H2[pre-write hook]
  H2 --> E[compute allocation envelope]
  E -->|backing required| FA[fallocate KEEP_SIZE]
  FA --> CO[COMMITTED]
  E -->|already backed| CO
  CO --> AM[allocator metadata mutation]
  AM --> R[return writable buffer]
```

Each component has a deliberately narrow responsibility:

| Component | Responsibility |
|---|---|
| dlmalloc adapter | Invoke a post-coalesce observation hook on free, and a pre-first-write admission hook on every allocation source path. |
| `PlasmaAllocator` | Own the two page bitmaps, the reclaimable-page count, the in-flight claim, bootstrap preparation, and preparation errors. |
| `PhysicalPageTrimmer` | Own a single persistent page cursor for both candidates and retries, apply the logical/backing policy, and run bounded REMOVE quantums. |
| `PlasmaStore` | Serialize Create, Free, and trim; prioritize Create and OOM recovery; translate preparation errors; and stop callbacks before shutdown. |

The proposed implementation does not add a thread that mutates the allocator.
Each small, synchronous trim quantum runs in an existing Store callback and
posts at most one successor.

### Exact accounting domain

The controller compares quantities taken from the same primary arena:

- `L` is the logical live bytes allocated from the primary arena;
- `P` is `fstat(primary_fd).st_blocks * 512`; and
- `ratio = L / P` when `P > 0`. When `P = 0`, there is no measured backing to
  reclaim, and the controller does not divide.

`Allocated()` counts logical bytes in both the primary arena and actual
fallback files, while `FallbackAllocated()` counts only fallback-file bytes.
Therefore `L = Allocated() - FallbackAllocated()`, and fallback files are
excluded from both the numerator and the denominator. The controller samples
the actual primary file descriptor rather than rediscovering the unlinked file
by path.

`P` reflects filesystem block accounting; it is neither process RSS nor
necessarily resident DRAM. Successfully advised bytes and the observed decrease
in `P` are reported separately, because delayed filesystem accounting or an
already sparse range can make them differ.

The ratio decides **when** to reclaim. It never decides **which** pages are
safe to reclaim; only the allocator hooks and the page ledger establish that.

### Allocator hooks and the fixed page-state ledger

The allocator keeps two fixed bitmaps, `reclaimable` and `recommit_required`,
each with one bit per primary-arena page. Together they encode four persistent
states. The numeric encoding is an implementation detail, not a compatibility
contract:

| Bits `(reclaimable, recommit_required)` | State | Meaning |
|---|---|---|
| `00` | `COMMITTED` | No known hole risk. The page may hold live data, protected metadata, or conservatively tracked free space. |
| `10` | `CANDIDATE` | A backed page certified as a metadata-safe interior of a current free chunk. |
| `01` | `NEEDS_RECOMMIT` | Initially sparse or possibly removed. Admission is required before any write, but no further REMOVE is pending. |
| `11` | `RETRY_PENDING` | A metadata-safe free page whose REMOVE returned a retryable result. It remains eligible for REMOVE and requires admission before reuse. |

With 4 KiB pages, the two bitmaps together cost about 1.875 MiB for a 30 GiB
arena, 6.25 MiB for 100 GiB, and 64 MiB for 1 TiB. Candidate and retry
discovery share the same `reclaimable` bitmap and page cursor; there is no
separate region retry bitmap or retry cursor.

The stable-state transitions are:

```text
COMMITTED                  --post-free certification--> CANDIDATE
CANDIDATE / RETRY_PENDING  --REMOVE succeeds----------> NEEDS_RECOMMIT
CANDIDATE / RETRY_PENDING  --REMOVE returns EAGAIN-----> RETRY_PENDING
CANDIDATE / RETRY_PENDING  --other issued REMOVE error-> NEEDS_RECOMMIT
CANDIDATE / RETRY_PENDING  --REMOVE not attempted------> unchanged
CANDIDATE                  --allocation admitted------> COMMITTED
NEEDS_RECOMMIT / RETRY_PENDING --fallocate succeeds----> COMMITTED
any envelope state         --admission fails----------> unchanged
```

The safety asymmetry is intentional. A false positive in `recommit_required`
costs an extra `fallocate`; a false negative can cause `SIGBUS` and is
forbidden. Metrics, `st_blocks`, and an observed zero-filled page never clear
this bit. Both `NEEDS_RECOMMIT` and `RETRY_PENDING` require backing admission
before any allocator or client write; only `RETRY_PENDING` remains scheduled
for REMOVE.

An in-flight REMOVE is represented separately, by a single claimed range that
records its address and page interval. This is the transient busy state, not a
fifth bitmap encoding. The claim, the syscall, and the matching finalization
all run synchronously while allocation and free are excluded, and the
allocation and free entry points reject an outstanding claim rather than
waiting on it. Admission also runs synchronously. Because it leaves the bitmap
unchanged until backing preparation succeeds, it needs neither a commit claim
nor a bitmap rollback on failure. When the raylet process exits, the unlinked
arena, the ledger, and any in-flight state are destroyed together.

### Sparse bootstrap

Sparse bootstrap is a startup-only safety mechanism, not a trim phase: it
performs no steady-state reclaim and reports no reclaimed bytes. It closes the
pre-existing `SIGBUS` window during arena initialization, when dlmalloc may
write to sparse pages before the steady-state allocation hooks are active.
Pages that this proposal's `MADV_REMOVE` later makes sparse are handled
separately, by backing admission on the Allocate path.

Because the primary file is sparse after `ftruncate`, the page ledger cannot
optimistically start with every page marked `COMMITTED`. Bootstrap therefore
proceeds in this order:

1. Validate tmpfs, page geometry, `MADV_REMOVE`, and `FALLOC_FL_KEEP_SIZE`
   support before enabling removal.
2. Identify and synchronously reserve the complete write set used to construct
   the initial dlmalloc segment and install the hooks.
3. Permanently classify allocator control pages as `COMMITTED`.
4. Initialize every remaining data page whose backing is unproven as
   `NEEDS_RECOMMIT`.
5. Enable trimming only after the pre-write hook covers every allocation source
   path.

The bootstrap write set is defined by allocator semantics, not merely by the
first and last raw file pages. It includes the initial segment header, the
actual `init_top` trailing header and `TOP_FOOT` placement, and any first-split
metadata write that can occur before the normal pre-write hook takes control.
The implementation must prove this with source assertions and a
capacity-constrained Linux test; inferring safe initialization from `st_blocks`
is not allowed.

An environment that fails the pre-bootstrap capability gates stays on the
existing non-trimming path. Once bootstrap has begun reserving the
initialization write set and classifying pages, however, a bootstrap failure
aborts Store startup. After establishing sparse-page state, bootstrap must not
silently fall back to lazy faults or drop the admission hook.

### Free path: certify reclaim candidates

The post-free hook runs under the allocator mutation gate once dlmalloc has
determined the final coalesced chunk. It receives that chunk's interval and
bookkeeping size, along with the original chunk being released. Some bin-link
writes happen after the hook; the pages they touch remain protected, and
trimming cannot interleave with these allocator mutations.

The final chunk's leading bookkeeping contains its header and free-list links,
including tree links where applicable. For an ordinary free chunk, the footer
is stored in the next chunk's `prev_foot` at `chunk_end`, outside the half-open
free interval. The top chunk instead borders a reserved segment tail that
contains a fake trailing header; that tail also lies outside the reclaimable
interval. The outer bounds for eligible complete pages are therefore:

```text
safe_begin = AlignUp(chunk_begin + required_leading_metadata, page_size)
safe_end   = AlignDown(chunk_end, page_size)
```

The leading pages remain protected even if bookkeeping occupies only part of a
page. The trailing partial page, if any, cannot be removed either, because it
also contains boundary metadata belonging to the next chunk or the reserved
tail. If `chunk_end` is page-aligned, that metadata begins on the next page, so
there is no unconditional last-page exclusion. An empty aligned interior yields
no candidates.

#### Locating the protected header and prefix

The header address comes from dlmalloc's own free operation.
`PlasmaAllocator::Free` passes the allocation address to `dlfree()`, which
recovers the original chunk with `mem2chunk(mem)` by subtracting two `size_t`
words from the user pointer. If a free predecessor is merged, dlmalloc moves
`p` back to that predecessor; merging forward extends the size instead. The
header to preserve is therefore the one at the **final coalesced `p`**, which
need not be the original chunk address.

The post-free hook passes that final pointer, the chunk size, and
`bookkeeping_size` to `PlasmaAllocator::AfterFreeHook` / `MarkFreeRange`. The
table below lists the four roles a free chunk can have, the metadata each role
keeps inside the chunk, and the leading prefix that the hook protects. The
chunk address is always the final `p`; the role determines only the size of the
prefix, not how the header is found.

| Free-chunk role | Metadata in the chunk | Leading prefix `k` supplied by the post-free hook |
|---|---|---|
| smallbin | `malloc_chunk`: `prev_foot`, `head`, `fd`, `bk`. | `sizeof(malloc_chunk)` |
| treebin | The same fields plus `child[2]`, `parent`, and `index`. | `sizeof(malloc_tree_chunk)` |
| designated victim (`dv`) | `p->head` remains in the chunk, but bin links are not maintained while it is the dv. The dv pointer and its cached size live in `malloc_state`. | Conservatively use `sizeof(malloc_chunk)` when `is_small(s)`, otherwise `sizeof(malloc_tree_chunk)`. |
| top | `p->head` remains in the chunk. The top pointer and its cached size live in `malloc_state`, and a fake trailing header also exists in the reserved segment tail. | Conservatively use `sizeof(malloc_tree_chunk)`. |

The dv and top prefixes are conservative exclusions; they do not claim that
those chunks currently use every field of a list or tree node. In particular,
caching `dvsize` or `topsize` in `malloc_state` does not remove the chunk's own
`head`, so the hook does not shrink the dv prefix to one word or the top prefix
to zero. The reserved top tail is excluded separately, by the chunk-end
boundary. Together, these allocator-supplied boundaries establish the protected
interval before page alignment.

The two figures below show the same addresses before and after one successful
REMOVE, with no intervening allocation. The example assumes 64-bit words and
pointers, no neighbor coalescing, `mem = 4160`, a 16 KiB chunk, and 64 bytes of
large-chunk bookkeeping. Thus `p = 4160 - 16 = 4144`, `metadata_end = 4208`,
and `chunk_end = 20528`. Page alignment leaves only `[8192, 20480)` eligible.
Both boundary pages stay backed, and neither the virtual mapping nor the
surviving metadata moves.

![Before REMOVE: header and free interior are backed.](2026-08-19-plasma-physical-page-reclamation/header-before-remove.png)

![After REMOVE: the same header stays backed while the complete interior pages lose backing.](2026-08-19-plasma-physical-page-reclamation/header-after-remove.png)

The following flowchart traces where the protected address range comes from and
how it is excluded from removal:

```mermaid
flowchart TD
  A["PlasmaAllocator::Free calls dlfree(mem)"]
  A --> B["Recover the original chunk<br/>p = mem2chunk(mem)<br/>p = (char*)mem - 2 * sizeof(size_t)"]
  B --> C["Coalesce adjacent free chunks<br/>A free predecessor moves p backward<br/>Keep final chunk start p and size s"]
  C --> D{"Which role does the final free chunk have?"}
  D -->|smallbin| E["k = sizeof(malloc_chunk)"]
  D -->|treebin| F["k = sizeof(malloc_tree_chunk)"]
  D -->|dv| V["Conservative prefix k<br/>is_small(s): sizeof(malloc_chunk)<br/>otherwise: sizeof(malloc_tree_chunk)"]
  D -->|top| T["k = sizeof(malloc_tree_chunk)<br/>Conservative prefix; head remains in the chunk"]
  E --> G["Post-free hook passes final p, s, k<br/>to PlasmaAllocator::MarkFreeRange"]
  F --> G
  V --> G
  T --> G
  G --> H["Protect the leading prefix [p, p + k)<br/>safe_begin = AlignUp(p + k, page_size)<br/>safe_end = AlignDown(p + s, page_size)"]
  H --> I["Certify eligible complete interior pages<br/>Later MADV_REMOVE uses only those pages<br/>Every page touched by the surviving metadata is excluded"]
  I --> J["Surviving allocator metadata stays in place<br/>The pages containing it keep their backing"]
  classDef preserved fill:#fff0d9,stroke:#825000,color:#533400;
  class G,H,J preserved;
```

#### Marking candidates

Each Free marks only the newly exposed window: the released chunk and the old
adjacent bookkeeping, rounded outward to include newly complete pages and then
intersected with the safety bounds above. Existing free neighbors keep their
ledger state, so their interiors are not rescanned. After coalescing, an old
internal header is no longer allocator metadata, and its page can become
eligible; the surviving outer header and neighboring live pages remain
protected.

Within that window, `COMMITTED` pages become `CANDIDATE`. `NEEDS_RECOMMIT` and
`RETRY_PENDING` pages keep their states, because freeing a chunk does not prove
that a previously removed page has backing.

Free never calls `MADV_REMOVE` synchronously. Ledger marking still scales with
the span of safe pages and bitmap words and must be benchmarked, but Free
avoids size-dependent kernel hole-punching work, and deferring removal lets the
trim policy coalesce adjacent candidates.

### Trim path and topology-independent bounded progress

The controller starts trimming only after `L/P` has stayed below
`plasma_physical_trim_start_ratio` continuously for
`plasma_physical_trim_low_ratio_grace_ms`, and it stops when `L/P` reaches
`plasma_physical_trim_stop_ratio`. While trimming, each Store turn:

1. enters the allocator mutation gate and suspends if primary allocation
   pressure is pending;
2. resamples `L` and `P`;
3. scans the fixed page-state array, starting from a persistent `page_cursor`;
4. claims the next run of contiguous set bits in `reclaimable` (`CANDIDATE`
   or `RETRY_PENDING`), capped at 4 MiB per range;
5. calls `MADV_REMOVE` on the claimed range and finalizes its page states as
   described below;
6. advances the cursor past every inspected range, including ranges that
   failed; and
7. stops at the 128 MiB scan budget, the end of the arena, an error, or the
   soft 10 ms deadline, then resamples usage and returns control to the event
   loop.

A range that has already been claimed is finalized even if scanning it crossed
the deadline. Create requests that arrive during the turn run after the
synchronous turn returns.

No raw dlmalloc pointer, chunk offset, or topology generation is retained
across turns. Allocations and frees update page states but never reset the
page cursor.

Let `N` be the number of pages in the arena, and let
`B = plasma_physical_trim_quantum_bytes / page_size` (32,768 pages with the
proposed defaults) be the maximum number of pages scanned per turn. Because no
allocator mutation erases cursor progress, a full pass completes once the
cumulative number of inspected pages reaches `N`. If every turn consumes its
full budget, that takes `ceil(N / B)` turns. The soft deadline, a state
transition, or Create/OOM suspension can end a turn early, so the design does
not claim an unconditional bound on the number of turns. This is a
bounded-progress **mechanism**, not a guarantee that every free page is
reclaimed: an adversarial workload may reuse a candidate before it is removed.

Pages freed behind the cursor stay marked. When the cursor reaches the end of
the arena and reclaimable pages remain, the next quantum wraps around to page
zero. Allocation and Free do not trigger an immediate restart. A successfully
removed page has its `reclaimable` bit cleared, so wrapping around does not by
itself advise that page again.

This design replaces the earlier chunk scanner's bounded catch-up policy. The
fixed page cursor never needs to reconstruct a chunk prefix after a topology
change, or to distinguish a normal pass from a special catch-up pass. Ordinary
wraparound still occurs, and there is no fixed limit of two passes per trimming
episode. Each turn remains bounded, while new candidates, allocation pressure,
and policy determine whether later turns run.

`NO_PROGRESS` means that the count of reclaimable pages has reached zero, not
that the last syscall failed to lower `st_blocks`; establishing it does not
require a full scan. While the free generation is unchanged, controller checks
perform no page scan. A Free that adds newly eligible pages increments the
generation, and the next check returns the controller to `IDLE`, where it
starts a fresh low-ratio grace period if trimming is eligible. A range that
returned `EAGAIN` remains reclaimable, so retry work keeps the controller active
without needing a new Free. Retry timing is described in
[`MADV_REMOVE` and remove-retry semantics](#madv_remove-and-remove-retry-semantics).

### Allocate path: transactional pre-write backing admission

Admitting backing after `dlmalloc` returns would be too late. Depending on the
source path, dlmalloc may unlink a bin entry, update headers, split off a
remainder, write boundary tags, or update the designated-victim or top chunk
before it returns the user pointer.

Every small-bin, tree-bin, designated-victim, and top-chunk source path
therefore calls the preparation hook after selecting the source interval but
before its first metadata mutation. The hook receives the selected chunk, the
source size, and the allocation size, and it computes a page-aligned allocation
envelope. The safety argument distinguishes three kinds of write targets:

- process-local allocator state, which lies outside the primary file;
- non-local bin/tree neighbor nodes and other allocator metadata inside the
  primary mapping, which must already be on protected `COMMITTED` pages; and
- source-local pages, which may be candidates or may require recommit, and
  therefore belong to the **sparse-capable allocation envelope**.

The sparse-capable envelope includes:

- the allocated chunk header and any alignment padding that will be written;
- chunk-local free-list or split bookkeeping inside the primary arena;
- a split remainder's header and trailing boundary tag;
- object data, object metadata, and the mutable Plasma header exposed to the
  client; and
- any adjacent allocator word that the selected path writes before returning.

Process-local allocator state, such as bin roots or `malloc_state`, must also
wait until admission succeeds, but its addresses are not part of the file
envelope. Likewise, links in distant free nodes must not expand a small
allocation into an arena-spanning `fallocate`; their metadata pages are already
protected. Allocator-path tests must establish that every write target in the
primary arena is either protected metadata or covered by the envelope. At
runtime, the hook only validates the selected interval and computes its
envelope; it does not enumerate and classify each distant metadata write.

Untouched tail bytes of the source free chunk are excluded from the envelope.
For the pages in the envelope:

1. allocation enters under the same allocator serialization gate, with no
   outstanding REMOVE claim;
2. if any page in the envelope has `recommit_required` set, a single
   `fallocate(FALLOC_FL_KEEP_SIZE)` call covers the whole envelope, including
   any already backed pages between sparse ones;
3. once preparation succeeds, both bitmap bits are cleared across the
   envelope, canceling any candidate or pending retry there; and
4. dlmalloc may then cross its mutation point and return the allocation.

On failure, the bitmap has not yet changed, so candidate and retry-pending
pages keep their previous states without any rollback. Allocator topology is
unchanged, no buffer or object-table entry is exposed, and the Create request
receives a typed error. The implementation must not retry this failure through
GC, spilling, or a fallback allocation, because doing so would hide the backing
admission failure.

`fallocate` reserves blocks for the admitted tmpfs range at the time of the
call. It does not pre-fault worker PTEs, and it cannot protect against a later
foreign truncate or hole punch. These limitations do not weaken the allocator
invariant within Ray's ownership boundary.

### Trigger policy and state machine

```mermaid
stateDiagram-v2
  [*] --> DISABLED: disabled by configuration or preflight
  [*] --> IDLE: enabled and startup validation succeeds
  IDLE --> TRIMMING: L/P below plasma_physical_trim_start_ratio for plasma_physical_trim_low_ratio_grace_ms
  TRIMMING --> IDLE: L/P reaches plasma_physical_trim_stop_ratio
  IDLE --> SUSPENDED_OOM: primary allocation pressure
  TRIMMING --> SUSPENDED_OOM: primary allocation pressure
  NO_PROGRESS --> SUSPENDED_OOM: primary allocation pressure
  SUSPENDED_OOM --> IDLE: separate callback observes no pending primary Create
  TRIMMING --> NO_PROGRESS: no reclaimable pages remain
  NO_PROGRESS --> IDLE: new eligible pages or L/P reaches plasma_physical_trim_stop_ratio
```

`DISABLED` describes only the trim controller. If a fatal trim error occurs
after holes may exist, new removal is fused off, but page-state tracking and
allocation admission stay active until the arena is destroyed. Disabling the
trim controller must never disable them.

`SUSPENDED_OOM` means that trimming is suspended because of primary allocation
pressure. A pending primary-arena Create or an observed primary allocation OOM
cancels scheduled trimming and enters this state, giving Create, spilling, and
eviction recovery priority. An observed OOM still counts as pressure even if a
later allocation succeeds, whether through eviction recovery or fallback. A
device-selection error is not primary-arena pressure.

Once no primary Create remains pending, a separate zero-delay callback returns
the controller to `IDLE` without sampling usage or reclaiming pages. The first
usage sample then waits for `plasma_physical_trim_check_interval_ms`, and
trimming requires a fresh `plasma_physical_trim_low_ratio_grace_ms` period
below the start ratio. With the defaults, resuming therefore takes a separate
callback, a 1 s wait before sampling, and a new 30 s low-ratio grace period;
there is no separate OOM-resume cooldown setting.

Normal foreground traffic follows a different scheduling rule. While the
controller is `TRIMMING`, processing a Create, Get, or Seal request replaces the
ordinary trim continuation with an eligibility check at a fixed delay of
`plasma_physical_trim_foreground_max_defer_ms`. Later requests do not extend
that deadline, and existing controller checks, including retry backoff, are
preserved. When the deadline fires, the check still tests allocation pressure
and trim eligibility; it guarantees neither that a quantum runs nor a hard
execution time. If it does run a quantum and trimming continues, the next
ordinary continuation waits at least one controller-check interval. This rule
keeps continuous foreground traffic from postponing the eligibility check
indefinitely while still leaving room to serve requests.

In `NO_PROGRESS`, the controller performs no page scan while the free
generation is unchanged. A newly eligible page, or the ratio reaching the stop
threshold, returns it to `IDLE`. If trimming remains eligible, a transient
`EAGAIN` leaves retry work in `TRIMMING`, which uses the ordinary
controller-check interval as backoff without requiring a new Free.

### Bounded execution, concurrency, and shutdown

With the default configuration, each quantum is limited to:

- inspecting at most 128 MiB worth of ledger pages;
- at most 4 MiB per `MADV_REMOVE` call; and
- a 10 ms soft wall-clock budget, checked before starting another claim and
  after an interrupted syscall.

Because claimed ranges within a turn do not overlap, successfully advised bytes
cannot exceed the inspected address-space budget. This limit follows from the
scan; it is not a separate cap on advised bytes. There is also no separate
32-call cap: fragmented ranges and `EINTR` retries can produce more than
`128 MiB / 4 MiB` calls.

The deadline is soft for two reasons: the controller cannot interrupt a kernel
syscall that is already running, and a range that has already been claimed is
finalized even if scanning it crossed the deadline. PoC-A's latency
measurements therefore inform the 4 MiB cap, while real Store Create latency
remains an acceptance measurement.

The ledger is accessed within the same external serialization domain as
allocator mutation, so it does not need its own page-state mutex. If a
dedicated state lock is used now or introduced later, the mandatory lock order
is:

```text
allocator mutation gate -> page-state lock
```

REMOVE and backing admission run synchronously while allocator mutation is
excluded. The callback checks for already queued Create pressure before
starting a turn. Because new event-loop requests cannot be observed inside a
synchronous turn, Create priority applies between quantums: a request that
arrives during claim, REMOVE, or finalization waits for the current Store
critical section to finish. The budgets limit how much work happens before
yielding, but they do not impose a hard bound on request latency. Each callback
returns and posts at most one successor. Shutdown first prevents new quantums,
then waits for the current synchronous turn to finish before destroying the
allocator, file descriptor, page ledger, or Store callbacks.

An implementation that offloads syscalls to another thread must preserve
explicit range ownership, quarantine in-flight ranges from allocator reuse,
cancel or join outstanding work at shutdown, and prove the same lock order.
Offloading is therefore not an implementation detail; it cannot be added
without revisiting the concurrency proof.

### `MADV_REMOVE` and remove-retry semantics

On a writable shared tmpfs mapping, Linux documents `MADV_REMOVE` as punching a
hole in the underlying file while preserving the VMA and the file length. A
later read returns zeros, and a later write allocates backing again
([`madvise(2)`](https://man7.org/linux/man-pages/man2/madvise.2.html)).

Once a REMOVE call may have entered the kernel, finalization sets
`recommit_required` on every page in the issued range, even if the call's
effect was partial or unknown. On success, finalization clears `reclaimable`,
producing `NEEDS_RECOMMIT`. On a retryable result, it keeps `reclaimable` set,
producing `RETRY_PENDING`. If REMOVE was never attempted, finalization
preserves the previous state.

`EINTR` retries the same range immediately; if the soft quantum deadline has
expired by the time an interrupted call returns, the result is treated as
`EAGAIN`. `EAGAIN` ends the current quantum. If the ratio still calls for
trimming, the controller stays in `TRIMMING` and schedules its next check after
`plasma_physical_trim_check_interval_ms`. A permanent error instead disables
new removal while keeping backing admission active.

By this point, the cursor has already advanced past the failed range.
Subsequent quantums continue through the rest of the arena, then wrap around
and revisit any retry-pending pages. Even if the failure occurred on the final
candidate, work remains scheduled without any intervening Allocate or Free.
There is no separate retry pass or exponential backoff, and the next callback
does not necessarily retry the failed range. Allocation pressure, ratio
changes, the remaining scan distance, and event-loop scheduling can all delay a
revisit, so the check interval does not bound when that range will be retried.

An allocation that overlaps a retry-pending range must admit its envelope
before reusing those pages. Success clears both bits only within that envelope;
any non-overlapping retry-pending tail remains eligible for the same cursor.
Ordinary `NEEDS_RECOMMIT` pages have no pending REMOVE work and are skipped.
This preserves retry progress without dynamic retry metadata and without
repeatedly advising pages that were already removed.

### Environment gates and error handling

The experiment is eligible only when all of the following hold:

- Linux with 4 KiB normal pages and `MADV_REMOVE`;
- one writable `MAP_SHARED`, tmpfs-backed primary arena identified by its fd;
- no huge pages, and `preallocate_plasma_memory=false`;
- a successful non-destructive capability probe for the required
  `FALLOC_FL_KEEP_SIZE` behavior; and
- valid, non-overflowing ratio, alignment, byte, and timing configuration.

If an unsupported environment is detected before any removal, the raylet logs
the reason and leaves the trimmer disabled; raylet startup proceeds normally.

For REMOVE, `EINTR` is retried immediately until the soft deadline is reached,
and `EAGAIN` yields to the interval-based continuation described above. Every
issued range keeps its recommit requirement. A permanent error fuses off new
trimming, increments an errno-labeled metric, and leaves admission in place.

For allocation admission:

- `EINTR` retries the same sparse-capable envelope; this synchronous admission
  loop has no configured limit on attempts or time;
- `ENOSPC` and `EDQUOT` map to a backing-store-capacity status, which surfaces
  as the ordinary Object Store full error seen by `ray.put`;
- every other errno, including `ENOMEM`, maps to a distinct backing-store error
  that follows the existing unexpected-error path; and
- no error permits allocator mutation, buffer exposure, object-table insertion,
  a GC/spill retry, or a fallback allocation.

`ENOMEM` remains distinct because it does not unambiguously indicate that tmpfs
or quota capacity is exhausted. Reclassifying it as Object Store full would
require portable kernel evidence, and this REP does not propose doing so.

If the startup probe finds `EOPNOTSUPP` or `ENOSYS`, the experiment is
disabled. If an invariant, fd, or range error such as `EINVAL`, `EBADF`, or
`EFBIG` appears after holes may exist, the trimmer is fused off and allocations
remain fail-closed. Propagation to task returns follows the existing wrapped
Object Store error path. Uniform propagation through every object-transfer path
is a separate completion criterion and is not claimed here.

### Configuration

The proposed configuration is internal, experimental, and disabled by default.

| Ray configuration | Default | Meaning |
|---|---:|---|
| `plasma_physical_trim_enabled` | `false` | Enable the trimmer after environment and bootstrap validation. |
| `plasma_physical_trim_start_ratio` | `0.50` | Become eligible to start when `L/P` is strictly below this value. |
| `plasma_physical_trim_stop_ratio` | `0.60` | Stop when `L/P` reaches this value. |
| `plasma_physical_trim_low_ratio_grace_ms` | `30000` | How long `L/P` must stay continuously below the start ratio. |
| `plasma_physical_trim_check_interval_ms` | `1000` | Interval for idle and no-progress checks and for retry backoff; also the wait before the first usage sample after allocation pressure clears. |
| `plasma_physical_trim_quantum_bytes` | `128 MiB` | Maximum scan/advice work per Store turn. |
| `plasma_physical_trim_syscall_bytes` | `4 MiB` | Maximum range per `MADV_REMOVE` call. |
| `plasma_physical_trim_quantum_time_ms` | `10` | Soft scan/syscall time budget per turn. |
| `plasma_physical_trim_min_yield_ms` | `0` | Minimum delay before an ordinary continuation; a fixed foreground eligibility check may run earlier. |
| `plasma_physical_trim_foreground_max_defer_ms` | `1000` | Fixed delay from the first Create/Get/Seal request during trimming to an eligibility check; later requests do not extend it. Zero disables this deferral. |

Validation requires page-aligned byte limits,
`page_size <= syscall_bytes <= quantum_bytes`,
`0 < start_ratio < stop_ratio <= 1`, and non-overflowing timing values.
The number of syscalls is observed rather than capped. Dividing
`quantum_bytes` by `syscall_bytes` predicts the count only for contiguous,
full-size ranges without retries.

### Observability

The final implementation must report policy inputs, page-state truth, requested
work, observed reclaim, and allocation admission separately:

| Metric family | Purpose |
|---|---|
| Primary logical/backing bytes and `L/P` | Report the controller inputs for the exact primary fd. |
| Ledger storage, persistent page states, and in-flight claims | Report bitmap bytes and counts of `COMMITTED`, `CANDIDATE`, `NEEDS_RECOMMIT`, and `RETRY_PENDING` pages; observe the in-flight claim separately. |
| Scanned pages/words, cursor, full-ledger passes, and `NO_PROGRESS` | Compare each turn with `B`, report quantums per pass, and demonstrate topology-independent bounded inspection. |
| Advised versus observed-reclaimed bytes | Keep requested `MADV_REMOVE` work separate from the change in `st_blocks`. |
| Quantum/REMOVE counts, ranges, errno, total duration, and maximum call duration | Expose scan and range limits, soft-deadline behavior, amplification, retries, and serialized stalls. |
| Whole-envelope `fallocate` calls, bytes, errno, repeated prepares, total duration, and maximum call duration | Expose the cost, redundancy, and failures of backing admission. |
| Create p50/p99/p999/max latency | Measure end-to-end user-visible impact rather than inferring it from syscall timing. |

The existing aggregate `object_store_physical_bytes` metric remains available
for compatibility, but it is not used as the denominator because it may include
fallback files. High-cardinality page offsets stay in debug/test telemetry
rather than in exported labels.

## Compatibility, Deprecation, and Migration Plan

This proposal does not change the user-facing Python API, the object ID format,
the shared-memory layout, or logical capacity. Existing clusters keep their
current behavior because the feature is off by default, and fallback allocation
and spilling behave as before when trimming is disabled.

Enabled mode requires an internal extension to the Plasma reply status to
report backing admission failures. `ENOSPC` and `EDQUOT` surface through the
ordinary Object Store full path; other backing errors remain distinct. Because
the raylet and Plasma clients are deployed as a single Ray version, this
internal protocol extension does not promise mixed-version compatibility.

The rollout plan is:

1. Merge the allocator hooks, page ledger, controller, Store integration,
   protocol changes, metrics, and tests with reclamation disabled by default.
2. Document the feature as experimental and limited to Linux and tmpfs.
3. Canary it only on normal-page primary arenas with
   `preallocate_plasma_memory=false` and monitored tmpfs headroom.
4. Compare Create latency, backing, reclaim/recommit churn, capacity errors,
   `SIGBUS`/OOM events, and object correctness against control nodes.

Disabling the configuration and restarting the raylet restores the existing
non-trimming behavior on the newly created arena; the previous unlinked arena is
destroyed along with the old process. Within a running arena, however, fusing
or disabling the trim controller must not disable admission for holes that may
already exist.

`preallocate_plasma_memory=true` is intentionally incompatible. Preallocation
exists to reserve backing up front and reduce later allocation-fault failures
([current source](https://github.com/ray-project/ray/blob/71df1551d91571a5fef508b8330f401e90f86170/src/ray/object_manager/plasma/dlmalloc.cc#L179-L189)).
Punching holes would revoke that guarantee while the option still claims to be
active.

## Test Plan and Acceptance Criteria

### Reproducible evidence boundary

An early standalone prototype reportedly reclaimed roughly 24 GiB of tmpfs
backing from a 36 GiB arena at about 12 GiB/s while validating retained
objects. However, its source, raw output, and full host environment were never
published, and it quarantined objects before calling `dlfree`. This REP
mentions it only as the origin of the investigation and does not rely on it as
evidence.

Three focused public PoCs are available at the immutable artifact commit
[`a2af81b`](https://github.com/wuxueyang96/enhancements/commit/a2af81b5a7b045638b9895eba994385230cfea74),
with build and run instructions in
[`README.md`](https://github.com/wuxueyang96/enhancements/blob/a2af81b5a7b045638b9895eba994385230cfea74/poc_plasma_reclaim/README.md).
The authoritative result set is
[`results/latest/`](https://github.com/wuxueyang96/enhancements/tree/a2af81b5a7b045638b9895eba994385230cfea74/poc_plasma_reclaim/results/latest),
which includes commands, environment details, manifests, source hashes, and
checksums.

PoC-A is an independent C harness that exercises the syscall. PoC-B and PoC-C
use a file-backed dlmalloc mspace and reproduce the **superseded chunk-cursor
and controller algorithms**. They do not test the proposed 2-bit page ledger,
the pre-write dlmalloc hook, whole-envelope recommit, PlasmaStore ordering, the
CreateRequestQueue, protocol errors, shutdown, or real Create latency.

The published results come from a single Linux 5.15 x86_64 host with 32
available CPUs, one NUMA node, 4 KiB pages, tmpfs `/dev/shm`, shmem THP set to
`never`, and zero memory PSI during PoC-A. They were used to select the proposed
parameters and to reject the old mechanisms; they do not establish production
readiness.

### Focused PoC results

#### PoC-A: `MADV_REMOVE` latency versus present PTEs

`poc_a_hole_punch_latency.c` varies the number of extra mappings (`M`), the
number of mappings with present PTEs (`P`, not to be confused with backing
bytes), whether clients are parked or active, and the advice size. Each
published cell used three randomized rounds, each with 32 warmups and 1,024
samples. Every sample observed a decrease in `st_blocks` and zero-fill, with no
syscall, backing, or validation failures. The aggregate results are in
[`poc_a_summary.csv`](https://github.com/wuxueyang96/enhancements/blob/a2af81b5a7b045638b9895eba994385230cfea74/poc_plasma_reclaim/results/latest/poc_a_summary.csv).

| M | P | Mode | Range | Mean p50 | Mean p99 | p50 throughput |
|---:|---:|---|---:|---:|---:|---:|
| 64 | 0 | parked | 4 MiB | 0.271 ms | 0.336 ms | 14,790 MiB/s |
| 256 | 0 | parked | 4 MiB | 0.305 ms | 0.423 ms | 13,106 MiB/s |
| 8 | 8 | parked | 4 MiB | 0.737 ms | 0.788 ms | 5,426 MiB/s |
| 32 | 32 | parked | 4 MiB | 1.713 ms | 1.781 ms | 2,335 MiB/s |
| 64 | 64 | parked | 4 MiB | 2.967 ms | 3.055 ms | 1,348 MiB/s |
| 64 | 64 | parked | 16 MiB | 11.772 ms | 12.186 ms | 1,359 MiB/s |

The number of mappings with present PTEs matters far more than the total number
of mappings. At `P=64`, growing the range from 4 MiB to 16 MiB improves p50
throughput by less than 1% while raising mean p99 from 3.055 ms to 12.186 ms.
This supports the proposed 4 MiB cap. PoC-A does not measure end-to-end Store
Create p99, and high-fanout active mappings on a non-oversubscribed host remain
unmeasured.

#### PoC-B: superseded chunk-cursor liveness evidence

`poc_b_cursor_rebuild.cc` places a known free range behind a large prefix of
live 512-byte objects, then mutates the allocator topology at a configured
cadence while the old scanner reconstructs its validation prefix.
[`poc_b_summary.csv`](https://github.com/wuxueyang96/enhancements/blob/a2af81b5a7b045638b9895eba994385230cfea74/poc_plasma_reclaim/results/latest/poc_b_summary.csv)
reports:

| Live prefix objects | Cadence | Mutation phase | Same-cursor recovery |
|---:|---:|---|---|
| 200K | 0 (stable control) | reached in 3 quantums | not needed |
| 200K | 8 | reached in 3 quantums | not needed |
| 200K | 4 | reached in 3 quantums | not needed |
| 200K | 2 | reached in 4 quantums | not needed |
| 200K | 1 | not reached in 4,000 quantums | reached in 2 quantums |
| 500K | 0 (stable control) | reached in 8 quantums | not needed |
| 500K | 1 | not reached in 400 quantums | reached in 7 quantums |
| 1M | 0 (stable control) | reached in 15 quantums | not needed |
| 1M | 1 | not reached in 400 quantums | reached in 15 quantums |

This demonstrates a mechanism-level liveness failure of the old
generation-reset cursor, not live-data corruption. Stable controls reach the
target quickly, whereas cadence-1 mutation repeatedly discards prefix progress.
The proposed 2-bit ledger does not use this mechanism, so PoC-B serves as a
rejection test for the old design and as a scale input for new
bounded-page-cursor tests, not as validation of the proposed implementation.

#### PoC-C: superseded controller amplification evidence

`poc_c_active_trim_churn.cc` drives the old standalone chunk scanner and
controller against a real file-backed mspace for 2,500 quantums, performing
eight small Allocate/Free operations per turn and checksumming retained objects.
Raw telemetry is published as
[`poc_c.csv`](https://github.com/wuxueyang96/enhancements/blob/a2af81b5a7b045638b9895eba994385230cfea74/poc_plasma_reclaim/results/latest/poc_c.csv)
and
[`poc_c.log`](https://github.com/wuxueyang96/enhancements/blob/a2af81b5a7b045638b9895eba994385230cfea74/poc_plasma_reclaim/results/latest/poc_c.log).

Live checksums passed across 10,000 cross-turn validations. Backing stayed at
about 260 MiB after `dlfree`, then fell from 272,646,144 to 4,460,544 bytes.
The old controller observed 2,499 topology changes and resets:

| Phase | Advised | Observed drop | Arena-end arrivals |
|---|---:|---:|---:|
| Active churn, 2,500 quantums | 9,995.2 MiB | 267.8 MiB summed, about 255.4 MiB net | 17 |
| Post-churn drain | 1,019.5 MiB | about 0.3 MiB | 2 |

With a deliberately chosen `stop_ratio=0.95`, repeated generation resets
produced about 17 passes, a ratio of advised to net reclaimed bytes near 39x,
and 1,409 turns that issued advice without any observed drop in backing. This
motivates rejecting unconditional rescans, but it does not validate the
replacement. The proposed page cursor has no topology-reset catch-up policy,
and PoC-C does not test ledger transitions, bootstrap safety, transient retry,
or transactional recommit.

### Required automated tests

The architecture above describes the normative target; it does not assert that
any current implementation already satisfies every transition. In particular,
the following remain merge criteria until they are demonstrated on the final
head: complete bootstrap coverage, admission failures that preserve page state
and allocator topology, transient REMOVE retry without a new Free, the
documented quantum limits, and the expanded admission and ledger metrics
described below.

Before merge, the final implementation must include:

1. **Ledger and controller tests:** all four persistent states, both bitmap
   bits, packed-word boundaries, claim/finalize, cursor wrap, ratio hysteresis,
   OOM suspension, Create priority, `NO_PROGRESS` when no reclaimable pages
   remain, and a reference oracle proving that every `CANDIDATE` page is a
   metadata-safe page of a current free chunk.
2. **Allocator hook tests:** small-bin, tree-bin, designated-victim, and top
   allocation sources; exact-page boundaries; alignment; splits, forward
   coalescing, and backward coalescing; headers, boundary tags, mutable Plasma
   metadata, and the exact sparse-capable allocation envelope. Small-bin and
   tree-bin unlink tests must prove that distant neighbor-node metadata stays
   `COMMITTED` and does not expand a small allocation's `fallocate` range.
3. **Bootstrap fault tests:** under a restricted tmpfs or quota, cover the
   actual `init_top` trailing header, `TOP_FOOT`, hook installation, and the
   first-split write set. Prove that no startup initialization write can raise
   `SIGBUS` before the steady-state admission hook is active, and that a system
   page size other than 4 KiB is rejected before sparse-state tracking begins
   in the proposed scope.
4. **REMOVE fault tests:** no call, success, partial or unknown effect, `EINTR`,
   `EAGAIN`, and permanent errors. An `EAGAIN` on the final candidate must stay
   scheduled and be retried without any intervening Allocate or Free, as long as
   trimming remains eligible and allocation pressure is absent. Verify the scan
   limits on each turn and that the cursor wraps before revisiting a failed
   range. An overlapping allocation must still force recommit before mutation,
   and repeated partial overlaps must preserve retry progress for every
   non-overlapping tail without growing dynamic retry metadata.
5. **Admission fault tests:** mixed committed/sparse envelopes and injected
   `EINTR`, `ENOSPC`, `EDQUOT`, `ENOMEM`, `EOPNOTSUPP`, and invariant errors.
   Assert that a failure leaves topology unchanged, exposes no buffer, inserts
   no object, performs no GC/spill/fallback retry, and returns the intended
   protocol and Python error.
6. **Bounded-progress tests:** reuse the 200K/500K/1M cadence-1 layouts and
   prove that every full bitmap pass stays within its theoretical page/word scan
   budget, with no topology reset or stale pointer access.
7. **Linux end-to-end tests:** on real tmpfs, show that `dlfree` alone does not
   materially reduce `st_blocks`; that trimming lowers backing; that checksums
   of neighboring live objects survive; that a removed range can be admitted,
   written, read, and freed again; and that capacity exhaustion returns an
   ordinary error instead of `SIGBUS`.
8. **Store, protocol, shutdown, and metrics tests:** task deduplication, Create
   queue priority, OOM suspension even after fallback success, resumption in a
   separate turn with a fresh ratio grace period, non-extending Create/Get/Seal
   deadlines, foreground requests waiting for an active quantum,
   disconnect/error completion, internal reply encoding, task error wrapping,
   no dangling callbacks, advised versus observed bytes, state counts, errno,
   and duration distributions.

These are acceptance criteria, not claims about an in-progress implementation.
All required checks must pass on the final implementation head. Source-level
test presence, author-reported local runs, and the standalone PoCs are not a
substitute for final CI execution.

### Required stress and performance validation

Before broad enablement, Linux validation must cover:

- mixed object sizes, from sub-page objects to multi-GiB objects;
- arenas of hundreds of GiB with continuous allocation, free, and reuse churn;
- continuous successful small Creates while the ratio stays low;
- high-fanout active mappers on non-oversubscribed hosts;
- Create OOM, spilling, fallback allocation, disconnect, and restart;
- unrelated tmpfs/cgroup pressure, refaults, recommit, and quota exhaustion;
- repeated enable/disable cycles, and shutdown while callbacks are pending; and
- all supported production kernel families and cgroup modes.

Acceptance requires:

- no corruption of live or reallocated objects, and no feature-induced
  `SIGBUS`;
- no false-negative ledger state, and no write before successful admission;
- bounded page-cursor inspection under cadence-1 topology churn;
- progress on transient REMOVE retries without a new allocator mutation;
- `L/P` moving toward `plasma_physical_trim_stop_ratio` as backing is reclaimed
  whenever certified, backed free pages exist, and otherwise the controller
  entering `NO_PROGRESS` without spinning;
- every syscall and Store turn respecting the scan and range limits and the
  documented soft-deadline behavior;
- a sustained Create storm demonstrating Create priority and no event-loop
  starvation;
- disabled-mode Create/Delete/eviction performance within benchmark noise; and
- publication of enabled-mode Create p50/p99/p999/max latency, reclaim
  throughput, recommit/refault cost, advice amplification, error outcomes, and
  canary data.

## Risks

### Allocator-hook and bootstrap maintainability

The two hooks sit at allocator commit points that may change whenever the
vendored dlmalloc is upgraded. Missing an allocation source's first metadata
write, a final-coalesce exclusion, or part of the real bootstrap write set would
break the safety invariant. The hooks must remain narrow, be documented next to
each mutation point, and be covered by source assertions and allocator-path
tests.

### Page-ledger false negatives

A page incorrectly marked `COMMITTED` or `CANDIDATE` could be written without
backing admission, or removed while live. For this reason, uncertain
initialization and syscall results keep the recommit-required bit set, and only
successful admission for an allocation clears it. A conservative false positive
costs an extra `fallocate`, which is preferable to a `SIGBUS`.

### Synchronous tail latency

`MADV_REMOVE` invalidates PTEs in every process that maps the range, and both
REMOVE and whole-envelope `fallocate` can exceed the soft Store deadline. Range
caps, Create priority, per-call maximum-duration metrics, real Create
tail-latency benchmarks, and canaries limit and expose this risk, but none of
them can put a hard bound on a single kernel call.

### Recommit contention and capacity

Another process may consume capacity after Plasma releases it. In that case,
the intended outcome is a typed admission failure before allocator mutation or
client exposure, not a speculative write by a worker or the raylet followed by
`SIGBUS`. This guarantee covers trimming and reuse performed by Ray; foreign
truncation, foreign hole punching, hardware faults, and external writes remain
outside the ownership model.

### Transient remove ambiguity

A syscall may have partially removed a range even if it returns an error.
Keeping the recommit-required bit set on every range that may have been issued
preserves safety. A retryable failure also keeps the reclaimable bit set, so the
uniform cursor can revisit the range without a new Free generation. Interval
backoff, wraparound, partial-overlap behavior, and allocation admission must
all be observable and tested. How long it takes to revisit a particular failed
range also depends on scan distance, allocation pressure, policy, and
event-loop scheduling.

### Conservative reclaim and fragmentation

Pages containing headers, boundary tags, small objects, or a mix of live and
free content stay backed. A low logical-to-physical ratio therefore does not
guarantee enough candidate pages to reach `plasma_physical_trim_stop_ratio`. In
that case, the controller reports `NO_PROGRESS` and stops rather than scanning
indefinitely; this feature does not compact live objects.

### Platform and evidence variability

tmpfs accounting, `fallocate` behavior, PTE invalidation, and cgroup pressure
all vary across kernels, so capability gates and canaries on production kernels
are required. The public PoCs characterize selected mechanisms on a single host
and explicitly do not validate the final ledger, admission, and Store
integration.

## Follow-on Work

Possible follow-on work, each item requiring its own safety and compatibility
review, includes:

- adaptive thresholds informed by reclaim/recommit and refault churn;
- richer region summaries that accelerate sparse candidate scans without
  weakening per-page truth;
- worker-side `MADV_DONTNEED` for live but locally unused object mappings;
- other file-backed arenas and huge-page-aware reclaim;
- asynchronous syscall offload with explicit range ownership, quarantine, and
  shutdown join semantics;
- uniform backing-error propagation across object-transfer paths; and
- evaluating an extent-based allocator that exposes page ownership directly.

The 2-bit ledger, bounded page cursor, and pre-write backing admission are part
of this REP, not deferred follow-on work.
