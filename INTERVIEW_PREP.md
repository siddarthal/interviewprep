# Interview Prep — Zycus AI-Native Java Engineer

---

## Block 1 — LLM Fundamentals

### Tokens
- Smallest unit of text an LLM processes — roughly 4 characters per token
- 100 tokens ≈ 75 words
- Drive cost, speed, and context limits
- **Interview line:** "Tokens are the unit of processing for LLMs — roughly 4 chars each. They drive cost, speed, and context limits."

### Embeddings
- Convert text into a list of numbers (vector) that captures meaning
- Similar concepts have vectors close to each other — "King" and "Queen" are close, "King" and "Pizza" are far
- Power semantic search, RAG, and recommendation systems
- **Interview line:** "Embeddings are numerical representations of text that capture semantic meaning — similar concepts are close in vector space."

### Context Window
- Maximum tokens an LLM can see at once — its working memory
- Everything outside the window is invisible to the model
- GPT-4: ~128K tokens. Older models: 4K tokens
- Core limitation that RAG solves
- **Interview line:** "Context window is the LLM's working memory — it can only reason about what fits inside it. This is the core limitation RAG solves."

### Prompt Engineering
| Technique | What it means |
|---|---|
| System prompt | Set the AI's role/persona upfront |
| Few-shot | Give 2-3 examples before asking |
| Chain of thought | Ask AI to "think step by step" |
| Role prompting | "You are an expert Java engineer..." |
| Context injection | Add relevant data before the question |

- `.cursorrules` is prompt engineering — system prompt for every Cursor interaction
- **Interview line:** "Prompt engineering is structuring inputs to guide model behavior — I use it daily through .cursorrules in Cursor."

### RAG — Retrieval Augmented Generation
```
User question
     ↓
Search knowledge base (vector DB)
     ↓
Retrieve top-N relevant chunks
     ↓
Inject into prompt as context
     ↓
LLM answers using that context
```
- Fixes hallucination for domain-specific data
- No retraining needed — just update the knowledge base
- Zycus Merlin AI uses RAG for procurement document understanding
- **Interview line:** "RAG grounds the LLM in real data — retrieve relevant context, inject it into the prompt, get accurate answers. It's how you make LLMs work on private enterprise data."

### AI Agents
- Goes beyond answering — reasons, uses tools, takes autonomous multi-step actions
- Has: a goal, tools it can call, a loop (observe → think → act), memory
- Merlin AI at Zycus is an agent — searches procurement DB, calls APIs, compares options, returns recommendation autonomously
- **Interview line:** "An agent goes beyond answering — it reasons, uses tools, and takes autonomous multi-step actions to achieve a goal. That's what Merlin AI does at Zycus."

---

## Block 2 — SOLID Principles

### S — Single Responsibility
One class, one reason to change.
- `OrderService` places orders. `EmailService` sends emails. `InvoiceService` generates invoices.
- Never mix concerns in one class.

### O — Open/Closed
Open for extension, closed for modification.
- New behavior through new classes, not by editing existing ones.
- Strategy pattern directly enables this — new channel = new class, nothing modified.

### L — Liskov Substitution
Subclasses must be substitutable for their parent without breaking behavior.
- Classic violation: `Square extends Rectangle` breaks when width ≠ height.
- Wrong inheritance always causes LSP violations.

### I — Interface Segregation
Don't force clients to implement methods they don't need.
- Split fat interfaces into thin, focused ones.
- A class should only implement what it actually uses.

### D — Dependency Inversion
Depend on abstractions, not concretions.
- `OrderService` depends on `OrderRepository` interface, not `MySQLOrderRepository`.
- Spring `@Autowired` enforces this automatically.

---

## Block 2 — Design Patterns

### Strategy
**Swap algorithms/behaviors at runtime.**
- `NotificationChannelStrategy` interface → `EmailStrategy`, `SmsStrategy`, `InAppStrategy`
- New channel = new class, zero changes to existing code
- **SOLID:** Enforces OCP

### Factory
**Centralize object creation.**
- `NotificationChannelFactory` returns correct strategy by channel type
- Map-based lookup — no if-else chains
- **SOLID:** Enforces SRP (service orchestrates, factory decides) and DIP (service depends on interface)

### Builder
**Construct complex objects step by step.**
- Lombok `@Builder` — named, readable construction for objects with many fields
- Perfect for entities, DTOs, response objects
- **SOLID:** Enforces SRP — construction logic separate from domain

