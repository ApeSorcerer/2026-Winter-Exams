# CT3532 Database Systems 2 — Exam Notesheet

*Built from the 2023-24, 2024-25 and 2025-26 Semester 1 papers. Format every year: **answer any 3 of 4 questions, 25 marks each, 2 hours** (about 40 minutes per question).*

---

## 1. What the three papers have in common

The paper is very predictable. Each question slot is almost the same topic every year.

| Topic | 23-24 | 24-25 | 25-26 | Years |
|---|---|---|---|---|
| **Minimal cover** (define + algorithm + compute one) | Q1a (10) | Q1a (8) | Q1a (10) | 3/3 |
| **BCNF is not dependency-preserving** | Q1b (5) | Q1b (8) | Q1b (5) | 3/3 |
| **Denormalisation** (examples + trade-offs) | Q1c (10) | Q1c (9) | Q1c (10) | 3/3 |
| **Lost / temporary update problem** (with a schedule) | Q2a (5) | Q3a (5) | Q2a (5) | 3/3 |
| **Concurrency protocol** (timestamping or 2PL) | Q2b: timestamping | Q3b: 2PL + deadlock | Q2b: 2PL | 3/3 |
| **B+tree** | Q3a: range pseudo-code | Q2b: node structure, vs B-tree | Q3a: range pseudo-code | 3/3 |
| **Dynamic hashing** (motivation + example) | Q3b | Q2a | Q3b | 3/3 |
| **Indexing several attributes** (grid file) | Q3c | Q4b | Q3c | 3/3 |
| **Parallel query processing / partitioning** | Q4a | Q2c (round-robin vs range) | Q4a (intra-query) | 3/3 |
| Distributed concurrency control | Q2c | – | Q2c | 2/3 |
| Deductive DBs / Datalog (select, project, join) | Q4c | – | Q4c | 2/3 |
| Recovery: system log, immediate update | – | Q3c | – | 1/3 |
| Join algorithms (sort-merge, hash) | – | Q4a | – | 1/3 |
| Parallel joins (hash / range-based) | – | Q4c | – | 1/3 |
| GROUP BY / HAVING evaluation | – | – | Q4b | 1/3 |
| Bell-LaPadula security | – | Q4b | – | 1/3 |

**Priority**
1. **Tier 1 (every year):** minimal cover, BCNF, denormalisation, lost/temporary update, 2PL + timestamping, B+tree, dynamic hashing, grid file, parallel query/partitioning.
2. **Tier 2 (2 of 3 years):** distributed concurrency control, Datalog.
3. **Tier 3 (once each):** recovery/log, join algorithms, parallel joins, GROUP BY/HAVING, Bell-LaPadula.

**Patterns worth knowing**
- **Q1 (normalisation) is identical in shape every year.** It is the most reliable question to pick.
- **Q3 (indexing) is also stable** (B+tree, hashing, multi-attribute index). 2025-26 repeated 2023-24's Q3 almost word for word.
- The concurrency question always opens with a 5-mark "explain the problem with an example schedule". The next part then reuses that schedule.
- Part (c) of most questions is the "discuss trade-offs / limitations" part. Marks go to showing both sides.
- The 2024-25 paper reshuffled topics across Q2-Q4. Learn the topics, not the question numbers.

**Safest plan:** nail **Q1 + Q3 topics**, then pick whichever of concurrency or parallel/Datalog you know best. That covers 3 questions with Tier 1 material. These are patterns, not guarantees, so still skim Tier 3 once.

---

## 2. Normalisation (Q1 every year)

### 2.1 Minimal cover

**Definition.** A minimal cover (canonical cover) Fmin of a set of functional dependencies (FDs, where X→Y means "X determines Y") is a set that:
1. is **equivalent** to F (same closure: it implies exactly the same FDs),
2. has a **single attribute on every right-hand side (RHS)**,
3. has **no extraneous attribute on any left-hand side (LHS)**,
4. has **no redundant FD** (removing any one FD changes the closure).

**Algorithm (write these 3 steps in the exam):**
1. **Split RHS.** Replace X→{A,B} with X→A and X→B.
2. **Remove extraneous LHS attributes.** For each FD with a multi-attribute LHS, e.g. XA→B, test whether A can be dropped. Compute the closure X⁺ using the *original* F. If B ∈ X⁺, then A is extraneous, so replace the FD with X→B.
3. **Remove redundant FDs.** For each FD X→A, temporarily remove it. If A is still in X⁺ computed from the remaining FDs, it is redundant and is deleted for good.

