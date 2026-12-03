# CT3532 Database Systems 2: Topic Notes

*Explanations only. Companion file: [[CT3532 Exam Analysis]].*

**Contents**
1. Normalisation and denormalisation
2. Transactions, concurrency control and recovery
3. Indexing and hashing
4. Query processing and parallel databases
5. Deductive databases and Datalog
6. Database security: Bell-LaPadula

---

## 1 Normalisation and denormalisation

### 1.1 Functional dependencies and closure
- A **functional dependency (FD)** X → Y means: whenever two tuples (rows) agree on X, they must agree on Y. X is the **determinant** (left-hand side, LHS) and Y the **dependent** (right-hand side, RHS).
- **Armstrong's axioms** generate all implied FDs: **reflexivity** (if Y ⊆ X then X → Y), **augmentation** (X → Y gives XZ → YZ), **transitivity** (X → Y and Y → Z give X → Z). Derived rules: union (X → Y, X → Z give X → YZ) and decomposition (X → YZ gives X → Y and X → Z).
- **Attribute closure X⁺:** the set of all attributes determined by X. Compute it by starting with X and repeatedly adding the RHS of any FD whose LHS is already inside the set, until nothing changes.
- A **superkey** is a set whose closure is every attribute. A **candidate key** is a *minimal* superkey (no attribute can be removed). A **prime** attribute is part of some candidate key.
- **3NF (third normal form):** for every FD X → A, either X is a superkey or A is prime. **BCNF (Boyce-Codd Normal Form):** for every non-trivial FD X → Y, **X is a superkey**. BCNF is stricter.

### 1.2 Minimal cover (canonical cover)
A **minimal cover** Fmin of a set of FDs F is a set that:
1. is **equivalent** to F (implies exactly the same closure),
2. has a **single attribute on every RHS**,
3. has **no extraneous attribute** on any LHS,
4. has **no redundant FD** (dropping any one would change the closure).

**Algorithm**
1. **Split RHS.** Replace X → AB with X → A and X → B.
2. **Remove extraneous LHS attributes.** For each FD whose LHS has more than one attribute, e.g. XA → B, test whether A can be dropped: compute X⁺ using the *original* F. If B ∈ X⁺ then A is extraneous, so replace the FD with X → B.
3. **Remove redundant FDs.** For each FD X → A in turn, remove it temporarily and compute X⁺ from the remaining FDs. If A is still in X⁺, the FD is redundant and stays removed.

The result is **not unique** (the order you test things in can give a different but equally valid cover). Always show each step.

**Worked example.** R(A, B, C, D, E), F = { A → BC, B → C, AB → D, D → E }.
- Step 1 (split): A → B, A → C, B → C, AB → D, D → E.
- Step 2 (extraneous): only AB → D has a multi-attribute LHS. A⁺ = {A, B, C, D, E} contains D, so **B is extraneous** (A alone gives D). Replace with A → D.
- Step 3 (redundant): A → C is redundant, since A → B and B → C give A → C. Remove it. Check the others: without A → D, A⁺ = {A, B, C} has no D, so keep; without B → C, B⁺ = {B}, keep; D → E and A → B are needed likewise.
- **Fmin = { A → B, A → D, B → C, D → E }.**

### 1.3 What a minimal cover is used for: 3NF synthesis
Algorithm to build a **lossless, dependency-preserving 3NF** design:
1. Compute a minimal cover.
2. Group the FDs by **LHS** and make one relation per group (LHS plus all its dependents).
3. If no relation contains a **candidate key** of the original relation, add one relation containing a candidate key.
4. Remove any relation whose attributes are contained in another.

### 1.4 Decomposition properties
- **Lossless-join:** joining the decomposed relations gives back exactly the original (no spurious tuples). For a split of R into R1 and R2 it holds if **R1 ∩ R2 → R1 or R1 ∩ R2 → R2** (the shared attributes are a key of one side).
- **Dependency-preserving:** every FD of the original can be **checked within a single decomposed relation**, without joining. If not, enforcing the FD needs a join each time data changes.
- 3NF decomposition can always be both lossless and dependency-preserving. **BCNF decomposition is always lossless but cannot always preserve dependencies.**

### 1.5 BCNF decomposition
**Algorithm:** while some relation R has a violating FD X → Y (non-trivial, X not a superkey): replace R with **R1 = X ∪ Y** and **R2 = R − (Y − X)** (everything except Y, keeping X as the link). Repeat on each result.

**Example showing the loss of a dependency.** R(Student, Course, Instructor) with FDs:
- {Student, Course} → Instructor
- Instructor → Course (each instructor teaches one course)

