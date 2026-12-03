# CT3532 Database Systems 2: Exam Analysis

*Exam-focused only: what is asked, how often, and the answers to the specific past questions. The explanations live in [[CT3532 Topic Notes]]; links point to the matching section.*

**Papers reviewed:** Semester 1 2023-24 (**A**), 2024-25 (**B**), 2025-26 (**C**).

## 1. Format
- **Answer any 3 of 4 questions, 25 marks each**, 2 hours, so about **40 minutes per question**.
- Every question has three parts, (a), (b), (c), worth 5-10 marks each. Most (c) parts are "discuss trade-offs / limitations".
- Written answers plus a little pseudo-code. No calculators or handouts.

## 2. Slot-by-slot pattern
| Slot | What it is | Stable? |
|---|---|---|
| **Q1** | **Normalisation**: minimal cover, BCNF not dependency-preserving, denormalisation | **Identical structure in A, B and C** |
| Q2 / Q3 / Q4 | Concurrency, indexing/hashing, parallel databases and miscellany | Topics are **shuffled between question numbers each year**, so learn topics, not slots |

## 3. Topic frequency
| Topic | A 23-24 | B 24-25 | C 25-26 | Years |
|---|---|---|---|---|
| **Minimal cover** (definition + algorithm + compute one) | Q1a (10) | Q1a (8) | Q1a (10) | **3/3** |
| **BCNF is not dependency-preserving** | Q1b (5) | Q1b (8) | Q1b (5) | **3/3** |
| **Denormalisation** (examples, trade-offs) | Q1c (10) | Q1c (9) | Q1c (10) | **3/3** |
| **Lost / temporary update problem** with a schedule | Q2a (5) | Q3a (5) | Q2a (5) | **3/3** |
| **Concurrency protocol**: timestamping (A) / 2PL + deadlock (B) / 2PL applied to your schedule (C) | Q2b (10) | Q3b (10) | Q2b (10) | **3/3** |
| **B+tree**: range pseudo-code (A, C) / node structure and B-tree comparison (B) | Q3a (7) | Q2b (10) | Q3a (7) | **3/3** |
| **Dynamic hashing**: motivation + an example | Q3b (9) | Q2a (8) | Q3b (9) | **3/3** |
| **Indexing several attributes** (grid file) | Q3c (9) | Q4b (7) | Q3c (9) | **3/3** |
| **Parallel query processing / partitioning** | Q4a (8) | Q2c (7): round-robin vs range | Q4a (10): intra-query | **3/3** |
| Distributed concurrency control | Q2c (10) | – | Q2c (10) | 2/3 |
| Deductive databases / Datalog (select, project, join) | Q4c (9) | – | Q4c (8) | 2/3 |
| Recovery: system log, immediate update | – | Q3c (10) | – | 1/3 |
| Join algorithms (sort-merge, hash) | – | Q4a (10) | – | 1/3 |
| Parallel joins (hash / range-based) | – | Q4c (8) | – | 1/3 |
| GROUP BY / HAVING evaluation | – | – | Q4b (7) | 1/3 |
| Bell-LaPadula security | Q4b (8) | – | – | 1/3 |

## 4. Priority
1. **Tier 1 (every year):** minimal cover, BCNF, denormalisation, lost/temporary update, timestamping and 2PL, B+tree, dynamic hashing, grid file, parallel query/partitioning.
2. **Tier 2 (2 of 3 years):** distributed concurrency control, Datalog.
3. **Tier 3 (once each):** recovery/log, join algorithms, parallel joins, GROUP BY/HAVING, Bell-LaPadula.

**Observations**
- **Q1 is the safest question to pick**: same three parts every year, with the minimal-cover computation the only variable (a different FD set).
- **The indexing material is nearly as stable.** Paper C repeated A's Q3 almost word for word.
- The concurrency question always opens with a **5-mark "explain the problem with an example schedule"**, and the next part **reuses that schedule**: A runs it through timestamping, C through 2PL. So **choose a simple schedule you can run through both protocols.**
- "Explain with an example" appears in almost every (b) and (c). Have one small example ready for each topic.
- Part (c) is often "discuss trade-offs": give **a benefit and a drawback**.

