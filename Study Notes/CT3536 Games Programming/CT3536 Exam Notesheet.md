# CT3536 Games Programming (Unity / C#) — Exam Notesheet

*Built from the 2023-24, 2024-25 and 2025-26 Semester 1 papers, plus the 2025-26 Autumn paper. **The Autumn 2025-26 paper has exactly the same questions as Semester 1 2025-26**, so treat it as one paper, not two.*

**Format:** answer any **3 of 5** questions, **20 marks each** (60 total), 2 hours (about 40 min per question). It is a **written-by-hand code exam**: you write C# scripts on paper. The last page lists "useful Unity SDK classes" (Instantiate, Destroy, Transform.Rotate/Translate/LookAt, Rigidbody.AddForce, Camera.ScreenToWorldPoint, Physics.Raycast, Input.GetKey and so on), so you do not need to memorise API names, but you do need to know *how* to use them.

---

## 1. What the papers have in common

The structure is nearly fixed. Questions are slotted by type:

| Slot | What it is | Same every year? |
|---|---|---|
| **Q1** | Script writing: MonoBehaviour, game loop, coroutines, simple movement/rotation code | Coroutines in all 3 years |
| **Q2** | **"Technical notes (approx. 150 words)" on 4 topics, 5 marks each** | Same pool of topics each year |
| **Q3** | Collider / Trigger / Rigidbody, `OnCollisionEnter`, plus a code scenario | Opening parts identical in all 3 years |
| **Q4** | One bigger scenario game (orbits, trampoline, waypoints) with code | Different each year |
| **Q5** | Raycast meaning, a raycast scenario, then "local and global coordinates" code | Raycast + coordinates in all 3 years |

| Topic | 23-24 | 24-25 | 25-26 | Years |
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

**Priority**
1. **Learn first (every year):** Collider/Trigger/Rigidbody, `OnCollisionEnter`, raycast, local/global transforms, coroutines, screen/viewport/world space, garbage collection. This is roughly **40 free marks** you can collect across questions.
2. **Learn next (latest two years):** object pool, composition vs inheritance.
3. **Skim (appeared once):** state machines, game loop, GUI score, plus the scenario games. Those scenario questions change each year, but they reuse the same building blocks (movement, input, triggers/collisions, raycasts, coroutines, scores).

**Easiest question to pick:** **Q2** (pure notes) is the most predictable. The topics come from a small pool (screen/viewport/world, garbage collection, object pool, composition, state machine, GUI score) and are repeated nearly verbatim. A good plan is Q2 + Q3 + one of Q1 or Q5.

**Exam habits that earn marks**
- Always say **which method** your code goes in (`Update`, `Start`, `FixedUpdate`, `OnCollisionEnter` and so on) and which GameObject the script sits on.
- State which **components** must be attached (Rigidbody, Collider, Is Trigger ticked, tags, Canvas) because "describe what you would need to add" appears in many parts.
- Use `Time.deltaTime` for anything "per second", and say so.
- 2D game means 2D classes: `Rigidbody2D`, `Collider2D`, `OnTriggerEnter2D`, `Physics2D.Raycast`.

---

## 2. Q2: Technical notes (about 150 words each)

### 2.1 Screen space, viewport space, world space
| Space | Units | Origin / range | Typical use |
|---|---|---|---|
| **Screen** | pixels | (0,0) bottom-left to (Screen.width, Screen.height). z = distance from camera. `Input.mousePosition` is here | Mouse clicks, UI placement |
| **Viewport** | normalised 0-1 relative to the camera | (0,0) bottom-left, (1,1) top-right. z = distance from camera | Resolution-independent placement, on-screen checks |
| **World** | scene units (metres) | The global 3D coordinate system of the scene | Where objects actually are |

**Converting (all on a `Camera`):** `ScreenToWorldPoint`, `WorldToScreenPoint`, `ScreenToViewportPoint`, `ViewportToScreenPoint`, `WorldToViewportPoint`, `ViewportToWorldPoint`, plus `ScreenPointToRay` / `ViewportPointToRay` (turn a screen/viewport position into a ray for picking).

**Why:** turn a mouse click into a world position or a ray (placing or selecting things); draw UI such as a health bar over a 3D enemy (`WorldToScreenPoint`); test whether an object is on screen (`WorldToViewportPoint`: x and y in 0-1 and z > 0); keep things inside the screen edges.