Closure X⁺ = start with X, repeatedly add the RHS of any FD whose LHS is already in the set, until nothing changes.

Note: the cover is **not unique**, and the order you check things in can change the answer. Show your working and any answer derived properly gets the marks.

**Worked: 2023-24.** R(A,B,C,D), F = {A→B, C→B, D→ABC, AC→D}
- Step 1 (split): A→B, C→B, D→A, D→B, D→C, AC→D
- Step 2 (extraneous LHS): only AC→D has a 2-attribute LHS. A⁺ = {A,B} has no D and C⁺ = {C,B} has no D, so neither A nor C can be dropped.
- Step 3 (redundant): **D→B** is redundant, because D→A and A→B give D→B. Every other FD fails the test. For example, without D→A we get D⁺ = {D,C,B}, which has no A.
- **Fmin = {A→B, C→B, D→A, D→C, AC→D}**

**Worked: 2024-25.** F = {AB→CDE, C→D, D→E, DE→F, E→B}
- Step 1: AB→C, AB→D, AB→E, C→D, D→E, DE→F, E→B
- Step 2: in DE→F, D⁺ = {D,E,F,B} contains F, so **E is extraneous**, giving D→F. A⁺ = {A} and B⁺ = {B}, so neither can be dropped from AB.
- Step 3: AB→D is redundant (AB→C→D). AB→E is redundant (AB→C→D→E). The rest are needed.
- **Fmin = {AB→C, C→D, D→E, D→F, E→B}**

*(2025-26 asked for the definition + procedure only, no computation, but be ready for either.)*

### 2.2 BCNF and why it is not dependency-preserving

- **BCNF (Boyce-Codd Normal Form):** for every non-trivial FD X→Y in a relation, X must be a **superkey** (a set of attributes that determines every attribute in the relation).
- **Decomposition algorithm:** while some relation R has a violating FD X→Y: replace R with **R1 = X ∪ Y** and **R2 = R − (Y − X)** (everything except Y, but keeping X as the link).
- **Lossless-join** is guaranteed: R1 ∩ R2 = X, and X is a key of R1.
- **Dependency-preserving** means every original FD can still be checked inside a *single* decomposed relation, without joining. BCNF decomposition does **not** guarantee this. (3NF always can; BCNF cannot always.)

**Standard example:** R(Student, Course, Instructor) with FDs:
- {Student, Course} → Instructor
- Instructor → Course (each instructor teaches one course)

Keys are {Student, Course} and {Student, Instructor}. Instructor→Course violates BCNF because Instructor is not a superkey. Decompose:
- R1(**Instructor, Course**)
- R2(**Student, Instructor**)

Both are in BCNF and the join is lossless. But **{Student, Course} → Instructor is lost**: Student and Course now live in different tables, so the FD can only be checked by joining R1 and R2. The database can no longer enforce "a student has only one instructor per course" with a simple key constraint.

### 2.3 Denormalisation

**Definition:** deliberately introducing redundancy into a normalised schema (breaking normal forms) to improve **read performance**, usually by cutting joins.

**Forms (know at least two, with an example each):**
1. **Pre-joined tables / merging tables.** For example, store `customer_name` and `customer_address` directly in `Orders`, or merge a 1:1 pair. Orders queries then need no join with Customers.
2. **Redundant / duplicated columns.** Copy a frequently read attribute into the table that needs it, e.g. product price into OrderLine.
3. **Derived / precomputed attributes.** Store `order_total` or `num_employees` in the parent table instead of computing SUM/COUNT each time.
4. **Summary (aggregate) tables.** Precomputed daily or monthly totals.
5. **Repeating groups.** Store phone1, phone2, phone3 in the row rather than in a separate table.

**Trade-offs (always give both sides):**

| Benefit | Cost |
|---|---|
| Faster reads, fewer joins | **Update anomalies:** insert, update and delete anomalies return, since the same fact lives in several places |
| Simpler, faster queries and reporting | **Data integrity risk:** copies can drift out of sync; needs triggers or application logic to keep them consistent |
| Good for read-heavy workloads | **Slower writes:** every copy must be updated |
| | **Extra storage:** duplicated data (also bigger rows) |

