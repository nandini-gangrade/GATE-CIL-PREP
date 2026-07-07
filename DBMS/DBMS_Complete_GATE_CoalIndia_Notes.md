# DBMS — Complete GATE + PSU (Coal India MT) Notes
### Based on "DBMS in One Shot" (Sanchit Sir, Knowledge Gate) — Rewritten, Elaborated & Organised in English

---

## How to use this document

- Each **Chapter** has: full explanation → worked examples → **GATE PYQs** → **Coal India MT / PSU style MCQs** → an **80/20 Quick Revision Box** (copy this into your physical notebook — reading just this box should let you recall the whole chapter).
- At the very end there is a **Master 1-Page Revision Sheet** for the night before your exam, and a **Mnemonic bank**.
- Symbols used: ⭐ = high GATE weightage, 🎯 = trick/shortcut, 📌 = definition to memorise word-for-word, 🏭 = specifically useful for Coal India / PSU-type conceptual MCQs.

### Quick Exam Strategy (from the lecture)
- DBMS carries roughly **7–8 marks / 5–6 questions** in GATE CS — a *scoring, low-time* subject. Most questions are numerical/conceptual, not rote.
- High-yield zones: **Transactions & Concurrency Control, ER Model, Keys/Normalization, Indexing, Relational Algebra/Calculus.**
- For PSU exams like Coal India MT (Paper-II, Professional Knowledge — objective, **no negative marking**), the focus shifts to **definitions, SQL commands, normal forms, and keys** — direct conceptual MCQs rather than heavy numericals.

---

# Table of Contents
1. Basics of Database Systems
2. Transactions & ACID Properties
3. Schedules, Serializability & Recoverability
4. Concurrency Control Protocols
5. ER Model (Entity-Relationship Model)
6. Relational Model & Keys
7. Functional Dependencies
8. Normalization
9. File Organization & Indexing
10. Relational Algebra
11. Relational Calculus
12. SQL Quick Reference (Bonus — needed for PSU/GATE both)
13. Master 80/20 Revision Sheet + Mnemonics
14. Extra GATE PYQ Bank (Mixed)
15. Coal India MT 2026 — Professional Knowledge MCQ Bank (DBMS)

---

# Chapter 1: Basics of Database Systems

## 1.1 Data vs Information
📌 **Data** = raw, unprocessed facts and figures (numbers, text, observations) about people, objects, geography, finance, weather, etc. Technically, *data is a set of values of qualitative or quantitative variables about one or more persons/objects*. ("Data" is grammatically plural; singular is "datum".)

📌 **Information** = data that has been **processed, organized, and given context/meaning** so that it becomes useful for decision-making.

> **GATE-lens distinction:** Don't just cram the textbook line. Understand — data becomes information the moment it becomes *relevant and structured enough to make a decision*. E.g., "35" is data; "the average age of employees is 35" is information.

## 1.2 Database and DBMS
📌 **Database** = an organized, related collection of data stored so that it can be efficiently accessed, managed, and updated.

📌 **DBMS (Database Management System)** = software that sits between the user/application and the physical database, allowing users to **define, create, maintain, and control access** to the database.

## 1.3 Why not just use Excel/File System? (File System vs DBMS)
The lecture uses a great real-life escalation: imagine you manage data first in a **notebook**, then in **Excel**, then you need a **real DBMS**. At each stage new problems appear that force an upgrade:

| Problem | File System (Excel/Flat files) | DBMS |
|---|---|---|
| **Data Redundancy & Inconsistency** | Same data duplicated across files → update anomalies | Centralized data, redundancy controlled |
| **Difficulty in Accessing Data** | Need a new program for every new kind of query | Powerful query language (SQL) |
| **Data Isolation** | Data scattered in multiple files/formats | Unified, integrated view |
| **Integrity Problems** | Constraints (e.g., balance > 0) hard-coded in every application separately | Constraints defined once, centrally |
| **Atomicity Problems** | A crash mid-operation (e.g., mid-fund-transfer) leaves data inconsistent, no rollback | Transactions guarantee all-or-nothing |
| **Concurrent Access Anomalies** | Multiple users editing the same Excel file clash/overwrite | Concurrency control manages simultaneous access safely |
| **Security Problems** | Hard to give selective access (e.g., only HR sees salary) | Fine-grained access control per user/view |

🎯 **Trick to recall all 6 problems:** mnemonic **"RAIDIC-S"** → **R**edundancy, **A**tomicity, **I**solation(concurrency), **D**ifficult access, **I**ntegrity, **C**oncurrent access, **S**ecurity (just remember: *Redundancy, Access-difficulty, Integrity, Isolation/Concurrency, Atomicity, Security*).

**Analogy from the lecture (IRCTC / Tatkal booking):** Imagine railway Tatkal booking selling 1 lakh tickets in 10 minutes using a plain Excel file — impossible; simultaneous writes will clash. This is exactly why concurrent, professional DBMS software is mandatory once scale + simultaneous access come into play.

