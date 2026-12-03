# CT3536 Games Programming (Unity / C#): Topic Notes

*Explanations and worked code only. Companion file: [[CT3536 Exam Analysis]].*

**Contents**
1. The game loop and MonoBehaviour
2. Coroutines
3. Transforms and coordinate spaces
4. Physics: colliders, triggers, rigidbodies
5. Raycasting
6. Screen, viewport and world space
7. Performance and design patterns
8. UI and scoring
9. Worked gameplay examples

---

## 1 The game loop and MonoBehaviour

`MonoBehaviour` is the base class of Unity scripts. Unity runs a **game loop** (read input → update game logic → run physics → render) and calls your script's **event methods** at fixed points in each frame:

| Method | When it runs | Typical use |
|---|---|---|
| `Awake()` | Once, when the object is loaded | Cache references (`GetComponent`) |
| `OnEnable()` | Each time the object/script is enabled | Register events, reset state |
| `Start()` | Once, before the first `Update` of that script | Initialisation that needs other objects |
| `FixedUpdate()` | At a **fixed time step**, before each physics step (may run 0, 1 or several times per frame) | Applying forces and other physics work |
| `OnCollision*`, `OnTrigger*` | From the physics step | Reacting to contacts |
| `Update()` | **Once per frame** | Input, non-physics movement, game logic |
| `LateUpdate()` | After every `Update` has run | Camera following a target |
| `OnDisable()` / `OnDestroy()` | When disabled / destroyed | Cleanup |

- Anything that depends on elapsed time must be scaled by **`Time.deltaTime`** (seconds since the last frame) so it is **frame-rate independent**. In `FixedUpdate`, `Time.fixedDeltaTime` is the step.
- **Coroutines** resume at defined points of the loop (section 2).
- Scripts attach to **GameObjects** as components. The `transform` and `gameObject` members refer to the object the script sits on. Use `GetComponent<T>()` to reach sibling components, and `GetComponentInChildren/InParent` for the hierarchy.

---

## 2 Coroutines

### 2.1 What they are
A **coroutine** is a method returning `IEnumerator` that uses `yield return` to **pause** and later **resume** where it left off. Start it with `StartCoroutine(...)`.
- It runs on the **main thread** (it is *not* multi-threading). Unity resumes it at the right point of the game loop, depending on what was yielded:
  - `yield return null` resumes next frame (after `Update`).
  - `yield return new WaitForSeconds(t)` resumes after t seconds of game time.
  - `WaitForFixedUpdate`, `WaitForEndOfFrame`, `WaitUntil(condition)`, or another coroutine: `yield return StartCoroutine(Other())`.
- Stop with `StopCoroutine` / `StopAllCoroutines`. A coroutine also stops if its GameObject is deactivated or destroyed.

### 2.2 Why they are useful
**(a) Spreading expensive work over several frames**, so the game doesn't freeze:
```csharp
IEnumerator ProcessAll(List<Item> items) {
    for (int i = 0; i < items.Count; i++) {
        Process(items[i]);
        if (i % 200 == 0) yield return null;   // let a frame render
    }
}
```
**(b) Keeping time-dependent logic neat.** A sequence reads top to bottom, with no timers and flags scattered through `Update`:
```csharp
IEnumerator Cutscene() {
    FadeIn();
    yield return new WaitForSeconds(2f);
    SpawnWave();
    yield return new WaitForSeconds(5f);
    ShowMessage("Next level");
}
```