**When to use:** read-heavy systems, data warehouses / OLAP (Online Analytical Processing) reporting, workloads where joins are proven to be the bottleneck, and data that rarely changes. Normalise first, denormalise only where measurement shows a need.

---

## 3. Concurrency control and recovery (Q2 / Q3)

### 3.1 The problems (always with a concrete schedule)

Notation: R_i(X) = transaction Ti reads X, W_i(X) = writes X.

**Lost update.** Two transactions read the same value and then both overwrite it, so one update vanishes.
- X = 100. T1: X = X − 10. T2: X = X + 20. The correct result is 110.
- Schedule: R1(X) R2(X) W1(X) W2(X). T1 writes 90, then T2 writes 120 from its stale read, and T1's update is lost.

**Temporary update (dirty read).** A transaction reads a value written by another transaction that later aborts.
- Schedule: R1(X) W1(X) [X = 90] R2(X) W2(X) abort(T1).
- T1 aborts and X is restored to 100. But T2 read the temporary value 90 and wrote based on it, so T2 acted on data that never officially existed.

(Others you may be asked: incorrect summary, unrepeatable read.)

### 3.2 Timestamping (23-24)

- Each transaction T gets a unique timestamp **TS(T)** when it starts (older = smaller). Each item X keeps **read_TS(X)** and **write_TS(X)** (the largest timestamps of transactions that have read or written it).
- **Read(X) by T:** if write_TS(X) > TS(T), a younger transaction already wrote X, so **abort and restart T with a new timestamp**. Otherwise allow the read and set read_TS(X) = max(read_TS(X), TS(T)).
- **Write(X) by T:** if read_TS(X) > TS(T) **or** write_TS(X) > TS(T), **abort T**. Otherwise allow the write and set write_TS(X) = TS(T).
- No locks, so **no deadlock**, and schedules are serialisable in timestamp order. The cost is that transactions may be aborted and restarted, with possible cascading rollback.
- **Applying to the temporary update schedule:** with TS(T1)=1 and TS(T2)=2, R1(X) and W1(X) are allowed. **Basic** timestamping would let T2 read the dirty value, since write_TS(X)=1 < 2. **Strict** timestamp ordering delays T2's read until T1 commits or aborts, so after T1 aborts T2 reads the restored value. State which variant you use.

### 3.3 Two-phase locking (2PL) (24-25, 25-26)

- Lock types: **shared (read) lock** and **exclusive (write) lock**. Shared locks are compatible with each other, while an exclusive lock conflicts with everything.
- **2PL rule:** each transaction has a **growing phase** (acquires locks, releases none) then a **shrinking phase** (releases locks, acquires none). This guarantees **conflict-serialisable** schedules.
- **Strict 2PL** holds exclusive locks until commit or abort. This prevents dirty reads and cascading rollbacks. 2PL alone does **not** prevent deadlock.

**Applying 2PL to the lost update schedule (25-26 Q2b):**
- If both transactions take a shared lock to read X, then both want to upgrade to exclusive to write. Each waits for the other's shared lock, so there is a **deadlock**, and the lost update is replaced by a deadlock that gets resolved by aborting one transaction (which then restarts).
- If T1 asks for an exclusive lock on X at the start, T2 is blocked until T1 commits, and the schedule is effectively serial. No update is lost.
- Either way, 2PL prevents the lost update. Describe both.

**Deadlock example (24-25):** T1: lock(X), T2: lock(Y), T1: lock(Y) waits for T2, T2: lock(X) waits for T1. Neither can proceed.

**Detection:** build a **wait-for graph** (node per transaction, edge Ti→Tj if Ti waits for a lock held by Tj). **A cycle means deadlock.**
**Resolution:** choose a **victim** (e.g. youngest, or least work done), abort and roll it back, release its locks, restart it later. Beware starvation if the same one is always chosen.
**Prevention (alternatives):** conservative 2PL (lock everything up front), timeouts, wait-die / wound-wait using timestamps.

### 3.4 Distributed concurrency control (23-24, 25-26)

Data is split (partitioned) and/or replicated across sites. Goals: all copies stay consistent, and global schedules are serialisable. Say you extend 2PL with a **distinguished copy** method:
- **Primary site:** one site holds all locks. Simple, but it is a bottleneck and a single point of failure. A backup site can mitigate this.
- **Primary copy:** each item has one distinguished copy, and lock requests for it go to that copy's site. The lock load is spread across sites. If that site fails, it needs a new election.
- **Voting (majority/quorum):** a lock request goes to all sites holding a copy, and the transaction proceeds only if a **majority** grant it. This is more fault-tolerant but costs more messages.
- Also mention: **global deadlock detection** (merge local wait-for graphs), **globally unique timestamps** (local clock + site ID) if using timestamping, and **two-phase commit** for atomic commit across sites.