## 1.4 Instance and Schema
📌 **Schema** = the **overall design/structure** of the database (like a variable's *type declaration*, e.g. `int i;`) — it **rarely changes**.
📌 **Instance** = the **actual data stored** in the database at a particular moment in time (like the *value* `i = 10`) — it **changes very frequently** (every insert/update/delete).

> Analogy used: declaring `int i` is the schema; assigning `i = 10` (and later `i = 20`) is the instance changing over time while the schema (that i is an integer) stays fixed.

Three schema levels (ANSI/SPARC 3-level architecture) — a classic GATE topic:

1. **Physical/Internal Level** — how data is *actually* stored on disk (file structures, indexes, storage details). Lowest level.
2. **Logical/Conceptual Level** — what data is stored and what relationships exist among data — describes the whole database structure for the whole community of users, hides physical storage detail.
3. **View/External Level** — describes only the part of the database that a *particular user group* needs to see (e.g., HR sees salary, others don't).

📌 **Data Independence** — the capacity to change the schema at one level without having to change the schema at the next higher level.
- **Physical Data Independence**: change internal/physical schema (e.g., add a new index, change file structure) **without** changing the conceptual/logical schema. (Easier to achieve.)
- **Logical Data Independence**: change conceptual/logical schema (e.g., add/remove an entity or attribute) **without** changing external schema/application programs. (Harder to achieve, because application code depends more directly on logical structure.)

🎯 **Trick:** Logical Data Independence is *harder* to achieve than Physical Data Independence — this exact comparison is a favourite one-liner GATE MCQ.

## 1.5 Database Languages
- **DDL (Data Definition Language)** — `CREATE, ALTER, DROP, TRUNCATE` — defines schema.
- **DML (Data Manipulation Language)** — `SELECT, INSERT, UPDATE, DELETE` — manipulates data.
- **DCL (Data Control Language)** — `GRANT, REVOKE` — controls access rights.
- **TCL (Transaction Control Language)** — `COMMIT, ROLLBACK, SAVEPOINT` — manages transactions.

## 1.6 Database Users / DBA
- **DBA (Database Administrator)** — has central control over data & programs, decides schema, grants authorization, monitors performance.
- Naive/parametric users, application programmers, sophisticated users (use query language directly), casual users.

---

### 📦 80/20 Quick Revision — Chapter 1
- Data (raw) → Information (processed, meaningful).
- DBMS solves: Redundancy, Access difficulty, Isolation, Integrity, Atomicity, Concurrency, Security (File system fails at these).
- **Schema = structure (rarely changes) ; Instance = data snapshot (changes constantly).**
- 3 levels: **Physical (internal) → Logical (conceptual) → View (external)**.
- **Physical Data Independence** (easy) vs **Logical Data Independence** (hard).
- DDL–structure, DML–data ops, DCL–permissions, TCL–transaction control.

---

# Chapter 2: Transactions & ACID Properties ⭐

## 2.1 What is a Transaction?
📌 A **transaction** is a single logical unit of work made up of one or more operations (read/write) on the database, which **must be executed as a whole** — either all operations succeed, or none do.

Classic example: **Fund Transfer** from account A to account B:
```
read(A);
A = A - 500;
write(A);
read(B);
B = B + 500;
write(B);
```
If the system crashes right after `write(A)` but before `write(B)`, ₹500 has vanished from the system — the database becomes **inconsistent**. This is exactly the kind of failure ACID properties are designed to prevent.

## 2.2 The Four ACID Properties 📌⭐

### A — Atomicity
"All or nothing." Either **all** instructions of the transaction execute, or **none** execute (as if the transaction never ran).
- Ensured by: **Transaction Control Manager / Recovery Control Manager** of the DBMS.
- Achieved using logs (undo/redo logging) — if a crash happens mid-way, the recovery manager **undoes** partial changes.

### C — Consistency
The database must move from **one consistent state to another consistent state**. All integrity constraints (e.g., total money in the bank before = total money after a transfer) must hold both before and after the transaction.
- Consistency is a joint responsibility of the **application/transaction logic** (programmer must write correct logic) and the DBMS enforcing constraints.

### I — Isolation
🎯 **Key lecture insight:** In the real world of high-concurrency systems (IRCTC, banks), we do **not** literally want isolation (i.e., we do not want only one transaction to run system-wide at a time — that would kill performance/throughput). What we actually want is: many transactions run **concurrently**, but it should **appear** to each transaction as though it is running **alone**, with no interference from others.

**Restaurant analogy (from the lecture):** A big restaurant seats 200 guests at once (high concurrency, high throughput) — but each guest should get exactly the order they placed, unaffected by what other guests ordered. Similarly, when you book a train ticket on IRCTC, you don't care how many other transactions are running simultaneously — you just want *your* ticket, correctly, in standard time.

📌 A transaction should execute *as if* it is in isolation from other transactions, **even though many transactions execute concurrently.**
- Ensured by: **Concurrency Control Manager**.

### D — Durability
Once a transaction **commits**, its effects must **permanently persist** even in the event of a system crash/power failure.
- **Bank analogy:** All your money today is digital — if it weren't durable, a bank could say "our database crashed, sorry" and everyone's balance resets to zero. Durability is the guarantee that never happens once a transaction commits.
- Ensured by: non-volatile storage + **write-ahead logging (WAL)**, checkpoints, and the recovery manager.

🎯 **Mnemonic: ACID** — **A**tomic (all-or-none), **C**onsistent (valid state→valid state), **I**solated (feels alone), **D**urable (survives crash).

## 2.3 Transaction States
```
Active → Partially Committed → Committed
   |
   └──────► Failed ────► Aborted (→ can be Restarted or Killed)
```
- **Active** — initial state, executing.
- **Partially Committed** — after final statement executes, before permanent storage confirmed.
- **Committed** — successful completion; permanent (durability).
- **Failed** — cannot proceed normally (hardware/logical error).
- **Aborted** — rolled back, DB restored to state before transaction began.

## 2.4 Operations
`read(X)` / `write(X)` — data ops. `commit` — makes permanent. `abort`/`rollback` — undoes all changes.

---

### 📦 80/20 Quick Revision — Chapter 2
- Transaction = logical unit of work; must satisfy **ACID**.
- **A**tomicity → Recovery/Transaction Control Manager; **C**onsistency → valid→valid state; **I**solation → looks alone even while concurrent (Concurrency Control Manager); **D**urability → survives crash once committed.
- States: **Active → Partially Committed → Committed** (happy path); **Active → Failed → Aborted** (unhappy path).
- 🎯 Real systems *want* concurrency, not literal isolation — isolation is the *illusion* of solitary execution.

---

# Chapter 3: Schedules, Serializability & Recoverability ⭐⭐ (Very high GATE weightage — numericals guaranteed)

## 3.1 What is a Schedule?
📌 A **schedule** is a chronological sequence of execution of instructions (read/write/commit) belonging to one or more transactions, preserving the order of operations within each individual transaction.

- **Serial Schedule**: transactions execute one completely after another, no interleaving (e.g., T1 fully, then T2 fully). Always consistent, but **no concurrency → poor performance**.
- **Concurrent (Non-serial) Schedule**: operations of different transactions are interleaved. Better performance, but risk of inconsistency.

**Goal of Concurrency Control:** allow interleaved (concurrent) execution while still guaranteeing the same *effect* as some serial schedule.

## 3.2 Serializability
📌 A schedule is **serializable** if its effect on the database is equivalent to the effect of *some* serial schedule of the same transactions. Serializability is the correctness criterion for concurrent schedules.

There are two types:

### (a) Conflict Serializability 🎯
Two operations are said to **conflict** if:
1. They belong to **different transactions**, AND
2. They operate on the **same data item**, AND
3. **At least one of them is a `write`** operation.

(So: Read-Read never conflicts; Read-Write / Write-Read / Write-Write conflict.)

**Method to check (Swapping Method):** A schedule is conflict serializable if we can convert it into a serial schedule by swapping only **non-conflicting** (adjacent, independent) operations.

**Method to check (Precedence Graph / Serialization Graph):**
1. Draw one node per transaction.
2. Draw an edge Ti → Tj if any operation of Ti conflicts with, and occurs **before**, an operation of Tj on the same data item.
3. **If the graph has NO cycle → schedule is conflict serializable.** The topological sort(s) of the graph give the equivalent serial order(s).
4. **If there is a cycle → NOT conflict serializable.**

🎯 **Trick:** If asked "how many equivalent serial schedules exist" — count the number of valid **topological orderings** of the precedence graph.

### (b) View Serializability
A more general (weaker/broader) notion than conflict serializability. Schedule S1 and S2 are **view equivalent** if for every data item Q:
1. **Initial Read:** if Ti reads the initial value of Q in S1, Ti must also read the initial value of Q in S2.
2. **Update Read Chain:** if Ti reads the value of Q that was written by Tj in S1, the same must hold in S2.
3. **Final Write:** the transaction that performs the **final write** on Q must be the same in both schedules.

📌 Every **conflict serializable** schedule is **also view serializable**, but NOT vice versa (view serializability is a superset).

🎯 **Special case — Blind Writes:** A schedule containing **blind writes** (a write operation on an item without a preceding read of that same item, by the same transaction) can be view serializable **without** being conflict serializable. This is the classic GATE trap: if you see a schedule with blind writes and a cycle in the precedence graph, don't immediately say "not serializable" — check view serializability separately.

## 3.3 Recoverability
This deals with a different issue: what happens to **commit dependency** across transactions when one of them fails/aborts.

- **Recoverable Schedule**: If Tj reads a value written by Ti, then Ti must **commit before** Tj commits. (I.e., you never permanently commit based on data from a transaction that might still be rolled back.)
- **Non-recoverable Schedule**: Tj commits before Ti commits, even though Tj read a value written by Ti — if Ti later aborts, Tj's commit is now based on data that never really existed. **Very dangerous — must be avoided.**
- **Cascadeless (Avoids Cascading Rollback) Schedule**: A stricter subclass of recoverable — Tj can read a value written by Ti **only after** Ti has already committed. This avoids a chain reaction (cascading rollback) where the abort of Ti forces Tj, Tk, ... to also abort.
- **Strict Schedule**: Even stricter — Tj cannot even **read or write** a data item that was previously written by Ti until Ti commits or aborts. This is what real DBMSs typically implement (via Strict 2PL) because it simplifies recovery (pure undo, no need for cascading considerations at all).

🎯 **Hierarchy (memorize this exact nesting — a favourite MCQ):**
```
Strict  ⊂  Cascadeless  ⊂  Recoverable  ⊂  All Schedules
```
Every Strict schedule is Cascadeless, every Cascadeless is Recoverable, but the reverse implications don't hold.

## 3.4 Worked Example — Conflict Serializability
Schedule:
```
T1: R(A)  W(A)           R(B)  W(B)
T2:            R(A) W(A)
```
Suppose actual order: T1:R(A), T1:W(A), T2:R(A), T2:W(A), T1:R(B), T1:W(B)
- Conflicting pairs on A: T1:W(A) before T2:R(A) → edge T1→T2. T1:W(A) before T2:W(A) → edge T1→T2 (same direction, no new info).
- No conflict on B (only T1 touches B).
- Precedence graph: T1 → T2 only. **No cycle → Conflict Serializable**, equivalent serial order: T1, T2.

---

### 📦 80/20 Quick Revision — Chapter 3
- **Schedule** = interleaved sequence of transaction operations; **Serial** = no interleaving; **Serializable** = equivalent in effect to some serial schedule.
- **Conflict**: same data item + different transactions + at least one write.
- **Conflict Serializable** ⇔ Precedence graph has **no cycle**. No. of topological sorts = no. of equivalent serial schedules.
- **View Serializable** ⊇ Conflict Serializable (broader). Check via Initial Read / Update-Read-Chain / Final Write rules.
- 🎯 **Blind writes → can make schedule view-serializable but NOT conflict-serializable.**
- **Recoverability hierarchy: Strict ⊂ Cascadeless ⊂ Recoverable.**
  - Recoverable: Ti commits before Tj commits (if Tj read from Ti).
  - Cascadeless: Tj reads from Ti only after Ti **commits**.
  - Strict: Tj can't even read/write an item after Ti writes it, until Ti commits/aborts.

---

# Chapter 4: Concurrency Control Protocols ⭐⭐

Concurrency control protocols are the mechanisms actually used by a DBMS to enforce serializability while allowing as much concurrency as possible.

## 4.1 Lock-Based Protocols

**Basic idea:** Before operating on a data item, a transaction must acquire a **lock** on it → guarantees **mutual exclusion**. But locking alone does **not** guarantee conflict serializability (it just prevents literal clashes) — the *pattern* in which locks are acquired/released matters (see 2PL below).

Two lock modes:
| Mode | Symbol | Allows | Compatible with |
|---|---|---|---|
| **Shared (Read) Lock** | S | Only Read | Other Shared locks (S–S compatible) |
| **Exclusive (Write) Lock** | X | Read + Write | Nothing else (X is compatible with nothing) |

**Compatibility Matrix:**
```
        S      X
  S    Yes    No
  X    No     No
```

🎯 Trick: More time a lock is held → less concurrency. The eternal trade-off in this whole chapter is **Concurrency vs Consistency**.

### Two-Phase Locking (2PL) ⭐⭐⭐ (extremely high yield)
📌 Every transaction is divided into exactly two phases:
1. **Growing Phase**: transaction may **acquire** locks, but **cannot release** any lock.
2. **Shrinking Phase**: transaction may **release** locks, but **cannot acquire** any new lock.

The point at which a transaction acquires its **last** lock is called the **Lock Point**.

📌 **Guarantee: Basic 2PL guarantees Conflict Serializability.** (It does NOT automatically guarantee freedom from deadlock, and does NOT automatically guarantee recoverability/avoid cascading rollback!)

**Variants of 2PL:**
- **Strict 2PL**: all **exclusive (X)** locks held by a transaction are released **only after commit/abort**. → Guarantees **cascadelessness** (avoids cascading rollback) in addition to conflict serializability. Most commonly implemented in real DBMSs.
- **Rigorous 2PL**: **all locks (both S and X)** are released only after commit/abort. → Guarantees the schedule is **Strict** (strongest recoverability guarantee) as well as conflict serializable.
- **Conservative (Static) 2PL**: transaction acquires **all the locks it will ever need before it starts executing** (in one shot). → Guarantees **freedom from deadlock**, but reduces concurrency (must know all data items in advance) and is impractical for many applications.

🎯 **Trick — remember by strictness:** `Basic 2PL < Strict 2PL < Rigorous 2PL` in terms of "how long locks are held" → the longer locks are held, the stronger the recovery guarantee, but the lower the concurrency.

### Lock Conversion (Upgrade/Downgrade)
- **Upgrade** (S → X): only allowed during the **Growing phase**.
- **Downgrade** (X → S): only allowed during the **Shrinking phase**.

### Deadlock in Locking
2PL (Basic/Strict/Rigorous) does **not** prevent deadlock — two transactions can each be waiting on a lock held by the other, forming a cycle in the **Wait-For Graph**.
- **Deadlock Detection**: periodically build a wait-for graph; a cycle ⇒ deadlock ⇒ abort one transaction (victim selection).
- **Deadlock Prevention** (via timestamps): 
  - **Wait-Die** (non-preemptive): an **older** transaction can wait for a **younger** one; a **younger** transaction requesting a lock held by an **older** one must **die** (abort, restart later with same timestamp).
  - **Wound-Wait** (preemptive): an **older** transaction **wounds** (forces abort of) a **younger** one holding the lock it needs; a **younger** transaction simply **waits** for an older one.
  
  🎯 Mnemonic: "**Old Waits, Young Dies**" for Wait-Die (older transaction waits; younger dies if it must wait for an older one). "**Old Wounds, Young Waits**" for Wound-Wait.

## 4.2 Graph-Based (Tree) Protocols
Requires data items to be organized as a **tree**; a transaction can lock a data item only if it already holds a lock on its **parent** (locks acquired top-down, released any time, but never re-acquired once released). Guarantees conflict serializability **and** deadlock freedom, but locks must be acquired in a specific order and released early, reducing flexibility.

## 4.3 Timestamp Ordering Protocol (TO)
📌 Every transaction Ti is assigned a unique **timestamp TS(Ti)** at the moment it enters the system — reflects the order in which transactions arrived. Each data item Q maintains:
- **W-timestamp(Q)** — largest timestamp of any transaction that successfully wrote Q.
- **R-timestamp(Q)** — largest timestamp of any transaction that successfully read Q.

**Basic Timestamp Ordering Rules:**
- For `read(Q)` by Ti: if `TS(Ti) < W-timestamp(Q)` → Ti is trying to read a value that was already overwritten by a "future" (later) transaction → **reject, rollback Ti**. Otherwise, allow the read and set `R-timestamp(Q) = max(R-timestamp(Q), TS(Ti))`.
- For `write(Q)` by Ti: if `TS(Ti) < R-timestamp(Q)` OR `TS(Ti) < W-timestamp(Q)` → some transaction with a later timestamp has already read or written Q → **reject, rollback Ti**. Otherwise, execute the write and set `W-timestamp(Q) = TS(Ti)`.

📌 **Guarantee:** Basic Timestamp Ordering guarantees **Conflict Serializability**, and specifically produces a schedule equivalent to the serial order **by increasing timestamp value**. It is also automatically **deadlock-free** (no transaction ever waits — it's either allowed or rolled back immediately).
⚠️ Basic TO does **NOT** guarantee recoverability by default.

### Thomas' Write Rule (modification of TO for writes only)
🎯 Relaxes the basic TO write rule: if `TS(Ti) < W-timestamp(Q)` (i.e., a later transaction already wrote a newer value), instead of rejecting Ti's write, we simply **ignore ("skip") Ti's obsolete write** — because it would've been immediately overwritten anyway. This is called **"obsolete write" rejection**, not rollback.
📌 **Effect:** Thomas' Write Rule allows **more schedules** than Basic TO — specifically it can generate schedules that are **View Serializable but not Conflict Serializable**. It gives up strict conflict-serializability guarantee in exchange for higher concurrency (fewer unnecessary rollbacks).

## 4.4 Relationship Between Protocols (Frequently Asked GATE Conceptual Set) 🎯⭐
- Every schedule allowed by **Basic Timestamp Ordering** is also allowed by **Thomas' Write Rule** (TWR is a superset/more liberal). ✅ TRUE
- Every schedule allowed by **Thomas' Write Rule** is NOT necessarily allowed by **Basic TO**. (TWR allows view-serializable-but-not-conflict-serializable schedules that basic TO would reject.) ❌ FALSE (reverse doesn't hold)
- 2PL and Timestamp Ordering are **independent** mechanisms — a schedule allowed under 2PL is not necessarily allowed under TO and vice versa; they use entirely different logic (locks vs. timestamps). Some schedules may be allowed by both, some by only one, some by neither.
- Every conflict-serializable schedule allowed under **2PL** is also allowed by **Basic Timestamp Ordering**? — **FALSE**, they can allow genuinely different sets of conflict serializable schedules (2PL is based on lock ordering/blocking; TO is based on comparing timestamps — the sets overlap but neither contains the other in general).

**Diagram to remember (concept, "circle of view serializability"):**
```
              ┌───────────── View Serializable ─────────────┐
              │        ┌──── Conflict Serializable ────┐    │
              │        │      2PL ⊂ this,  Basic TO ⊂ this │    │
              │        └────────────────────────────────┘    │
              │              Thomas Write Rule reaches here   │
              └────────────────────────────────────────────────┘
```

## 4.5 Multiple Granularity & Multi-version Concurrency Control (brief, lower weightage)
- **Multiple Granularity Locking**: locks can be taken at different levels (database → table → page → record) using special **intention locks** (IS, IX, SIX) to make locking efficient at various sizes.
- **MVCC (Multiversion Concurrency Control)**: instead of blocking readers, keep multiple versions of a data item so that reads never block writes and vice versa (used heavily in modern DBs like PostgreSQL).

---

### 📦 80/20 Quick Revision — Chapter 4
- Locks: **S (read-only), X (read+write)**; S-S compatible, everything else incompatible.
- **2PL** = Growing phase (acquire only) + Shrinking phase (release only) → guarantees **conflict serializability only**.
- **Strict 2PL**: release X-locks only after commit/abort → + cascadelessness.
- **Rigorous 2PL**: release ALL locks only after commit/abort → + strict schedule (strongest recovery).
- **Conservative 2PL**: acquire all locks upfront → + deadlock-free.
- Upgrade (S→X) only in growing phase; downgrade (X→S) only in shrinking phase.
- Deadlock prevention: 🎯 **Wait-Die = "Old Waits, Young Dies"**; **Wound-Wait = "Old Wounds, Young Waits."**
- **Basic Timestamp Ordering**: reject/rollback if a "too-late" read or write is attempted → guarantees conflict serializability + deadlock-free, but NOT automatically recoverable.
- **Thomas Write Rule**: ignore obsolete writes instead of rejecting → allows MORE schedules (up to view-serializable) but conflict-serializability guarantee is lost.
- 🎯 TO vs TWR vs 2PL: **TWR ⊇ Basic TO** (every basic-TO-schedule is TWR-allowed, not vice versa). **2PL and TO sets are independent of each other** — neither contains the other in general.

---

# Chapter 5: ER Model (Entity-Relationship Model) ⭐⭐

📌 The **ER Model**, introduced by **Peter Chen in 1976**, is a **non-technical, conceptual-level design method** based on the perception of the real world, used to design a database schema before implementation. Because it's non-technical, even non-technical stakeholders/clients can understand it, and it's easy to convert to the relational (table) model — that's precisely why it became so popular.

## 5.1 Entity, Entity Set
📌 **Entity** = a "thing" or "object" in the real world that is **distinguishable from all other objects**, based on the values of the attributes it possesses.

**Uniqueness analogy (ant colony, from the lecture):** Imagine thousands of identical-looking ants; a photograph alone can't guarantee identification (a contract killer shown a photo still can't be 100% sure "which ant is which" in a crowd) — but if each ant carried some **distinguishing characteristic**, we could identify it uniquely. That distinguishing capability — a value (or set of values) that lets you *pick this one out of the group* — is exactly what makes something usable as an entity identifier. This is why unique identification matters so much: **you store data in a DB so that later you can retrieve exactly the row you want** ("give me the row where name = Smith" or "salary = $65,000") — that requires some attribute-based uniqueness.

**Types of Entities:**
- **Tangible Entity** — physically exists in the real world (e.g., a **bank locker** — you can physically go, unlock it, and touch what's inside).
- **Intangible Entity** — logically exists but has **no physical existence** (e.g., a **bank account** — your ₹X,Y,Z doesn't physically sit anywhere; it's represented via IFSC code, account number, chequebook — purely a logical/representative construct). Another example: *this very course video* — logically it exists as hours of effort, but you can't "hold" it in your hand.

📌 **Entity Set** = a collection of similar type of entities (that share the same attributes/structure). In the **Relational Model**, an Entity Set = a **Table**; a single Entity = a single **Row (Tuple)**.

🎯 **Trick — Entity vs Entity Set, Instance vs Schema:** An **Entity is an Instance** (actual data — a row value), NOT part of the schema. That's why **individual entities/rows are never shown in an ER diagram** — an ER diagram represents the **schema** (structure) only, not instance data. Similarly, "how many students are there" is an instance-level question that an ER diagram cannot answer.

**Representation:** In an ER diagram, a **Rectangle** represents an Entity Set. Every rectangle becomes a separate table when converted to the relational model.

## 5.2 Attributes
📌 **Attribute** = a descriptive property possessed by every member of an entity set; the columns of a table. Represented as an **Oval/Ellipse**, connected to its Entity Set.

**Types of Attributes:**
| Type | Meaning | Example | ER symbol |
|---|---|---|---|
| **Simple / Atomic** | Cannot be divided further | Age, Roll No | plain oval |
| **Composite** | Can be divided into sub-parts | Name → (First, Last); Address → (City, State, Pin) | oval with sub-ovals |
| **Single-valued** | Only one value per entity | Age, Aadhar No | plain oval |
| **Multi-valued** | Can have more than one value | Phone Number(s), Email(s) | **double oval** |
| **Derived** | Can be computed/derived from another attribute | Age (from Date of Birth); Total experience | **dashed/dotted oval** |
| **Key Attribute** | Uniquely identifies an entity | Roll No, Aadhar No | underlined name |

🎯 In the lecture, **Age** was shown with a **dotted oval** to represent a derived attribute (derivable from Date-of-Birth), distinguishing it from ordinary single-valued attributes.

## 5.3 Relationship & Relationship Set
📌 **Relationship** = an association among **two or more** entities.
📌 **Relationship Set** = collection of similar relationships. Represented as a **Diamond**, connecting the participating entity sets.

**Degree of a relationship** = number of entity sets participating:
- **Unary/Recursive** (degree 1) — an entity set relates to itself. E.g., `Employee — Manages → Employee` (a manager is also an employee).
- **Binary** (degree 2) — most common, e.g., `Student — Enrolls → Course`.
- **Ternary** (degree 3) — e.g., `Supplier — Supplies → Part` combined with `Project` (Supplier-Part-Project ternary relationship).

## 5.4 Cardinality / Mapping Constraints ⭐
Describes the **maximum** number of entities to which another entity can be associated via a relationship:
- **One-to-One (1:1)**
- **One-to-Many (1:N)**
- **Many-to-One (N:1)**
- **Many-to-Many (M:N)**

**Notation:** Represented using an arrow (→) on the "one" side, or explicit numbers (min, max) on each edge. 🎯 If **no cardinality is written at all** on an edge, treat it as **Many** by default (i.e., unconstrained/plural) — the lecture stresses this default assumption, because otherwise students get confused when a diagram is drawn without arrows.

## 5.5 Participation Constraints (Min-Max Cardinality) ⭐
Two numbers per entity set in a relationship: **(min, max)**.
- **Total Participation** (represented by a **double line**): Minimum cardinality ≥ 1 → **every** entity in the entity set *must* participate in at least one relationship instance.
- **Partial Participation** (represented by a **single line**): Minimum cardinality = 0 → **some** entities of the set may not participate at all.

**Worked example from the lecture (Engineer–Project, relationship "Works"):**
- Every project needs at least 6 engineers (min=6) and at most 100 (max=100) → from the **Project side**, this is **Total Participation** (min ≥ 1, no project can exist with zero engineers).
- An engineer may be on **no project at all** ("on the bench" — a common CS-industry term for an idle employee) up to a max of 3 projects → from the **Engineer side**, min = 0 → **Partial Participation**.

🎯 **Trick to remember direction:** the participation constraint (min, max) written **near an entity set** describes **how many times that entity (of that set) participates**, and you read it by asking: "for one instance of the *other* side, how many of *this* entity are required/allowed?"

## 5.6 Keys in ER Model
- **Super Key**: a set of attributes that uniquely identifies an entity.
- **Candidate Key**: minimal super key (no unnecessary attribute).
- **Primary Key**: the candidate key chosen by the designer to uniquely identify entities; underlined in ER diagram.

(Full depth on keys is in Chapter 6.)

## 5.7 Weak Entity Set ⭐
📌 A **Weak Entity Set** is an entity set that **does not have a primary key of its own** — it depends on another entity set (the **Owner/Identifying/Strong entity**) for its unique identification.
- The weak entity has only a **Partial/Discriminator Key** (unique only *within* the group belonging to one owner, not unique globally).
- Its true unique identity = **Primary key of owner entity + its own partial key**.
- **Total participation** of the weak entity in the identifying relationship is **mandatory** (a weak entity cannot exist without its owner).

**Notation:** Weak entity set = **double rectangle**; identifying relationship = **double diamond**; partial/discriminator key = **dashed underline**.

**Classic Example:** `Loan` (strong entity with Loan-Number as PK) and `Payment` (weak entity — Payment-Number is unique only per Loan, not across the whole bank). Full PK of Payment = (Loan-Number, Payment-Number).

## 5.8 Generalization, Specialization & Aggregation
- **Specialization**: Top-down process — start with a higher-level (generic) entity set and split it into lower-level, more specific entity sets (e.g., `Employee` → `Manager`, `Engineer`, `Clerk`).
- **Generalization**: Bottom-up process — combine several entity sets sharing common attributes into a single higher-level, generalized entity set (reverse of specialization).
- **Constraints on Specialization/Generalization:**
  - **Disjoint vs Overlapping** — can an entity belong to more than one sub-class simultaneously? Disjoint = No; Overlapping = Yes.
  - **Total vs Partial** — must every entity of the super-class belong to *some* sub-class? Total = Yes; Partial = No.
- **Aggregation**: Treats a **relationship set** as a higher-level abstraction, allowing it to participate in another relationship — used when a relationship itself needs to relate to a third entity set (e.g., `(Employee–Works_On–Project)` as a whole participates in `Manages` with `Manager`).

## 5.9 ER-to-Relational Mapping Rules ⭐ (very important — bridges ER Model → Actual Tables)
1. **Strong Entity Set** → a separate table, with all simple/single-valued attributes as columns; primary key underlined.
2. **Weak Entity Set** → a separate table; its primary key = (owner's primary key + its own partial/discriminator key); the owner's key acts as a **foreign key**.
3. **Composite Attribute** → only its leaf-level simple components become columns (the composite attribute itself is not stored directly).
4. **Multi-valued Attribute** → **cannot be a plain column**; requires its **own separate table**, containing (primary key of owner entity + the multi-valued attribute), with the two together forming a composite key.
5. **Relationship Mapping (binary):**
   - **Many-to-Many**: 🎯 must create a **new, separate table** for the relationship, whose primary key = **combination of the primary keys of both participating entities** (each acting as a foreign key).
   - **One-to-Many / Many-to-One**: **no separate table required** — simply place the primary key of the "one" side as a **foreign key** in the table of the "many" side.
   - **One-to-One**: no separate table required — place the primary key of either entity as a foreign key in the other's table (commonly on the side with total/mandatory participation).
6. Every relationship's own descriptive attributes (if any) get added as columns to the relationship's table (or absorbed as a foreign-key-side column for 1:1/1:N cases).

🎯 GATE PYQ pattern check (from the lecture): *"Given R is a Many-to-One relationship from E1 to E2, and E1's cardinality is greater than E2's — which of the following about R is true?"* — Solving this requires you to carefully track: which side is "Many," which side is "One," and whether participation is total or partial for both, then reason about how the relationship maps to tables. This is a very common style of ER-based GATE question — **always draw a small diagram and re-derive the direction of the arrow before answering.**

---

### 📦 80/20 Quick Revision — Chapter 5
- ER Model (Peter Chen, 1976) = conceptual, non-technical database design tool.
- **Entity = row/instance (not shown in ER diagram) ; Entity Set = Table = Rectangle.**
- Attribute = Column = Oval. Types: Simple, **Composite** (splits further), **Multi-valued** (double oval), **Derived** (dashed oval), Key (underlined).
- Relationship = Diamond; **Degree** = unary/binary/ternary.
- **Cardinality**: 1:1, 1:N, N:1, M:N — 🎯 no arrow written = assume Many.
- **Participation**: Total (double line, min≥1, mandatory) vs Partial (single line, min=0, optional).
- **Weak Entity** (double rectangle) has NO own primary key → identified by **Owner's PK + Partial/Discriminator key** → total participation mandatory in identifying relationship (double diamond).
- **Specialization** = top-down split; **Generalization** = bottom-up merge; constraints = Disjoint/Overlapping, Total/Partial.
- **Mapping to tables:** Strong entity → own table. Weak entity → table with composite PK (owner PK + partial key). Composite attribute → only leaves stored. Multi-valued attribute → **separate table**. **M:N relationship → separate table (PK = combined FKs)**; 1:N / 1:1 → **no separate table**, just FK placement.

---

# Chapter 6: Relational Model & Keys ⭐⭐

## 6.1 Basic Terminology
- **Relation** = Table. **Tuple** = Row. **Attribute** = Column. **Domain** = set of allowable/permissible values for an attribute. **Degree** = number of attributes (columns). **Cardinality** = number of tuples (rows).

## 6.2 Types of Keys ⭐ (extremely common MCQ/GATE topic)

1. **Super Key** — any set of one or more attributes which, taken together, uniquely identifies a tuple in a relation. (A super key can have *extra, unnecessary* attributes.)
2. **Candidate Key** — a **minimal** super key — no proper subset of it is also a super key (removing any single attribute breaks uniqueness). A relation can have **multiple candidate keys**.
3. **Primary Key** — the candidate key **chosen by the database designer** to be the principal means of identifying tuples. Cannot contain NULL values (Entity Integrity Constraint).
4. **Alternate Key(s)** — candidate key(s) that were **not** chosen as the primary key.
5. **Foreign Key** — an attribute (or set of attributes) in one relation that **references the primary key** of another (or the same) relation, establishing a link between the two. Enforces **Referential Integrity**.
6. **Composite Key** — a candidate/primary key made up of **two or more attributes** together (neither attribute alone is sufficient).

🎯 **Formula-based trick for finding candidate keys via attribute closure (used constantly in Normalization/FD too):**
- **Attribute present only on the LHS of every FD, never on the RHS** → this attribute **must** be part of every candidate key.
- **Attribute present only on the RHS, never on the LHS of any FD** → this attribute **cannot** be part of any candidate key.
- Any attribute that never appears in any FD at all → it must also be part of every candidate key (since nothing else can ever derive it).

## 6.3 Integrity Constraints
- **Entity Integrity Constraint**: No attribute of the Primary Key can be NULL.
- **Referential Integrity Constraint**: A foreign key value must either be NULL, or match an existing primary key value in the referenced relation — you cannot have a "dangling" foreign key pointing nowhere.
- **Domain Constraint**: Value of each attribute must be within its defined domain (data type/range).
- **Key Constraint**: no two tuples can have the same value for the primary/candidate key.

## 6.4 Constraints on FK deletion/update (Referential Actions)
`ON DELETE / ON UPDATE`: `CASCADE` (propagate the change/delete to child rows), `SET NULL`, `SET DEFAULT`, `RESTRICT`/`NO ACTION` (disallow the operation if it would break referential integrity).

---

### 📦 80/20 Quick Revision — Chapter 6
- **Super Key** (can have extra attrs) ⊇ **Candidate Key** (minimal) → one is chosen as **Primary Key**; the rest are **Alternate Keys**.
- **Foreign Key** = reference to another table's PK → enforces **Referential Integrity**.
- **Composite Key** = key made of 2+ attributes together.
- 🎯 LHS-only attribute across all FDs → must be in every candidate key. RHS-only attribute → never in any candidate key.
- Entity Integrity: PK ≠ NULL. Referential Integrity: FK = NULL or must match existing PK.

---

# Chapter 7: Functional Dependencies (FD) ⭐⭐⭐ (Numerical goldmine)

## 7.1 Definition
📌 A **Functional Dependency** `X → Y` means: the value of attribute set **X uniquely determines** the value of attribute set **Y**. (For every pair of tuples, if they agree on X, they must agree on Y.) X is called the **determinant**.

## 7.2 Armstrong's Axioms (Inference Rules) — sound & complete 📌
1. **Reflexivity**: If Y ⊆ X, then X → Y. (Trivial FD.)
2. **Augmentation**: If X → Y, then XZ → YZ for any Z.
3. **Transitivity**: If X → Y and Y → Z, then X → Z.

**Derived (secondary) rules — save time in numericals:**
4. **Union**: If X → Y and X → Z, then X → YZ.
5. **Decomposition**: If X → YZ, then X → Y and X → Z.
6. **Pseudo-transitivity**: If X → Y and WY → Z, then WX → Z.

## 7.3 Closure of Attribute Set (X⁺) 🎯⭐ — THE most important numerical tool
📌 **X⁺ (closure of X)** = the set of **all** attributes that can be functionally determined by X, using the given FDs.

**Algorithm:**
1. Start: `result = X`.
2. Repeat: for each FD `A → B` in the FD set, if `A ⊆ result`, then add B to `result`.
3. Stop when no more attributes can be added.

**Use of closure:**
- If `X⁺` = **all attributes of the relation**, then X is a **Super Key**.
- If X is a super key AND no subset of X has this property, X is a **Candidate Key**.

## 7.4 Finding ALL Candidate Keys — Systematic Method 🎯
1. Classify every attribute as: **Only-LHS** (call this set L), **Only-RHS** (call this set R), **Both LHS & RHS** (call this set M — "middle"), **Neither** (call this N).
2. Every candidate key **must** contain **L ∪ N** (mandatory attributes).
3. Compute `(L ∪ N)⁺`. If it equals all attributes → **L ∪ N is the only candidate key**.
4. Otherwise, try adding subsets of M (one at a time, then combinations) to `(L∪N)` and compute closures until you find all **minimal** sets whose closure = all attributes.

## 7.5 Equivalence of FD Sets & Canonical Cover (Minimal Cover)
Two FD sets F and G are **equivalent** if F⁺ = G⁺ (i.e., F logically implies every FD in G, and vice versa).

📌 **Canonical Cover (Fc)** = a minimal, equivalent set of FDs with:
1. No FD has any **extraneous (redundant) attribute** on its LHS.
2. No FD in the set is **redundant** (derivable from the others).
3. Every LHS is unique (single FD per determinant; combine RHS attributes if determinants repeat).

**Steps to find canonical cover:**
1. Convert all FDs to **singleton RHS** (split X→YZ into X→Y and X→Z) using decomposition.
2. Remove **extraneous LHS attributes**: for each FD X→A, for each attribute B in X, check if `(X-B)⁺` (computed using the whole FD set) still contains A; if yes, B is extraneous — remove it.
3. Remove **redundant FDs**: for each FD X→A, check if A ∈ X⁺ computed using the *remaining* FDs (without this one); if yes, this FD is redundant — remove it.
4. Combine FDs with the same LHS.

## 7.6 Worked Numerical Example
Given R(A,B,C,D,E) with FDs: `A→BC`, `CD→E`, `B→D`, `E→A`.
- Find candidate keys.
- Classify: LHS-only appears: A (yes, also RHS via E→A actually A is RHS too) — let's just compute directly:
  - Attributes appearing on RHS: B,C (from A→BC), E (from CD→E), D (from B→D), A (from E→A). So every attribute appears on some RHS at least once here → check via closures directly instead of the L/R/M/N shortcut in this particular case.
  - Try `A⁺`: start {A} → apply A→BC: {A,B,C} → apply B→D: {A,B,C,D} → apply CD→E: {A,B,C,D,E} = **ALL attributes!** So **A is a candidate key** (super key + minimal, since a single attribute has no smaller subset to check).
  - Check `E⁺`: {E} → E→A: {E,A} → A→BC: {E,A,B,C} → B→D: {E,A,B,C,D} = **ALL attributes!** So **E is also a candidate key.**
  - Any other single attribute won't reach all 5 (B⁺={B,D}, C⁺={C}, D⁺={D} — none complete). So Candidate Keys = **{A}** and **{E}**.

---

### 📦 80/20 Quick Revision — Chapter 7
- FD `X → Y`: X determines Y.
- **Armstrong's Axioms**: Reflexivity, Augmentation, Transitivity (primary); Union, Decomposition, Pseudo-transitivity (derived — save time).
- **Closure X⁺** = everything derivable from X. `X⁺ = all attributes` → X is super key.
- 🎯 Classify attributes: **Only-LHS + Never-appearing → mandatory in every candidate key**; **Only-RHS → never in any candidate key**.
- **Canonical Cover**: singleton RHS + no extraneous LHS attribute + no redundant FD + merge same LHS.
- Practice attribute closure repeatedly — it is reused in Normalization, Keys, and Lossless-Join checks.

---

# Chapter 8: Normalization ⭐⭐⭐ (Guaranteed GATE numerical, 2–3 marks)

## 8.1 Why Normalize?
📌 **Normalization** = the process of decomposing a relation into smaller relations to eliminate **redundancy** and the resulting **update, insertion, and deletion anomalies**, while preserving all original information.

**The Three Classic Anomalies:**
- **Update Anomaly**: same fact stored redundantly in multiple rows → updating it in one place but not others creates inconsistency.
- **Insertion Anomaly**: unable to insert a fact about one entity because data about another, unrelated entity is also mandatorily required in the same row (e.g., can't add a new course unless a student has enrolled in it, if course-info and enrollment-info live in the same table).
- **Deletion Anomaly**: deleting a row accidentally destroys/loses an unrelated fact (e.g., deleting the only student enrolled in a course deletes all information about that course too).

## 8.2 First Normal Form (1NF)
📌 A relation is in 1NF if every attribute holds only **atomic (indivisible) single values** — no multi-valued or composite attributes, no repeating groups.

## 8.3 Second Normal Form (2NF)
📌 A relation is in 2NF if it is in **1NF** AND has **no Partial Dependency** — i.e., no **non-prime attribute** (an attribute not part of any candidate key) is functionally dependent on **only a part** of a composite candidate key (it must depend on the *whole* key).
(2NF is only a meaningful/different condition when the candidate key is composite.)

## 8.4 Third Normal Form (3NF)
📌 A relation is in 3NF if it is in **2NF** AND has **no Transitive Dependency** of a non-prime attribute on the candidate key — i.e., for every FD `X → Y`, at least one of the following holds:
1. X is a **super key**, OR
2. Y is a **prime attribute** (part of some candidate key).

(This second clause — "Y is prime" — is the special leniency 3NF has over BCNF; it's what makes 3NF always achievable while preserving dependencies.)

## 8.5 Boyce-Codd Normal Form (BCNF) ⭐
📌 A relation is in BCNF if for **every** non-trivial FD `X → Y`, **X must be a super key** (no exception for prime attributes — stricter than 3NF).

🎯 **BCNF vs 3NF — the key exam distinction:**
- **BCNF ⊂ 3NF** (every relation in BCNF is automatically in 3NF, but not vice versa).
- 3NF allows a special case that BCNF forbids: an FD `X → Y` where X is **not** a super key, but Y **is prime** — 3NF tolerates this; BCNF does not.
- BCNF guarantees a fully redundancy-free (with respect to FDs) schema, but achieving BCNF is **not always possible while also preserving all functional dependencies** during decomposition. 3NF is always achievable **with both lossless join and dependency preservation** — this is why 3NF is often the practical target in real system design, while BCNF is the theoretical ideal.

## 8.6 Decomposition Properties ⭐⭐
When we split (decompose) relation R into R1 and R2, we want to check two properties:

### (a) Lossless (Non-additive) Join Decomposition 📌
A decomposition of R into R1, R2 is **lossless** if, when we **natural-join** R1 and R2 back together, we get back **exactly** the original relation R (no spurious/extra tuples, no lost information).

🎯 **Test (Chase-style condition):** Decomposition of R into R1 and R2 is lossless **if and only if**:
```
(R1 ∩ R2) → R1     OR     (R1 ∩ R2) → R2
```
(i.e., the common attribute(s) of R1 and R2 must form a **super key** for at least one of the two decomposed relations.)

### (b) Dependency Preserving Decomposition 📌
A decomposition preserves dependencies if the **union of the FDs that hold on each individual decomposed relation** is equivalent to (has the same closure as) the original set of FDs on R — i.e., you can check all original constraints **without needing to join tables back together**.

🎯 **Important combos to remember:**
- **BCNF decomposition** always guarantees **Lossless Join**, but does **NOT** always guarantee **Dependency Preservation**.
- **3NF decomposition** (via the standard synthesis algorithm using canonical cover) always guarantees **BOTH Lossless Join AND Dependency Preservation** — this is the single biggest practical reason 3NF is preferred over BCNF in many real-world designs.

## 8.7 Multivalued Dependency (MVD) and Fourth Normal Form (4NF)
📌 **Multivalued Dependency `X →→ Y`**: for a fixed value of X, there is a set of values of Y, **independent** of the values of all other attributes (Z) in the relation. MVDs arise from having **two or more independent multi-valued facts** about the same entity stuffed into a single table (causing needless repetition, even if the table is already in BCNF).

**Classic example:** A table `Employee(Emp, Skill, Language)` where an employee can have multiple skills AND multiple languages independently. Storing all combinations of (skill, language) pairs per employee creates massive redundancy — this is a MVD problem, not a plain FD problem.

📌 **4NF**: A relation is in 4NF if it is in **BCNF** AND has **no non-trivial multivalued dependency** other than ones where X is a super key. Fix: split the independent multivalued facts into **two separate tables**, each holding X with just one of the multivalued attributes.

## 8.8 Join Dependency and Fifth Normal Form (5NF)
📌 **Join Dependency**: a relation R satisfies join dependency `*(R1, R2, ..., Rn)` if R can be losslessly reconstructed by joining R1,...,Rn (a generalization of MVD to more than two projections).
📌 **5NF (Project-Join Normal Form, PJNF)**: a relation is in 5NF if it is in 4NF and every join dependency in it is implied by the candidate keys — i.e., it cannot be decomposed further without loss of information; there's no "extra" redundancy left to eliminate.

## 8.9 Normalization Ladder — Summary Table 🎯
| Normal Form | Removes | Extra Condition |
|---|---|---|
| 1NF | Non-atomic values | atomic attributes |
| 2NF | Partial dependency | 1NF + full dependency on whole key |
| 3NF | Transitive dependency (with prime exception) | 2NF + (X super key OR Y prime) |
| BCNF | Transitive dependency (no exception) | every determinant is a super key |
| 4NF | Multivalued dependency redundancy | BCNF + no non-trivial MVD (unless X is superkey) |
| 5NF | Join dependency redundancy | 4NF + every JD implied by candidate keys |

🎯 **Memory hierarchy: 1NF ⊃ 2NF ⊃ 3NF ⊃ BCNF ⊃ 4NF ⊃ 5NF** (each stricter form is a subset of the previous, less strict one).

---

### 📦 80/20 Quick Revision — Chapter 8
- Normalization removes **Update, Insertion, Deletion anomalies**.
- **1NF**: atomic values. **2NF**: 1NF + no partial dependency (whole-key dependency). **3NF**: 2NF + no transitive dependency **unless RHS is prime**. **BCNF**: every determinant must be a super key (no prime exception).
- 🎯 **BCNF ⊂ 3NF.**
- **Lossless Join Test:** common attributes of R1∩R2 must be a **super key** of R1 or R2.
- **Dependency Preservation:** original FDs derivable from union of FDs on decomposed relations.
- 🎯 **BCNF decomposition → always lossless, NOT always dependency-preserving.** **3NF decomposition (synthesis algo) → always BOTH lossless AND dependency-preserving.**
- **MVD `X→→Y`**: independent multivalued facts → fixed by **4NF** (split into separate tables).
- **5NF**: eliminates join-dependency redundancy; nothing further to decompose.
- Order: **1NF ⊃ 2NF ⊃ 3NF ⊃ BCNF ⊃ 4NF ⊃ 5NF**.

---

# Chapter 9: File Organization & Indexing ⭐⭐

## 9.1 File Organization Methods
- **Heap (Pile) File Organization**: records placed in the order they are inserted, no particular order → fast insertion (O(1) at the end), but slow searching (O(n) linear scan needed).
- **Sequential File Organization**: records stored **in sorted order** of a key field → fast searching (binary search, O(log n)) but slow, expensive insertion/deletion (may need to shift many records to maintain order).
- **Hash File Organization**: a hash function maps the key value directly to the address/bucket where the record is stored → very fast average-case access, O(1) ideally.
- **Clustered File Organization**: records with the same/similar value of a particular (usually non-key) attribute are stored physically close together on disk.

## 9.2 Indexing — Why?
📌 An **Index** is an auxiliary data structure that helps locate records **faster** than scanning the entire file, at the cost of extra storage space and index-maintenance overhead on every insert/update/delete.

An index consists of **(Search Key, Pointer)** pairs stored separately, typically much smaller than the actual data file, so it can often be scanned/searched faster (or even fit in main memory).

## 9.3 Types of Indexes ⭐

### (a) Primary Index (a.k.a. Clustering Index in some texts — careful with terminology!)
- Built on the **primary key** of a **sequentially ordered** data file.
- Two sub-types:
  - **Dense Index**: an index entry for **every single record** in the data file.
  - **Sparse Index**: an index entry for only **some** records (typically one per block/page) — you jump to the block, then linearly scan within that block.

### (b) Clustering Index
- Built on a **non-key, ordering attribute** when the data file is physically sorted by that non-key attribute (multiple records can share the same value, e.g., "Department" or "City").
- Always **sparse** in nature (one index entry per distinct value/block, not per record) since records with the same value are grouped together.

### (c) Secondary Index (Non-clustering Index)
- Built on an attribute of an **unordered** (or differently-ordered) file, or on a non-primary candidate key.
- Must always be **Dense** (an entry for every distinct search-key value is required, because you have no other way to locate scattered/unordered records).

🎯 **Trick table — Dense vs Sparse eligibility:**
| Index type | Can be Dense? | Can be Sparse? |
|---|---|---|
| Primary Index | ✅ | ✅ |
| Clustering Index | ❌ (rarely; conventionally sparse) | ✅ (typical) |
| Secondary Index | ✅ (mandatory) | ❌ (not possible) |

## 9.4 Multilevel Index
When even the (single-level) index itself becomes too large to fit in memory, build an **index on the index** — recursively — reducing the number of disk accesses needed. This idea directly leads into **B-Tree / B+ Tree** structures.

## 9.5 B-Tree and B+ Tree ⭐⭐ (Frequent numerical GATE topic)

### B-Tree
- A **balanced, multi-way search tree** where each node can have multiple keys and children.
- **Data pointers (actual record pointers) exist at ALL levels — internal nodes AND leaf nodes** — a key is stored **only once** in the whole tree.
- Because data can be found at internal nodes too, average search time can sometimes be less than reaching the leaf — but this makes range queries (sequential access) inefficient (no direct linked-list traversal across leaves).

### B+ Tree (far more commonly used in real DBMS and far more frequently asked in GATE)
- **All data pointers exist ONLY at the leaf level.**
- **Internal (non-leaf) nodes only store keys for navigation/routing** — they do not point to actual records; a key value may be **duplicated** (once for routing in an internal node, once again at the leaf).
- **All leaf nodes are linked together** in a sequential linked list — this makes **range queries and sequential (ordered) access extremely efficient** (just walk the leaf-level linked list), which is precisely why B+ Trees are preferred in practice over B-Trees.

**Order of a B+ Tree (`p`)**: Each internal node can have at most `p` children (pointers) and `p-1` keys, and at least `⌈p/2⌉` children (except the root). Leaf nodes hold at most `p-1` (key,pointer) pairs typically, plus one pointer to the next leaf.

🎯 **Standard GATE numerical pattern:** Given block size, key size, pointer size — compute the **order (p)** of the B+ Tree using:
```
p × (pointer size) + (p−1) × (key size) ≤ Block size
```
Then compute **height of the tree** for `n` records using `p` and the leaf capacity, and finally the **number of disk accesses** needed for a search (≈ height + 1).

## 9.6 Hashing ⭐

### Static Hashing
A fixed number of buckets; a hash function `h(key)` maps each key to one bucket.
- **Collision**: when two different keys hash to the same bucket/address.
- **Collision Resolution Techniques:**
  - **Open Addressing**: Linear Probing, Quadratic Probing, Double Hashing — find another slot within the same table.
  - **Chaining**: each bucket maintains a linked list of all records hashing to it.

**Worked idea from the lecture (roll numbers, mod hashing):** Given roll numbers 1, 11, 21, 31... and a hash function `h(key) = key mod 10` — all of these map to bucket 1, causing heavy collisions. In the **worst case** (all n keys collide into a single bucket, using chaining), searching for a key can take up to **O(n)** comparisons (e.g., "3000 comparisons in the worst case" if there are 3000 records all colliding) — this is the classic argument for why a *good* hash function (uniform distribution) matters enormously, and why static hashing's performance degrades badly if the number of records grows far beyond what the fixed bucket count was designed for.

### Dynamic Hashing (Extendible Hashing)
- Solves the "database growth/shrinkage" problem of static hashing by **dynamically growing/shrinking the number of buckets** as data grows/shrinks, using a **directory** of pointers whose size is `2^(global depth)`, and re-hashing/splitting only the affected bucket (not the whole file) when it overflows.
- Avoids full-file reorganization — much more scalable than static hashing for databases whose size changes unpredictably over time.

---

### 📦 80/20 Quick Revision — Chapter 9
- File org: **Heap** (fast insert, slow search) / **Sequential** (sorted, fast search, slow insert) / **Hash** (O(1) avg) / **Clustered**.
- Index = (search key, pointer) pairs, smaller & faster than full file scan.
- 🎯 **Primary Index**: on sorted PK — can be Dense or Sparse. **Clustering Index**: on sorted non-key attribute — typically Sparse. **Secondary Index**: on unordered/non-key attribute — must be **Dense** (mandatory).
- **B-Tree**: data pointers at all levels, key stored once. **B+ Tree**: data pointers ONLY at leaves, keys may repeat in internal nodes, **leaves linked → great for range queries** → industry favorite.
- B+ Tree order formula: `p·(pointer size) + (p−1)·(key size) ≤ block size`.
- **Static Hashing**: fixed buckets, collisions via chaining/open addressing; worst case O(n). **Dynamic/Extendible Hashing**: directory doubles/halves as needed, avoids full reorganization.

---

# Chapter 10: Relational Algebra ⭐⭐

📌 **Relational Algebra** is a **procedural** query language — it describes **how** to obtain a result step by step, using a set of fundamental operators on relations, each producing another relation as output (**closure property**).

## 10.1 Fundamental (Basic) Operations
| Operator | Symbol | Meaning |
|---|---|---|
| Select | σ (sigma) | filters **rows** based on a condition, `σ_condition(R)` |
| Project | π (pi) | selects specific **columns**, `π_col1,col2(R)`, automatically removes duplicate rows |
| Union | ∪ | rows in R1 or R2 (must be **union-compatible**: same no. of attributes, matching domains) |
| Set Difference | − | rows in R1 but NOT in R2 |
| Cartesian Product | × | combines **every** row of R1 with **every** row of R2 → result has `(rows R1 × rows R2)` tuples and `(cols R1 + cols R2)` attributes |
| Rename | ρ (rho) | renames a relation and/or its attributes |

## 10.2 Derived Operations (built from the fundamental ones, but heavily tested directly)
- **Intersection** (∩): `R1 ∩ R2 = R1 − (R1 − R2)`.
- **Join** (⋈):
  - **Theta Join** (`R1 ⋈₍θ₎ R2`): Cartesian Product followed by a Selection based on condition θ, i.e. `σ_θ(R1 × R2)`.
  - **Equi-Join**: a theta join where θ uses only equality (`=`) conditions.
  - **Natural Join** (`⋈`): an equi-join on **all common attribute names** between R1 and R2, with duplicate columns automatically removed from the result.
  - **Outer Join**: preserves unmatched tuples too (padded with NULLs) — **Left Outer**, **Right Outer**, **Full Outer**.
  - **Semi-Join**: `R1 ⋉ R2` returns only tuples of R1 that have at least one matching tuple in R2 (projected back onto R1's attributes only).
- **Division** (÷): `R1 ÷ R2` returns tuples of R1 that are associated with **every** tuple in R2 — the classic "find X that relates to ALL of Y" query (e.g., "find students who have taken ALL courses offered").

## 10.3 Worked Example
`Employee(Eid, Ename, Dept, Salary)`; find names of employees in the "Sales" department earning more than 50,000:
```
π_Ename ( σ_(Dept='Sales' AND Salary>50000) (Employee) )
```
Note the order: apply **Selection first**, then **Projection**, matching the standard convention (though algebraically π and σ can sometimes be reordered depending on the condition).

## 10.4 Key Points/Tricks
- 🎯 Cartesian Product row count = |R1| × |R2|; the number of columns = attributes(R1) + attributes(R2).
- 🎯 Projection **removes duplicate rows automatically** (relational algebra works on **sets**, not bags) — a very common trick question: "how many rows after projecting on a non-key column" — always check for duplicate elimination.
- 🎯 Natural Join is possible **only if** there's at least one common attribute name between the two relations with a compatible domain; if there are **no** common attributes, natural join degenerates into a Cartesian Product.
- Division is the algebra equivalent of a "for all" (universal quantification) query — remember it whenever the English question uses the word **"every"/"all"**.

---

### 📦 80/20 Quick Revision — Chapter 10
- Relational Algebra = **procedural** (says *how*).
- Fundamental ops: **σ (select–rows), π (project–columns, removes duplicates), ∪, −, ×, ρ**.
- Derived: **∩, ⋈ (theta/equi/natural/outer/semi), ÷ (division = "for all")**.
- Natural Join = Equi-join on common attributes + remove duplicate columns.
- 🎯 Division ↔ English word **"every"/"all"** in the query.

---

# Chapter 11: Relational Calculus ⭐

📌 **Relational Calculus** is a **non-procedural (declarative)** query language — it describes **what** result is wanted, not how to get it, using **predicate logic** (formulas with variables, quantifiers, and logical connectives).

## 11.1 Tuple Relational Calculus (TRC)
- Uses **tuple variables** ranging over rows of a relation.
- General form: `{ t | P(t) }` — read as "the set of all tuples t such that predicate P(t) is true."
- Example: "find names of employees earning > 50000" → `{ t.Ename | Employee(t) ∧ t.Salary > 50000 }`

## 11.2 Domain Relational Calculus (DRC)
- Uses **domain variables**, each ranging over the domain of a single attribute (rather than a whole tuple).
- General form: `{ <x1, x2, ..., xn> | P(x1, x2, ..., xn) }`.
- Example: `{ <name, salary> | ∃dept (Employee(name, dept, salary) ∧ salary > 50000) }`.

## 11.3 Quantifiers
- **Existential Quantifier (∃)**: "there exists at least one..." 
- **Universal Quantifier (∀)**: "for all..."
- 🎯 **De Morgan's-style Equivalence (frequently tested):** `∀x (P(x))` is logically equivalent to `¬∃x (¬P(x))` — "for all x, P holds" is the same as "there does NOT exist an x for which P fails." This conversion is critical because **many DBMS query-processing/optimization discussions and even SQL's `NOT EXISTS` pattern rely on rewriting universal quantification using double-negation with existential quantifiers** (since raw universal quantification cannot be evaluated efficiently/directly the same way).

## 11.4 Safety of Expressions
An expression in relational calculus must be **safe** — meaning it only refers to a finite set of values (drawn from the relations mentioned), so it always produces a finite result and doesn't require evaluating over an infinite domain (like "all integers not in a table").

## 11.5 Expressive Power — Very Important Conceptual Result 📌⭐
🎯 **Relational Algebra, Tuple Relational Calculus (safe), and Domain Relational Calculus (safe) are all equivalent in expressive power** — anything expressible in one can be expressed in the others (this is a foundational theoretical result, frequently the basis of "true/false" GATE statements).

---

### 📦 80/20 Quick Revision — Chapter 11
- Relational Calculus = **declarative** (says *what*, not *how*).
- **TRC**: variable ranges over **tuples** — `{t | P(t)}`.
- **DRC**: variable ranges over **domain values** — `{<x1,...,xn> | P(...)}`.
- Quantifiers: **∃** (exists), **∀** (for all). 🎯 `∀x P(x) ≡ ¬∃x ¬P(x)`.
- Expressions must be **safe** (finite result).
- 🎯 **Relational Algebra ≡ Safe TRC ≡ Safe DRC** in expressive power (classic GATE true/false fact).

---

# Chapter 12: SQL Quick Reference (Bonus)
*The lecture treats the "Query Part" (SQL commands) as a separate video, but both GATE and Coal India MT need working SQL knowledge, so here is a compact, practical reference.*

## 12.1 Core Commands
```sql
-- DDL
CREATE TABLE Employee (Eid INT PRIMARY KEY, Ename VARCHAR(50), Dept VARCHAR(20), Salary INT);
ALTER TABLE Employee ADD Email VARCHAR(50);
DROP TABLE Employee;

-- DML
INSERT INTO Employee VALUES (1, 'Ravi', 'Sales', 55000);
UPDATE Employee SET Salary = 60000 WHERE Eid = 1;
DELETE FROM Employee WHERE Eid = 1;

-- Query
SELECT Ename, Salary FROM Employee WHERE Dept = 'Sales' ORDER BY Salary DESC;
```

## 12.2 Aggregate Functions & Grouping
```sql
SELECT Dept, COUNT(*), AVG(Salary), MAX(Salary), MIN(Salary), SUM(Salary)
FROM Employee
GROUP BY Dept
HAVING COUNT(*) > 5;
```
🎯 **WHERE filters rows BEFORE grouping; HAVING filters groups AFTER aggregation.** (One of the most common conceptual MCQs.)

## 12.3 Joins in SQL
```sql
SELECT E.Ename, D.DeptName
FROM Employee E INNER JOIN Department D ON E.Dept = D.Did;

SELECT E.Ename, D.DeptName
FROM Employee E LEFT OUTER JOIN Department D ON E.Dept = D.Did;
```

## 12.4 Subqueries & Set Operators
```sql
SELECT Ename FROM Employee WHERE Salary > (SELECT AVG(Salary) FROM Employee);

SELECT Ename FROM Employee WHERE Dept IN (SELECT Did FROM Department WHERE Location='Delhi');

SELECT Ename FROM Employee
UNION
SELECT Cname FROM Customer;   -- UNION removes duplicates; UNION ALL keeps them
```

## 12.5 Constraints (SQL DDL level)
`PRIMARY KEY`, `FOREIGN KEY ... REFERENCES`, `UNIQUE`, `NOT NULL`, `CHECK`, `DEFAULT`.

## 12.6 Views
```sql
CREATE VIEW HighEarners AS
SELECT Ename, Salary FROM Employee WHERE Salary > 100000;
```
📌 A **View** is a virtual table based on the result of a query — does not store data itself (usually), always reflects the current data in underlying tables.

## 12.7 Common Conceptual MCQ Traps 🎯
- `NULL` is never equal to `NULL` — always use `IS NULL` / `IS NOT NULL`, never `= NULL`.
- `DELETE` (DML, can be rolled back, fires triggers, row-by-row) vs `TRUNCATE` (DDL-like, faster, resets identity, cannot usually be rolled back, removes all rows) vs `DROP` (removes the entire table structure).
- `COUNT(*)` counts all rows including NULLs; `COUNT(column)` ignores NULLs in that column.
- Order of logical query execution: `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY`.

---

### 📦 80/20 Quick Revision — Chapter 12
- DDL (structure) / DML (data) / DCL (permissions) / TCL (transactions).
- 🎯 **WHERE before grouping, HAVING after grouping.**
- **INNER JOIN** = only matches; **LEFT/RIGHT/FULL OUTER** = keep unmatched too (NULL-padded).
- **View** = virtual table from a query, no separate storage of its own data.
- 🎯 Execution order: **FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY**.
- `DELETE` (DML, rollback-able) vs `TRUNCATE` (removes all rows fast) vs `DROP` (removes table entirely).

---

# Chapter 13: Master 80/20 Revision Sheet (Night-Before-Exam Page)

**Write this single page in your own notebook — reading it should trigger recall of the whole subject.**

1. **DBMS beats File System at**: Redundancy, Access-difficulty, Isolation/Concurrency, Integrity, Atomicity, Security.
2. **Schema** = structure (stable) ; **Instance** = data snapshot (volatile). 3 Levels: **Physical → Logical → View**. **Logical Data Independence harder than Physical.**
3. **ACID**: Atomic (all-or-none, via Recovery Manager), Consistent (valid→valid state), Isolated (looks alone, via Concurrency Manager), Durable (survives crash post-commit).
4. **Transaction states**: Active → Partially Committed → Committed | Active → Failed → Aborted.
5. **Conflict**: different transactions + same data item + ≥1 write. **Conflict Serializable ⇔ Precedence graph acyclic.** **View Serializable ⊇ Conflict Serializable** (blind writes create the gap).
6. **Recoverability ladder: Strict ⊂ Cascadeless ⊂ Recoverable.**
7. **2PL**: Growing (acquire-only) + Shrinking (release-only) → guarantees conflict-serializability only. **Strict 2PL** (+cascadeless), **Rigorous 2PL** (+strict), **Conservative 2PL** (+deadlock-free, lock all upfront).
8. **Wait-Die** = Old Waits, Young Dies. **Wound-Wait** = Old Wounds, Young Waits.
9. **Basic Timestamp Ordering**: reject "too-late" reads/writes → conflict-serializable + deadlock-free, NOT auto-recoverable. **Thomas Write Rule**: skip obsolete writes instead of rejecting → allows more (up to view-serializable) schedules.
10. **ER Model** (Peter Chen, 1976): Entity=row(not in diagram)/Entity Set=Table=Rectangle; Attribute=Column=Oval (Simple/Composite/Multi-valued=double oval/Derived=dashed oval/Key=underlined); Relationship=Diamond. **Cardinality** (1:1,1:N,N:1,M:N — no arrow = assume Many). **Participation**: Total=double line(mandatory) vs Partial=single line(optional). **Weak Entity** (double rectangle) = owner PK + partial key, mandatory total participation, double diamond.
11. **ER→Table mapping**: Strong entity→own table; Weak entity→composite PK table; Composite attr→only leaves stored; Multivalued attr→**separate table**; **M:N relationship→separate table**; 1:N/1:1→**no separate table, just FK**.
12. **Keys**: Super Key ⊇ Candidate Key(minimal) → Primary Key chosen, rest = Alternate. Foreign Key → Referential Integrity. LHS-only attribute → in every candidate key; RHS-only → in none.
13. **FD & Closure**: `X⁺` = everything derivable. `X⁺=all attrs` → super key. **Armstrong's Axioms**: Reflexivity, Augmentation, Transitivity (+ derived: Union, Decomposition, Pseudo-transitivity). **Canonical Cover**: singleton RHS, no extraneous LHS attr, no redundant FD.
14. **Normalization ladder: 1NF⊃2NF⊃3NF⊃BCNF⊃4NF⊃5NF.** 1NF=atomic; 2NF=no partial dep; 3NF=no transitive dep **unless RHS prime**; BCNF=every determinant is superkey (no exception); 4NF=no non-trivial MVD; 5NF=no join-dependency redundancy.
15. **Lossless Join test**: `R1∩R2` must be superkey of R1 or R2. **BCNF decomposition→always lossless, not always dependency-preserving. 3NF (synthesis)→always both.**
16. **Indexing**: Primary Index (sorted PK, dense/sparse both possible); Clustering Index (sorted non-key attr, typically sparse); **Secondary Index (unordered, must be Dense).**
17. **B-Tree**: data pointers at all levels. **B+ Tree**: data pointers ONLY at leaves, leaves linked → best for range queries → industry standard. Order formula: `p·(ptr)+(p−1)·(key) ≤ block size`.
18. **Hashing**: Static (fixed buckets, collision via chaining/probing, worst case O(n)); Dynamic/Extendible (directory grows/shrinks, avoids full reorg).
19. **Relational Algebra** (procedural): σ(rows), π(cols, removes duplicates), ∪, −, ×, ρ, ⋈(joins), ÷(="for all"/"every").
20. **Relational Calculus** (declarative): TRC `{t|P(t)}` tuple vars; DRC `{<x1..xn>|P}` domain vars. `∀x P(x) ≡ ¬∃x ¬P(x)`. **Algebra ≡ safe TRC ≡ safe DRC** in power.
21. **SQL**: WHERE before GROUP BY, HAVING after. Execution order: FROM→WHERE→GROUP BY→HAVING→SELECT→ORDER BY. DELETE(rollback-able,DML) vs TRUNCATE(fast, all rows) vs DROP(entire table).

---

## Mnemonic Bank 🎯
- **ACID** → Atomic, Consistent, Isolated, Durable.
- **Wait-Die / Wound-Wait** → "**O**ld **W**aits, **Y**oung **D**ies" / "**O**ld **W**ounds, **Y**oung **W**aits".
- **Normalization Ladder** → 1-2-3-B-4-5: "**1**tomic, **2**-Partial-No, **3**-Transitive-No(-ish), **B**-No-Exceptions, **4**-Multivalued-No, **5**-Join-No".
- **Strict ⊂ Cascadeless ⊂ Recoverable** → "S-C-R: Safety Comes with Restrictions" (stricter schedule = fewer, safer schedules).
- **Division (÷) in Relational Algebra** → the word **"ALL / EVERY"** in an English query = division.
- **Dense vs Sparse** → "**S**econdary is always **S**olid(Dense)"; Clustering is typically Sparse because same-value rows are already grouped.

---

# Chapter 14: Extra GATE-Style PYQ Practice Bank (Mixed Topics, with Solutions)

*These are reconstructed in the classic GATE style/difficulty level to match previous years' patterns across all chapters above — solve them without looking at the answer first.*

**Q1.** A schedule S involves transactions T1, T2, T3. The precedence graph drawn from S has edges T1→T2, T2→T3, T3→T1. Is S conflict serializable?
> **Answer:** No — the graph has a cycle (T1→T2→T3→T1), so S is **not conflict serializable**.

**Q2.** A transaction T2 reads a value written by T1, and T2 commits before T1 commits. Later, T1 aborts. What kind of schedule is this, and what problem occurs?
> **Answer:** This is a **non-recoverable schedule** — T2 has already committed based on a value that no longer exists (since T1's write is undone), which is unacceptable; the database is left in an inconsistent, unrecoverable state.

**Q3.** In Strict Two-Phase Locking, when are exclusive locks released?
> **Answer:** Only after the transaction **commits or aborts** — never during execution. This guarantees cascadelessness in addition to conflict serializability.

**Q4.** A relation R(A,B,C,D) has FDs: A→B, B→C, C→D. What is the candidate key, and is R in BCNF?
> **Answer:** `A⁺ = {A,B,C,D}` = all attributes → A is the (only) candidate key. Check BCNF: for B→C, is B a super key? `B⁺={B,C,D}` ≠ all attributes, so **B is not a super key** → this FD violates BCNF. **R is NOT in BCNF** (though it is in 3NF, since C is not prime here — wait, actually check 3NF too: for B→C, is C prime? No. Is B a superkey? No. So this actually also **violates 3NF**). So R is only in **2NF** with respect to this chain (assuming 1NF already, and no partial dependency since key is single-attribute A).

**Q5.** Decompose R(A,B,C) into R1(A,B) and R2(B,C) given FD B→C. Is this decomposition lossless?
> **Answer:** Common attribute = {B}. Check: does B→R1 or B→R2? We're given B→C, and R2={B,C}, so B→R2 holds (B is a super key of R2) → **Lossless.**

**Q6.** Which of the following is true? (i) Every conflict serializable schedule is view serializable. (ii) Every view serializable schedule is conflict serializable.
> **Answer:** (i) **True.** (ii) **False** — a schedule with blind writes can be view serializable without being conflict serializable.

**Q7.** In a B+ Tree of order p=4 (max 3 keys per node, max 4 children), what is the minimum number of children a non-root internal node must have?
> **Answer:** `⌈p/2⌉ = ⌈4/2⌉ = 2` children minimum (except the root, which can have as few as 2 children if it's not a leaf).

**Q8.** An entity set "Payment" has Payment_Number unique only within a given Loan, and every payment must be linked to some loan. What kind of entity is "Payment", and what is its full identifying key?
> **Answer:** **Weak entity set.** Full key = (Loan_Number [owner's PK] + Payment_Number [partial key]).

**Q9.** True or False: "Thomas' Write Rule allows every schedule that Basic Timestamp Ordering allows, but not vice versa."
> **Answer:** **True.** Thomas Write Rule is strictly more liberal (a superset).

**Q10.** A relation R(A,B,C,D,E) has FDs: AB→C, C→D, D→E. Find A B⁺.
> **Answer:** Start {A,B} → apply AB→C: {A,B,C} → apply C→D: {A,B,C,D} → apply D→E: {A,B,C,D,E} = all attributes. So `(AB)⁺` = {A,B,C,D,E} → AB is a candidate key (assuming no smaller subset also works, and since A alone / B alone don't appear as determinants, AB is minimal).

**Q11.** Which normal form specifically eliminates "transitive dependency" while still allowing an exception when the dependent attribute is prime?
> **Answer:** **3NF** (BCNF removes this exception entirely).

**Q12.** In relational algebra, `R ÷ S` (division) answers which type of English query?
> **Answer:** Queries containing "**for all / every**" — e.g., "find suppliers who supply ALL parts."

**Q13.** What does a Secondary Index always have to be, and why?
> **Answer:** Always **Dense** — because the data file is unordered (or ordered differently) with respect to the indexed attribute, so every distinct search key value needs its own explicit pointer; you cannot rely on physical ordering/estimation to locate ranges.

**Q14.** State whether TRUE/FALSE: "Every schedule that is Strict is also Cascadeless, and every Cascadeless schedule is also Recoverable."
> **Answer:** **True** — this is the standard nested hierarchy: Strict ⊂ Cascadeless ⊂ Recoverable.

**Q15.** A relation is decomposed into R1 and R2 using BCNF decomposition rules. What guarantee(s) does this decomposition always provide?
> **Answer:** Always **Lossless Join**. **Not** guaranteed to be **Dependency Preserving**.

---

# Chapter 15: Coal India MT 2026 — Professional Knowledge MCQ Bank (DBMS Focus)

*Coal India MT (System discipline) Paper-II is objective, conceptual, no negative marking — very similar in flavor to Bank IT-Officer style Professional Knowledge papers. These MCQs emphasize direct definitions and terminology (less numerical-heavy than pure GATE), which is exactly what this section drills.*

**1.** DBMS stands for:
a) Data Base Management Software b) **Database Management System** c) Data Backup Management System d) Data Block Management System
> **Answer: b**

**2.** Which of the following is NOT one of the ACID properties?
a) Atomicity b) Consistency c) **Isolation-Level** d) Durability
> **Answer: c** (The property is "Isolation," not "Isolation-Level" — trick option.)

**3.** A key that uniquely identifies a row and is chosen by the designer among candidate keys is called:
a) Super Key b) Alternate Key c) **Primary Key** d) Composite Key
> **Answer: c**

