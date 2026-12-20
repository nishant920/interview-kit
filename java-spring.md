# Java + Spring Boot: Interview Revision Sheet

**How to use this file**
1. Read only the **30-second answer** lines first. That is what you say out loud in the interview.
2. Cover the rest and say the answer aloud from memory. If you blank, read the **Details**, then try again.
3. Every topic has an **Analogy** (a picture to hang the answer on) and a **Trap** (what interviewers use to catch you).
4. Sections marked **[ADDED, NOT YET TESTED]** were not part of our Q&A rounds. Read them, then answer a few aloud before you rely on them.

**Contents**
1. Java core and OOP [ADDED, NOT YET TESTED]
2. Collections internals
3. Exceptions, streams, threads [ADDED, NOT YET TESTED]
4. JVM memory and GC [ADDED, NOT YET TESTED]
5. Spring Boot core
6. Spring Security and JWT
7. Spring Data JPA and transactions [ADDED, NOT YET TESTED]
8. Rapid-fire sheet (night-before revision)
9. Weak-spot tracker

---

# 1. Java core and OOP [ADDED, NOT YET TESTED]

### Q: What are the 4 pillars of OOP?
**30-second answer:** Encapsulation (hide data behind methods), Inheritance (child reuses parent), Polymorphism (same method name, different behavior), Abstraction (show what it does, hide how).

| Pillar | One-line meaning | Analogy |
|---|---|---|
| Encapsulation | Fields are `private`, access through getters/setters | Medicine capsule: contents are protected |
| Inheritance | `class Car extends Vehicle` | Child inherits family traits |
| Polymorphism | Overloading (compile time), overriding (runtime) | One "Start" button: car starts engine, bike starts differently |
| Abstraction | Interfaces and abstract classes | You press the accelerator, you don't see the fuel injection |

### Q: Overloading vs overriding?
| | Overloading | Overriding |
|---|---|---|
| Where | Same class | Parent and child class |
| Signature | Same name, **different parameters** | **Same** name and parameters |
| Decided | Compile time | Runtime |
| Return type | Can differ | Must be same (or a subtype) |

**Trap:** You cannot overload by changing only the return type.

### Q: Abstract class vs interface?
| | Abstract class | Interface |
|---|---|---|
| Fields | Normal fields allowed | Only constants (`public static final`) |
| Constructor | Yes | No |
| Multiple inheritance | A class can extend only one | A class can implement many |
| Methods | Abstract and normal | Abstract, plus `default` and `static` (Java 8+) |

**Rule of thumb:** use an interface for "can do" (`Comparable`, `Runnable`). Use an abstract class when children share code and state.

### Q: `==` vs `equals()`? What is the String pool?
- `==` compares **references** (same object in memory?).
- `equals()` compares **content**, if the class overrides it (String does).

```java
String a = "hi";
String b = "hi";
String c = new String("hi");
a == b        // true  (both point to the same pooled object)
a == c        // false (new creates a separate object)
a.equals(c)   // true  (same text)
```

### Q: Why is String immutable?
- **Security:** it is used for passwords, URLs, DB connections, so nobody should change it after creation.
- **String pool:** many variables safely share one object.
- **Thread-safe** with no locks.
- **hashCode can be cached**, which makes it a fast HashMap key.

| | String | StringBuilder | StringBuffer |
|---|---|---|---|
| Mutable | No | Yes | Yes |
| Thread-safe | Yes (immutable) | No | Yes (synchronized, slower) |
| Use | Fixed text | Building text in loops (default choice) | Rarely |

### Q: `final`, `finally`, `finalize`?
- `final`: variable can't be reassigned, method can't be overridden, class can't be extended.
- `finally`: block that runs after try/catch (except if the JVM exits).
- `finalize()`: old method called before garbage collection. Deprecated, don't use.

### Q: JDK vs JRE vs JVM?
JVM runs bytecode. JRE = JVM + libraries. JDK = JRE + tools to develop (compiler `javac`). **Write once, run anywhere** works because `.java` compiles to bytecode, and each OS has its own JVM.

### Q: Is Java pass-by-value or pass-by-reference?
**Always pass-by-value.** For objects, the *value* being copied is the reference (the address). So a method can change the object's contents, but it cannot make your original variable point to a different object.

---

# 2. Collections internals

## 2.1 How does HashMap work internally?

**30-second answer:** A HashMap is an array of buckets. `put(key, value)` computes the key's `hashCode`, converts it to a bucket index, and stores the entry there. If two keys land in the same bucket (collision), they sit in a linked list, and `equals()` finds the exact key. If a bucket gets crowded, the list turns into a tree. If the map gets too full, the array doubles.

**Analogy:** A hotel with numbered rooms. The hash is the room-number formula. Two guests given the same room share it (collision). If one room gets very crowded, the hotel reorganizes it (tree). If the hotel is 75% full, it builds a bigger hotel and moves everyone.

**Step by step:**
1. `put(key, value)`: call `key.hashCode()`.
2. Spread the bits, then `index = hash & (capacity - 1)`.
3. If the bucket is empty, store a new node there.
4. If not empty, walk the bucket. For each node: same key (`==` or `equals`)? Then **replace the value**. Otherwise add a new node at the end.
5. If a bucket reaches **8 nodes** and the table has at least **64 slots**, the list becomes a **red-black tree**: search goes from O(n) to O(log n). (If it shrinks to 6 or fewer, it goes back to a list.)
6. If `size > capacity x 0.75`, the array **doubles** and everything is re-placed (resize/rehash).

**`get(key)`:** hash it, go to the bucket, walk the nodes using `equals()`, return the value or `null`.