## 5. Suggested plan
- Learn the **Q1 and indexing topics** first, then pick whichever of concurrency or parallel/Datalog you know best for the third question. That gives three questions built from Tier 1 material.
- Skim Tier 3 once. These are patterns from three papers, not guarantees.
- Time: about 40 minutes per question; give most time to the 10-mark parts.

## 6. Answers to the specific past variants

### Minimal cover, 2023-24 (10 marks)
R(A, B, C, D), F = { A → B, C → B, D → ABC, AC → D }
- Step 1 (split): A → B, C → B, D → A, D → B, D → C, AC → D.
- Step 2 (extraneous LHS): only AC → D has two attributes. A⁺ = {A, B} has no D, and C⁺ = {C, B} has no D, so neither A nor C can be dropped.
- Step 3 (redundant): **D → B** is redundant, because D → A and A → B give D → B. Every other FD fails the test; for example, without D → A we get D⁺ = {D, C, B}, which has no A.
- **Fmin = { A → B, C → B, D → A, D → C, AC → D }**

### Minimal cover, 2024-25 (8 marks)
F = { AB → CDE, C → D, D → E, DE → F, E → B }
- Step 1: AB → C, AB → D, AB → E, C → D, D → E, DE → F, E → B.
- Step 2: in DE → F, D⁺ = {D, E, F, B} contains F, so **E is extraneous**, giving D → F. A⁺ = {A} and B⁺ = {B}, so neither can be dropped from AB.
- Step 3: AB → D is redundant (AB → C → D). AB → E is redundant (AB → C → D → E). The rest are needed.
- **Fmin = { AB → C, C → D, D → E, D → F, E → B }**

*(2025-26 asked only for the definition and the procedure, but expect either form. Method: [[CT3532 Topic Notes#1 Normalisation and denormalisation]] §1.2.)*

### Follow-ups that reuse your schedule
- **Timestamping on the temporary-update schedule** (2023-24 Q2b): see §2.3 of the topic notes. State whether you use basic or strict ordering. Basic lets the dirty read through, strict delays it.
- **2PL on the lost-update schedule** (2025-26 Q2b): see §2.4 of the topic notes. With shared locks plus upgrades you get a **deadlock** that is resolved by aborting one transaction. With an exclusive lock taken first it is serial. Give both.
- **Deadlock under 2PL, detection and resolution** (2024-25 Q3b): wait-for graph, cycle, victim selection. See §2.5.

### Dynamic hashing "show how it adapts as records are inserted" (2025-26)
Work through a small example that triggers both a **directory doubling** and a **split without doubling**. The worked example in [[CT3532 Topic Notes#3 Indexing and hashing]] §3.2 does exactly that. Draw the directory after each insert.

### Datalog (2023-24, 2025-26)
Expected: define a deductive database (facts + rules, inference, recursion), then write select, project and join rules. All in §5 of the topic notes.

## 7. Checklist (tick when you can do it from a blank page)
- [ ] Minimal cover: definition, 3-step algorithm, and compute one for a new FD set
- [ ] Decompose a relation into BCNF and name the lost FD (§1.5)
- [ ] Two denormalisation techniques with benefits and drawbacks (§1.6)
- [ ] Write the lost-update and temporary-update schedules and explain each (§2.2)
- [ ] Timestamp read/write rules and a schedule run through them (§2.3)
- [ ] 2PL; deadlock example; wait-for graph detection and resolution (§2.4-2.5)
- [ ] 2PL applied to the lost-update schedule (§2.4)
- [ ] One distributed concurrency control approach (§2.6)
- [ ] Log entries, write-ahead logging and UNDO/REDO (§2.7)
- [ ] B+tree node structure, advantages over a B-tree, range-search pseudo-code (§3.1)
- [ ] Extendible hashing example including a directory doubling (§3.2)
- [ ] Grid file: how it works, efficiency, limitations (§3.3)
- [ ] Intra-query parallelism (inter- vs intra-operator) and the partitioning comparison (§4.4-4.5)
- [ ] Hash join vs sort-merge join; parallel hash and range joins (§4.1, §4.6)
- [ ] GROUP BY via sort or hash; where HAVING applies (§4.2)
- [ ] Select, project, join in Datalog (§5)
- [ ] Bell-LaPadula's two properties (§6)