**Trap:** `ScreenToWorldPoint` needs a **z value** (distance in front of the camera). If z = 0 you just get the camera's own position.

### 2.2 Garbage collection (GC) and low-garbage code
- Unity's C# runtime uses a **managed heap**. Reference-type allocations (classes, arrays, strings, boxed values) are reclaimed by the **garbage collector**, which periodically pauses the program to free unused memory. A pause in the middle of gameplay is a **frame-rate spike / stutter**.
- **Goal:** allocate as little as possible while the game is running, especially inside `Update`.
- **Low-garbage techniques:**
  - **Cache** references (`GetComponent`, `Camera.main`, `Find`) in `Awake`/`Start`, never per frame.
  - **Don't build strings every frame** (string concatenation allocates). Update UI text only when the value changes, or use `StringBuilder`.
  - **Reuse collections** (`list.Clear()` instead of `new List`), and avoid LINQ and closures/lambdas in hot code.
  - **Avoid boxing** (value types passed as `object`) and use `struct`s for small data.
  - Use `CompareTag("Enemy")` instead of `gameObject.tag == "Enemy"` (the property allocates a string).
  - Use **non-allocating physics calls** (`RaycastNonAlloc`, `OverlapSphereNonAlloc`) and `collision.GetContact(i)` instead of `collision.contacts` (which allocates an array).
  - **Cache coroutine waits** (`new WaitForSeconds` once, reuse it).
  - **Don't `Instantiate`/`Destroy` repeatedly**: use an **object pool** (see 2.3).

### 2.3 Object pool pattern
- **Idea:** create a fixed number of objects **up front** (e.g. 50 bullets), deactivated, kept in a collection (queue/stack/list). To "spawn", take an inactive one, set position/state and `SetActive(true)`. To "destroy", `SetActive(false)` and return it to the pool.
- **Why:** `Instantiate`/`Destroy` are expensive (memory allocation, initialisation) and generate **garbage**, causing GC spikes. Pooling gives predictable performance. Ideal for bullets, particles, enemies, effects.
- **Details to mention:** reset the object's state when reused (e.g. in `OnEnable`); decide what happens when the pool runs out (grow it, or recycle the oldest); the cost is memory held in advance.

```csharp
public class BulletPool : MonoBehaviour
{
    public GameObject prefab; public int size = 50;
    Queue<GameObject> pool = new Queue<GameObject>();

    void Start() {
        for (int i = 0; i < size; i++) {
            GameObject o = Instantiate(prefab);
            o.SetActive(false);
            pool.Enqueue(o);
        }
    }
    public GameObject Get(Vector3 pos) {
        GameObject o = pool.Count > 0 ? pool.Dequeue() : Instantiate(prefab);
        o.transform.position = pos;
        o.SetActive(true);
        return o;
    }
    public void Release(GameObject o) { o.SetActive(false); pool.Enqueue(o); }
}
```

### 2.4 Composition vs inheritance
- **Inheritance ("is-a"):** behaviour is shared through a class hierarchy (Enemy → FlyingEnemy → FlyingFireEnemy). Problems: **rigid, deep hierarchies**; combinations explode (flying + fire + shielded needs many classes); C# has **single inheritance**; changing a base class can break all subclasses (fragile base class).
- **Composition ("has-a"):** an entity is built by **attaching small, single-purpose components** (Health, Mover, Shooter, Rigidbody, Collider). In Unity a GameObject is an empty container and its behaviour comes from its components (the **entity-component approach**).
- **Benefits:** reuse, flexible mix-and-match, configure in the Inspector, add/remove behaviour at runtime (`AddComponent`), designers can build without code.
- **Costs:** more components and objects to manage, harder to trace logic across components, components communicate via `GetComponent`, events or `SendMessage`.
- Note that you can combine both. Components themselves still inherit from `MonoBehaviour`.