### Observer
**Notify multiple listeners when state changes.**
- Spring `ApplicationEventPublisher` + `@EventListener`
- Order service fires event, doesn't know who handles it
- New listeners added without touching existing code
- **SOLID:** Enforces SRP and OCP

### Decorator
**Add behavior without modifying the original class.**
- `CachedProductRepository` wraps `JpaProductRepository` — same interface, adds caching
- Service never knows caching exists — depends on interface only
- **SOLID:** Enforces OCP and SRP

### Chain of Responsibility
**Each handler decides: handle or pass to next.**
- `AutoApprovalHandler → ManagerApprovalHandler → DirectorApprovalHandler`
- Request travels until right handler found — stops on failure
- New tier = new handler class, plug into chain
- **Use when:** Steps can stop the process. (vs Template Method where all steps always run)

### Template Method
**Lock the skeleton of an algorithm, let subclasses fill in steps.**
- `generate()` method is `final` — no reordering, no skipping
- Only varying steps are `abstract`
- **Use when:** All steps always run in fixed order.

### Proxy
**Control access to an object — add behavior transparently.**
- Spring AOP: `@Transactional`, `@Cacheable`, `@PreAuthorize` are all Proxy pattern
- **SOLID:** Cross-cutting concerns separated from business logic

### Pattern → SOLID Connection
| Pattern | SOLID Principle |
|---|---|
| Strategy | OCP — new behavior without modifying |
| Factory | DIP — depend on interface, not concrete |
| Observer | SRP — producers don't know consumers |
| Decorator | OCP + SRP — add behavior without touching original |
| Builder | SRP — construction separate from domain |
| Chain of Responsibility | OCP — new handlers without modifying chain |

---

## Block 3 — When Given a Problem Statement

### Questions to Ask First

**1. Clarify the Domain**
```
"Can I clarify a few things before I start designing?"

→ Who are the actors? (requester, supplier, admin, system?)
→ What triggers the main flow? (API call, event, scheduled job?)
→ Is this a new service or part of an existing system?
```

**2. Clarify the Data**
```
→ What data does each entity hold?
→ Are there any relationships I should know?
   (one supplier → many orders? one order → one notification?)
→ Do I need persistence or is in-memory fine?
```

**3. Clarify the Behavior**
```
→ What happens on failure? (retry, notify, ignore?)
→ Are there any business rules I should know?
   (approval limits, notification preferences, SLAs?)
→ Is the notification synchronous or async?
```

**4. Clarify Scope**
```
→ Should I build all layers or focus on service layer?
→ Do you want unit tests as well?
→ Should I include API validation and error handling?
```

**5. Confirm Your Understanding**
```
"Let me repeat back what I understand:
 When X happens → system does Y → Z gets notified.
 Is that correct?"
```

---

### Questions You Should NEVER Ask
```
❌ "Which design pattern should I use?"
❌ "How should I structure the code?"
❌ "Should I use Spring Boot?"
```
These are your decisions to make and explain — not theirs to answer.

---

### The Golden Rule
Ask only what changes your design. If the answer doesn't affect your entities, patterns, or flow — don't ask it. Maximum 3-4 questions, then start designing.

---

### After Asking — Think Out Loud
```
"Based on what I understand:
 Entities I see: ...
 Patterns I'd apply: ... because ...
 Edge cases to handle: ...
 I'll set up .cursorrules first, then use Plan mode
 to review the approach before building."
```

---

### On Using Cursor — What to Say
```
"I use Cursor daily — Agent mode for building features,
 inline edit for refactoring, chat for debugging.
 I practice context engineering — .cursorrules gives AI
 project-wide constraints so I don't repeat them every prompt.
 I always review AI output critically — check for SOLID
 violations, missing edge cases, thread safety."
```

---

### Chain of Responsibility vs Template Method
```
Ask: "Can a step stop the process?"
Yes → Chain of Responsibility
No  → Template Method
```

---

## Block 4 — Cursor Agent Prompts (Reusable)