### 3.5 Recovery and the system log (24-25)

- **System log:** an append-only file, stored on stable storage, recording every transaction action. It lets the DBMS (database management system) restore a consistent state after a crash or abort.
- **Main entries:**
  - `[start_transaction, T]`
  - `[write_item, T, X, old_value, new_value]`
  - `[read_item, T, X]` (sometimes)
  - `[commit, T]`
  - `[abort, T]`
  - plus periodic **checkpoints**
- **Immediate update:** a transaction may write changes to the database **before** it commits. So both undo and redo may be needed (**UNDO/REDO**).
- **Write-ahead logging (WAL):** the log record must reach disk **before** the changed data item does.
- **Recovery after a crash:** scan the log. **UNDO** every transaction with a start but no commit, by applying `old_value`s, in reverse order. **REDO** every committed transaction by applying `new_value`s, in forward order. Checkpoints mean only the log after the last checkpoint must be examined.
- Contrast: deferred update does not write to the database until commit, so it needs no UNDO.

---

## 4. Indexing and hashing (Q3 every year)

### 4.1 B+tree

**Node structure (order p):**
- **Internal node:** up to p child pointers and p−1 search-key values. It holds **no record pointers**, only routing keys.
- **Leaf node:** (key, record/data pointer) entries, plus a **next-leaf pointer** linking leaves in key order. **All leaves are at the same depth.** Nodes are kept at least half full.

**Advantages over a B-tree:**
- Internal nodes are smaller (no data pointers), so there is **higher fan-out and a shallower tree**, which means fewer disk accesses per search.
- **Leaf chain** makes range queries and sequential scans efficient.
- Every search ends at a leaf, so lookup cost is uniform and predictable.

**Range query pseudo-code (asked in 23-24 and 25-26, usually 7 marks):**
```
RangeSearch(root, x, y):          # return all keys k with x <= k <= y
    node = root
    while node is not a leaf:
        find the first key K_i in node such that x <= K_i
        if none exists: node = last child pointer
        else:           node = child i      # (convention: go left when x <= K_i)
    results = empty list
    while node is not null:
        for each key k (with its record pointer) in node, in order:
            if k > y:  return results
            if k >= x: add (k, pointer) to results
        node = node.next_leaf
    return results
```
Cost: O(log n) to reach the first leaf, then a sequential scan of the leaves in the range. State your tie-breaking convention.

### 4.2 Dynamic hashing

**Why (motivation):** static hashing has a fixed number of buckets. If the file **grows**, buckets overflow into long chains and access slows down. If it **shrinks**, space is wasted. Rehashing the whole file is expensive. Dynamic hashing lets the file grow and shrink gracefully, reorganising only **one bucket at a time**.

**Extendible hashing:**
- A **directory** of 2^d pointers (d = **global depth**) is indexed by the first d bits of the hash value.
- Each bucket has a **local depth** d' ≤ d. Several directory entries can point to one bucket.
- **On overflow:**
  - if d' < d, **split the bucket** using d'+1 bits and fix the directory pointers;
  - if d' = d, **double the directory** (d = d+1), then split.
- Lookup takes 1 directory lookup + 1 bucket access.

**Example** (bucket capacity 2, 4-bit hash values, indexed by leading bits):
1. Insert 0010, 0101 → one bucket {0010, 0101}, d=0.
2. Insert 1001 → overflow and d'=d=0, so double the directory (d=1). Split by the first bit: bucket 0 = {0010, 0101}, bucket 1 = {1001}.
3. Insert 1100 → goes to bucket 1 = {1001, 1100}. Insert 1110 → overflow and d'=d=1, so double the directory (d=2). Split by two bits: 10 → {1001}, 11 → {1100, 1110}. Directory entries 00 and 01 both still point to the old bucket "0" (local depth 1).
4. Insert 0111 → bucket "0" overflows with d'=1 < d=2, so just split it with no directory doubling: 00 → {0010}, 01 → {0101, 0111}.