### 2.5 State machines (23-24)
- A **finite state machine (FSM)** has a set of **states** and exactly **one current state**. **Transitions** between states are triggered by conditions/events. Each state has `Enter`, `Update` and `Exit` behaviour.
- **Example:** enemy AI with Patrol → Chase (player seen) → Attack (in range) → Dead.
- **Implementation:** an `enum` plus a `switch` in `Update`, or separate state classes sharing an interface (State pattern), or Unity's Animator.
- **Benefits:** replaces tangled `if`/bool flag logic with clear, extendable structure. Also good for menus, game flow (Menu / Playing / Paused / GameOver), animation.
- **Limit:** many states cause "state explosion" (use hierarchical FSMs or behaviour trees).

### 2.6 Displaying and updating a score (23-24, 24-25)
- Create a **Canvas** with a **Text** (or TextMeshPro) object. An **EventSystem** is created automatically.
- A script holds a reference to the text and an integer score. Whenever the score changes, set `scoreText.text = "Score: " + score;`.
- Update **when the score changes**, not every frame, to avoid generating string garbage.
- Legacy alternative: `OnGUI()` with `GUI.Label(...)`, redrawn every frame.

```csharp
using UnityEngine.UI;   // or TMPro for TextMeshProUGUI
public class ScoreManager : MonoBehaviour
{
    public static ScoreManager Instance;
    public Text scoreText;          // drag the Text object in the Inspector
    int score;
    void Awake() { Instance = this; }
    public void AddPoints(int n) { score += n; scoreText.text = "Score: " + score; }
}
```

### 2.7 MonoBehaviour and the game loop (23-24 Q1i)
`MonoBehaviour` is the base class of Unity scripts. Unity calls its **event methods** at set points of each frame of the game loop (input → update → physics → render):
- `Awake()`: once when the object is loaded. `OnEnable()`: when enabled.
- `Start()`: once, before the first `Update` of that script.
- `FixedUpdate()`: fixed time step, **before** each physics step. Use for physics/Rigidbody forces.
- `OnCollision*` / `OnTrigger*`: called from the physics step.
- `Update()`: **once per frame**. Use for input and non-physics movement. Use `Time.deltaTime` to be frame-rate independent.
- `LateUpdate()`: after all `Update`s (e.g. camera following a target).
- `OnDisable()` / `OnDestroy()`: when disabled / destroyed.
- **Coroutines** resume at defined points of the loop (see 3.1).

---

## 3. Coroutines (Q1, every year)

### 3.1 Theory
- A **coroutine** is a method returning `IEnumerator` that uses `yield return` to **pause** and later **resume** where it left off. It is started with `StartCoroutine(...)`.
- It runs on the **main thread** (it is not multi-threading). Unity resumes it at the right point of the game loop, depending on what was yielded:
  - `yield return null` resumes next frame (after `Update`).
  - `yield return new WaitForSeconds(t)` resumes after t seconds of game time.
  - `WaitForFixedUpdate`, `WaitForEndOfFrame`, `WaitUntil(...)`, or another coroutine (`yield return StartCoroutine(...)`).
- Stop with `StopCoroutine` / `StopAllCoroutines`. A coroutine also stops if its GameObject is deactivated or destroyed.

**(a) Expensive work across multiple frames:** do a chunk of work, `yield return null`, continue. For example, process 10,000 items at 200 per frame, or generate a level in stages, so the game doesn't freeze.
```csharp
IEnumerator ProcessAll(List<Item> items) {
    for (int i = 0; i < items.Count; i++) {
        Process(items[i]);
        if (i % 200 == 0) yield return null;   // let a frame render
    }
}
```
**(b) Neat time-dependent logic:** a sequence reads top to bottom without timers and flags in `Update`.
```csharp
IEnumerator Cutscene() {
    FadeIn();
    yield return new WaitForSeconds(2f);
    SpawnWave();
    yield return new WaitForSeconds(5f);
    ShowMessage("Next level");
}
```

### 3.2 Coroutine code that was asked
**Move through two positions with a pause (24-25 Q1iii):**
```csharp
IEnumerator MoveBetween(Vector3 pos1, Vector3 pos2)
{
    yield return StartCoroutine(MoveTo(pos1));
    yield return new WaitForSeconds(1f);
    yield return StartCoroutine(MoveTo(pos2));
}
IEnumerator MoveTo(Vector3 target)
{
    while (transform.position != target)
    {
        transform.position = Vector3.MoveTowards(transform.position, target, 10f * Time.deltaTime);
        yield return null;                 // wait for next frame
    }
}
```
**Generalised version with a list (24-25 Q1iv):**
```csharp
IEnumerator MoveBetween(List<Vector3> positions, float waitTime)
{
    foreach (Vector3 p in positions)
    {
        yield return StartCoroutine(MoveTo(p));
        yield return new WaitForSeconds(waitTime);
    }
}
```
**Coin bounces up for 1 second then is destroyed (25-26 Q1iv).** Full coin code is in section 4.