Candidate keys: {Student, Course} and {Student, Instructor}. Instructor → Course violates BCNF (Instructor is not a superkey). Decompose:
- R1(**Instructor, Course**)
- R2(**Student, Instructor**)

Both are in BCNF and the join is lossless (R1 ∩ R2 = Instructor, a key of R1). But **{Student, Course} → Instructor is not preserved**: Student and Course are now in different relations, so the rule "a student has one instructor per course" can only be checked by joining R1 and R2. The database can no longer enforce it with a simple key constraint.

### 1.6 Denormalisation
**Definition:** deliberately introducing **redundancy** into a normalised schema (violating normal forms) to improve **read performance**, usually by avoiding joins.

**Common forms**
1. **Pre-joined / merged tables:** store customer name and address directly in the orders table, or merge a 1:1 pair.
2. **Redundant (duplicated) columns:** copy a frequently read attribute into the table that uses it, e.g. product price into order lines.
3. **Derived / precomputed attributes:** keep `order_total` or `num_employees` stored instead of computing SUM/COUNT each query.
4. **Summary (aggregate) tables:** precomputed daily or monthly totals.
5. **Repeating groups:** phone1, phone2, phone3 columns instead of a separate table.

| Benefits | Costs |
|---|---|
| Faster reads, fewer joins | **Update anomalies** return: insert, update and delete anomalies, because one fact is stored in several places |
| Simpler, faster queries and reports | **Integrity risk:** copies can drift apart; needs triggers or application code to keep them in step |
| Good for read-heavy workloads | **Slower writes:** every copy must be updated |
| | **Extra storage** |

**When appropriate:** read-heavy systems, data warehouses and OLAP (Online Analytical Processing) reporting, data that rarely changes, and cases where joins are measured to be the bottleneck. The usual practice is to **normalise first, then denormalise selectively**.

---

## 2 Transactions, concurrency control and recovery