**4.** In the ANSI-SPARC architecture, which level is closest to the actual physical storage?
a) External Level b) Conceptual Level c) **Internal (Physical) Level** d) View Level
> **Answer: c**

**5.** Which SQL command is used to remove a table's structure completely, including all data and the schema definition?
a) DELETE b) TRUNCATE c) **DROP** d) REMOVE
> **Answer: c**

**6.** A relation is in 1NF but has a non-prime attribute dependent on only part of a composite primary key. It violates:
a) 1NF b) **2NF** c) 3NF d) BCNF
> **Answer: b**

**7.** Which normal form requires that every determinant be a candidate key, with no exceptions?
a) 2NF b) 3NF c) **BCNF** d) 1NF
> **Answer: c**

**8.** In an ER diagram, a diamond shape represents a:
a) Entity b) Attribute c) **Relationship** d) Weak Entity
> **Answer: c**

**9.** A weak entity set is best described as:
a) An entity with many attributes b) **An entity set that has no primary key of its own and depends on another entity set for identification** c) An entity that is rarely used d) An entity with only derived attributes
> **Answer: b**

**10.** Which clause in SQL is used to filter groups AFTER aggregation, unlike WHERE which filters rows BEFORE grouping?
a) WHERE b) **HAVING** c) ORDER BY d) GROUP BY
> **Answer: b**