---

## 4. Colliders, triggers, rigidbodies (Q3, every year)

### 4.1 Definitions (6 marks, give a use for each)
- **Collider:** a component that defines the **shape** (box, sphere, capsule, mesh) used for collision detection. On its own it does not move anything. *Use:* walls and floors that stop a character walking through.
- **Trigger:** a collider with **Is Trigger** ticked. It **detects overlap but gives no physical response**, so objects pass through. It raises `OnTriggerEnter/Stay/Exit`. *Use:* a coin pickup, a checkpoint, a damage zone.
- **Rigidbody:** puts the GameObject under **physics engine control** (mass, drag, gravity, forces, velocity). *Use:* a ball, crate or projectile that falls and bounces. A kinematic Rigidbody is moved by script but still affects other bodies. A Rigidbody is also needed for collision/trigger events (at least one of the two objects must have one).

### 4.2 When does `OnCollisionEnter` run?
- It is called **once, on the first physics step** where this object's (non-trigger) collider **starts touching** another (non-trigger) collider.
- Conditions: **both colliders are non-trigger** and **at least one object has a (non-kinematic) Rigidbody**. The script must be on the GameObject that has the collider/Rigidbody. It is called on **both** objects' scripts.
- Related: `OnCollisionStay` (every step while touching), `OnCollisionExit`; triggers use `OnTriggerEnter/Stay/Exit(Collider other)`; **2D** uses `OnCollisionEnter2D` / `OnTriggerEnter2D`.

**What the `Collision` parameter gives you:** `collider` (the other collider), `gameObject`, `transform`, `rigidbody`, `relativeVelocity`, `impulse`, and `contacts` (array of `ContactPoint`: `point`, `normal`, `thisCollider`, `otherCollider`, `separation`). Also `GetContact(i)` (non-allocating).

### 4.3 Sparks at the points of contact (23-24 Q3ii)
In `OnCollisionEnter`, loop over `collision.contacts`. For each contact, instantiate the spark prefab **at `contact.point`**, rotated so it points **along `contact.normal`** (the direction pointing out of the surface), so the sparks fly outwards. Destroy the effect after a short time.
```csharp
void OnCollisionEnter(Collision collision)
{
    foreach (ContactPoint contact in collision.contacts)
    {
        Quaternion rot = Quaternion.FromToRotation(Vector3.up, contact.normal);
        GameObject fx = Instantiate(sparkPrefab, contact.point, rot);
        Destroy(fx, 2f);
    }
}
```
(Use `Vector3.up` or `Vector3.forward` in `FromToRotation` depending on which axis your particle prefab emits along. Say which you assume.)

### 4.4 Coin: rotate and collect (25-26 Q1)
```csharp
public class CoinRotator : MonoBehaviour
{
    public float degreesPerSecond = 90f;
    void Update() { transform.Rotate(0, degreesPerSecond * Time.deltaTime, 0); }
}
```
(`Rotate` defaults to local space. Add `Space.World` for the world Y axis.)

```csharp
public class CoinCollector : MonoBehaviour
{
    void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Player"))        // only the player collects it
            StartCoroutine(BounceAndDestroy());
    }
    IEnumerator BounceAndDestroy()
    {
        GetComponent<Collider>().enabled = false;      // stop re-triggering
        Vector3 start = transform.position;
        float t = 0f;
        while (t < 1f)
        {
            t += Time.deltaTime;
            float height = Mathf.Sin(Mathf.Clamp01(t) * Mathf.PI) * 2f;   // smooth up and back down over 1 s
            transform.position = start + Vector3.up * height;
            yield return null;
        }
        Destroy(gameObject);
    }
}
```
Notes: the player needs the tag **"Player"** and a Collider, and either the player or the coin needs a Rigidbody for the trigger event to fire.