**Numbers to remember**
- Default capacity: **16**
- Load factor: **0.75**
- Treeify threshold: **8** (and capacity at least **64**)
- Capacity is always a **power of 2**, so `hash & (n-1)` works as a fast replacement for modulo.

**Facts:** HashMap allows **one null key** and many null values. It is **not thread-safe**. Order is **not guaranteed**.

**Traps / follow-ups**
- *Why power of 2?* Fast index calculation, and resizing distributes entries evenly.
- *Is HashSet different?* A HashSet is a HashMap inside: your element is the key, with a dummy value.
- *HashMap vs TreeMap vs LinkedHashMap?* HashMap: no order, O(1). LinkedHashMap: insertion order, O(1). TreeMap: sorted by key, O(log n).
- *Fail-fast iterator:* changing a HashMap/ArrayList while looping over it throws `ConcurrentModificationException`. Remove using `iterator.remove()` or `removeIf`.

## 2.2 equals() and hashCode()

**30-second answer:** If two objects are `equals()`, they **must** have the same `hashCode()`. HashMap uses `hashCode` to find the bucket and `equals` to find the exact key inside it. Override only one and lookups break.

**Analogy:** A library. `hashCode` = genre code (which shelf). `equals` = check the exact title on that shelf.

**The contract**
- `a.equals(b)` is true, so `a.hashCode() == b.hashCode()` **must** be true.
- Same hashCode does **not** mean equal (collisions are allowed).

**Case 1: override `equals()` only**
```
emp1 = new Employee(101, "Amit")  -> hashCode() = 4821 -> Bucket [2]
emp2 = new Employee(101, "Amit")  -> hashCode() = 9104 -> Bucket [7]

map.put(emp1, "Dev");   // stored in Bucket [2]
map.get(emp2);          // looks in Bucket [7] -> empty -> returns null  (BUG)
```

**Case 2: override `hashCode()` only**
```
emp1 -> hashCode() = 101 -> Bucket [5]
emp2 -> hashCode() = 101 -> Bucket [5]

map.put(emp1, "Dev");   // Bucket [5] -> [emp1]
map.get(emp2);          // goes to Bucket [5], emp1.equals(emp2) is FALSE (default ==) -> null  (BUG)
// In a HashSet, you'd even get duplicates.
```

**The correct way**
```java
@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (o == null || getClass() != o.getClass()) return false;
    Employee e = (Employee) o;
    return id == e.id && Objects.equals(name, e.name);
}

@Override
public int hashCode() {
    return Objects.hash(id, name);
}
```

**Self-test:** build a `Point(x, y)` class with neither method, put one in a HashMap, then `get` with a new `Point(1,2)`. You get `null`.

**Trap:** **Mutable keys.** If you change a field used in `hashCode` after inserting the key, the entry is stranded in the wrong bucket. Use immutable keys (String, Integer, records).

## 2.3 HashMap vs Hashtable vs synchronizedMap vs ConcurrentHashMap

**30-second answer:** HashMap isn't thread-safe: two threads writing at once can lose updates. `Hashtable` and `Collections.synchronizedMap` fix that with **one lock on the whole map**, so every thread waits, even readers. `ConcurrentHashMap` (Java 8+) locks much more finely: **CAS** for empty buckets, **`synchronized` only on one bucket's first node** for collisions, and **reads are lock-free**.

**Analogy:** Whole-map lock = an office with one toilet: everyone queues. ConcurrentHashMap = many toilets: only people who want the same one wait.

```
Hashtable / synchronizedMap (map-level lock)
Thread 1 (put K1) ---> [ LOCK ENTIRE MAP ] ---> Bucket [0]
Thread 2 (put K9) --->   (BLOCKED)
Thread 3 (get K5) --->   (BLOCKED)   <-- even readers wait!

ConcurrentHashMap, Java 8+ (bucket-level lock, lock-free reads)
Thread 1 (put K1) ---> Bucket [0] -> lock Bucket 0 -> update node
Thread 2 (put K9) ---> Bucket [4] -> lock Bucket 4 -> update node   (runs in parallel)
Thread 3 (get K5) ---> Bucket [2] -> NO LOCK -> volatile read
```

| | HashMap | Hashtable | synchronizedMap | ConcurrentHashMap |
|---|---|---|---|---|
| Thread-safe | No | Yes | Yes | Yes |
| Lock | None | Whole map | Whole map | Per bucket (CAS + synchronized on head node) |
| Reads | Free | Blocked | Blocked | Lock-free (volatile) |
| Null key/value | 1 null key, null values OK | Not allowed | Depends on inner map | **Not allowed** |
| Speed under load | Fastest (single thread) | Slow | Slow | Fast |

**What goes wrong in plain HashMap with threads:** lost updates (two puts overwrite each other), stale reads, and (old Java 7) an infinite loop during resize.

**Why no nulls in ConcurrentHashMap?** `get()` returning `null` must mean "key absent". With many threads, you can't safely double-check with `containsKey`, so nulls are banned.

**Trap:** ConcurrentHashMap makes each **single** operation safe, but "check then act" is **not** safe:
```java
if (!map.containsKey(k)) map.put(k, v);   // NOT atomic
map.putIfAbsent(k, v);                    // atomic, use this
map.merge(k, 1, Integer::sum);            // atomic counter
```

## 2.4 ArrayList vs LinkedList

**30-second answer:** ArrayList is a resizable array in contiguous memory, so index access is O(1). LinkedList is nodes connected by pointers scattered in memory, so reaching index `i` means walking `i` nodes, O(n). In practice **ArrayList wins almost always**, even for middle inserts.