**Linear hashing:** no directory. Buckets are split in a fixed **linear order** using a split pointer, **regardless of which bucket overflowed** (overflowed buckets use temporary overflow chains until their turn). Uses hash functions h_i and h_{i+1}: if h_i(k) is below the split pointer, use h_{i+1}. Pro: no directory and smooth growth. Con: overflow chains can persist for a while.

### 4.3 Indexing several attributes: the grid file

**How it works (e.g. age and salary):**
- Each attribute gets a **linear scale** dividing its range into intervals (age: <25, 25-40, 40+; salary: similarly). Together the scales define a 2-D **grid of cells**.
- Each cell points to a **disk bucket**. Several adjacent cells may share one bucket.
- **Point query:** look up each value in its scale to find the cell, then read the bucket (about 2 disk accesses).
- **Range / partial-match query** (e.g. age 30-40, any salary): select the block of matching cells and read only their distinct buckets.
- **Insert into a full bucket:** split the bucket. If it was shared by several cells, just re-point cells. Otherwise add a split to one of the scales and extend the grid.

**Efficiency:** good for multi-attribute and range queries, since it prunes on **both** dimensions, unlike two separate indexes.

**Limitations:**
- The grid grows **exponentially with the number of dimensions**, so it is poor beyond a few attributes.
- **Skewed data** leaves many empty or sparse cells and wastes space.
- Maintenance is costly: scale splits and directory reorganisation on inserts and deletes.
- The grid directory itself may not fit in memory.

**Alternatives worth one line each:** composite B+tree index on (A, B) (only efficient when the query uses the **leading** attribute), partitioned/multi-key hashing, bitmap indexes, k-d trees / R-trees.

---

## 5. Parallel databases (Q4 / Q2)

### 5.1 Architectures and why parallelism helps
- **Shared memory**, **shared disk**, **shared nothing**. Shared nothing scales best.
- Parallelism gives **speed-up** (same job, more nodes, less time) and **scale-up** (bigger job, more nodes, same time).
- **Inter-query** parallelism runs different queries at the same time, so it raises throughput. **Intra-query** parallelism splits **one** query across processors, so it reduces response time.

### 5.2 Intra-query parallelism (25-26 Q4a, 23-24 Q4a)
- **Intra-operator:** split the *data* and run the same operator on each partition at once. Examples: parallel scan, parallel sort (range-partition, sort locally, concatenate), parallel join, parallel aggregation.
- **Inter-operator:** run *different* operators at once.
  - **Pipelined:** one operator's output tuples stream straight into the next (e.g. scan → select → join) without waiting for it to finish.
  - **Independent:** operators that do not depend on each other run on different processors (e.g. the two sub-joins of (A⋈B)⋈(C⋈D)).
- Limits: start-up cost, skew, interference, and blocking operators (e.g. sort) that cannot be pipelined.

### 5.3 Partitioning (24-25 Q2c)

| Method | How | Good for | Bad for |
|---|---|---|---|
| **Round-robin** | Tuple *i* goes to disk *i mod n* | Even load (no skew), scanning the whole relation | **Range and point queries**, since every disk must be searched |
| **Hash** | hash(attribute) mod n | Point (equality) queries on the partitioning attribute; even load with a good hash | Range queries |
| **Range** | Attribute value ranges per disk | **Range and point queries** on the partitioning attribute, because only the relevant disks are touched | **Data skew / hot spots**: all of a range query's work may land on one node |

**Range queries:** range partitioning wins on efficiency because it skips irrelevant partitions. Round-robin has to query all nodes (maximum parallelism, but wasted work). The drawback of range partitioning is that a narrow range hits very few nodes, giving less parallelism and a potential hot spot.

### 5.4 Parallel joins (24-25 Q4c)
- **Partitioned (hash) join:** partition **both** R and S with the **same hash function** on the join attribute into n partitions. Send partition *i* of each to node *i*. Each node joins locally (any local algorithm) and the results are unioned. Works for **equi-joins / natural joins only**. Best with large relations and evenly distributed keys. Skew hurts.
- **Range-based join:** partition both with the **same range vector** on the join attribute, then join locally at each node. It supports **non-equi joins** (e.g. R.a < S.b, band joins). Best for range or inequality joins. Needs a good range vector (e.g. from sampling) to avoid skew.
- Bonus: **fragment-and-replicate** when one relation is small. Replicate the small one to all nodes.

