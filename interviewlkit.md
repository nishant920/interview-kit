1. The Problem

Checking a bank balance gives a false sense of security. If you have ₹50,000 in your account, it looks like you can spend ₹20,000—even if ₹30,000 is already spoken for by rent, EMIs, and bills due before your next paycheck. Existing trackers only log past expenses; they don't protect upcoming obligations.

2. Architecture
Backend: Java 17, Spring Boot 3, Spring Security 6 (stateless JWT + BCrypt), Spring Data JPA / Hibernate, JavaMailSender (SMTP email verification).
Database: PostgreSQL 15 using NUMERIC(12, 2) for exact currency precision.
Frontend: Modular ES6 Vanilla JavaScript, HTML5, CSS3 (zero-bundler architecture with dynamic local/prod API detection and a pre-spend risk warning modal).
Deployment: Containerized backend + PostgreSQL with Docker Compose on an AWS EC2 Ubuntu instance (internal Docker bridge network isolating port 5432, exposing only API port 8080 and frontend port 8081).
3. Key Decisions & Why
BigDecimal over double/float: Binary floating-point types lose precision on base-10 decimals (0.1 + 0.2 != 0.3). BigDecimal with explicit RoundingMode.HALF_UP and PostgreSQL NUMERIC(12, 2) guarantees zero rounding drift.
Decoupling Commitments (PENDING → PAID) from Transactions (SPEND / INCOME): Marking a bill PAID un-reserves the obligation, while logging a SPEND deducts actual cash. This keeps obligation scheduling clean and independent from raw cash-flow history, wrapped in @Transactional so balance updates and transaction writes succeed or roll back atomically.
Pre-Spend Risk Check (POST /api/balance/check-risk): A read-only pre-flight check before saving a SPEND, warning the user if a purchase will eat into committed funds.
AWS EC2 + Docker Compose over PaaS (like Render): Chose EC2 to learn real Linux server administration, Security Groups, container networking, and .env secret management instead of relying on one-click PaaS hosting.
4. One Hard Bug Solved
The Bug: Cross-origin API requests from the deployed frontend were failing with CORS errors, even though WebMvcConfigurer (addCorsMappings) was configured.
Root Cause: For requests with Authorization: Bearer headers, the browser sends an unauthenticated OPTIONS preflight request first. In Spring Security 6, the Security Filter Chain runs before Spring MVC (DispatcherServlet). Because the OPTIONS request had no JWT, Spring Security rejected it with 401/403 before WebMvcConfigurer ever ran—and without Access-Control-Allow-Origin headers, the browser blocked it as a CORS error.
The Fix: Defined a CorsConfigurationSource bean and wired http.cors(Customizer.withDefaults()) directly into SecurityFilterChain so preflight OPTIONS requests are handled at the filter level before JwtFilter.
5. What I'd Change / Improve Next
Concurrency Control: Right now, recordTransaction updates User.currentBalance in Java memory. Under simultaneous requests from the same user, this could cause a Lost Update. I would add Pessimistic Locking (SELECT ... FOR UPDATE) or Optimistic Locking (@Version) by re-fetching the user inside @Transactional.
Production Infrastructure: Attach an AWS Elastic IP, put Nginx in front as a reverse proxy with HTTPS/TLS (Let's Encrypt) to eliminate mixed-content issues, and replace ddl-auto=update with Flyway database migrations.
⏱️ 60-Second Spoken Pitch

*"I built a Personal Finance Tracker using Java, Spring Boot, PostgreSQL, and Docker, deployed on AWS EC2.

Most expense trackers only tell you what you already spent. The problem I wanted to solve is preventing overspending before it happens. My app calculates a real-time Free-to-Spend Balance—your current bank balance minus all unpaid commitments like rent and EMIs due this month. Whenever you try to log a spend, the frontend hits a pre-flight risk-check endpoint that warns you if that purchase will eat into your committed money.

On the backend, I used stateless JWT authentication with email verification, BigDecimal everywhere to avoid floating-point precision errors, and @Transactional boundaries to keep balance updates atomic. I deployed the backend and PostgreSQL using Docker Compose on AWS EC2 so I could manage networking, security groups, and environment secrets hands-on."*

🎙️ 3-Minute Deep-Dive (Structured Walkthrough)

Use this 4-part flow when the interviewer says "Walk me through your Finance Tracker project":

Product & Core Formula (~30 sec):
Explain the problem: seeing ₹50,000 in the bank makes you feel safe to spend ₹20,000 even if ₹30,000 in bills is due.
State the core formula: Free-to-Spend = Current Balance - Sum(PENDING Commitments).
Mention the Pre-Spend Risk Check modal that warns users before a SPEND pushes their free-to-spend balance negative.
Backend Architecture & Data Integrity (~60 sec):
Walk through the 4-layer Spring Boot architecture (Controller → Service → Repository → PostgreSQL).
Explain Auth: BCrypt password hashing, email verification tokens with 30-min expiry + resend cooldown, and stateless JWT via a custom JwtFilter.
Explain two key engineering choices:
BigDecimal + NUMERIC(12,2) for exact financial math.
Decoupling Commitment status (PENDING → PAID) from SPEND transactions, with @Transactional ensuring balance updates and transaction logs never go out of sync (including balance reversal on DELETE).
Deployment & One Hard Bug (~60 sec):
Mention Docker Compose on AWS EC2: Spring Boot + PostgreSQL on an internal Docker bridge network (DB port 5432 never exposed publicly), .env kept out of Git on the server, and a DataInitializer seeder for one-click interviewer demo login.
Tell the CORS + Spring Security Filter Chain story (preflight OPTIONS has no JWT → rejected before Spring MVC → fixed with CorsConfigurationSource + .cors(Customizer.withDefaults())).
What I'd Improve Next (~30 sec):
Concurrency: Add Pessimistic Locking (@Lock(PESSIMISTIC_WRITE)) on User balance updates to prevent lost updates under concurrent requests.
Prod Hardening: Nginx reverse proxy + HTTPS/TLS, Elastic IP, and Flyway migrations instead of ddl-auto=update.

#NEED TO REVISE BASIC AWS CONCEPTS HERE 
AWS POINT TO SEARCH - Port 22 (SSH) is open to all IPv4 addresses
Port 22 (SSH) is currently open to all IPv4 addresses, indicated by 0.0.0.0/0 in the inbound rule in your security group . For increased security, consider restricting access to only the EC2 Instance Connect service IP addresses for your Region:

MOVING ONTO NEXT PROJECT

Job track Project -
seekers typically track applications across messy spreadsheets, browser bookmarks, and separate notes—with no link between where they applied, what stage they are in, and how to prepare for that specific role.

JobTrack solves this in one place: a multi-user application tracker with real-time pipeline stats, isolated user data, and on-demand AI interview question generation tailored to each saved job's role, company, and experience level.

Architecture
Frontend (Decoupled Static Site on Render): Vanilla HTML, CSS, and modular ES6 JavaScript (config.js, auth.js, api.js, ui.js, main.js) separating API transport, token storage, DOM rendering, and event coordination.
Backend (Dockerized Spring Boot 4.0.5 / Java 17 on Render):
Security Layer: Stateless Spring Security filter chain (AuthConfiguration + AuthFilter) validating JWTs (jjwt) on every protected request.
Controller & Service Layer: UserController, JobController, AiController, plus UserService, JobService, AiService, MailService, and RateLimitingService.
Persistence Layer: PostgreSQL on Render with Spring Data JPA / Hibernate (User, Job, Company, and verification token entities).
External Integrations: Google Gemini (google-genai SDK) for interview questions, Gmail SMTP + Thymeleaf for HTML email verification.
Deployment: Multi-stage Dockerfile (Maven 3.9.9 JDK 17 builder) 
Key Decisions & Why
Stateless JWT Auth instead of Server Sessions:
Why: Scales horizontally without sticky sessions and works cleanly with a decoupled static frontend hosted on a separate origin.
Email Verification via Thymeleaf + APP_BASE_URL:
Why: Prevents fake signups and ties account activation to real email ownership, with environment-driven URLs so the same build works on localhost and Render.
Bucket4j Rate Limiting (5 req/hr) + ConcurrentHashMap Cache in AiService:
Why: Protects the Gemini API key from abuse and quota exhaustion while returning instant cached responses for repeated profile queries.
Profile-Specific Spring Config (application.properties vs application-prod.properties) + Multi-Stage Docker:
Why: Keeps SQL logs verbose and schema auto-updated in local dev, while production binds dynamically to Render's $PORT, disables SQL stdout logging, and shrinks the container image by excluding Maven/JDK from the runtime stage.
Auto-Seeded Demo Account (DemoDataSeeder CommandLineRunner + 1-Click UI Login):
Why: Eliminates signup/email-verification friction for recruiters and interviewers testing the live app.


#Authentication and Autherisation 
Authenication is about providing entry in the application, it's like an ID that any user have to show and verify to show it's actully them who is accessing it
Autherisation is about giving acess after the user is sucessfully authenticated, what they allow acees to and what not is all about autherization.
401 is UNAUTHRIZED -> When user pass wrong credentials or expired JWT or JWT got tempered by some attecker
403 is FORBIDDEN -> When an Autherized user is trying to acess someting they are not allowed to do like customer hit an api that only have access to admin 

Security filter chain - Any request must security filter first before accesing any other end point. Spring security filter is the first point any request pass through the filter extends OncePerRequestFilter abstract class and implement doFilterInternal methode where if the request is correct (sucessfully verified) than it pass the filter and context of request stored in springsecuritycontextholder

JWT - > Jason WEB tocken has theree parts SEPRATED BY DOTS AND IT IS BASE64URL ENCODED HEADER.PAYLOAD.SIGNATURE -> HEADER contains the meta deta of JWT AND NAME OF SIGNATURE ALGORITHM, PAYLOAD - CONTAINS THE ACTUAL INFORMATION ABOUT USER AND REQUEST, SIGNATURE REPRESENTS THE SIGNIN ALGORITHEM USE TO SIGNED THE TOKEN, WHCIH IS BOTH HELAPFUL AND GENREATING AND VERIFYING THE TOKEN.

The server checkes the JWT by verifing using same signin algorithem which was used during token genration if the token is tamered with the verification failed meaning the signatr has been changed, so this is how we know the request is geniune or not without checking the DB.

Walk through what happens from POST /login to a successful GET /expenses-style call, using your own code as the example. Include:
what the server returns at login,
so when the user clicked login which is not protected end point by spring security so it won't pass to filter, we verify the credentials from the database, then genrate JWT if correct, and return genrated token to the user which then get stored in localstorage in user's end and it will get sends back to server everytime user wansts to access protected end point
where your custom JWT filter sits in the chain (hint: it extends a particular base class and runs before a particular default filter),
the security filter sits at top of chain every protected end point request must pass this filter before acessing the end point. It extends OncePerRequestFilter  
what it puts into SecurityContextHolder, and why.
In SecurityContextHolder the actual payload gets stored as a genric object

Password storage. What do you store in the DB, and why not plain text or plain SHA-256? What is a salt, and which encoder class do you use in Spring?
I stored password as random Hash value becouse of data security and password lekage might mapped in case of data got breach, it also provide privacy to the user that the password they set can't be seen by anyone even to the pepople who own that database, so this is why we can't store it as plane text, even storing SHA-256 is not safe becouse it's deterministic and produce same value for some input same passward have same hash, thats why i use BcryptPassword hashing that genrate random hash using a random salt value and a cost factor

JWT vs session. What does "stateless" really mean here, and what do you gain? Then the real interview question: how do you log a user out or revoke a JWT if the server stores nothing? Be honest if you haven't solved this in your project.

Stateless means the server dosen't really store the any INFORMATION about the request or user, in case of JWT being stateless is that user have keep their own identity for the server to verify them, by being staeless we gain efficieny there is no need of seprate storage to store user seession detail. To log user OUT they clicked the logout button on UI and the token dets deleted from local storage which means the user can't send the token in the header of the request so they will get logged out.

Access token vs refresh token. Why not simply issue one long-lived token? What does the split buy you?

long-lived token might cause problem as incase if it deletd by the user they have to genrate again anyway so, i have no idea about this question.

How do you define your security rules today? (Hint: WebSecurityConfigurerAdapter is gone, so what replaced it?) And why do stateless JWT APIs usually disable CSRF? What attack is CSRF, and why does a session cookie make you vulnerable while a token in an Authorization header mostly doesn't?
No idea

#HashMap internal
HashMap is data structure use to store key value pair means we can assin a value to particular key, every key must be unique and it takes O(1) time complxity in searching up the value stored in it.

the internal of hashmap invlolves an array with linked list attached to every indices, whenever we use .put(key, value) methode with hashmap object it calculate the index using hashcode genrated by hashfunction and do & operation with the size of array to get the index to store the key, value pair. If for some value that we wnant to insert in the map we get same index by the && operation of hashcode and size of array it called collinsion, to counter this we use linked list sttached to that index and the elment get stored in that linked list node instaed of overriting the older value in the same index, and if the calue kepps getting clustored in the index and in the same linked list it turn into red black tree to make searching in log(n), also hasmap resize it self if the all the data occupies more than 75% space of that array.
two points I copy pasted from google
"1. Hashing: First, it calls key.hashCode() and applies a bit-spreading hash function to mix the upper and lower bits, reducing collisions. (If the key is null, it always goes directly to index 0.)
2. Index Calculation: Next, it finds the exact array bucket using a bitwise AND operation: index = (n - 1) & hash, where n is the array size. Because n is always a power of two, (n - 1) & hash works like a fast modulo operation to keep the index within array bounds."

Question 2 round 1 -
If a.equals(b) is true, then a.hashCode() == b.hashCode() MUST be true. (Equal objects must always land in the same bucket.)
  CASE 1: Override equals() ONLY (hashCode() uses default Object memory address)
  -------------------------------------------------------------------------------
  emp1 = new Employee(101, "Amit")  --> hashCode() = 4821  --> Bucket [2]
  emp2 = new Employee(101, "Amit")  --> hashCode() = 9104  --> Bucket [7]

  map.put(emp1, "Dev");   // Stored in Bucket [2]
  map.get(emp2);          // Looks in Bucket [7] --> Bucket is EMPTY --> Returns NULL! (Bug!)


  CASE 2: Override hashCode() ONLY (equals() uses default Object '==' reference)
  -------------------------------------------------------------------------------
  emp1 = new Employee(101, "Amit")  --> hashCode() = 101   --> Bucket [5]
  emp2 = new Employee(101, "Amit")  --> hashCode() = 101   --> Bucket [5]

  map.put(emp1, "Dev");   // Bucket [5] -> [ emp1 : "Dev" ]
  map.get(emp2);          // Goes to Bucket [5] -> Checks emp1.equals(emp2) -> FALSE!
                          // Reaches end of chain --> Returns NULL! (Bug!)

Question 
  Hashtable / Collections.synchronizedMap (Map-Level Lock)
  ===================================================================
  Thread 1 (put K1) ---> [ LOCK ENTIRE MAP ] ---> Bucket [0]
  Thread 2 (put K9) --->   (BLOCKED / WAITING)
  Thread 3 (get K5) --->   (BLOCKED / WAITING)  <-- Even readers wait!


  ConcurrentHashMap in Java 8+ (Bucket-Level Locking + Lock-Free Reads)
  ===================================================================
  Thread 1 (put K1) ---> Bucket [0] -> [ LOCK Bucket 0 ] -> Update Node
  Thread 2 (put K9) ---> Bucket [4] -> [ LOCK Bucket 4 ] -> Update Node (Runs in parallel!)
  Thread 3 (get K5) ---> Bucket [2] -> [ NO LOCK NEEDED ] -> Volatile Read (Instant!)
Collections.synchronizedMap() locks the entire map for every single read and write, whereas ConcurrentHashMap uses lock-free reads and fine-grained, bucket-level locking (via CAS and synchronized on individual bucket head nodes) for writes

Feature	Collections.synchronizedMap()	ConcurrentHashMap (Java 8+)
Lock Granularity	Whole map (single mutex lock)	Bucket-level (locks only the head node of a single bucket)
Read Operations (get)	Blocking (acquires the map-wide lock)	Lock-free (uses volatile(volatile variable, it invalidates its local cached value and pulls the latest state written by any other thread from main memor) reads; zero blocking)


1. The Traversal Cost: Even though linking a node is O(1), LinkedList has no index array. It has to walk node-by-node from head (or tail) 5,000 times just to find index 5000 (O(n) traversal).
2. The Pointer Swap: Once it arrives at node 5000, it creates a new Node(), points newNode.prev and newNode.next to the neighbors, and updates their pointers (O(1)).
3. Meanwhile in ArrayList: list.add(5000, newItem) jumps straight to index 5000 in O(1), then uses System.arraycopy()—a native C++ hardware-optimized memory block copy—to shift elements 5000..9999 in nanoseconds. In real benchmarks, ArrayList often beats LinkedList even on middle insertions!

• When Would You Actually Pick LinkedList?
	1. Heavy Head/Tail Queue or Deque Operations: When you strictly add/remove from both ends (addFirst(), removeFirst(), addLast())—for example, implementing an LRU Cache (paired with a HashMap) or a FIFO queue where you never call get(index).
	2. Strict No-Resize Latency Spikes: When you cannot afford the occasional O(n) latency spike of ArrayList copying its internal array during a resize (and don't know the initial capacity upfront).

#Bean life scyle and IoC

The Spring Bean Life Cycle describes the stages a bean passes through within the Spring IoC container, from instantiation to destruction.

Supports custom initialization and cleanup through lifecycle callbacks.
Destruction callback execution depends on the bean's scope.
Spring Bean Life Cycle
Spring processes beans through several stages before making them available to the application.
The main stages of a typical singleton bean lifecycle are:

Container Initialization: Spring loads configuration metadata, registers bean definitions and prepares infrastructure components.
Bean Instantiation: Spring creates the bean using a constructor or factory method. Constructor dependencies are supplied during this stage.
Dependency Injection: Setter and field dependencies are populated after instantiation.
Pre-initialization Processing: Spring invokes applicable BeanPostProcessor callbacks before initialization.
Initialization: Lifecycle callbacks such as @PostConstruct, afterPropertiesSet() and custom initialization methods are executed.
Post-initialization Processing: Additional bean processing takes place, which may include creating proxies.
Bean Ready for Use: The application can access the bean and execute its business methods.
Destruction: Registered destruction callbacks execute when the container destroys the managed singleton, typically during context shutdown.

Internally, the @SpringBootApplication annotation combines three core annotations:

@Configuration : Marks the class as a source of bean definitions for the Spring container. It allows defining beans directly within the application class.
@EnableAutoConfiguration : Enables Spring Boot’s auto-configuration mechanism. It automatically configures beans based on the dependencies present on the classpath (for example, a web server if spring-boot-starter-web is included).
@ComponentScan : Enables scanning for Spring components such as @Controller, @Service, @Repository, and @Component within the package of the main class and its sub-packages.

 JWT (JSON Web Token) consists of three Base64Url-encoded parts separated by dots (xxxxx.yyyyy.zzzzz): the Header, the Payload, and the Signature.

1. The Three Parts of a JWT

• Header: Holds metadata about the token itself—specifically the token type ("typ": "JWT") and the signing algorithm being used (such as "alg": "HS256" or "RS256").
• Payload: Holds the claims—statements about an entity (typically the user) and additional metadata. These include standard registered claims (like sub for subject/user ID, iat for issued-at timestamp, and exp for expiration) as well as custom application data (like user roles or permissions).
• Signature: Holds a cryptographic hash created by taking the encoded Header, the encoded Payload, a secret key (or private key), and running them through the algorithm specified in the Header. Its sole purpose is integrity verification—proving the token wasn't altered in transit.
No, a standard JWT (JWS) is signed, not encrypted.
• Can someone read it without the secret key? Yes, easily. The Header and Payload are merely Base64Url-encoded, not encrypted. Anyone who intercepts the token can decode those first two sections in seconds using a standard Base64 decoder (or jwt.io) and read every claim inside in plain text.
• What does the secret key actually protect? The secret key prevents tampering, not reading. If an attacker decodes the Payload, changes "role": "USER" to "role": "ADMIN", and re-encodes it, the Signature will no longer match when the server recalculates it with the secret key, causing the server to reject the token