### 2.3 Movement sequences
**Move to a point, wait, move to another:**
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
        yield return null;                 // wait for the next frame
    }
}
```
**Generalised to a list of positions with a pause at each:**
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
`Vector3.MoveTowards(current, target, maxStep)` never overshoots, so the loop ends exactly at the target.

---

## 3 Transforms and coordinate spaces

**Key rules**
- `transform.position` / `rotation` are **world** values; `localPosition` / `localRotation` are relative to the **parent**.
- `transform.Translate(v)` and `transform.Rotate(...)` default to **`Space.Self`** (the object's own axes). Pass `Space.World` for global axes.
- `transform.forward`, `up`, `right` are the object's own axes **expressed in world space**.
- Anything "per second" applied every frame needs **`* Time.deltaTime`**.

| Task | Code |
|---|---|
| Rotate 5° around the **world** y axis | `transform.Rotate(0, 5, 0, Space.World);` |
| Move 7 units **towards** another object | `transform.position = Vector3.MoveTowards(transform.position, other.position, 7f);` (or `position += (other.position - position).normalized * 7f`) |
| Move 10 units forward in the direction it faces | `transform.Translate(0, 0, 10);` (Space.Self default) or `transform.position += transform.forward * 10f;` |
| Move 5 units **backwards** in its facing direction | `transform.Translate(Vector3.back * 5f);` or `transform.position -= transform.forward * 5f;` |
| Move **6 units/second upwards in world space**, each frame | `transform.Translate(Vector3.up * 6f * Time.deltaTime, Space.World);` in `Update` |
| Face **towards** another object | `transform.LookAt(other);` |
| Face **directly away** from another object | `Vector3 away = transform.position - other.position; transform.rotation = Quaternion.LookRotation(away);` |
| Turn gradually towards a target | `transform.forward = Vector3.RotateTowards(transform.forward, toTarget, radiansPerSecond * Time.deltaTime, 0f);` |

**The trap:** "6 units per second upwards in the *world's* coordinate system" needs `Space.World`. Without it a tilted object would move along its own local up.

**The dot product for "is it facing it?":** `Vector3.Dot(a, b)` of two **unit** vectors is **cos(angle between them)**: 1 = same direction, 0 = perpendicular, −1 = opposite. `Vector3.Dot(transform.forward, toTarget.normalized) > 0.98f` means "facing it to within about 11°".

**Local ↔ world conversion methods:** `transform.TransformPoint(local)` (local → world position), `InverseTransformPoint(world)` (world → local position), `TransformDirection` / `InverseTransformDirection` (directions, ignoring position and scale), `TransformVector` / `InverseTransformVector` (vectors, including scale).

---

## 4 Physics: colliders, triggers, rigidbodies

### 4.1 Definitions
- **Collider:** a component defining the **shape** (box, sphere, capsule, mesh) used for collision detection. On its own it moves nothing. *Use:* walls and floors that stop a character walking through.
- **Trigger:** a collider with **Is Trigger** ticked. It **detects overlap but gives no physical response**, so objects pass through. It raises `OnTriggerEnter/Stay/Exit`. *Use:* a coin pickup, a checkpoint, a damage zone.
- **Rigidbody:** puts the GameObject under **physics engine control** (mass, drag, gravity, forces, velocity). *Use:* a ball, crate or projectile that falls and bounces. A **kinematic** Rigidbody is moved by script but still affects other bodies. Collision and trigger events require **at least one of the two objects to have a Rigidbody**.

### 4.2 `OnCollisionEnter`
- Called **once, on the first physics step** where this object's (non-trigger) collider **starts touching** another (non-trigger) collider.
- Conditions: **both colliders are non-trigger** and **at least one object has a (non-kinematic) Rigidbody**. The script must be on the GameObject with the collider/Rigidbody. It is called on **both** objects' scripts.
- Related: `OnCollisionStay` (every step while touching), `OnCollisionExit`; triggers use `OnTriggerEnter/Stay/Exit(Collider other)`. **2D** uses `OnCollisionEnter2D` / `OnTriggerEnter2D`.

**What the `Collision` parameter provides:** `collider` (the other collider), `gameObject`, `transform`, `rigidbody`, `relativeVelocity`, `impulse`, and `contacts` (an array of `ContactPoint`: `point`, `normal`, `thisCollider`, `otherCollider`, `separation`). `GetContact(i)` is the non-allocating way to read one contact.

**Example: sparks at every contact, flying outwards from the surface.** For each contact, instantiate the spark prefab **at `contact.point`**, rotated to point **along `contact.normal`** (the direction out of the surface).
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
(Use `Vector3.up` or `Vector3.forward` in `FromToRotation` depending on which axis your particle prefab emits along.)

### 4.3 Moving things with physics
- Apply **forces** with `rb.AddForce(direction * magnitude, ForceMode.Force/Impulse)` in **`FixedUpdate`** (use `Impulse` for one-off kicks such as jumps and throws). `AddForceAtPosition` applies a force at a point (producing torque). `AddTorque` rotates.
- `rb.velocity` sets velocity directly (renamed `linearVelocity` in Unity 6; use the name your course uses).
- For a **kinematic** body use `rb.MovePosition(...)` in `FixedUpdate`, so the physics engine knows it is moving and pushes other bodies correctly.
- **Gravity** acts only along one fixed world vector. For anything else (such as orbits), turn off **Use Gravity** and apply your own forces.

### 4.4 2D physics
2D games use a **separate** set of classes: `Rigidbody2D`, `Collider2D` (`BoxCollider2D`, `CircleCollider2D`...), `Physics2D.Raycast`, `OnCollisionEnter2D(Collision2D)`, `OnTriggerEnter2D(Collider2D)`, and **`PhysicsMaterial2D`** (bounciness, friction). Mixing 2D and 3D components does not work: they don't interact.

---

## 5 Raycasting

A **raycast** casts an invisible ray from an **origin** in a **direction** (optionally up to a maximum distance and filtered by a layer mask) and checks whether it hits a **collider**.
- `Physics.Raycast(origin, direction, out RaycastHit hit, maxDistance, layerMask)` returns `true` if something was hit; `hit` then holds `point`, `normal`, `distance`, `collider`, `transform`, `rigidbody`.
- 2D version: `Physics2D.Raycast(...)` returns a `RaycastHit2D`; test `hit.collider != null`.
- Related: `SphereCast`, `BoxCast`, `RaycastAll`, `RaycastNonAlloc` (no garbage).
- **Uses:** ground checks, line of sight, hitscan weapons, **mouse picking** (`Camera.ScreenPointToRay(Input.mousePosition)`), detecting what the camera is looking at.
- A ray that **starts inside** a collider does not hit that collider, but it can hit the character's own collider if started carelessly. Use a **layer mask** or start the ray just outside the body.

**Ground check (3D):**
```csharp
bool IsGrounded()
{
    // ray from the character's centre straight down; length = half height + small margin
    return Physics.Raycast(transform.position, Vector3.down, halfHeight + 0.1f);
}
```

---

## 6 Screen, viewport and world space

| Space | Units | Origin / range | Typical use |
|---|---|---|---|
| **Screen** | pixels | (0,0) bottom-left to (`Screen.width`, `Screen.height`). z = distance from the camera. `Input.mousePosition` is here | Mouse clicks, UI placement |
| **Viewport** | normalised 0-1 relative to the camera | (0,0) bottom-left, (1,1) top-right. z = distance from the camera | Resolution-independent placement, on-screen tests |
| **World** | scene units (metres) | The global 3D coordinate system | Where objects actually are |

**Converting (methods on `Camera`):** `ScreenToWorldPoint`, `WorldToScreenPoint`, `ScreenToViewportPoint`, `ViewportToScreenPoint`, `WorldToViewportPoint`, `ViewportToWorldPoint`, plus `ScreenPointToRay` / `ViewportPointToRay` (turn a screen/viewport position into a ray for picking).

**Why convert:** turn a mouse click into a world position or a ray (placing or selecting things); draw UI such as a health bar over a 3D enemy (`WorldToScreenPoint`); test whether an object is on screen (`WorldToViewportPoint`: x and y between 0 and 1, and z > 0); keep things inside the screen edges.

**Trap:** `ScreenToWorldPoint` needs a **z value** (the distance in front of the camera). With z = 0 you simply get the camera's own position.

---

## 7 Performance and design patterns

### 7.1 Garbage collection (GC) and low-garbage code
- Unity's C# runtime uses a **managed heap**. Reference-type allocations (classes, arrays, strings, boxed values) are reclaimed by the **garbage collector**, which periodically pauses the program to free unused memory. A pause in the middle of gameplay is a **frame-rate spike / stutter**.
- **Goal:** allocate as little as possible while the game runs, especially inside `Update`.
- **Techniques**
  - **Cache** references (`GetComponent`, `Camera.main`, `Find`) in `Awake`/`Start`, never per frame.
  - **Don't build strings every frame** (concatenation allocates). Update UI text only when the value changes, or use `StringBuilder`.
  - **Reuse collections** (`list.Clear()` instead of `new List`), and avoid LINQ and closures/lambdas in hot code.
  - **Avoid boxing** (value types passed as `object`); use `struct`s for small data.
  - Use `CompareTag("Enemy")` instead of `gameObject.tag == "Enemy"` (the property allocates a string).
  - Use **non-allocating physics calls** (`RaycastNonAlloc`, `OverlapSphereNonAlloc`) and `collision.GetContact(i)` instead of `collision.contacts` (which allocates an array).
  - **Cache coroutine waits** (create `new WaitForSeconds` once and reuse it).
  - **Don't `Instantiate`/`Destroy` repeatedly**: use an object pool.

### 7.2 Object pool
- **Idea:** create a fixed number of objects **up front** (e.g. 50 bullets), deactivated, kept in a collection (queue/stack/list). To "spawn", take an inactive one, set its position/state and `SetActive(true)`. To "destroy", `SetActive(false)` and return it to the pool.
- **Why:** `Instantiate`/`Destroy` are expensive (memory allocation, initialisation) and generate **garbage**, causing GC spikes. Pooling gives predictable performance. Ideal for bullets, particles, enemies, effects.
- **Details:** reset the object's state when it is reused (e.g. in `OnEnable`); decide what happens when the pool runs out (grow it, or recycle the oldest); the cost is memory held in advance.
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

### 7.3 Composition vs inheritance
- **Inheritance ("is-a"):** behaviour is shared through a class hierarchy (Enemy → FlyingEnemy → FlyingFireEnemy). Problems: **rigid, deep hierarchies**; combinations explode (flying + fire + shielded needs many classes); C# has **single inheritance**; changing a base class can break all subclasses (the fragile base class problem).
- **Composition ("has-a"):** an entity is built by **attaching small, single-purpose components** (Health, Mover, Shooter, Rigidbody, Collider). In Unity a GameObject is an empty container and its behaviour comes from its components (the **entity-component approach**).
- **Benefits:** reuse, flexible mix-and-match, configuration in the Inspector, adding/removing behaviour at runtime (`AddComponent`), and designers can build without code.
- **Costs:** more components and objects to manage, harder to trace logic across components, components must communicate (`GetComponent`, events, `SendMessage`).
- The two combine: components themselves still inherit from `MonoBehaviour`.

### 7.4 State machines
- A **finite state machine (FSM)** has a set of **states** and exactly **one current state**. **Transitions** between states are triggered by conditions/events. Each state has `Enter`, `Update` and `Exit` behaviour.
- **Example:** enemy AI: Patrol → Chase (player seen) → Attack (in range) → Dead.
- **Implementation:** an `enum` plus a `switch` in `Update`; or separate state classes sharing an interface (the State pattern); or Unity's Animator.
- **Benefits:** replaces tangled `if`/bool flag logic with a clear, extendable structure. Also suits menus and game flow (Menu / Playing / Paused / GameOver) and animation.
- **Limit:** many states cause "state explosion" (use hierarchical FSMs or behaviour trees).

---

## 8 UI and scoring

- Create a **Canvas** with a **Text** (or TextMeshPro) object. An **EventSystem** is created automatically.
- A script holds a reference to the text and an integer score. Whenever the score changes, set `scoreText.text = "Score: " + score;`.
- Update **when the score changes**, not every frame, to avoid generating string garbage.
- The legacy alternative is `OnGUI()` with `GUI.Label(...)`, redrawn every frame.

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
Other scripts then call `ScoreManager.Instance.AddPoints(10);`.

---

## 9 Worked gameplay examples

### 9.1 Collectible coin: spin, collect with a bounce
```csharp
public class CoinRotator : MonoBehaviour
{
    public float degreesPerSecond = 90f;
    void Update() { transform.Rotate(0, degreesPerSecond * Time.deltaTime, 0); }
}
```
(`Rotate` defaults to local space; add `Space.World` for the world Y axis.)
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
The player needs the tag **"Player"** and a Collider, and either the player or the coin needs a Rigidbody for the trigger event to fire.

### 9.2 Turn to face a target
**Face the camera when it is close:**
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

### 9.3 Chaser that turns gradually and only advances when facing its target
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

### 9.4 Throwing a projectile where the player clicks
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
`ray.direction` is "away from the camera through the clicked point". In the bomb script:
```csharp
void OnCollisionEnter(Collision c) { Destroy(gameObject); }   // optionally spawn an explosion first
```

### 9.5 Camera shake (random movement for 0.5 s)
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

### 9.6 Waypoint patrol
```csharp
public class TargetSphere : MonoBehaviour
{
    List<Vector3> waypoints = new List<Vector3>();
    int current = 0;
    public float speed = 5f;