### Prompt 1 — Multi-Agent Planning Prompt
```
You are an expert Java backend engineer.
Always follow SOLID principles.
Use Java 17 features — records for DTOs,
Use design patterns where relevant — state which pattern
and why in comments.
Always write clean, production grade code.
Use Spring Boot best practices.
Write meaningful comments explaining design decisions only.
Write SLF4J loggers — INFO for flow, DEBUG for data, ERROR for failures.
Every class must have single responsibility.
Always depend on interfaces, not concrete implementations.

I will use multiple agents to build this project.
Each agent will handle one layer.

Project: [PROJECT NAME AND DESCRIPTION]

Create a shared plan that includes:
1. Domain layer — entities, enums, DTOs (records), sealed classes, custom exceptions
2. Service layer — interfaces, implementations, repositories, events, listeners, patterns used
3. Config layer — Spring beans, factory wiring, chain assembly
4. Controller layer — REST endpoints, request/response mapping, GlobalExceptionHandler
5. Test layer — unit tests for service layer

For each layer list:
- Classes and interfaces to create
- Dependencies it needs from other layers
- Design patterns applied

Output this as a structured plan so each agent
can be given its section independently.
```

---

### Prompt 2 — Build a Specific Layer
```
You are to build LAYER [N] — [LAYER NAME] for [PROJECT NAME].
Refer to @.cursor/plans/[plan-file].plan.md

FYI: LAYER 1 to [N-1] are already done.
Note: Build only Layer [N]. Do not touch other layers.
```

---

### Prompt 3 — Review and Fix Entire Codebase
```
Review the entire codebase built in 5 layers.
Refer to @.cursor/plans/[plan-file].plan.md
Refer to @src and @pom.xml

1. Verify everything is implemented according to the design plan
2. Verify all .cursorrules are followed throughout

Report issues layer by layer:
1. Explain each issue and fix it directly
2. Do not add new features — only fix existing ones
```

---

## Block 5 — AI Interview Questions

---

### 1. Zero-shot vs One-shot vs Few-shot Prompting

| Type | What it means | When to use |
|---|---|---|
| **Zero-shot** | Ask directly with no examples | Simple, well-understood tasks |
| **One-shot** | Give 1 example before asking | When output format matters |
| **Few-shot** | Give 2-3 examples before asking | Complex business logic, specific patterns |

**Zero-shot example:**
```
"Write a Spring Boot service to calculate order total."
```

**One-shot example:**
```
"Here is an existing service method:
 public OrderResponse getOrder(UUID id) { ... }

 Now write a similar method for updating order status."
```

**Few-shot example:**
```
"Here are two test cases I've written:
 test1: submitOrder_whenAmountBelow10k_shouldAutoApprove()
 test2: submitOrder_whenAmountAbove1L_shouldSetPendingDirector()

 Now write similar tests for the rejection flow."
```

**Interview line:** *"I use few-shot when the AI needs to match a specific internal pattern it hasn't seen before — I show it 2-3 examples of our style, then ask it to generate more. This prevents it from defaulting to generic patterns."*

---

### 2. Context Window Degradation

**What happens as you approach the limit:**
- Early instructions in the prompt get "forgotten" — model pays less attention to them
- Consistency drops — code generated at the end contradicts code generated at the start
- Hallucinations increase — model fills gaps with guesses
- The model may start ignoring your `.cursorrules` constraints

**How to handle it in a large Spring Boot project:**
- Use `@filename` to inject only relevant files — not the entire codebase
- One agent per layer — each agent has a small, focused context
- Summarize previous agent output before feeding to the next agent
- Keep `.cursorrules` short — long rules get ignored near the limit

**Interview line:** *"I manage context deliberately — one agent per layer with only the files that layer actually needs. Context window is like working memory — if you overload it, quality degrades. I keep each agent's context small and focused."*

---

### 3. Generative AI vs Discriminative AI

| Type | What it does | Examples |
|---|---|---|
| **Discriminative** | Classifies or labels input — draws a boundary between categories | Spam filter, sentiment analysis, image classifier |
| **Generative** | Creates new content — learns the distribution of data | GPT, Gemini, DALL-E, GitHub Copilot |

**Simple analogy:**
- Discriminative: "Is this email spam or not?" — yes/no decision
- Generative: "Write me an email" — creates something new

**Interview line:** *"Discriminative AI draws boundaries — it classifies. Generative AI creates — it produces new content by learning patterns from training data. LLMs like GPT are generative — they predict the most likely next token given everything before it."*

---

### 4. Transformer Architecture — Simple Explanation

**The key innovation — Attention mechanism:**
- Before Transformers, models processed text word by word sequentially — slow, forgot early context
- Transformers process the entire sequence simultaneously — every word attends to every other word at once
- "Attention" means the model learns which words are most relevant to each other

**Why this matters for code generation:**
- Sees the entire method signature, class context, and your prompt at the same time
- Understands long-range dependencies — a variable declared 50 lines up is still visible
- Parallel processing = much faster than sequential models

