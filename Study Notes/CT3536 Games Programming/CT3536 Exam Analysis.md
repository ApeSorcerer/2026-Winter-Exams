# CT3536 Games Programming: Exam Analysis

*Exam-focused only: what is asked, how often, and where each past question is answered. The explanations and code live in [[CT3536 Topic Notes]]; links and section numbers point there.*

**Papers reviewed:** Semester 1 2023-24 (**A**), 2024-25 (**B**), 2025-26 (**C**), and the Autumn 2025-26 repeat sitting (**D**). **D has exactly the same questions as C** (checked by comparing the text), so treat them as one paper: three distinct papers.

## 1. Format
- **Answer any 3 of 5 questions, 20 marks each** (60 total), 2 hours, so about **40 minutes per question**.
- It is a **handwritten code exam**: you write C# scripts on paper.
- The last page of the paper lists **"useful Unity SDK classes"**: `Instantiate`, `Destroy`, `Transform.Rotate/Translate/LookAt/TransformPoint`, `Rigidbody.AddForce/MovePosition`, `Camera.ScreenToWorldPoint/ScreenPointToRay`, `Physics.Raycast`, `Input.GetKey/GetMouseButtonDown`, the MonoBehaviour event methods, and so on. You don't need to memorise exact API names, but you do need to know **how** to use them.

## 2. Slot-by-slot pattern
| Slot | What it is | Stable? |
|---|---|---|
| **Q1** | Script writing: MonoBehaviour, game loop, coroutines, simple movement/rotation | Coroutines in all 3 papers |
| **Q2** | **"Technical notes (approx. 150 words)" on 4 topics, 5 marks each** | Same pool of topics every year |
| **Q3** | Collider / Trigger / Rigidbody, `OnCollisionEnter`, then a code scenario | Opening parts **identical** in all 3 papers |
| **Q4** | One bigger scenario game (orbits, trampoline, waypoints) with code | New scenario each year |
| **Q5** | Raycast meaning, a raycast scenario, then "local and global coordinates" code | Raycast + coordinates in all 3 papers |

## 3. Topic frequency
| Topic | A 23-24 | B 24-25 | C 25-26 | Years |
|---|---|---|---|---|
| **Define Collider, Trigger, Rigidbody** + a typical use of each (6) | Q3i | Q3i | Q3i | **3/3** |
| **When does `OnCollisionEnter` run?** (3-6) | Q3ii (+ `contacts`) | Q3ii (+ what `Collision` provides) | Q3ii | **3/3** |
| **What is a raycast?** (4-10) | Q5i | Q5i | Q5i | **3/3** |
| Raycast used in code | Q5i: standing on ground | Q5ii: teleport light | Q5ii: snooker click | **3/3** |
| **Local/global coordinate transformations** (8 marks, 3 bullets) | Q3iii | Q5iii | Q5iii | **3/3** |
| **Coroutines** (theory and/or code) | Q1ii | Q1ii-iv | Q1iii-iv | **3/3** |
| **Screen / viewport / world space** (5) | Q2iv | Q2ii | Q2ii | **3/3** |
| **Garbage collection and low-garbage code** (5) | Q2ii | Q2iv | Q2iv | **3/3** |
| Object pool pattern (5) | – | Q2i | Q2i | 2/3 |
| Composition vs inheritance (5) | – | Q2iii | Q2iii | 2/3 |
| Score shown on a GUI | Q2i | Q4ii | – | 2/3 |
| Make an object face / look at something | Q1iii (zombie) | Q1i, Q5iii | Q5iii (face away) | 3/3 |
| Destroy object + add score (click / trigger / collision) | – | Q4ii | Q4iv | 2/3 |
| State machines (5) | Q2iii | – | – | 1/3 |
| MonoBehaviour and the game loop (5) | Q1i | – | – | 1/3 |
| Orbits (planet, moon, general script) | Q4 | – | – | 1/3 |
| Platformer movement with `Rigidbody2D` | Q5ii | – | – | 1/3 |
| Trampoline game (2D physics, bounce, score) | – | Q4 | – | 1/3 |
| Archery target scoring | – | Q3iii | – | 1/3 |
| Coin rotate + collect (trigger, tag check) | – | – | Q1 | 1/3 |
| Throw bomb on click, camera shake | – | – | Q3 | 1/3 |
| Waypoint-following spheres | – | – | Q4 | 1/3 |

## 4. Priority
1. **Learn first (every year):** Collider/Trigger/Rigidbody, `OnCollisionEnter`, raycast, local/global transforms, coroutines, screen/viewport/world space, garbage collection. This is roughly **40 free marks** you can collect across questions.
2. **Learn next (latest two years):** object pool, composition vs inheritance.
3. **Skim (appeared once):** state machines, game loop, GUI score, plus the scenario games. The scenarios change each year, but they reuse the same building blocks (movement, input, triggers/collisions, raycasts, coroutines, scores).

**Easiest question to pick:** **Q2** (pure notes) is the most predictable. The topics come from a small pool (screen/viewport/world, garbage collection, object pool, composition, state machine, GUI score) and repeat nearly verbatim. A good plan is **Q2 + Q3 + one of Q1 or Q5.**