    void Start()
    {
        for (int i = 0; i < 20; i++)
            waypoints.Add(Random.insideUnitSphere * 50f);    // random point within 50 m of the origin
    }
    void Update()
    {
        Vector3 target = waypoints[current];
        transform.position = Vector3.MoveTowards(transform.position, target, speed * Time.deltaTime);
        if (Vector3.Distance(transform.position, target) < 1f)
            current = (current + 1) % waypoints.Count;       // wraps from the last back to the first
    }
}
```
(A random point in a ±50 cube also works: `new Vector3(Random.Range(-50f,50f), ...)`.)

### 9.7 Click an object to destroy it and score
The object needs a **Collider**. Easiest: put this in its script
```csharp
void OnMouseDown() { ScoreManager.Instance.AddPoints(1); Destroy(gameObject); }
```
or raycast from the mouse (see 9.11) and test `hit.collider.GetComponent<TargetSphere>() != null`. A score holder such as `ScoreManager` (section 8) is the extra piece the game needs.

### 9.8 Orbits
**Problem:** built-in gravity only pulls along one fixed world vector, so it cannot pull a planet toward a sun.

**Physics-based orbit.** Give the planet (and sun) a **Rigidbody** with **Use Gravity off**. In `FixedUpdate` add a force toward the attractor, F = G·M·m / r². In `Start`, give the planet an initial **tangential velocity** (for a circular orbit, v = √(G·M / r)).
```csharp
public class GravityBody : MonoBehaviour
{
    public Rigidbody attractor;          // the sun (or the planet, for a moon)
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
**A moon:** add the same script with `attractor = planet`. Because the velocity starts as `attractor.velocity + tangent...`, the moon also moves along with the planet. (The planet's `Start` must run first so its velocity is already set.)

**Simple non-physics orbit:** rotate about the centre each frame with `transform.RotateAround(sun.position, Vector3.up, degreesPerSecond * Time.deltaTime)`.

**A general reusable orbit script** (public settings: the object to circle, the axis, the speed). If the centre is itself moving (a planet, for a moon), the script must also carry the object along with it, otherwise the orbit distorts:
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
Attach it to the planet (centre = sun) and to the moon (centre = planet). A hierarchy alternative: make the moon a child of an empty pivot placed at the planet, and rotate the pivot.

### 9.9 2D platformer movement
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

### 9.10 2D bouncing game with a goal trigger and a score
**Components:**
- **Paddle/trampoline:** `Rigidbody2D` (Body Type **Kinematic**, so gravity doesn't drop it but it still bounces objects) + `Collider2D` + a **bouncy `PhysicsMaterial2D`**.
- **Ball prefab:** `Rigidbody2D` + `CircleCollider2D` (+ bouncy material), **tag "Ball"**.
- **Goal zone** (e.g. the right-hand edge): an empty object with a `BoxCollider2D` set to **Is Trigger**.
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
**Score in the goal zone** (script on the trigger):
```csharp
void OnTriggerEnter2D(Collider2D other)
{
    if (other.CompareTag("Ball"))
    {
        ScoreManager.Instance.AddPoints(1);     // updates the GUI text (section 8)
        Destroy(other.gameObject);
    }
}
```

### 9.11 Raycast examples
**Gaze detection ("is the camera looking at this collider?")**: cast a ray from the camera along its forward direction every frame; if the first thing hit is the target collider, turn a light on.
```csharp
public class GazeLight : MonoBehaviour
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
**Click on a ball and hold: longer hold = harder push at the click point.** Raycast from the mouse to find the ball, store the time on mouse-down, and on mouse-up convert the hold time to a force applied **at the impact point**.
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
(`-hit.normal` is an alternative push direction. Pick one and say why.)

### 9.12 Score by distance from a centre (target rings)
Find how far the contact point is from the target's centre (its local origin), then divide by the ring width.
```csharp
void OnCollisionEnter(Collision collision)
{
    Vector3 hit = collision.GetContact(0).point;
    float d = Vector3.Distance(hit, transform.position);     // metres from the centre
    int[] scores = { 100, 50, 25, 10, 5 };                   // example value per ring
    if (d > 1f) return;                                      // outside the target
    int ring = Mathf.Min(Mathf.FloorToInt(d / 0.2f), 4);     // 0-0.2 -> ring 0, 0.2-0.4 -> ring 1, ...
    ScoreManager.Instance.AddPoints(scores[ring]);
}
```
(In local space the same idea is `transform.InverseTransformPoint(point).magnitude`, which is in metres only if the target's scale is 1. World distance avoids that issue.)