### 4.5 Archery target scoring (24-25 Q3iii)
Find the distance of the contact point from the target's centre (its local origin), then divide by the ring width 0.2 m.
```csharp
void OnCollisionEnter(Collision collision)
{
    Vector3 hit = collision.GetContact(0).point;
    float d = Vector3.Distance(hit, transform.position);     // metres from centre
    int[] scores = { 100, 50, 25, 10, 5 };                   // ring values (the paper says "and so on": state your assumption)
    if (d > 1f) return;                                      // outside the target
    int ring = Mathf.Min(Mathf.FloorToInt(d / 0.2f), 4);     // 0-0.2 -> 0, 0.2-0.4 -> 1, ...
    ScoreManager.Instance.AddPoints(scores[ring]);
}
```
(Equivalent in local space: `transform.InverseTransformPoint(point).magnitude`, which is only metres if the target's scale is 1. World distance avoids that issue.)

### 4.6 Throwing bombs on click, camera shake (25-26 Q3)
```csharp
public GameObject bombPrefab; public float throwForce = 15f;
void Update()
{
    if (Input.GetMouseButtonDown(0))
    {
        Camera cam = Camera.main;
        Ray ray = cam.ScreenPointToRay(Input.mousePosition);
        Vector3 pos = cam.ScreenToWorldPoint(
            new Vector3(Input.mousePosition.x, Input.mousePosition.y, cam.nearClipPlane + 1f)); // z needed!
        GameObject bomb = Instantiate(bombPrefab, pos, Quaternion.identity);
        bomb.GetComponent<Rigidbody>().AddForce(ray.direction * throwForce, ForceMode.Impulse);
    }
}
```
`ray.direction` is "away from the camera, through the clicked point". Bomb script:
```csharp
void OnCollisionEnter(Collision c) { Destroy(gameObject); }   // optionally spawn explosion + shake first
```
**Camera shake (0.5 s of random movement each frame):**
```csharp
public void Shake() { StartCoroutine(ShakeRoutine(0.5f, 0.3f)); }
IEnumerator ShakeRoutine(float duration, float magnitude)
{
    Vector3 original = transform.localPosition;
    for (float t = 0f; t < duration; t += Time.deltaTime)
    {
        transform.localPosition = original + Random.insideUnitSphere * magnitude;
        yield return null;
    }
    transform.localPosition = original;            // always restore
}
```

---

## 5. Raycasts (Q5, every year)

### 5.1 Meaning (4 marks)
A **raycast** casts an invisible ray from an **origin** in a **direction** (optionally up to a max distance and filtered by a layer mask) through the scene and checks whether it hits a **collider**. `Physics.Raycast(origin, direction, out RaycastHit hit, maxDistance, layerMask)` returns `true` if something was hit, and `hit` holds the `point`, `normal`, `distance`, `collider`, `transform`, `rigidbody`. 2D version: `Physics2D.Raycast`, which returns a `RaycastHit2D` (test `hit.collider != null`). Related: `SphereCast`, `BoxCast`, `RaycastAll`, `RaycastNonAlloc`.

**Uses:** ground checks, line of sight, hitscan weapons, **mouse picking** (`camera.ScreenPointToRay(Input.mousePosition)`), detecting what the camera is looking at.

### 5.2 Standing on something (23-24 Q5i)
```csharp
bool IsGrounded()
{
    // ray from the character's centre straight down; length = half height + small margin
    return Physics.Raycast(transform.position, Vector3.down, halfHeight + 0.1f);
}
```
Use a layer mask (or start the ray just below the character) so it doesn't hit the character's own collider.

### 5.3 2D platformer movement (23-24 Q5ii)
Character has `Rigidbody2D` + `Collider2D`. Read input in `Update`, apply physics in `FixedUpdate`.
```csharp
public class PlatformerCharacter : MonoBehaviour
{
    public float moveSpeed = 5f, jumpForce = 7f;
    public LayerMask groundMask;
    Rigidbody2D rb; Collider2D col; bool jumpRequested;

    void Awake() { rb = GetComponent<Rigidbody2D>(); col = GetComponent<Collider2D>(); }
    void Update()
    {
        if (Input.GetKeyDown(KeyCode.UpArrow) && IsGrounded()) jumpRequested = true;
    }
    void FixedUpdate()
    {
        float h = 0f;
        if (Input.GetKey(KeyCode.LeftArrow))  h = -1f;
        if (Input.GetKey(KeyCode.RightArrow)) h =  1f;
        rb.velocity = new Vector2(h * moveSpeed, rb.velocity.y);        // keep gravity's vertical speed
        if (jumpRequested) { rb.AddForce(Vector2.up * jumpForce, ForceMode2D.Impulse); jumpRequested = false; }
    }
    bool IsGrounded()
    {
        RaycastHit2D hit = Physics2D.Raycast(col.bounds.center, Vector2.down,
                                             col.bounds.extents.y + 0.05f, groundMask);
        return hit.collider != null;
    }
}
```
(In Unity 6 `Rigidbody2D.velocity` is renamed `linearVelocity`. Use the name your course notes use.)

### 5.4 Teleport light: "is the camera looking at the collider?" (24-25 Q5ii)
Cast a ray from the camera along its forward direction every frame. If the first thing hit is the nested collider, switch the light on, otherwise off.
```csharp
public class Teleport : MonoBehaviour
{
    Collider target; Light nestedLight; Transform cam;
    void Start()
    {
        cam = Camera.main.transform;
        target = GetComponentInChildren<Collider>();
        nestedLight = GetComponentInChildren<Light>(true);   // true: also finds it while inactive
    }
    void Update()
    {
        bool lookingAt = Physics.Raycast(cam.position, cam.forward, out RaycastHit hit, 100f)
                         && hit.collider == target;
        nestedLight.gameObject.SetActive(lookingAt);
    }
}
```

### 5.5 Snooker: click a ball, hold longer = harder push (25-26 Q5ii)
Raycast from the mouse to find the ball, store the time on mouse-down, and on mouse-up convert the hold time into a force applied **at the impact point**.
```csharp
public class CueController : MonoBehaviour
{
    public float forcePerSecond = 5f, maxHold = 2f;
    Rigidbody ball; Vector3 hitPoint, pushDir; float downTime;

    void Update()
    {
        if (Input.GetMouseButtonDown(0))
        {
            Ray ray = Camera.main.ScreenPointToRay(Input.mousePosition);
            if (Physics.Raycast(ray, out RaycastHit hit) && hit.rigidbody != null)
            {
                ball = hit.rigidbody; hitPoint = hit.point;
                pushDir = ray.direction; downTime = Time.time;
            }
        }
        if (Input.GetMouseButtonUp(0) && ball != null)
        {
            float held = Mathf.Min(Time.time - downTime, maxHold);
            ball.AddForceAtPosition(pushDir * held * forcePerSecond, hitPoint, ForceMode.Impulse);
            ball = null;
        }
    }
}
```
(`-hit.normal` is an alternative push direction. Say which you chose and why.)

### 5.6 Click a sphere to destroy it and score (25-26 Q4iv, 3 marks)
Spheres need a **Collider**. Easiest: add to the sphere script
```csharp
void OnMouseDown() { ScoreManager.Instance.AddPoints(1); Destroy(gameObject); }
```
or raycast from the mouse (5.5) and test `hit.collider.GetComponent<TargetSphere>() != null`. A score variable (e.g. `ScoreManager`) is the extra thing "to add to the game".

---

## 6. Local vs global coordinates (Q5 / Q3, every year, 8 marks)

**Key rules:**
- `transform.position`/`rotation` are **world**; `localPosition`/`localRotation` are relative to the parent.
- `transform.Translate(v)` and `transform.Rotate(...)` default to **`Space.Self`** (local axes). Pass `Space.World` for global.
- `transform.forward`/`up`/`right` are the object's own axes **expressed in world space**.
- Anything "per second" and applied every frame needs **`* Time.deltaTime`**.

| Task | Code |
|---|---|
| Rotate 5° around the **world** y axis | `transform.Rotate(0, 5, 0, Space.World);` |
| Move 7 units **towards** another object | `transform.position = Vector3.MoveTowards(transform.position, other.position, 7f);` (or `position += (other.position - position).normalized * 7f`) |
| Move 10 units forward in the direction it faces | `transform.Translate(0, 0, 10);` (Space.Self default) or `transform.position += transform.forward * 10f;` |
| Move 5 m **backwards** in facing direction | `transform.Translate(Vector3.back * 5f);` or `transform.position -= transform.forward * 5f;` |
| Move **6 m/s upwards in world space**, each frame | `transform.Translate(Vector3.up * 6f * Time.deltaTime, Space.World);` in `Update` |
| Face **directly away** from another object | `Vector3 away = transform.position - other.position; transform.rotation = Quaternion.LookRotation(away);` |
| Face towards another object | `transform.LookAt(other);` |

**The trap:** the "6 m per second upwards in the **world's** system" bullet only works if you add `Space.World` (an object that is tilted would otherwise move along its own local up).

### Face the camera when close (24-25 Q1i)
```csharp
public float maxDistance = 10f;           // editable in the Inspector
Transform cam;
void Start() { cam = Camera.main.transform; }
void Update()
{
    if (Vector3.Distance(transform.position, cam.position) <= maxDistance)
        transform.LookAt(cam);
}
```

### Zombie rotates towards the player, moves only if facing it (23-24 Q1iii-iv)
```csharp
public class ZombieAI : MonoBehaviour
{
    public float turnSpeed = 1f, moveSpeed = 2f;
    void Update()
    {
        Vector3 toPlayer = Player.activePlayer.transform.position - transform.position;
        // rotate a little each frame (maxRadiansDelta is in radians)
        transform.forward = Vector3.RotateTowards(transform.forward, toPlayer,
                                                  turnSpeed * Time.deltaTime, 0f);
        // dot of two unit vectors = cos(angle): 1 = facing straight at it
        if (Vector3.Dot(transform.forward, toPlayer.normalized) > 0.98f)
            transform.Translate(Vector3.forward * moveSpeed * Time.deltaTime);
    }
}
```

---

## 7. Scenario games (Q4): building blocks

### 7.1 Waypoint-following sphere (25-26 Q4)
```csharp
public class TargetSphere : MonoBehaviour
{
    List<Vector3> waypoints = new List<Vector3>();     // (i)
    int current = 0;
    public float speed = 5f;

    void Start()                                        // (ii)
    {
        for (int i = 0; i < 20; i++)
            waypoints.Add(Random.insideUnitSphere * 50f);    // random point within 50 m of (0,0,0)
    }
    void Update()                                       // (iii)
    {
        Vector3 target = waypoints[current];
        transform.position = Vector3.MoveTowards(transform.position, target, speed * Time.deltaTime);
        if (Vector3.Distance(transform.position, target) < 1f)
            current = (current + 1) % waypoints.Count;       // wraps from last back to first
    }
}
```
(A random point in a ±50 cube is also fine: `new Vector3(Random.Range(-50f,50f), ...)`.)

### 7.2 Trampoline game (24-25 Q4)
**Components to note:**
- **Trampoline:** `Rigidbody2D` (Body Type **Kinematic**, so gravity doesn't drop it but it still bounces balls) + `Collider2D` + a **bouncy `PhysicsMaterial2D`**.
- **Ball prefab:** `Rigidbody2D` + `CircleCollider2D` (+ bouncy material), **tag "Ball"**.
- **Right-hand edge:** an empty object with a `BoxCollider2D` set to **Is Trigger**.
- Use the **2D** versions of everything.

```csharp
public class TrampolineController : MonoBehaviour
{
    public float speed = 8f;
    Rigidbody2D rb;
    void Awake() { rb = GetComponent<Rigidbody2D>(); }
    void FixedUpdate()
    {
        float h = 0f;
        if (Input.GetKey(KeyCode.LeftArrow))  h = -1f;
        if (Input.GetKey(KeyCode.RightArrow)) h =  1f;
        rb.MovePosition(rb.position + Vector2.right * h * speed * Time.fixedDeltaTime);
    }
}
```
**Score on the right-hand edge** (script on the trigger zone):
```csharp
void OnTriggerEnter2D(Collider2D other)
{
    if (other.CompareTag("Ball"))
    {
        ScoreManager.Instance.AddPoints(1);     // updates the GUI text (see 2.6)
        Destroy(other.gameObject);
    }
}
```
GUI needs: a **Canvas** with a **Text** (or TMP) object, and the `ScoreManager` script with that text referenced in the Inspector.

### 7.3 Orbits (23-24 Q4)
**Problem:** Unity's built-in gravity only pulls along one fixed world vector, so it cannot pull a planet toward the sun.

**Answer (i): apply your own gravity force.** Put a **Rigidbody** on the planet (and sun) with **Use Gravity off**. Each `FixedUpdate`, add a force toward the sun, F = G·M·m / r². Give the planet an initial **tangential velocity** (for a circular orbit, v = √(G·M / r)) in `Start`.
```csharp
public class GravityBody : MonoBehaviour
{
    public Rigidbody attractor;          // the sun (or the planet, for the moon)
    public float G = 1f;
    Rigidbody rb;
    void Start()
    {
        rb = GetComponent<Rigidbody>();
        rb.useGravity = false;
        Vector3 offset = rb.position - attractor.position;
        Vector3 tangent = Vector3.Cross(Vector3.up, offset).normalized;
        rb.velocity = attractor.velocity + tangent * Mathf.Sqrt(G * attractor.mass / offset.magnitude);
    }
    void FixedUpdate()
    {
        Vector3 dir = attractor.position - rb.position;
        rb.AddForce(dir.normalized * G * attractor.mass * rb.mass / dir.sqrMagnitude);
    }
}
```
**(ii) Moon:** add the same script to the moon with `attractor = planet`. Because `rb.velocity = attractor.velocity + tangent...`, the moon also moves with the planet.

**Simpler non-physics alternative:** rotate about the sun each frame with `transform.RotateAround(sun.position, Vector3.up, degreesPerSecond * Time.deltaTime)` in `Update`.

**(iii) General orbit script** (public settings: the object to circle, the axis, the speed). For a moon, the centre (the planet) is itself moving, so the script must also carry the object along with it, otherwise the orbit distorts:
```csharp
public class Orbiter : MonoBehaviour
{
    public Transform centre;                        // object to orbit
    public Vector3 axis = Vector3.up;               // axis of rotation
    public float degreesPerSecond = 30f;            // speed
    Vector3 lastCentre;
    void Start() { lastCentre = centre.position; }
    void Update()
    {
        transform.position += centre.position - lastCentre;   // follow a moving centre
        lastCentre = centre.position;
        transform.RotateAround(centre.position, axis, degreesPerSecond * Time.deltaTime);
    }
}
```
Attach it to the planet (centre = sun) and to the moon (centre = planet). A hierarchy alternative: make the moon a child of an empty pivot positioned at the planet, and rotate the pivot.

---

## 8. Self-test checklist (write these from a blank page)

- [ ] Define Collider, Trigger, Rigidbody with one use each
- [ ] When does `OnCollisionEnter` fire? What does `Collision` give you?
- [ ] What is a raycast? Ground check and mouse-click picking code
- [ ] Six local/global transform lines (rotate world Y, move towards, forward, backward, up in world at 6 m/s, face away)
- [ ] What is a coroutine? `MoveBetween` (two positions, then list), plus the 2 example uses
- [ ] Coin collector with player tag check; bounce up for 1 s via coroutine
- [ ] Screen vs viewport vs world space and the conversion methods; the z trap
- [ ] Garbage collection: why it hurts and 5 low-garbage habits
- [ ] Object pool: purpose and operation
- [ ] Composition vs inheritance
- [ ] Update a GUI score with Canvas + Text
- [ ] State machine: states, transitions, example
- [ ] MonoBehaviour methods in game-loop order
- [ ] Rotate towards a target with `RotateTowards`; move only when `Dot` is near 1
- [ ] Waypoint list + `MoveTowards` + wrap-around
- [ ] Orbit with custom gravity (`AddForce` in `FixedUpdate`), and a general `RotateAround` script
- [ ] 2D platformer movement; trampoline with `Rigidbody2D` and `OnTriggerEnter2D`
- [ ] Bomb throw (`ScreenPointToRay` + `AddForce`), snooker click with `Time.time`, camera shake

*Tip: for any scenario question, quickly list "components to add" first (Collider, Rigidbody, tags, Canvas), then the script, then say which method each piece goes in. It usually picks up marks even if a line of code is wrong.*