## 5. Where each past question is answered
| Past question | Topic notes |
|---|---|
| Q2 notes: screen/viewport/world | [[CT3536 Topic Notes#6 Screen, viewport and world space]] |
| Q2 notes: garbage collection, object pool, composition vs inheritance, state machines | [[CT3536 Topic Notes#7 Performance and design patterns]] §7.1-7.4 |
| Q2 notes: score on screen | [[CT3536 Topic Notes#8 UI and scoring]] |
| Q1: MonoBehaviour and the game loop | [[CT3536 Topic Notes#1 The game loop and MonoBehaviour]] |
| Q1: coroutines, `MoveBetween`, list version | [[CT3536 Topic Notes#2 Coroutines]] §2.1-2.3 |
| Q1: zombie turns towards player / moves if facing; face the camera | [[CT3536 Topic Notes#9 Worked gameplay examples]] §9.2, §9.3 |
| Q1: coin rotator, collector, bounce coroutine | §9.1 |
| Q3: define Collider/Trigger/Rigidbody; `OnCollisionEnter`; sparks via `contacts` | [[CT3536 Topic Notes#4 Physics, colliders, triggers, rigidbodies]] §4.1, §4.2 |
| Q3: bombs on click, bomb destroy, camera shake | §9.4, §9.5 |
| Q3: archery target score | §9.12 |
| Q3 / Q5: six transform one-liners | [[CT3536 Topic Notes#3 Transforms and coordinate spaces]] |
| Q4: orbits (planet, moon, general script) | §9.8 |
| Q4: trampoline game and GUI score | §9.10, §8 |
| Q4: waypoint spheres, click to destroy and score | §9.6, §9.7 |
| Q5: raycast meaning, ground check | [[CT3536 Topic Notes#5 Raycasting]] |
| Q5: 2D platformer movement | §9.9 |
| Q5: teleport light (gaze), snooker click-and-hold | §9.11 |

## 6. Assumptions made in the model answers (state your own in the exam)
- **Archery target (B Q3iii):** the paper gives 100 and 50 for the first two rings, then "and so on". The model answer uses 100, 50, 25, 10, 5. Say which values you assume.
- **Snooker (C Q5ii):** the model answer pushes along the camera ray's direction; `-hit.normal` is an alternative. Say which you chose.
- **Trampoline (B Q4):** the model answer uses a **kinematic** `Rigidbody2D` moved with `MovePosition`, and **2D** callbacks (`OnTriggerEnter2D`). A 2D game means 2D classes throughout.
- **`Rigidbody2D.velocity`** is called `linearVelocity` in Unity 6. Use the name your course uses.
- **Orbit (A Q4):** the answer gives a physics-based version (custom gravity force in `FixedUpdate`) and a simple `RotateAround` version. The question stresses that Unity's gravity works along a fixed vector, which is the hint to build your own force.

## 7. Exam habits that earn marks
- Always say **which method** your code goes in (`Update`, `Start`, `FixedUpdate`, `OnCollisionEnter`...) and which GameObject the script sits on.
- State which **components** must be attached (Rigidbody, Collider, **Is Trigger** ticked, tags, Canvas), since "describe what you would need to add" appears in several parts.
- Use **`Time.deltaTime`** for anything "per second", and say so.
- **2D game ⇒ 2D classes:** `Rigidbody2D`, `Collider2D`, `OnTriggerEnter2D`, `Physics2D.Raycast`.
- For any scenario question, **list the components first**, then the script, then say which method each piece goes in. It usually earns marks even if a line of code is slightly wrong.
- For the "technical notes" parts, aim for about 150 words: a definition, how it works, one concrete example, and one benefit/drawback.

## 8. Checklist (write these from a blank page)
- [ ] Define Collider, Trigger, Rigidbody with one use each (§4.1)
- [ ] When does `OnCollisionEnter` fire? What does `Collision` give you? (§4.2)
- [ ] What is a raycast? Ground check and mouse-click picking code (§5)
- [ ] The six transform lines: rotate world Y, move towards, forward, backward, up in world at 6 units/s, face away
- [ ] What is a coroutine? `MoveBetween` (two positions, then list), plus the two example uses (§2)
- [ ] Coin collector with player tag check; bounce up for 1 s via coroutine (§9.1)
- [ ] Screen vs viewport vs world space and the conversion methods; the z trap (§6)
- [ ] Garbage collection: why it hurts and 5 low-garbage habits (§7.1)
- [ ] Object pool: purpose and operation (§7.2)
- [ ] Composition vs inheritance (§7.3)
- [ ] Update a GUI score with Canvas + Text (§8)
- [ ] State machine: states, transitions, example (§7.4)
- [ ] MonoBehaviour methods in game-loop order (§1)
- [ ] Rotate towards a target with `RotateTowards`; move only when `Dot` is near 1 (§9.3)
- [ ] Waypoint list + `MoveTowards` + wrap-around (§9.6)
- [ ] Orbit with custom gravity (`AddForce` in `FixedUpdate`), and a general `RotateAround` script (§9.8)
- [ ] 2D platformer movement; trampoline with `Rigidbody2D` and `OnTriggerEnter2D` (§9.9, §9.10)
- [ ] Bomb throw (`ScreenPointToRay` + `AddForce`), snooker click with `Time.time`, camera shake (§9.4, §9.11, §9.5)