**11.** Which of the following joins returns ALL rows from the left table, and matched rows from the right table, with NULLs where there is no match?
a) INNER JOIN b) **LEFT OUTER JOIN** c) RIGHT OUTER JOIN d) CROSS JOIN
> **Answer: b**

**12.** The property of a DBMS ensuring that once a transaction is committed, it remains so, even after a system crash, is called:
a) Atomicity b) Consistency c) Isolation d) **Durability**
> **Answer: d**

**13.** Which locking protocol divides a transaction's life into a "growing" phase and a "shrinking" phase?
a) Timestamp Ordering b) **Two-Phase Locking (2PL)** c) Thomas Write Rule d) Graph-based protocol
> **Answer: b**

**14.** In indexing, which type of index must always be dense?
a) Primary Index b) Clustering Index c) **Secondary Index** d) Sparse Index
> **Answer: c**

**15.** A foreign key constraint enforces which type of integrity?
a) Entity Integrity b) **Referential Integrity** c) Domain Integrity d) Key Integrity
> **Answer: b**

**16.** Which data structure is most commonly used by modern DBMS engines for indexing due to its efficient range-query support via linked leaf nodes?
a) Binary Search Tree b) B-Tree c) **B+ Tree** d) AVL Tree
> **Answer: c**

**17.** DDL stands for:
a) Data Definition Language b) Both DDL includes CREATE, ALTER, DROP c) **Data Definition Language, used to define schema/structure** d) Data Deletion Language
> **Answer: c** (i.e., DDL = Data Definition Language: CREATE, ALTER, DROP)