**Analogy:** ArrayList = a row of numbered lockers (jump straight to #5000). LinkedList = a treasure hunt where each clue points to the next (walk 5000 clues to reach #5000).

| Operation | ArrayList | LinkedList |
|---|---|---|
| `get(i)` | O(1) | O(n) |
| Add at end | O(1) amortized | O(1) |
| Insert in middle | O(n) (shift elements) | O(n) (walk) + O(1) (pointer change) |
| Add/remove at start | O(n) | O(1) |
| Memory | Compact | Extra: each node stores `prev` and `next` |
| CPU cache | Friendly (contiguous) | Unfriendly (scattered) |

**The classic trap: "LinkedList is faster for inserts."** Only true if you **already hold the node**. To insert at index 5000:
1. LinkedList walks 5000 nodes first (O(n)), then does the O(1) pointer swap.
2. ArrayList jumps to 5000 in O(1), then shifts the rest with `System.arraycopy()`, a native, hardware-optimized block copy that is very fast.

In real benchmarks, ArrayList often beats LinkedList even on middle insertions.

**When LinkedList is actually reasonable**
- Heavy add/remove at **both ends** (queue/deque), or an **LRU cache** (HashMap + linked list; Java's `LinkedHashMap` already does this).
- You can't afford the rare O(n) pause when ArrayList resizes.
- Even for queues, **`ArrayDeque`** is usually better.

**Resize facts:** ArrayList default capacity is 10, then grows by about 1.5x (copies the array). If you know the size, use `new ArrayList<>(n)`.

---

# 3. Exceptions, streams, threads [ADDED, NOT YET TESTED]

## 3.1 Exceptions

```
Throwable
 +-- Error                (OutOfMemoryError, StackOverflowError: don't catch)
 +-- Exception
      +-- Checked         (IOException, SQLException: compiler FORCES you to handle)
      +-- RuntimeException = Unchecked (NullPointerException, IllegalArgumentException)
```

| | Checked | Unchecked |
|---|---|---|
| Checked by compiler | Yes (`try/catch` or `throws`) | No |
| Use for | Recoverable problems outside your control (file, network) | Programming bugs / invalid state |

- `throw` = actually throw one. `throws` = declares a method may throw.
- **try-with-resources** closes things automatically: `try (Connection c = ...) { ... }`.
- `finally` always runs (except `System.exit`).
- **In Spring:** handle errors in one place with `@RestControllerAdvice` + `@ExceptionHandler`, and return a clean JSON error with the right status code.

**Trap:** Don't catch `Exception` and ignore it (empty catch). Don't use exceptions for normal flow.

## 3.2 Streams and lambdas

**30-second answer:** A stream is a pipeline to process a collection: source, then intermediate steps (`filter`, `map`, `sorted`), then **one terminal step** (`collect`, `sum`, `forEach`). Intermediate steps are **lazy**: nothing runs until the terminal step is called.

```java
double total = expenses.stream()
    .filter(e -> e.getAmount() > 500)       // keep big ones
    .map(Expense::getAmount)                // turn Expense into amount
    .reduce(0.0, Double::sum);              // add them up

Map<String, List<Expense>> byCategory = expenses.stream()
    .collect(Collectors.groupingBy(Expense::getCategory));
```

- `map` transforms each item (1 to 1). `flatMap` flattens (1 to many, then merged into one stream).
- A stream can be used **once**. It does not change the original list.
- Functional interfaces: `Predicate<T>` (returns boolean), `Function<T,R>` (T to R), `Consumer<T>` (takes, returns nothing), `Supplier<T>` (returns, takes nothing).
- `Optional<T>`: a box that may be empty. Use `orElse`, `orElseThrow`, `ifPresent`. Don't use `Optional.get()` blindly.

## 3.3 Threads (basics)

- **Process** = a running program with its own memory. **Thread** = a lightweight worker inside a process, sharing the memory.
- Create: implement `Runnable` (preferred) or extend `Thread`. In real code, use `ExecutorService` (thread pool) so you don't create threads yourself.
- **Race condition:** two threads change shared data at the same time and results depend on timing. Fix: `synchronized`, locks, atomic classes (`AtomicInteger`), or thread-safe collections.
- `synchronized` = only one thread at a time (mutual exclusion). `volatile` = value is always read from main memory (visibility), but it does **not** make `count++` atomic.
- **Deadlock:** thread A holds lock 1 and waits for lock 2, thread B holds lock 2 and waits for lock 1. Fix: always take locks in the same order.
- **Spring link:** Spring beans are singletons shared by all request threads, so **never keep per-request data in a bean's fields**.

---

# 4. JVM memory and GC [ADDED, NOT YET TESTED]

**30-second answer:** Objects live in the **heap** (shared, cleaned by the garbage collector). Each thread has its own **stack** (method calls, local variables). Class info and static metadata live in **Metaspace**.

**Analogy:** Office. The **heap** is the shared storage room (everyone can reach it, janitor = GC cleans unused stuff). The **stack** is your desk (your own notes, cleared when you finish the task).

```
Heap
 +-- Young generation:  Eden  ->  Survivor S0 / S1     (new objects, cleaned often, fast)
 +-- Old generation:    long-lived objects             (cleaned rarely, slower)
Stack (per thread): one frame per method call
Metaspace: class definitions, static metadata
```

**Object life:** `new Object()` goes to Eden. A minor GC removes dead objects. Survivors move between S0/S1 and age. After enough survivals they are promoted to Old. A major/full GC cleans Old (slower, can pause the app).

**Garbage collection:** an object is garbage when **no live reference** points to it. You can't force GC (`System.gc()` is only a request).

| Error | Cause |
|---|---|
| `StackOverflowError` | Stack full: usually infinite or very deep recursion |
| `OutOfMemoryError` | Heap full: too many objects or a memory leak |

**Memory leak in Java:** objects that are still referenced but no longer needed (growing static `List`/`Map`, unclosed resources, caches with no limit).

**Local variable vs object:** `int x = 5;` inside a method lives on the stack. `new Employee()` lives on the heap. The *reference* to it (`Employee e`) lives on the stack.

---

# 5. Spring Boot core

## 5.1 IoC and DI

**30-second answer:** **IoC (Inversion of Control)** is the principle: you stop creating and managing objects yourself, and the Spring container does it. **DI (Dependency Injection)** is how it's done: an object **receives** the objects it needs instead of building them with `new`. DI is one way to achieve IoC.

**Analogy:** A restaurant. The chef (your class) doesn't go shopping. Ingredients (dependencies) are delivered to the kitchen. The restaurant manager (Spring container) decides what arrives.

**Why it's better than `new`**
- **Loose coupling:** depend on an interface, not a concrete class, so you can swap the implementation.
- **Easy testing:** inject a fake/mock in tests.
- **Spring manages lifecycle and scope:** one shared instance (singleton), cleanup, proxies (`@Transactional`).

```java
// Tightly coupled: glued to one class
class ExpenseService { private ExpenseRepo repo = new ExpenseRepo(); }

// DI: Spring hands it in
class ExpenseService {
    private final ExpenseRepo repo;
    ExpenseService(ExpenseRepo repo) { this.repo = repo; }
}
```

**Trap:** People say "IoC = DI". Say: *IoC is the idea, DI is the technique.*

**Also know:** `BeanFactory` is the basic container (lazy). `ApplicationContext` is the full container (what you really use: events, i18n, eager singleton creation).

## 5.2 Constructor vs field vs setter injection

**30-second answer:** Constructor injection is preferred. Dependencies are **explicit**, fields can be **`final`** (immutable), the object can't exist half-built, and tests are easy (`new Service(mockRepo)` with no Spring needed).

| | Constructor | Field (`@Autowired` on field) | Setter |
|---|---|---|---|
| Immutable (`final`) | Yes | No | No |
| Easy unit test | Yes | Needs reflection / Spring | Yes |
| Missing dependency | Fails at startup | Fails at startup | May stay `null` |
| Hides too many dependencies | No (long constructor is a visible warning) | Yes | No |
| Use | **Default** | Avoid | Optional dependencies |

**Notes:** With one constructor, `@Autowired` is optional (Spring 4.3+). Constructor injection also exposes **circular dependencies** early (A needs B and B needs A fails at startup, so redesign).

**Two beans of the same type?** `NoUniqueBeanDefinitionException`. Fix with `@Primary` (default choice) or `@Qualifier("name")` (pick one).

## 5.3 @Component vs @Bean (+ stereotype annotations)

**30-second answer:** `@Component` goes on a **class** and Spring finds it by component scanning. `@Bean` goes on a **method** inside a `@Configuration` class: **you** write the creation code and Spring manages the returned object. Use `@Bean` for classes you can't annotate (third-party) or when creation needs logic.

| | @Component | @Bean |
|---|---|---|
| Placed on | Class | Method (in `@Configuration` class) |
| Found by | Component scan | Explicit method call by Spring |
| Who creates the object | Spring (via constructor) | **You** (inside the method) |
| Typical use | Your own classes | `PasswordEncoder`, `ObjectMapper`, `RestTemplate`, third-party classes |

```java
@Configuration
class AppConfig {
    @Bean
    PasswordEncoder passwordEncoder() { return new BCryptPasswordEncoder(); }
}
```

**Stereotypes (all are `@Component` underneath):**
- `@Component`: generic
- `@Service`: business logic layer
- `@Repository`: data layer, also translates DB exceptions into Spring's `DataAccessException`
- `@Controller` / `@RestController`: web layer (`@RestController` = `@Controller` + `@ResponseBody`, returns JSON)

`@Autowired` is about **injection**, not about creating the bean. Don't mix it up with `@Component`.

## 5.4 Bean scopes

| Scope | Meaning |
|---|---|
| **singleton** (default) | One shared instance per container |
| prototype | New instance every time it's requested |
| request / session | One per HTTP request / session (web only) |

**Trap:** Singleton does **not** mean thread-safe. All requests share the one bean, so don't store per-user or per-request data in its fields.

## 5.5 Bean life cycle

**30-second answer:** Spring creates the bean, injects its dependencies, runs init callbacks, gives it to the app, and runs destroy callbacks on shutdown.

**Analogy:** Onboarding a new employee: **hired** (instantiate), **given tools** (inject dependencies), **orientation** (`@PostConstruct`), **working** (ready to use), **exit interview** (`@PreDestroy`).

**Order**
1. Container starts, bean definitions are loaded.
2. **Instantiate** the bean (constructor / factory method).
3. **Inject dependencies** (setters / fields).
4. Aware callbacks (`BeanNameAware`, `ApplicationContextAware`), rarely used.
5. `BeanPostProcessor` **before** initialization.
6. **Init callbacks:** `@PostConstruct`, then `afterPropertiesSet()`, then custom `init-method`.
7. `BeanPostProcessor` **after** initialization. **This is where proxies are created** (`@Transactional`, `@Async`, AOP).
8. **Bean ready** for use.
9. On shutdown: `@PreDestroy`, `destroy()`, custom destroy-method.

**Notes:** Destroy callbacks run for singletons at context shutdown. **Prototype beans are not destroyed by Spring.**

**Trap this explains:** `@Transactional` works through a proxy made in step 7. Calling another method **inside the same class** (`this.save()`) skips the proxy, so the transaction rules don't apply.

## 5.6 @SpringBootApplication and auto-configuration

**30-second answer:** `@SpringBootApplication` = three annotations in one:
- `@SpringBootConfiguration`: marks the class as a configuration class (a specialized `@Configuration`)
- `@EnableAutoConfiguration`: turns on Boot's auto-configuration
- `@ComponentScan`: scans the main class's package and sub-packages for `@Component`, `@Service`, `@Repository`, `@Controller`

**How Boot decides what to configure**
1. Starters put jars on your classpath (for example `spring-boot-starter-data-jpa` + the Postgres driver).
2. Boot reads a list of candidate auto-config classes (from `META-INF/spring/...AutoConfiguration.imports` inside Boot's jars).
3. Each one is guarded by **conditions**:
   - `@ConditionalOnClass`: only if a class is on the classpath (is the driver there?)
   - `@ConditionalOnMissingBean`: only if **you** haven't defined that bean
   - `@ConditionalOnProperty`: only if a property is set
4. **DataSource example:** JPA starter + Postgres driver on classpath + `spring.datasource.url` set, so Boot builds a **HikariCP** DataSource. If you define your own `DataSource` bean, Boot **backs off**.

**Analogy:** Hotel room service that stocks the minibar only if you haven't stocked your own.

**Trap:** The annotation is `@SpringBootConfiguration` (not `@AutoConfiguration`). `@AutoConfiguration` exists, but it's used by library authors writing their own auto-config.

**Debug tip:** run with `--debug` or `debug=true` to see the conditions report (what was configured and why).

## 5.7 Spring MVC request flow

```
Client -> [Security filters] -> DispatcherServlet -> HandlerMapping (which controller?)
       -> Controller -> Service -> Repository -> DB
       -> result -> HttpMessageConverter (Jackson: object to JSON) -> Response
```

- **DispatcherServlet** is the front controller: every request enters through it.
- Spring Security's filters run **before** the DispatcherServlet.

**Common annotations**
- `@GetMapping`, `@PostMapping`, ...: map HTTP method + URL
- `@PathVariable` (`/expenses/5`), `@RequestParam` (`?month=3`), `@RequestBody` (JSON body into object)
- `@Valid` + `@NotNull`, `@Size`, ...: validate input
- `ResponseEntity<T>`: control status code and headers

**Good practice:** return **DTOs**, not JPA entities, so you don't leak fields (like passwords) or trigger lazy-loading problems.

## 5.8 Config, properties, profiles

- `application.properties` / `application.yml` hold settings.
- `@Value("${jwt.secret}")` reads one value. `@ConfigurationProperties(prefix="jwt")` binds a group of values to a class.
- **Profiles:** `application-dev.yml`, `application-prod.yml`, activated with `spring.profiles.active=prod`.
- **Secrets (DB password, JWT secret)** go in **environment variables**, never in Git. Docker/EC2 pass them at run time.
- **Boot 3 note:** needs Java 17+, and imports moved from `javax.*` to `jakarta.*`.

---

# 6. Spring Security and JWT

## 6.1 Authentication vs authorization (401 vs 403)

**30-second answer:** **Authentication** = proving who you are. **Authorization** = what you're allowed to do after that. **401** = "I don't know who you are" (no/invalid/expired token). **403** = "I know who you are, but you're not allowed."

**Analogy:** Airport. Passport control = authentication (fail = 401). Boarding gate = authorization (fail = 403).

| Code | Meaning | Examples |
|---|---|---|
| 401 Unauthorized (really "unauthenticated") | Identity not established | Wrong credentials, missing/expired/tampered JWT |
| 403 Forbidden | Authenticated but no permission | A CUSTOMER calls an ADMIN-only API |

## 6.2 The security filter chain

**30-second answer:** Spring Security is a chain of filters that runs **before** the request reaches your controllers. Each filter does one job (CORS, CSRF, authentication, authorization). My custom JWT filter reads the token and, if it's valid, puts the user in the `SecurityContextHolder`.

**Analogy:** A building lobby with several checkpoints before you reach any office.

```
Request -> [CorsFilter] -> [CSRF] -> [YOUR JwtFilter] -> [UsernamePasswordAuthenticationFilter]
        -> ... -> [AuthorizationFilter: "are you allowed on this URL?"] -> DispatcherServlet -> Controller
```

**Important points**
- Spring Security is **one servlet filter** (`FilterChainProxy`) that holds many internal filters.
- Your JWT filter **does not block** bad requests itself. It decides whether to set authentication, and then **must call `chain.doFilter(...)`**. If the token is bad, nothing is set, and the **AuthorizationFilter** later rejects the request.
- It extends **`OncePerRequestFilter`** (runs exactly once per request) and overrides `doFilterInternal`.
- Registered with `addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)`.

## 6.3 JWT structure (and "is it encrypted?")

**30-second answer:** A JWT has three Base64URL-encoded parts separated by dots: `HEADER.PAYLOAD.SIGNATURE`. It is **signed, not encrypted**: anyone can read the payload, but nobody can change it without breaking the signature.

| Part | Holds |
|---|---|
| **Header** | Token type (`"typ":"JWT"`) and **name of the signing algorithm** (`"alg":"HS256"`) |
| **Payload** | **Claims**: `sub` (user), `iat` (issued at), `exp` (expiry), plus custom data like roles |
| **Signature** | Hash of `base64(header) + "." + base64(payload)` made with the **secret key** using the algorithm from the header |

- The **header names** the algorithm. The **signature is the output** of running it. These are not the same thing.
- **Base64URL is encoding, not encryption.** Paste a token into jwt.io and you can read everything.
- The secret key prevents **tampering**, not **reading**.
- So **never put passwords or sensitive data in the payload.**

## 6.4 How the server trusts a token without a database

**30-second answer:** The server **recomputes the signature** from the incoming header + payload using its **secret key** and compares it with the signature on the token. If someone edits `"role":"USER"` to `"role":"ADMIN"`, the recomputed signature won't match, and the token is rejected. It also checks `exp`.

**Analogy:** A festival wristband with a tamper-proof seal. Anyone can read it, but only the festival owns the sealing machine.

**Attack it stops:** forging or editing a token. An attacker doesn't have the secret key, so they can't make a matching signature.

## 6.5 End-to-end flow (use this for your project)

```
1. POST /login (public, permitAll)
     -> check username in DB, check password with PasswordEncoder.matches()
     -> generate JWT (sub, roles, exp, signed with secret)
     -> return token to client
2. Client stores the token (localStorage)
     -> sends header on every call:  Authorization: Bearer <token>
3. GET /expenses
     -> JwtFilter: read header, strip "Bearer "
     -> validate signature + expiry
     -> extract username, load UserDetails
     -> create UsernamePasswordAuthenticationToken(user, null, authorities)
     -> SecurityContextHolder.getContext().setAuthentication(auth)
     -> chain.doFilter(...)
4. AuthorizationFilter: "Is this user allowed here?" -> Controller runs
```

**What goes into `SecurityContextHolder`?** An **`Authentication` object** (who the user is + their authorities). It is stored there so that later checks (`hasRole`, `@PreAuthorize`) and your controllers (`@AuthenticationPrincipal`, `Principal`) know who is calling. It lives **per request** (thread-local) and is cleared after the response.

```java
@Override
protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
        throws ServletException, IOException {
    String header = req.getHeader("Authorization");
    if (header != null && header.startsWith("Bearer ")) {
        String token = header.substring(7);
        if (jwtService.isValid(token)) {
            String username = jwtService.extractUsername(token);
            UserDetails user = userDetailsService.loadUserByUsername(username);
            var auth = new UsernamePasswordAuthenticationToken(user, null, user.getAuthorities());
            SecurityContextHolder.getContext().setAuthentication(auth);
        }
    }
    chain.doFilter(req, res);   // always pass the request on
}
```

**Trap:** `hasRole("ADMIN")` looks for the authority **`ROLE_ADMIN`**. A missing `ROLE_` prefix is a very common bug.

**Where to store the token?**
- `localStorage`: easy, but any injected script (XSS) can read it.
- `HttpOnly` cookie: JavaScript can't read it, but then **CSRF** matters again.
- Know this tradeoff. Interviewers like it.

## 6.6 Password storage

**30-second answer:** I store only a **BCrypt hash** of the password, never plain text. BCrypt adds a random **salt** and a **cost factor**, so it is slow on purpose and the same password gives a different hash for every user.

**Why not plain text?** If the DB leaks, every password is exposed. Even the DB owners must not see passwords.

**Why not plain SHA-256?**
- It's **deterministic**: same password gives the same hash, so one cracked hash exposes everyone with that password, and attackers use precomputed tables (rainbow tables).
- It's **fast**: attackers try billions of guesses per second.

**What BCrypt adds**
- **Salt:** a random value mixed into each hash. It is stored *inside* the hash string, so same password gives different hashes, which defeats rainbow tables.
- **Cost factor:** controls how slow hashing is. Raise it as computers get faster.

**Spring:** `BCryptPasswordEncoder` (implements `PasswordEncoder`).
- Save: `encoder.encode(rawPassword)`
- Login check: `encoder.matches(rawPassword, hashFromDb)`. **Never use `equals()`**, because you can't "decrypt" a hash.

**Note:** it's a *hash* (one-way), not encryption (two-way).

## 6.7 JWT vs session; "stateless"; logout

**30-second answer:** **Stateless** = the server stores no session. Everything it needs (who you are, expiry) is inside the signed token. Because of that, **any server instance can verify any token** with no shared session store. That's exactly what you want with multiple servers or microservices.

| | Session | JWT |
|---|---|---|
| Where user state lives | Server memory/DB | Inside the token (client holds it) |
| Scaling | Needs sticky sessions or shared store | Any server can verify |
| Logout / revoke | Easy (delete session) | Hard |

**Logout problem (be honest in interviews)**
- Deleting the token from localStorage is only a **client-side logout**. If someone copied the token, it **still works until `exp`**.
- A pure JWT cannot be revoked without adding *some* state. The options:
  1. **Short-lived access tokens** + refresh tokens (see 6.8). This is the standard answer.
  2. A **denylist** of revoked token IDs (`jti`) in Redis, kept until each token's expiry.
  3. Rotating the signing key (logs out **everyone**).

## 6.8 Access token vs refresh token

**30-second answer:** The **access token** is short-lived (5 to 15 min) and sent on every request. The **refresh token** is long-lived (days), sent **only** to the `/refresh` endpoint, and stored **server-side** so it can be revoked. If an access token is stolen, it dies quickly. Logout = delete the refresh token.

**Analogy:** Hotel. The **room key card** (access token) opens doors but expires in hours. The **ID you keep at reception** (refresh token) is only shown at the desk to get a new key card.

**Why not one long-lived token?** The issue isn't convenience, it's **theft**. A stolen long-lived token gives an attacker access for days, and you can't revoke it. Splitting gives a short damage window and real logout, without forcing the user to log in every 10 minutes.

**Flow**
```
Login -> access (15 min) + refresh (7 days, saved in DB)
Access expires -> POST /refresh with refresh token -> new access token
Logout -> delete refresh token from DB -> no more new access tokens
```
**Good practice:** rotate the refresh token each time it is used.

## 6.9 Security config in Spring Boot 3 (+ CSRF and CORS)

**Config:** `WebSecurityConfigurerAdapter` was removed. You now define a **`SecurityFilterChain` bean**.

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    SecurityFilterChain chain(HttpSecurity http, JwtFilter jwtFilter) throws Exception {
        return http
            .csrf(csrf -> csrf.disable())                      // stateless JWT API
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(a -> a
                .requestMatchers("/auth/**").permitAll()        // login/register are public
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())                  // everything else needs a valid token
            .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)
            .build();
    }

    @Bean
    PasswordEncoder passwordEncoder() { return new BCryptPasswordEncoder(); }
}
```

**CSRF (Cross-Site Request Forgery)**
- **The attack:** you're logged in to `bank.com`. You visit `evil.com`, which has a hidden form that sends a request to `bank.com`. **The browser automatically attaches your session cookie**, so the bank thinks it's you.
- **Analogy:** a courier who automatically shows *your* ID to anyone who hands him a package addressed to your bank.
- **Why JWT APIs disable CSRF:** the token is in the `Authorization` header and your own JavaScript attaches it manually. `evil.com` can't read your site's storage (same-origin policy) and can't forge the header. Nothing is attached automatically.
- **Catch:** if you store the JWT in a **cookie**, the browser sends it automatically, so CSRF protection matters again.

**CORS (don't confuse with CSRF)**
- A **browser rule**: a page from one origin (React on `localhost:3000`) can't call another origin (API on `localhost:8080`) unless the server allows it.
- Fix: configure allowed origins/methods/headers (`CorsConfigurationSource` bean or `@CrossOrigin`).
- Postman and servers ignore CORS. Only browsers enforce it.

**Method-level security:** add `@EnableMethodSecurity`, then use `@PreAuthorize("hasRole('ADMIN')")` on methods.

**One sentence per piece: "this exists because an attacker could..."**
- Signature: ...edit the payload to become admin.
- BCrypt + salt: ...steal the DB and read or crack passwords quickly.
- Short access token: ...steal a token and use it for days.
- CSRF protection: ...make your browser send requests with your cookie.

---

# 7. Spring Data JPA and transactions [ADDED, NOT YET TESTED]

## 7.1 JPA vs Hibernate vs Spring Data JPA

- **JPA** = the **specification** (a set of rules/interfaces).
- **Hibernate** = the most popular **implementation** of JPA (does the real work, generates SQL).
- **Spring Data JPA** = a layer on top that gives you **repositories** so you rarely write DAO code.

```java
public interface ExpenseRepository extends JpaRepository<Expense, Long> {
    List<Expense> findByUserIdAndCategory(Long userId, String category);   // derived query

    @Query("SELECT e FROM Expense e WHERE e.amount > :min")                // custom JPQL
    List<Expense> findBigExpenses(@Param("min") double min);
}
```
- `JpaRepository` gives `save`, `findById`, `findAll`, `deleteById`, `count`, paging (`Pageable`), and more for free.
- **JPQL** queries entities/fields. **Native SQL** queries tables/columns (`nativeQuery = true`).

## 7.2 Entities and relationships

```java
@Entity
@Table(name = "expenses")
public class Expense {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private double amount;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id")        // foreign key column lives here (owning side)
    private User user;
}

@Entity
public class User {
    @Id @GeneratedValue private Long id;

    @OneToMany(mappedBy = "user")        // inverse side: no FK column here
    private List<Expense> expenses;
}
```
- The **owning side** has the foreign key (`@JoinColumn`). `mappedBy` marks the other (inverse) side.
- **Fetch defaults:** `@ManyToOne` / `@OneToOne` = **EAGER**. `@OneToMany` / `@ManyToMany` = **LAZY**.
- **LAZY** = data loaded only when you touch it. If you touch it **after the session/transaction is closed**, you get `LazyInitializationException`.
- `spring.jpa.hibernate.ddl-auto`: `none` / `validate` in production. Avoid `update` / `create` in production (they alter your schema).

## 7.3 The N+1 problem

**30-second answer:** One query loads N parent rows, then Hibernate fires **N more queries**, one per parent, to lazily load each child. 1 + N queries instead of 1 or 2.

**Analogy:** You ask for a list of 100 customers (1 trip to the warehouse), then walk back separately 100 times to fetch each customer's orders.

```java
List<User> users = userRepo.findAll();            // 1 query
for (User u : users) u.getExpenses().size();       // +N queries (one per user)
```
**Fixes**
- `JOIN FETCH` in your query: `SELECT u FROM User u JOIN FETCH u.expenses`
- `@EntityGraph(attributePaths = "expenses")` on the repository method
- Batch fetching (`@BatchSize`) or DTO projections that select only what's needed

**How to spot it:** turn on `spring.jpa.show-sql=true` and see the same SELECT repeated.

## 7.4 Persistence context and dirty checking (simple version)

- Inside a transaction, Hibernate keeps loaded entities in a **persistence context** (first-level cache). Loading the same id twice returns the same object, with no second query.
- **Dirty checking:** if you change a managed entity's field inside a transaction, Hibernate notices and runs the `UPDATE` automatically at commit, even without calling `save()`.
- `save()` on an object with **no id** = insert. With an existing id = update (merge).

## 7.5 @Transactional

**30-second answer:** A transaction groups DB operations so they **all succeed or all roll back**. `@Transactional` on a service method makes Spring start a transaction before the method and commit after it, or roll back if it throws.

**Analogy:** Bank transfer: debit one account and credit another. If the credit fails, the debit must be undone.

**ACID**
- **A**tomicity: all or nothing
- **C**onsistency: data stays valid (rules/constraints hold)
- **I**solation: concurrent transactions don't mess each other up
- **D**urability: once committed, it survives a crash

**How it works:** Spring wraps your bean in a **proxy** (created in bean life-cycle step 7). The proxy opens the transaction, calls your method, then commits or rolls back.

**Rules and traps**
- **Rolls back by default only on unchecked exceptions** (`RuntimeException`, `Error`). For checked exceptions, use `@Transactional(rollbackFor = Exception.class)`.
- **Self-invocation:** calling another `@Transactional` method **in the same class** (`this.method()`) bypasses the proxy, so the annotation is ignored.
- **`private` / `final` methods:** ignored, because the proxy can't intercept them.
- Put it on the **service layer**, not the controller or repository.
- `@Transactional(readOnly = true)` for read-only methods (small optimization, and a safety hint).

**Propagation (what happens if a transaction already exists)**
| Type | Meaning |
|---|---|
| **REQUIRED** (default) | Join the existing transaction, or create one if none |
| **REQUIRES_NEW** | Always start a new one, pausing the outer |
| SUPPORTS / MANDATORY / NEVER / NOT_SUPPORTED / NESTED | Rarely needed, know the names |

**Isolation levels and the problems they stop**
| Problem | Meaning |
|---|---|
| Dirty read | Reading another transaction's **uncommitted** data |
| Non-repeatable read | Same row read twice gives **different values** (someone updated it) |
| Phantom read | Same query run twice returns **different set of rows** (someone inserted/deleted) |

Levels, weakest to strongest: `READ_UNCOMMITTED`, `READ_COMMITTED`, `REPEATABLE_READ`, `SERIALIZABLE`. Higher = safer but slower. PostgreSQL's default is `READ_COMMITTED`. Spring's `DEFAULT` uses the database's default.

---

# 8. Rapid-fire sheet (night before the interview)

| Question | One-line answer |
|---|---|
| HashMap internals | Array of buckets; `hash & (n-1)` picks the bucket; collisions = list, tree at 8+ (table at least 64); resize at 0.75 |
| equals/hashCode | Equal objects must have equal hashCodes; else `get()` looks in the wrong bucket |
| HashMap vs ConcurrentHashMap | HashMap isn't thread-safe; CHM uses CAS + per-bucket lock, lock-free reads, no nulls |
| ArrayList vs LinkedList | ArrayList (array, O(1) index, cache-friendly) wins almost always; LinkedList only for end operations (and ArrayDeque is better) |
| IoC vs DI | IoC = principle (container controls objects); DI = technique (dependencies are handed in) |
| Why constructor injection | Explicit, `final`, easy tests, fails fast |
| @Component vs @Bean | Class-level + scan vs method-level + you create the object (third-party classes) |
| Bean scopes | singleton (default, **not** thread-safe by itself), prototype, request, session |
| Bean life cycle | Instantiate, inject, post-processors, `@PostConstruct`, ready, `@PreDestroy`; proxies made after init |
| @SpringBootApplication | `@SpringBootConfiguration` + `@EnableAutoConfiguration` + `@ComponentScan` |
| Auto-config decision | Classpath + `@ConditionalOnClass` / `@ConditionalOnMissingBean` / properties; backs off if you define your own bean |
| 401 vs 403 | 401 = who are you?; 403 = I know you, not allowed |
| Filter chain | Filters run before controllers; JwtFilter sets auth in `SecurityContextHolder`, then calls `chain.doFilter` |
| JWT parts | header.payload.signature; Base64URL **encoded, not encrypted**; signature = integrity |
| Verify without DB | Recompute signature with secret key + check `exp` |
| Password storage | BCrypt: salted, slow, one-way; check with `matches()` |
| Stateless | No server session; any instance can verify the token |
| Revoking JWT | Short access token + refresh token (stored server-side), or `jti` denylist |
| Spring Security config (Boot 3) | `SecurityFilterChain` bean; `WebSecurityConfigurerAdapter` is gone |
| CSRF | Browser auto-sends cookies; header-based JWT isn't auto-sent, so CSRF is disabled |
| N+1 | 1 parent query + N lazy child queries; fix with `JOIN FETCH` / `@EntityGraph` |
| @Transactional | Proxy-based; rolls back on unchecked exceptions; self-calls bypass it |
| Isolation problems | Dirty read, non-repeatable read, phantom read |

---

# 9. Weak-spot tracker

Re-answer these **out loud, from memory**, then tick them off. Reading again is not the same as recalling.

| Topic | Status | Note |
|---|---|---|
| 2.1 HashMap internals | [ ] | Round 1 answer was too short. Say all 6 steps |
| 2.2 equals/hashCode | [ ] | Run the `Point` experiment yourself |
| 5.5 Bean life cycle | [ ] | Use the onboarding analogy |
| 5.6 @SpringBootApplication | [ ] | Right names + how conditions decide |
| 6.3 "Is JWT encrypted?" | [ ] | Signed, not encrypted |
| 6.5 Filter steps + SecurityContext | [ ] | Say it as arrows, then in words |
| 6.8 Access vs refresh token | [ ] | Was blank: explain with the hotel analogy |
| 6.9 SecurityFilterChain + CSRF | [ ] | Was blank: open your own `SecurityConfig` and find each line |
| 7.x JPA + transactions | [ ] | Not yet tested: answer N+1 and `@Transactional` rules aloud |

**Daily habit:** after every mock or real interview, add the questions you fumbled to this file (new "Q:" entries), and revise one section per day.