### 2.1 Background
- A **transaction** is a logical unit of work. It should have the **ACID** properties: **A**tomicity (all or nothing), **C**onsistency, **I**solation (concurrent transactions don't interfere), **D**urability (committed changes survive failure).
- A **schedule** is an interleaving of the operations of several transactions. A schedule is **serialisable** if its effect equals some **serial** (one-after-another) execution. Concurrency control aims to allow interleaving while guaranteeing serialisability.
- Notation: R1(X) = transaction T1 reads item X; W1(X) = T1 writes X.

### 2.2 Concurrency problems (with schedules)
**Lost update.** Two transactions read the same value and both write back, so one update is overwritten.
- X = 100. T1: X = X − 10. T2: X = X + 20. A serial run would give 110.
- Schedule: R1(X) R2(X) W1(X) W2(X). T1 writes 90, then T2 writes 120 from its stale read. **T1's update is lost.**

**Temporary update (dirty read).** A transaction reads a value written by another transaction that later **aborts**.
- Schedule: R1(X) W1(X) [X = 90] R2(X) W2(X) abort(T1).
- T1 aborts and X is rolled back to 100, but T2 used the temporary value 90, so T2's result is based on data that never officially existed.

Others: **incorrect summary** (an aggregate reads items while another transaction is mid-update) and **unrepeatable read** (the same item read twice gives different values).

### 2.3 Timestamp ordering
- Each transaction T gets a unique **timestamp TS(T)** when it starts (older = smaller). Each item X stores **read_TS(X)** and **write_TS(X)**: the largest timestamps of transactions that have read or written it.
- **Read(X) by T:** if write_TS(X) > TS(T), a younger transaction already wrote X, so **abort and restart T with a new timestamp**. Otherwise allow it and set read_TS(X) = max(read_TS(X), TS(T)).
- **Write(X) by T:** if read_TS(X) > TS(T) **or** write_TS(X) > TS(T), **abort T**. Otherwise allow it and set write_TS(X) = TS(T). (The Thomas write rule lets a write with write_TS(X) > TS(T) be skipped instead of aborting.)
- **No locks, so no deadlock.** Schedules are serialisable in timestamp order. The cost is that transactions may be **aborted and restarted**, possibly cascading.
- **Dirty reads:** *basic* timestamp ordering does not stop a transaction reading an uncommitted value if the timestamps allow it. **Strict** timestamp ordering delays a read of X until the transaction that last wrote X has committed or aborted.
- **Example:** in the temporary update schedule above, with TS(T1) = 1 and TS(T2) = 2: R1(X) and W1(X) are allowed (write_TS(X) = 1). Under basic ordering R2(X) is also allowed (1 < 2), so T2 reads the dirty value. Under strict ordering T2 waits until T1 aborts, then reads the restored value.

### 2.4 Two-phase locking (2PL)
- Items are locked: a **shared (read) lock** can be held by many transactions; an **exclusive (write) lock** by only one and conflicts with all others.
- **2PL rule:** every transaction has a **growing phase** (acquires locks, releases none) then a **shrinking phase** (releases locks, acquires none). 2PL guarantees **conflict-serialisable** schedules.
- **Strict 2PL** holds all exclusive locks until commit or abort, which prevents dirty reads and **cascading rollbacks**. Plain 2PL does **not** prevent deadlock.

**Applying 2PL to the lost update schedule**
- If both T1 and T2 take a **shared** lock to read X, both then need to **upgrade** to exclusive to write. Each waits for the other's shared lock to be released, giving a **deadlock**. The lost update has turned into a deadlock that is resolved by aborting one transaction, which then restarts and sees the other's result.
- If each transaction takes an **exclusive** lock on X before reading it, the second waits until the first commits. The result is effectively serial and **no update is lost**.

### 2.5 Deadlock
**Example:** T1: lock(X), T2: lock(Y), T1: lock(Y) → waits for T2, T2: lock(X) → waits for T1. Neither can proceed.
- **Detection:** build a **wait-for graph** (a node per transaction, an edge Ti → Tj if Ti waits for a lock Tj holds). **A cycle means deadlock.**
- **Resolution:** pick a **victim** (e.g. the youngest, or the one with least work done), abort and roll it back, release its locks, restart it later. Avoid always choosing the same victim (**starvation**).
- **Prevention alternatives:** conservative 2PL (acquire all locks up front), **timeouts**, and timestamp schemes **wait-die** / **wound-wait**.

### 2.6 Distributed concurrency control
Data is **partitioned** and/or **replicated** across sites. The goals: replicas stay consistent, and global schedules stay serialisable. A standard approach extends 2PL with a **distinguished copy**:
- **Primary site:** one site holds every lock. Simple, but a bottleneck and a single point of failure (a backup site can mitigate).
- **Primary copy:** each item has one distinguished copy and lock requests go to that copy's site, which spreads the load. If that site fails, a new distinguished copy must be chosen.
- **Voting (majority/quorum):** a lock request goes to **all** sites holding a copy and succeeds only if a **majority** grant it. More fault-tolerant, more messages.
- Also needed: **global deadlock detection** (merge local wait-for graphs), globally unique timestamps if timestamping is used (local clock + site ID), and **two-phase commit** so all sites commit or abort together.

### 2.7 Recovery and the system log
- The **system log** is an append-only file on stable storage recording every transaction action, so the DBMS (database management system) can restore a consistent state after a crash or abort.
- **Typical entries:** `[start_transaction, T]`, `[write_item, T, X, old_value, new_value]`, `[read_item, T, X]` (optional), `[commit, T]`, `[abort, T]`, plus **checkpoints**.
- **Immediate update:** a transaction may write to the database **before** it commits, so recovery may need both **UNDO** and **REDO**.
- **Write-ahead logging (WAL):** a log record must reach disk **before** the corresponding data change does.
- **Recovery after a crash:** scan the log. **UNDO** every transaction with a start but no commit, restoring `old_value`s in **reverse** order. **REDO** every committed transaction, applying `new_value`s in **forward** order. Checkpoints mean only the log after the last checkpoint needs examining.
- Compare **deferred update**: nothing is written to the database until commit, so no UNDO is needed (only REDO).

---

## 3 Indexing and hashing

### 3.1 B+tree
**Structure (order p):**
- **Internal node:** up to p child pointers and p − 1 search keys. It holds **no record pointers**, only routing information.
- **Leaf node:** (key, record pointer) entries plus a **next-leaf pointer** linking leaves in key order. **All leaves are at the same depth.** Nodes are kept at least about half full.

**Advantages over a B-tree**
- Internal nodes are smaller (no data pointers), so there is **higher fan-out and a shallower tree**, so fewer disk accesses per search.
- The **leaf chain** gives efficient range queries and full ordered scans.
- Every search ends at a leaf, so lookup cost is uniform.

**Range search pseudo-code** (return all values k with x ≤ k ≤ y):
```
RangeSearch(root, x, y):
    node = root
    while node is not a leaf:
        find the first key K_i in node with x <= K_i      (convention: go left when x <= K_i)
        if none exists: node = last child pointer
        else:           node = child i
    results = empty list
    while node is not null:
        for each key k (with its record pointer) in node, in order:
            if k > y:  return results
            if k >= x: add (k, pointer) to results
        node = node.next_leaf
    return results
```
Cost: O(log n) to reach the first leaf, then a sequential scan along the leaf chain. State your tie-breaking convention.

### 3.2 Dynamic hashing
**Motivation:** **static hashing** has a fixed number of buckets. If the file **grows**, buckets overflow into long chains and access slows; if it **shrinks**, space is wasted. Rehashing the whole file is expensive. **Dynamic hashing** lets the file grow and shrink gracefully, reorganising **one bucket at a time**.

**Extendible hashing**
- A **directory** of 2^d pointers (d = **global depth**) is indexed by the first d bits of the hash value.
- Each bucket has a **local depth** d' ≤ d. Several directory entries can point to one bucket.
- **On overflow:** if d' < d, **split the bucket** using d' + 1 bits and fix the pointers. If d' = d, **double the directory** (d = d + 1), then split.
- Lookup = 1 directory access + 1 bucket access.

**Example** (bucket capacity 2, 4-bit hash values, indexed by leading bits):
1. Insert 0010, 0101 → one bucket {0010, 0101}, d = 0.
2. Insert 1001 → overflow, d' = d = 0, so **double** the directory (d = 1) and split by the first bit: bucket "0" = {0010, 0101}, bucket "1" = {1001}.
3. Insert 1100 → bucket "1" = {1001, 1100}. Insert 1110 → overflow, d' = d = 1, so **double** again (d = 2) and split by two bits: "10" → {1001}, "11" → {1100, 1110}. Directory entries 00 and 01 both still point to the old bucket "0" (local depth 1).
4. Insert 0111 → bucket "0" overflows with d' = 1 < d = 2, so **just split it** with no doubling: 00 → {0010}, 01 → {0101, 0111}.

**Linear hashing:** no directory. Buckets split in a fixed **linear order** using a **split pointer**, **regardless of which bucket overflowed** (an overflowing bucket uses a temporary overflow chain until its turn). It uses two hash functions h_i and h_{i+1}: if h_i(k) is below the split pointer, use h_{i+1}. Pro: no directory and smooth growth. Con: overflow chains can persist for a while.

### 3.3 Indexing several attributes: the grid file
**How it works (e.g. age and salary):**
- Each attribute gets a **linear scale** dividing its range into intervals (age: < 25, 25-40, 40+; salary similarly). Together the scales define a 2-D **grid of cells**.
- Each cell points to a **disk bucket**. Several adjacent cells may share one bucket.
- **Point query:** find the cell via the scales, then read its bucket (about 2 disk accesses).
- **Range or partial-match query** (e.g. age 30-40, any salary): select the block of matching cells and read only their distinct buckets.
- **Insert into a full bucket:** split the bucket. If several cells shared it, just re-point cells; otherwise add a split to one scale and extend the grid.

**Efficiency:** good for multi-attribute and range queries because it **prunes on every dimension**, unlike two separate single-attribute indexes.

**Limitations:** the grid grows **exponentially with the number of dimensions**; **skewed data** leaves many empty or sparse cells; maintenance (scale splits, directory reorganisation) is costly; the grid directory itself may not fit in memory.

**Alternatives:** a **composite B+tree index** on (A, B), which is efficient only for queries that use the **leading** attribute; partitioned (multi-key) hashing; bitmap indexes; k-d trees and R-trees.

---

## 4 Query processing and parallel databases

### 4.1 Join algorithms
| | **Sort-merge join** | **Hash join** |
|---|---|---|
| Idea | Sort both relations on the join attribute (external sort if needed), then **merge** in one pass | **Build** a hash table on the smaller relation, then **probe** it with each tuple of the larger. If memory is too small, **Grace hash join**: partition both with hash h1 to disk, then build and probe each partition pair with h2 |
| Cost | Sorting cost + one pass over each relation | About one pass over each if the build side fits in memory; about 3 × (pages of R + S) with Grace |
| Strengths | Great when inputs are **already sorted** (or an index gives order); output comes **sorted** (useful for ORDER BY) | Fastest for large **unsorted** inputs; no sorting |
| Weaknesses | Sort cost, extra space | **Equi-joins only**; sensitive to memory and skew; output unordered |

### 4.2 GROUP BY and HAVING
- **Sort-based:** sort on the grouping attributes, then scan once, accumulating the aggregate per group.
- **Hash-based:** hash on the grouping attributes, keeping a running aggregate per group (for AVG keep sum and count). One scan, no sort.
- **HAVING** filters the **finished groups**, so it is applied **after** grouping (a condition only on grouping attributes can be pushed down into a WHERE).
- **In parallel:** hash-partition on the grouping attributes and aggregate locally; or **pre-aggregate locally** first, then repartition and combine the partial results (less data moved).

### 4.3 Parallel architectures and goals
- **Shared memory**, **shared disk**, **shared nothing**. Shared nothing scales best.
- **Speed-up:** same job, more nodes, less time. **Scale-up:** bigger job, more nodes, same time.
- **Inter-query** parallelism runs different queries simultaneously (higher throughput). **Intra-query** parallelism splits **one** query across processors (lower response time).

### 4.4 Data partitioning
| Method | How | Good for | Bad for |
|---|---|---|---|
| **Round-robin** | Tuple *i* → disk *i mod n* | Even load (no skew); scanning the whole relation | **Range and point queries**: every disk must be searched |
| **Hash** | hash(attribute) mod n | Point (equality) queries on the partitioning attribute; even load with a good hash | Range queries |
| **Range** | Attribute value ranges per disk | **Range and point queries** on the partitioning attribute (only the relevant disks are touched) | **Data skew / hot spots**: a range query's work may land on one node |

For **range queries**, range partitioning is more efficient because it skips irrelevant partitions. Round-robin must query every node (maximum parallelism but wasted work). The drawback of range partitioning is that a narrow range hits few nodes, giving less parallelism and a possible hot spot.

### 4.5 Intra-query parallelism
- **Intra-operator:** split the *data* and run the same operator on each partition at once. Examples: parallel scan, parallel sort (range-partition, sort locally, concatenate), parallel join, parallel aggregation.
- **Inter-operator:** run *different* operators at once.
  - **Pipelined:** one operator's output tuples stream straight into the next (scan → select → join) without waiting.
  - **Independent:** operators with no dependency run on different processors (the two sub-joins of (A ⋈ B) ⋈ (C ⋈ D)).
- **Limits:** start-up cost, skew, interference, and blocking operators (e.g. sort) that cannot pipeline.

### 4.6 Parallel joins
- **Partitioned (hash) join:** partition **both** R and S with the **same hash function** on the join attribute into n partitions. Send partition *i* of each to node *i*. Each node joins locally (any local algorithm) and the results are unioned. Works for **equi-joins / natural joins only**. Best with large relations and evenly distributed keys; skew hurts.
- **Range-based join:** partition both with the **same range vector** on the join attribute, then join locally at each node. It supports **non-equi joins** (e.g. R.a < S.b, band joins). Best for range or inequality joins. Needs a good range vector (e.g. from sampling) to avoid skew.
- **Fragment-and-replicate:** when one relation is small, **replicate** it to all nodes and partition only the large one.

---

## 5 Deductive databases and Datalog

- A **deductive (logic) database** stores **facts** (the *extensional database*, EDB: the ordinary tables) plus **rules** (the *intensional database*, IDB) from which new facts are **inferred**. It supports **recursion**, which plain relational algebra cannot express (e.g. ancestor of an ancestor).
- **Datalog** notation: `head :- body.` means "head is true if every body literal is true". Variables are capitalised; a comma means AND.

**Relational operators** (R(A, B), S(B, C)):
- **Select** σ_{A=5}(R): `result(X,Y) :- r(X,Y), X = 5.`
- **Project** π_A(R): `result(X) :- r(X,Y).`
- **Join** R ⋈ S on B: `result(X,Y,Z) :- r(X,Y), s(Y,Z).` (the shared variable Y performs the join)
- **Union:** two rules with the same head. **Difference:** `result(X,Y) :- r(X,Y), not s(X,Y).` **Cartesian product:** no shared variable.
- **Recursion:** `ancestor(X,Y) :- parent(X,Y).` and `ancestor(X,Y) :- parent(X,Z), ancestor(Z,Y).`

---

## 6 Database security: Bell-LaPadula

A **mandatory access control** model for **confidentiality**. Subjects have a **clearance** class(S) and objects a **classification** class(O), with ordered levels such as U < C < S < TS (unclassified, confidential, secret, top secret).
- **Simple security property ("no read up"):** S may read O only if **class(S) ≥ class(O)**.
- **Star property (\*-property, "no write down"):** S may write O only if **class(S) ≤ class(O)**. This stops a high-level subject copying secrets into a lower-level object.
- Together they prevent information flowing from high to low. A **strong star property** allows writes only at the **same** level.