**18.** A view in SQL is:
a) A physical copy of a table b) **A virtual table based on the result-set of a SQL query** c) An index d) A stored procedure
> **Answer: b**

**19.** Which of the following commands belongs to TCL (Transaction Control Language)?
a) GRANT b) **COMMIT** c) SELECT d) CREATE
> **Answer: b**

**20.** Which anomaly occurs when deleting a row unintentionally removes information about another, unrelated entity, because both were stored in the same un-normalized table?
a) Update Anomaly b) Insertion Anomaly c) **Deletion Anomaly** d) Redundancy Anomaly
> **Answer: c**

**21.** A relationship in which one employee can manage many other employees, but each employee has exactly one manager, is an example of:
a) Many-to-Many b) **One-to-Many** c) One-to-One d) Many-to-One only, never one-to-many
> **Answer: b** (One manager → many employees = One-to-Many from the manager's side.)

**22.** In relational algebra, which operator is used to select specific columns from a relation?
a) σ (Sigma) b) **π (Pi)** c) ρ (Rho) d) ⋈ (Join)
> **Answer: b**

**23.** What is the main advantage of using a DBMS over a traditional file system?
a) Uses less disk space always b) **Reduces data redundancy and improves data integrity, security, and concurrent access** c) Requires no programming knowledge at all d) Eliminates the need for backups
> **Answer: b**