### 5.5 Join algorithms (24-25 Q4a)
| | Sort-merge join | Hash join |
|---|---|---|
| Idea | Sort both on the join attribute (external sort if needed), then merge in one pass | **Build** a hash table on the smaller relation, then **probe** it with each tuple of the larger one. If memory is too small, use **Grace hash join**: partition both with h1 to disk, then build/probe each partition pair with h2 |
| Cost | Sorting cost + one pass over each relation | About one pass each if the build side fits in memory, and about 3x(pages of R + S) with Grace |
| Strengths | Great if inputs are **already sorted** or an indexed order exists, and output comes out **sorted** (useful for ORDER BY) | Fastest for large **unsorted** inputs, with no sorting |
| Weaknesses | Sort cost, extra space | **Equi-joins only**, sensitive to memory and skew, output unordered |

### 5.6 GROUP BY and HAVING (25-26 Q4b)
- **Sort-based:** sort on the grouping attributes, then scan once, accumulating the aggregate per group.
- **Hash-based:** hash on the grouping attributes, keeping a running aggregate per group (for AVG keep sum and count). Scan once, no sort.
- **HAVING** is applied **after** grouping, as a filter on the finished groups. (A condition only on grouping attributes can be pushed down into a WHERE.)
- **In parallel:** hash-partition on the grouping attributes and aggregate locally, or pre-aggregate locally first and then repartition and combine the partial results (less data moved).

---

## 6. Deductive databases and Datalog (Q4c: 23-24, 25-26)

- A **deductive database** (logic database) stores **facts** (the extensional database, EDB, which is the ordinary tables) plus **rules** (the intensional database, IDB) from which new facts are **inferred**. It supports **recursion**, which plain relational algebra cannot express (e.g. ancestor of an ancestor).
- **Datalog** notation: `head :- body.` means "head is true if all the body literals are true". Variables are capitalised, and a comma means AND.

**Relational operators (R(A,B), S(B,C)):**
- **Select** σ_{A=5}(R): `result(X,Y) :- r(X,Y), X = 5.`
- **Project** π_A(R): `result(X) :- r(X,Y).`
- **Join** R ⋈ S on B: `result(X,Y,Z) :- r(X,Y), s(Y,Z).` (the shared variable Y does the join)
- Extras if asked: **union** (two rules with the same head), **difference** (`result(X,Y) :- r(X,Y), not s(X,Y).`), **Cartesian product** (no shared variable).
- Recursion example: `ancestor(X,Y) :- parent(X,Y).` and `ancestor(X,Y) :- parent(X,Z), ancestor(Z,Y).`

---

## 7. Security: Bell-LaPadula (23-24 only, lower priority)

A **mandatory access control** model for confidentiality. Subjects have a clearance class(S) and objects have a classification class(O), with levels such as U < C < S < TS (unclassified, confidential, secret, top secret).
- **Simple security property ("no read up"):** S can read O only if **class(S) ≥ class(O)**.
- **Star property (\*-property, "no write down"):** S can write O only if **class(S) ≤ class(O)**. This stops a high-level subject copying secrets into a lower-level object.
- Together these prevent information flowing from high to low. (A *strong* star property allows writes only at the **same** level.)

---

## 8. Self-test checklist (can you do these from a blank page?)

- [x] State the 3-step minimal cover algorithm and compute both worked examples above
- [ ] Decompose R(Student, Course, Instructor) to BCNF and name the lost FD
- [ ] Two denormalisation techniques, each with benefits and drawbacks
- [ ] Write the lost-update and temporary-update schedules and explain each
- [ ] State the timestamp read/write rules and run a schedule through them
- [ ] Explain 2PL, a deadlock example, wait-for graph detection and resolution
- [ ] Apply 2PL to the lost-update schedule
- [ ] Outline one distributed concurrency control approach (primary copy or voting)
- [ ] Log entries, write-ahead logging, and UNDO/REDO for immediate update
- [ ] B+tree node structure, advantages over a B-tree, range-search pseudo-code
- [ ] Extendible hashing example including a directory doubling
- [ ] Grid file: how it works, efficiency, limitations
- [ ] Intra-query parallelism (inter- vs intra-operator), partitioning comparison
- [ ] Hash join vs sort-merge join, and parallel hash/range joins
- [ ] GROUP BY via sort or hash; where HAVING applies
- [ ] Select / project / join in Datalog
- [ ] Bell-LaPadula's two properties

*Tip: for every "discuss" part, give at least one benefit **and** one drawback, and include a small concrete example. Those are where the marks are.*