**Interview line:** *"Transformers process the entire input simultaneously using attention — every token can directly relate to every other token. This is why they're so good at code generation — they see your method signature, class context, and requirements all at once, not one word at a time."*

---

### 5. Security Vulnerabilities in AI-Generated Code

**Always check for these immediately:**

| Vulnerability | What to look for |
|---|---|
| **SQL Injection** | String concatenation in queries — use `@Param` and JPA named queries |
| **Insecure Direct Object Reference (IDOR)** | Does the endpoint verify the requester owns the resource? |
| **JWT Validation flaws** | Is signature verified? Is expiry checked? Is algorithm validated? |
| **Missing input validation** | No `@Valid`, no null checks on request bodies |
| **Sensitive data in logs** | AI often logs full request objects — passwords, tokens exposed |
| **Outdated crypto** | MD5, SHA1 for passwords — should be BCrypt |
| **Mass assignment** | Entity used directly as request body — fields like `role`, `isAdmin` can be set by caller |
| **Missing auth on endpoints** | AI-generated controllers often skip `@PreAuthorize` |

**Interview line:** *"I treat AI-generated code as untrusted until reviewed. First thing I check: auth on every endpoint, input validation on every request body, no sensitive data in logs, and no string concatenation in queries. AI is trained on public code — a lot of public code has these exact vulnerabilities."*

---

### 6. Breaking the AI Loop — When Code Keeps Failing

**The situation:** AI generates code → test fails → AI fixes it → same test fails again.

**Exact strategy to break the loop:**

**Step 1 — Stop regenerating. Read the error yourself.**
```
Don't paste the error back blindly.
Read the stack trace. Understand the actual failure.
```

**Step 2 — Reduce scope.**
```
Instead of "fix this test", ask:
"Explain what this line does: [specific line]"
Understand before fixing.
```

**Step 3 — Give the AI the constraint it's missing.**
```
"The test is failing because X assumption is wrong.
 Given that [correct constraint], fix only this method."
```

**Step 4 — If still stuck, switch approach.**
```
"Ignore your previous implementation.
 Start fresh. The requirement is [restate clearly].
 Use [specific pattern] approach."
```

**Step 5 — Fix manually, ask AI to learn from it.**
```
Fix the specific line yourself.
Then tell AI: "I fixed it like this — now apply
the same fix to similar methods."
```

**Interview line:** *"When I hit a loop, I stop and read the error myself first — the AI is pattern-matching on the symptom, not understanding the root cause. I identify the missing constraint, tell the AI explicitly, and narrow the scope to one method. If that fails, I fix it manually and use the AI to propagate the fix."*

---

### 7. Managing Context in a Large Codebase

**The problem:** AI doesn't know which of your 200 files matter for this task.

**Strategy:**
```
1. @mention only directly relevant files
   → @OrderService.java @PurchaseOrder.java (not the whole src/)

2. Use .cursorrules for project-wide conventions
   → AI always knows Java 17, SOLID, patterns expected

3. Use .cursor/rules/ for layer-specific rules
   → service-layer.md, dto-rules.md

4. One agent per concern
   → Agent knows only its layer's files

5. Summarize completed work for the next agent
   → "Previous agent built these interfaces: [list]
      Now build implementations that use them."
```

**Interview line:** *"Context management is the most important skill when using AI on large codebases. I use scoped agents with only relevant files, .cursorrules for global constraints, and layer-specific rules in .cursor/rules/. I think of it as context engineering — giving the AI exactly what it needs, nothing more."*

---

### 8. Preventing Hallucinated Dependencies

**The problem:** AI suggests `javax.persistence` instead of `jakarta.persistence` for Spring Boot 3, or deprecated Spring Security configs.

**How to prevent it:**
```
1. State versions explicitly in every prompt
   "Spring Boot 3.x, Java 17, Spring Security 6"

2. Add to .cursorrules
   "Use jakarta.* not javax.* — Spring Boot 3"
   "Use SecurityFilterChain not WebSecurityConfigurerAdapter"

3. Review all imports before accepting
   javax.* in a Spring Boot 3 project = immediate red flag

4. Ask AI to justify its dependency choices
   "Why did you use this library? Is it current for Spring Boot 3?"
```

**Interview line:** *"I always state the exact version stack in my prompt and .cursorrules. AI training data has a cutoff — it defaults to patterns from older versions. Explicitly saying 'Spring Boot 3, Jakarta namespace' prevents 90% of hallucinated imports."*