**24.** Which of these is a Non-Procedural query language, describing "what" data is needed rather than "how" to get it?
a) Relational Algebra b) **Relational Calculus / SQL** c) C programming d) Assembly language
> **Answer: b**

**25.** The default cardinality assumed for a relationship edge in an ER diagram when no explicit number/arrow is drawn is generally treated as:
a) One b) **Many** c) Zero d) Undefined, cannot be determined
> **Answer: b**

---

# Further Reading & Resources
- GATE Overflow (gateoverflow.in) — the largest crowd-source-verified repository of actual GATE CS previous year questions with discussion, organized by subject/year — extremely useful for drilling further DBMS PYQs beyond this document.
- Silberschatz, Korth, Sudarshan — *Database System Concepts* — the standard reference textbook for deep dives into any topic above (ACID, normalization proofs, B+ Tree algorithms).
- Elmasri & Navathe — *Fundamentals of Database Systems* — especially strong on the ER Model and Normalization chapters.
- Official GATE syllabus (gate.iitXX.ac.in, changes host IIT each year) — always cross-check the current year's official CS syllabus PDF for any last-minute topic additions/removals.
- For Coal India MT (System) 2026 specifically: since CIL does not publish a very granular official syllabus for Paper-II, treat it as a **PSU IT-Officer-style Professional Knowledge paper** (similar pattern to SBI SO IT / IBPS SO IT) — practicing standard GATE-level DBMS, OS, CN, and DS MCQs (rather than long numericals) is the most efficient prep strategy. Recheck **coalindia.in → Career with CIL → Jobs at Coal India** close to your exam date for any official syllabus PDF release.

---

*End of Notes. All the best for GATE and Coal India MT 2026 — revise the 80/20 boxes 4–5 times, and you will comfortably clear the DBMS section.*
