# IT-MBS — Question Bank with Correct Answers (All Exams)

> **Course:** IT-MBS — Model-based Software / Real-time Software — SoSe26
> **What this file is:** Every question found in the `Question/` folder (the `2022.pdf` exam, the older `Question_paper.pdf`/`OLDQ*.jpg` exam, the separate MCQ photo set `1–10.jpeg/jpg`, and the single-page PDFs `4–7.pdf`), each written out with its options and the **correct answer**.
> **How answers were checked:** Every answer was verified against the class notes (the 8 lecture PDFs reconstructed in `README.md`). Numerical answers (two's-complement, fixed-point, WCET) were recomputed and cross-checked with Python.
> **বাংলা নোট:** প্রতিটা প্রশ্নের সঠিক উত্তর ক্লাস note থেকে verify করা। যেগুলো ছবির উপর নির্ভরশীল (scheduling graph, state-machine chart) সেগুলোতে পুরো পদ্ধতি দেওয়া আছে।

---

## ⚠️ How to read the confidence marks

Because the questions are **photos and scans**, some text had to be recovered with OCR. Each answer carries a confidence tag:

| Tag | Meaning |
|-----|---------|
| ✅ **Verified** | Answer fully checked against class notes / recomputed. Trust this. |
| 🔶 **Reconstructed** | Question photo was partly illegible (often the question *stem* at the top of a photo was cut off). The stem is reconstructed from the visible options + course material; the answer itself is still solid. |
| 📐 **Method-only** | The question needs a **diagram** that OCR cannot fully read (a task-dependency graph or a state-machine chart). I give the exact solution **method** + every number I *could* read + the class-notes worked example to copy. Solve it on your printed copy using the shown steps. |

> The **points ( pt )** shown after each task come straight from the exam paper headers.

---

## 📑 What's in the `Question/` folder (map)

The folder mixes **three exam papers** plus loose copies. Here is the map so nothing is "lost":

| Source files | What it is | Tasks |
|--------------|------------|-------|
| `2022.pdf`, `2022Q2…Q10.jpg`, `WhatsApp …8e596494 / 9aeb96f0 / 21dcd875 / 371bf50e / 42658659 / 7497fc2c / c83216ca / ef8df1c1.jpg` | **2022 Exam** (the `2022Q*.jpg` and `WhatsApp` images are photo-crops of the same pages) | 2 – 11 *(Task 1 is not in the provided files)* |
| `Question_paper.pdf`, `OLDQ1.jpg … OLDQ8.jpg` | **Older Exam** (`OLDQ*.jpg` are photo-crops of the same paper) | 1 – 9 |
| `1,2,3,5,6,7,8,9,10.jpeg`, `2.jpg`, `3.jpg` | **MCQ practice set** (photos; `2.jpg/3.jpg/3.jpeg` are duplicates of `10.jpeg`) | 1–13, 18–20 |
| `4.pdf` | WCET code (= Older Exam Task 6) | — |
| `5.pdf`, `6.pdf` | State-machine chart questions | — |
| `7.pdf` | Signed-integer / two's-complement, **x = 698** (= 2022 Exam Task 9) | — |

> Duplicate photos (same content, different file) are listed once. No question is dropped.

---

# 📄 PAPER A — 2022 Exam

> *Source: `2022.pdf`. Task 1 of this exam is **not present** in the provided files (the PDF starts at Task 2).*

---

## Task 2 — Time-controlled vs Event-controlled (6+3 = 9 pt)

**Q (reconstructed):** Distinguish **time-controlled** and **event-controlled** real-time systems. Answer the following questions: … *(b)* How are external events handled in time- or event-controlled systems?

✅ **Answer (from VL_02 / VL_03 — triggering classification):**

- **Time-triggered (time-controlled):** the system acts at **fixed, predetermined points in time** (a clock tick / period). Activities are started by a **timer**, not by an event.
- **Event-triggered (event-controlled):** the system acts **only when an external event arrives** (a sensor signal, a message, an interrupt). Activities are started by the **event**.

| Aspect | Time-triggered | Event-triggered |
|--------|----------------|-----------------|
| Starts work when… | the **clock** ticks (predictable period) | an **event** arrives (aperiodic) |
| Predictability | **High** (you know exactly when things happen) | Lower (events can bunch up / burst) |
| Typical use | Hard real-time, safety-critical control | Reactive systems, user/driver input |
| (b) Event handling | Events are **sampled periodically** at each clock tick ( polled at the next tick) | Events are handled **immediately** via interrupt / ISR as soon as they occur |

> বাংলা: **Time-triggered** = ঘড়ির tick-এ নির্দিষ্ট সময়ে কাজ শুরু (predictable); **Event-triggered** = কোনো event এলেই সাথে সাথে কাজ শুরু। Event handling: time-triggered-এ event গুলো পরের tick-এ sample করা হয়; event-triggered-এ interrupt দিয়ে এক্ষুনি handle করা হয়।

---

## Task 3 — "Real-time systems …" (Multiple answers, 3 pt)

**Q:** Which answers are correct? *(Multiple answers possible)* — **Real-time systems …**

- ☐ do not require careful timing management.
- ☐ always operate on specialized hardware.
- ☐ **must be predictable.** ✅
- ☐ are used exclusively in industrial control applications.
- ☐ **respond to external events within a guaranteed time frame.** ✅

✅ **Correct: "must be predictable" AND "respond to external events within a guaranteed time frame."**

**Why (VL_02):** *Real-time ≠ fast; real-time = **predictable*** and every task must finish within its **deadline** (= guaranteed response time). The other three are false: RT systems *do* need careful timing; they need not be on specialized hardware; and they are used far beyond industrial control (cars, medical, consumer, …).

---

## Task 4 — "Why is timing hard to predict?" (Multiple answers, 3 pt)

**Q (reconstructed):** Why is it difficult to predict the timing behaviour of computer systems? *(Multiple answers possible)*

- ☐ Computer systems are highly standardized, making it difficult to predict their behaviour.
- ☐ Computer systems [interact / do not operate] in isolation … making it difficult to predict interactions.
- ☐ **The complexity of computer systems makes it difficult to model all possible behaviours.** ✅
- ☐ Timing behaviour is not affected by external factors, so it is always predictable.
- ☐ The reliability of computer components makes it difficult to predict when they will fail.

✅ **Correct (primary): "The complexity of computer systems makes it difficult to model all possible behaviours."**

**Why (VL_02 accidents + VL_10):** Real systems have caches, pipelines, branch prediction, interrupts, shared resources — too many interacting states to model exhaustively, so the worst case is hard to bound. *(If the interactions-option is worded as "computers interact with other systems → hard to predict", that is also correct. The "standardized → hard" and "not affected by external factors → predictable" options are logically false.)*

---

## Task 5 — Model-Based Software Development (4 pt)

**Q:** What is model-based software development, and what are some benefits and drawbacks of using this approach? Provide an example.

✅ **Answer (VL_05 — Topic 4.1 / 4.18):**

- **Definition:** Model-Based Design (MBD) builds software by first drawing an **executable model** of the system (e.g. in MATLAB/Simulink), **simulating** it, and then **automatically generating the target code (ANSI C)** from that model — instead of hand-writing code first.
- **Example:** An engine controller is modelled as a Simulink block diagram, simulated against test data (MIL), then C-code is auto-generated and tested on the chip (PIL/HIL) before series release.

**Benefits:** quick prototypes; high modularity & transparency; **early validation** (MIL before hardware exists); **seamless auto code-generation**; design + test in one environment (MIL/SIL/PIL); requirements traceability; shorter time-to-market.

**Drawbacks:** **high tooling cost** (~€41 000/seat; RCP ≈ €14 000); complex tool chain; an **extra step** to convert the floating-point model to **fixed-point**.

> বাংলা: MBD = মডেল এঁকে → simulate → automatically কোড generate. সুবিধা: দ্রুত prototype, আগেই test (MIL), auto code-gen, traceability। অসুবিধা: tool খরচ বেশি, tool-chain জটিল, floating→fixed-point করতে একটা extra step।

---

## Task 6 — Fixed-point numbers (6/2/2/3 = 13 pt) ✅

**Q (signed, two's-complement, fixed-point):**

**(a)** Give the **minimum**, **maximum** decimal value and the **resolution** of a signed (two's-complement) fixed-point representation with **3 fractional bits**.

✅ **Answer (a):**
- **Resolution = 2^(−3) = 0.125.**
- **Range (formula):** with *I* integer bits (plus 1 sign bit), range = **[ −2^I , 2^I − 2^(−3) ]**.
- The total word width is not legible in the scan. If the format is the common **1 sign + 4 integer + 3 fractional = 8 bits**:
  - **Minimum = −16.000**, **Maximum = +15.875**, **Resolution = 0.125**.
  - *(binary: min `1 0000 . 000` = −16; max `0 1111 . 111` = 15.875)*
  - If a different width is printed on your copy, keep **resolution = 0.125** and use the range formula above.

**(b)** Represent the decimal value **14.5625** in binary fixed-point.

✅ **Answer (b):**
- 14 = `1110`; 0.5625 = `0.1001` (because 0.5625 = 0.5 + 0.0625 = 2⁻¹ + 2⁻⁴).
- **14.5625₁₀ = `1110.1001`₂** (4 integer bits + **4 fractional bits**).
- ⚠️ Note: **4 fractional bits are required** to represent 14.5625 *exactly*. With only 3 fractional bits it cannot be stored exactly (it would round to `1110.100` = 14.5).

**(c)** Convert `0101.1` to decimal. → ✅ **5.5**  *(4 + 1 + 0.5 = 5.5)*

**(d)** Convert `1011.` to decimal. → ✅ **−5** (signed two's-complement: −8 + 2 + 1 = −5). *(If your examiner wants unsigned magnitude, it is 11. The exam context is two's-complement → use **−5**.)*

> Verified by computation: 0.5625 × 16 = 9 = `1001` → `.1001` ✓.

---

## Task 7 — ASAP / ALAP Scheduling (5/1/5/4 = 15 pt) 📐

**Q:** Given the embedded-system architecture (resources **ASIC, CPU, FPGA** connected by **PCI-Bus, RS-232**) and a **problem graph** of tasks **A, B, C, D** with the runtimes below: (a) perform **ASAP** scheduling (optimal/minimal execution time, ignore bus communication); (b) give the **latency**; (c) perform **ALAP** within the same latency; (d) write the **mobility** of each task.

**Data recovered from the scan (runtime of each task on a resource):** ASIC = **130 ms** and 80 ms; CPU = **50 ms** and 100 ms; FPGA = **40 ms** and 20 ms. *(The exact task→resource binding and the task-dependency arrows are an image OCR cannot fully read — see method below.)*

📐 **Solve it with this exact method (class notes, IT_MBS_Scheduling):**

1. **Read the problem graph (DAG):** write down every arrow `Tᵢ → Tⱼ` (Tⱼ may start only after Tᵢ finishes). Identify **source(s)** (no predecessors) and **sink** (no successors).
2. **ASAP (forward):** `sᵢ = max over predecessors (sⱼ + cⱼ)`; a source starts at 0. With **exclusive resources**, a task waits if its resource is busy. Tie-break: smallest task index first.
3. **Latency** `L = max over all tasks (sᵢ + cᵢ)` = finish time of the last task.
4. **ALAP (backward, same L):** sink finishes at L; `sᵢ = min over successors (sⱼ) − cᵢ`.
5. **Mobility** `Mᵢ = sᵢ^ALAP − sᵢ^ASAP`. **M = 0 ⇒ critical** (no slack); **M > 0 ⇒ flexible**.
6. **Sanity check:** total work on the busiest resource is a **lower bound** on L.

📐 **Template — the class worked example (copy this layout onto your graph):**
A graph with two exclusive resources A, B, durations 3 (on A) and 4 (on B) gives:
- ASAP latency **L = 15**, bottleneck = resource A (busy 0→15),
- critical tasks (M=0): T1, T4, T5, T6, T7; flexible: T2 (M=2), T3 (M=4).
*Apply the same 6 steps to your A/B/C/D graph with the ASIC/CPU/FPGA runtimes.*

---

## Task 8 — WCET static analysis (16 pt) 📐

**Q:** Perform a static code analysis and calculate the **worst-case execution time (WCET)** of the given function. Count, for each block, the number of required basic operations.
*Hint: a loop "LOOP FROM 1 to 50" runs 50 times; the LOOP operation is performed at each loop run **and after the last run**; a RETURN stops the function.*

The 2022 code (reconstructed) is **structurally different** from the Other-Exam Task 6: it has an early-return `IF (b<0)` at the top, a second `IF`, then a **fixed loop `1 to 50` containing an inner `IF (a<0) {a=a+1} ELSE {a=a*2}`**, then a `LOOP 1 to b {a=a+b}`.

📐 **Method (identical to the worked example below in Paper B Task 6 / `4.pdf`):**
1. Split into **basic blocks**; count operations in each (remember **N+1 LOOP ops** for N iterations).
2. The first `IF (b<0)` **THEN returns** → on the WCET path you must take **ELSE** so execution can continue (the early-return branch cannot be the global maximum).
3. Inside the `1 to 50` loop, the inner `IF (a<0)` has two branches — pick the **locally larger** one (compare `a=a+1` vs `a=a*2` with the given operation costs) and multiply by 50 iterations (+1 LOOP check).
4. The final `LOOP 1 to b`: `b` depends on the second `IF` → take the branch giving the **larger loop count b**.
5. **Sum the worst feasible path.** State the input condition that reaches it.

⚠️ The exact operation-cost table on this page is partly illegible in the scan. **Once you read the cost of `+ , * , IF , LOOP , RETURN , :=` from your printed copy, plug them into the same block-counting shown in Paper B Task 6** (where the same method gives **2227 ns**).

---

## Task 9 — Signed integer, two's-complement, hex (3/3/2 = 8 pt) ✅

**Q:** Given a number **x = 698** in the decimal system, 16-bit signed (two's-complement) representation.
(a) Convert x into the dual (binary) system with 16 bit — provide the calculation with remainder.
(b) Provide **−x** in 2's complement (16 bit).
(c) What is the representation of x in the hexadecimal system?

> *Note: `7.pdf` is the same question and clearly shows **x = 698**.*

✅ **Answers (verified by computation):**

**(a) x = 698 → binary (16 bit):** **`0000 0010 1011 1010`**
Calculation with remainder (read remainders bottom-up):
```
698 : 2 = 349 r 0
349 : 2 = 174 r 1
174 : 2 =  87 r 0
 87 : 2 =  43 r 1
 43 : 2 =  21 r 1
 21 : 2 =  10 r 1
 10 : 2 =   5 r 0
  5 : 2 =   2 r 1
  2 : 2 =   1 r 0
  1 : 2 =   0 r 1     →  1 0101 1101 0  =  1010111010  → 16-bit: 0000 0010 1011 1010
```
Check: 512+128+32+16+8+2 = **698** ✓

**(b) −x = −698 in 2's complement (16 bit):** **`1111 1101 0100 0110`**  (= 65536 − 698 = 64838 = **0xFD46**)
Method: invert `0000 0010 1011 1010` → `1111 1101 0100 0101`, then +1 → `1111 1101 0100 0110`. ✓

**(c) x = 698 in hexadecimal:** **`0x02BA`**  (= 2·256 + 11·16 + 10 = 512 + 176 + 10 = 698) ✓

---

## Task 10 — Bit operations, 5th bit (3/3 = 6 pt) ✅

**Q:** *(Wrong answers get −1 point each.)*
**(a)** Which C command **turns ON** the 5th bit of `register`?
**(b)** Which C command **turns OFF** the 5th bit of `register`?

*5th bit (counting the LSB as the 1st bit) = `1 << 4`.*

✅ **(a) Turn ON:** `register = register | (1 << 4);`   *(OR sets the bit)*
✅ **(b) Turn OFF:** `register &= ~(1 << 4);`          *(AND-NOT clears the bit)*

> *If your examiner numbers bits from 0 (so "bit 5" = `1 << 5`), use `1 << 5` instead — the **operation** (`|` to set, `&= ~` to clear) stays the same.*

---

## Task 11 — State-machine chart (3/3 = 6 pt) 📐

**Q:** Given the Stateflow chart: (a) describe its functionality in words (focus on the *function*, not on the states); (b) write a piece of C/pseudo-code with the same functionality.

📐 **Method:** Read the chart's **states** (one is the default/initial state), **transitions** with their labels `event[condition]/action`, and any **state actions**. Then:
- **(a)** describe in plain words: *"In state X the system does …; when condition … holds it moves to state Y and sets …"*.
- **(b)** translate to code with a `switch(state)` (or `if/else`) and a loop, updating variables exactly as the transition actions specify.

> The chart image itself could not be machine-read. Once you read the state names + transition labels from your copy, plug them into the template in **Paper C Task 6** below (full C-code template included there).

---
---

# 📄 PAPER B — Older Exam (`Question_paper.pdf` / `OLDQ1–8.jpg`)

---

## Task 1 — Properties of embedded systems (10 pt) 🔶

**Q (reconstructed):** Name properties of embedded systems. Draw a table and specify how strongly the properties apply for your exam piles/examples (strongly `++`, applicable `+`, less important `−`, not important `−−`). Examples given: *Examples of Embedded Systems, … interfaces, Reliability, Real-time, Controllability, Resources, Priority, …*

✅ **Answer framework (VL_02 / VL_03):** Use these properties and rate them `++ / + / − / −−` for each example system:

| Property | Meaning |
|----------|---------|
| **Special-purpose / single function** | does one job (vs general-purpose PC) |
| **Real-time behaviour** | must react within deadlines (hard/firm/soft) |
| **Reliability** | must run correctly for a long time |
| **Limited resources** | small memory, low power, low cost |
| **Interfaces** | sensors / actuators / buses (CAN, LIN, …) |
| **Controllability** | controls a physical plant |
| **Determinism** | predictable timing/behaviour |
| **Priority / concurrency** | many tasks with different urgencies |
| **Not freely programmable by end-user** | firmware fixed |

*Fill the table per example: e.g. an **airbag ECU** = real-time `++`, reliability `++`, resources `−` (tight); a **washing machine** = real-time `−/soft`, reliability `+`, resources `+`.*

---

## Task 2 — Interrupts (6 pt) ✅

**Q:** What are interrupts? Typical situations where they are useful; how do you use them? Meaning of **interrupt request** and **interrupt service routine**. What are interrupts *not* (counter-examples)? Provide pseudocode.

✅ **Answer (VL_06 concurrency + course):**
- **Interrupt:** a **hardware signal** that temporarily suspends the current program so the CPU can handle an **urgent event** immediately, then resumes the program.
- **Interrupt Request (IRQ):** the signal line/event by which a peripheral *asks* for service.
- **Interrupt Service Routine (ISR):** the special software function that is executed *automatically* when the IRQ fires (the "handler").
- **Useful when:** an external event is **urgent/aperiodic** and must be handled quickly without polling — e.g. a button press, a sensor threshold crossed, a character received on UART, a timer tick.
- **NOT useful when:** the task is **long / predictable / periodic** (a long ISR blocks everything else) or when **deterministic timing** is critical and an unexpected interrupt would jitter the schedule — better to poll or use a time-triggered design.

✅ **Pseudocode (Arduino-style, as on the paper):**
```c
const int LED = 13;
const int BUTTON = 2;

// ISR — runs automatically when the button (IRQ on pin 2) fires
void interruptServiceRoutine() {
    if (digitalRead(BUTTON) == HIGH) {
        digitalWrite(LED, HIGH);     // turn LED on
    }
}

void setup() {
    pinMode(LED, OUTPUT);
    pinMode(BUTTON, INPUT);
    attachInterrupt(BUTTON, interruptServiceRoutine, RISING);  // register the ISR
}

void loop() {
    // main program keeps running; ISR preempts it on a button press
}
```

---

## Task 3 — Specification vs Requirement (3 pt) ✅

**Q:** What is the difference between **specification** and **requirement**? Which properties must a specification have?

✅ **Answer (VL_05 — Topic 4.2 / 4.4):**
- **Requirement** = what the **customer needs** / what the product **must fulfil** ("*what is needed*").
- **Specification** = what the product/software **does** — the formal description of behaviour ("*how it behaves / what it does*").

**Properties of a good specification (SRS):** Correct · Unambiguous · Complete · Consistent · Ranked for importance · Verifiable · Modifiable · Traceable. *(Mnemonic: CU-C-CR-VMT.)*

> বাংলা: **Requirement** = গ্রাহক কী চায়; **Specification** = product আসলে কী করে।

---

## Task 4 — Hard real-time examples (2/1/1 pt) ✅

**Q:** Show in which [domains] "hard" real-time applies; give examples.

✅ **Answer (VL_02):** In **hard real-time**, missing a deadline causes **catastrophic consequences** (injury, death, damage). Examples: **airbag control, pacemaker, flight control, nuclear reactor control, ABS/ESP, railway signalling, antilock braking.** (Contrast: *firm* = late result useless but harmless, e.g. video; *soft* = late result degraded, e.g. UI.)

---

## Task 5 — ASAP / ALAP Scheduling (12 pt) 📐

**Q:** Given an architecture (resources **PCI, CPU, FPGA, USB, DSP**) and a problem graph of tasks **T1–T5** with runtimes in a resource graph. (a) ASAP scheduling (ignore bus communication); (b) ALAP within the same latency; etc.

**Runtimes recovered from the scan:** DSP ≈ 30 ms, 20 ms; FPGA ≈ 60 ms, 80 ms, 50 ms; CPU ≈ 30 ms, 50 ms. *(Task→resource binding and dependency arrows are an image — use the method.)*

📐 **Use exactly the same 6-step method as 2022 Task 7 above** (ASAP forward → latency L = max finish → ALAP backward → mobility = ALAP − ASAP → lower-bound sanity check). Apply it to the T1–T5 graph with the DSP/FPGA/CPU runtimes.

---

## Task 6 — WCET static analysis (17 pt) ✅

**Q:** Given the pseudo-code and the execution time of the basic operations, perform a static code analysis and calculate the **WCET**. Count, for each block, the number of required basic operations.
*Hint: a loop "LOOP FROM 1 to 50" runs 50 times; the LOOP operation runs at each loop run **and after the last run**; a RETURN stops the function.*

**Code:**
```c
FUNCTION f(int a, int b, int c) {
  LOOP FROM 1 TO 100 { a = a*2;  a = a+7; }      // Block A
  IF (c < 0) THEN { a = 2*a;  RETURN a; }        // Block B  (THEN returns early)
  ELSE            { a = c+2; }                    //          (ELSE continues)
  IF (b < 0) THEN { b = 3*3; }   // b = 9        // Block C
  ELSE            { b = 10; }    // b = 10
  LOOP FROM 1 TO b { a = a+a; }                   // Block D
  RETURN a;
}
```
**Operation costs:** `+` = 2 ns · `*` = 10 ns · `IF` = 5 ns · `LOOP` = 5 ns · `RETURN` = 10 ns · `:=` (assignment) = 2 ns.

✅ **WCET = 2227 ns.** *(This is the same worked example reproduced in `README.md` PDF 7.)*

**Working:**

**Block A — fixed loop 1..100** (`a=a*2` = `*`+`:=`; `a=a+7` = `+`+`:=`):
- LOOP: 100 iterations + 1 final check = **101 × 5 = 505**
- `*`: 100 × 10 = **1000**
- `+`: 100 × 2 = **200**
- `:=`: 200 × 2 = **400**
- **T_A = 505 + 1000 + 200 + 400 = 2105 ns**  ⚠️ (the N+1 trap: 101 LOOP ops, not 100)

**Block B — first IF (c<0):** THEN = `IF+*+:=+RETURN` = 5+10+2+10 = 27 ns but **returns** (can't be global max); ELSE = `IF+(+)+(:=)` = 5+2+2 = **9 ns** and **continues** → WCET takes ELSE. **T_B = 9 ns** (condition c ≥ 0).

**Block C+D — IF(b<0) then LOOP 1..b {a=a+a}:**
| Branch | new b | final loop | total |
|--------|------:|------------|------:|
| THEN (b<0): b=3*3=9 | 9 | LOOP 10×5 + body 9×(`+`+`:=`=4) + RETURN 10 = 50+36+10=96 | IF 5 + `3*3`(*10+:==2=12) + 96 = **113 ns** |
| ELSE (b≥0): b=10 | 10 | LOOP 11×5 + body 10×4 + RETURN 10 = 55+40+10=105 | IF 5 + `10`(:=2) + 105 = **112 ns** |

WCET picks **THEN (b=9) = 113 ns** (1 ns worse). Condition: b < 0.

**Total WCET = 2105 + 9 + 113 = 2227 ns**, reached when **c ≥ 0** (take ELSE in B) and **b < 0** (take THEN in C → b = 9).

**Feasible-path cross-check:**
| Condition | Path | Total |
|-----------|------|------:|
| c < 0 | A → B-THEN → RETURN | 2105 + 27 = **2132 ns** |
| c ≥ 0, b < 0 | A → B-ELSE → C-THEN(b=9) | 2105 + 9 + 113 = **2227 ns** ← max |
| c ≥ 0, b ≥ 0 | A → B-ELSE → C-ELSE(b=10) | 2105 + 9 + 112 = **2226 ns** |

> ✅ Verified: 2227 ns is the unique worst case (by 1 ns). *(The class slide prints "2405" in one cell — that is a typo for 2105; the arithmetic 2226/2227 is correct.)*

---

## Task 7 — Signed 16-bit integer, x = 349 (6/2/3/2 pt) ✅

**Q:** Word length 16 bit, signed (two's-complement). x = **349** (decimal).
(a) Largest positive & smallest negative decimal representable in 16 bit + binary.
(b) Convert x = 349 to binary (16 bit) — calculation with remainder.
(c) Provide **−x** in 2's complement (16 bit).
(d) Representation of x in hexadecimal.

✅ **Answers (verified by computation):**

**(a) Range (16-bit signed two's-complement):**
- **Largest positive = +32767** = `0111 1111 1111 1111` (= **0x7FFF**)
- **Smallest negative = −32768** = `1000 0000 0000 0000` (= **0x8000**)

**(b) x = 349 → binary (16 bit):** **`0000 0001 0101 1101`**
Calculation with remainder (bottom-up): 349→174 r1, 174→87 r0, 87→43 r1, 43→21 r1, 21→10 r1, 10→5 r0, 5→2 r1, 2→1 r0, 1→0 r1 ⇒ `1 0101 1101` → 16-bit `0000 0001 0101 1101`. Check: 256+64+16+8+4+1 = **349** ✓

**(c) −x = −349 in 2's complement (16 bit):** **`1111 1110 1010 0011`** (= 65536 − 349 = 65187 = **0xFEA3**) ✓

**(d) x = 349 in hexadecimal:** **`0x015D`** (= 1·256 + 5·16 + 13 = 349) ✓

---

## Task 8 — Bit operations, 3rd bit (5/5 pt) ✅

**Q:**
**(a)** Which C command **turns ON** the 3rd bit of `register`?
**(b)** Which C command **turns OFF** the 3rd bit of `register`?

*(All options on the paper use `1 << 3` — so the answer is decided by the **operation**.)*

✅ **(a) Turn ON:** `register |= (1 << 3);`        *(OR sets the bit)*
✅ **(b) Turn OFF:** `register &= ~(1 << 3);`      *(AND-NOT clears the bit)*

> Distractors on the paper: `register / (1<<3)`, `register & (1<<3)`, `register - (1<<3)` — none of these correctly set/clear a single bit.

---

## Task 9 — State-machine charts (2/3/2/3 pt) 📐

**Q:** Two Stateflow charts are given. (a)/(c) describe each chart's functionality in words; (b)/(d) write C/pseudo-code with the same functionality.

**Recovered from the scan:** a state **`E_eins` (entry, =0)** with transition actions such as **`k = k*2`** and **`k = k+2`** (a chart that modifies a counter `k` depending on a condition, with one initial state).

📐 **Method & template (apply to each chart):**
- **(a)/(c) Describe:** *"The chart starts in `E_eins`. While [condition] it stays and on each step does `k = k*2` (doubles k); when [other condition] it does `k = k+2` (adds 2 to k) …"* — say what the chart **does**, don't list states.
- **(b)/(d) Code template** (matches a `k = k*2` / `k = k+2` style chart):
```c
int k = 0;                 // E_eins entry action (=0)
while (/* running */) {
    if (/* condition for doubling */) {
        k = k * 2;         // transition action
    } else {
        k = k + 2;         // transition action
    }
    // ... exit condition breaks the loop
}
```
*Replace the conditions/actions with the exact labels read from each chart.*

---
---

# 📄 PAPER C — MCQ Practice Set (`1–10.jpeg/jpg`)

> These are photos of a multiple-choice practice exam. Some **question stems** were cut off in the photos; where so, I reconstructed the stem (🔶) from the visible options + course material. The **answers** are solid.

---

## Task 1 — Advantage of Model-Based Development (3 pt, multiple) 🔶

**Q:** What is/are a key advantage(s) of using model-based development for embedded systems? *(Multiple answers possible)*

- ☐ Faster code optimization
- ☐ **Improved system understanding and visualization** ✅
- ☐ Easier integration with third-party software
- ☐ Improved security
- ☐ Reduced power consumption
- ☐ **Faster development time** ✅

✅ **Correct: "Improved system understanding and visualization" AND "Faster development time."**
*(VL_05: MBD gives modularity/transparency/visualization and shorter time-to-market.)*

---

## Task 2 — Real-time systems must be… (3 pt, multiple) 🔶

**Q:** Which answers are correct? *(Multiple answers possible)* — **Real-Time Systems must be:**

- ☐ fast
- ☐ **deterministic** ✅
- ☐ time-sharing
- ☐ systems with many processors
- ☐ **predictable** ✅

✅ **Correct: "deterministic" AND "predictable."** *(Real-time ≠ fast; real-time = predictable. VL_02.)*

---

## Task 3 — When can WCET/static analysis fail? (3 pt, multiple) 🔶

**Q (reconstructed):** [Which of the following] makes a program's exact WCET **undecidable / impossible to determine statically**? *(Multiple answers possible)*

- ☐ it has too many lines of program code
- ☐ **it is not possible to decide whether a program terminates or not** ✅ *(halting problem)*
- ☐ it does not support direct memory access (DMA)
- ☐ it has too many shared resources
- ☐ it has no cache
- ☐ all of that

✅ **Correct: "it is not possible to decide whether a program terminates or not."**
*(This is the **halting problem** — the fundamental reason a program's exact worst-case time is undecidable in general. VL_10 "not observed ≠ impossible".)*

---

## Task 4 — Term: time between event and response (3 pt) 🔶

**Q:** In real-time software, what is the term for the **maximum allowable time between an event occurrence and the system's response**?

- ☐ Throughput
- ☐ Bandwidth
- ☐ **Latency** ✅
- ☐ Deadline *(appears in one variant of the photo)*
- ☐ Reliability
- ☐ Runtime

✅ **Correct: "Latency."** *(Latency = the delay between a stimulus/event and the system's response. The "Deadline" variant is a near-synonym for the *allowed* maximum, but the keyed answer across the photo variants is **Latency**.)*

---

## Task 5 — Hard vs Soft real-time (6 pt) ✅

**Q:** Explain the terms **hard** and **soft** real-time in the context of real-time systems.

✅ **Answer (VL_02):**
- **Hard real-time:** missing a deadline ⇒ **catastrophic consequences** (loss of life / damage). *Example: airbag, pacemaker, flight control, engine failure.* "A correct result too late = wrong system behaviour."
- **Soft real-time:** missing a deadline ⇒ the result still has **some utility**, but performance is **degraded**. *Example: a slightly slow user interface, streaming with minor lag.*
- *(Firm, in between: a late result is useless but harmless — e.g. a dropped video frame.)*

> বাংলা: **Hard** = deadline miss মানে দুর্ঘটনা/প্রাণহানি; **Soft** = deadline miss মানে performance কমে কিন্তু কাজ চলে।

---

## Task 6 — Finite State Machine (chart) 🔶📐

**Q (from `6.jpeg`):** [FSM/Stateflow question.] (a) describe the functionality of the chart; (b) write the necessary code.

**Recovered from the scan:** a chart with actions **`k = k*2`** and **`k = k+2`**, a condition `if(E…) else`, states **A / B**, "one initial state", "check the loop".

✅ **Conceptual answer (VL_13 FSM primer):** An **FSM (Finite State Machine)** is a model where the system is always in **one of a finite set of states** and moves between them on **transitions** triggered by events/conditions, executing **actions**.
- **Moore machine:** output depends only on the **state**.
- **Mealy machine:** output depends on **state + input**.
- This chart (Mealy-style) modifies a counter `k` (`k=k*2` or `k=k+2`) depending on a condition, moving between states A and B.

✅ **Code template:**
```c
typedef enum { STATE_A, STATE_B } State;
State s = STATE_A;          // initial state
int k = 0;
while (/* running */) {
    switch (s) {
        case STATE_A:
            if (/* E condition */) { k = k * 2; s = STATE_B; }   // transition A->B
            else                    { /* stay */ }
            break;
        case STATE_B:
            if (/* condition */)   { k = k + 2; s = STATE_A; }   // transition B->A
            break;
    }
}
```

---

## Task 7 — Concurrent same-time resource access (pt) 🔶

**Q (reconstructed):** When a system accesses a [shared] resource at the same time [as another], which [problem] can arise?

- ☐ Segmentation Fault
- ☐ Bottleneck
- ☐ Race Condition *(if listed)*
- ☐ none of the mentioned

✅ **Correct concept: a Race Condition** *(concurrent unsynchronised access to shared data → result depends on timing — Therac-25 was caused by this, VL_02).* If "Race Condition" is **not** among the printed options, the keyed answer is **"none of the mentioned."**

---

## Task 8 — What describes a task's timing? (3 pt) 🔶

**Q (reconstructed):** [Which of the following] describes a task's timing? *(visible option)*

- ☐ **The execution time or duration of each task.** ✅
- ☐ none of the mentioned

✅ **Correct: "The execution time or duration of each task."** *(For scheduling each task τᵢ carries Cᵢ = its execution time/duration — VL_10 / Scheduling.)*

---

## Task 9 — Real-time task requirement (3 pt) 🔶

**Q (reconstructed):** [In real-time] software development for embedded systems, [tasks must finish] …?

- ☐ **deadlines** ✅
- ☐ resource conflicts
- ☐ constraints
- ☐ **in advance of their deadlines** ✅
- ☐ none of the mentioned

✅ **Correct: tasks must meet their "deadlines" / finish "in advance of their deadlines."** *(Real-time = each task completes by its deadline — VL_02.)*

---

## Task 10 — Execution time of a task (3 pt) 🔶

**Q (reconstructed):** What is the **execution time** of a task?

- ☐ **The time it takes for a task to complete its execution.** ✅
- ☐ The power consumption of the embedded system.
- ☐ The number of tasks running concurrently in the system.
- ☐ none of the mentioned

✅ **Correct: "The time it takes for a task to complete its execution."**

---

## Task 11 — Purpose of a problem graph (3 pt) 🔶

**Q:** What is the **primary purpose of a problem graph** in scheduling?

- ☐ To visualize the execution order of tasks.
- ☐ To represent circular dependencies among tasks.
- ☐ **To determine the total execution time of all tasks.** ✅
- ☐ none of the mentioned

✅ **Correct: "To determine the total execution time of all tasks."**
*(Strictly, a problem graph = a DAG that captures **precedence/dependencies** between tasks; from it you compute the schedule and its **latency** = total execution time. "Visualize execution order" is the **Gantt chart/schedule**, not the problem graph; "circular dependencies" is wrong because a DAG has no cycles.)*

---

## Task 12 — Definition of WCET (3 pt) 🔶

**Q (reconstructed):** What is the **Worst Case Execution Time (WCET)** in embedded systems?

- ☐ The average time it takes for a task to complete its execution.
- ☐ The minimum time required to complete a task under optimal conditions.
- ☐ **The maximum time it can take for a task to execute, considering all possible scenarios and inputs.** ✅
- ☐ The time allocated for debugging and code optimization during software development.
- ☐ none of the mentioned

✅ **Correct: "The maximum time it can take for a task to execute, considering all possible scenarios and inputs."** *(WCET = safe upper bound over all feasible executions — VL_10.)*

---

## Task 13 — Why is WCET crucial? (3 pt) 🔶

**Q:** Why is calculating and considering the WCET crucial in real-time software development for embedded systems?

- ☐ It helps minimize code complexity and reduce software development time.
- ☐ It ensures that tasks always execute as fast as possible, improving system responsiveness.
- ☐ **It guarantees that tasks meet their timing requirements, preventing missed deadlines and potential system failures.** ✅
- ☐ It provides a measure of code maintainability and readability for embedded systems.
- ☐ none of the mentioned

✅ **Correct: "It guarantees that tasks meet their timing requirements, preventing missed deadlines and potential system failures."**

---

## Task 18 — `set4thBit` (4 pt) ✅

**Q:** Which function correctly **sets** the 4th bit of `reg`?

```c
uint8_t set4thBit(uint8_t reg) {
    return reg | 0x08;        // ✅ 0x08 = 1<<3 = the 4th bit (LSB = 1st)
}
```
✅ **Correct: `return reg | 0x08;`** *(OR sets the bit. Distractors: `reg & 0xF7`, `reg & 0x08`, `reg / 0x08` do not set it.)*

---

## Task 19 — `delete4thBit` (4 pt) ✅

**Q:** Which function correctly **clears (deletes)** the 4th bit of `reg`?

```c
uint8_t delete4thBit(uint8_t reg) {
    return reg & 0xF7;        // ✅ 0xF7 = ~(0x08) = all bits except the 4th
}
```
✅ **Correct: `return reg & 0xF7;`** *(AND with the inverted mask clears the bit. `0xF7 = ~0x08`.)*

---

## Task 20 — `isAlarmSet` (4 pt) ✅

**Q:** Which function **extracts the alarm bit (MSB, bit 15)** of a `uint16_t` value using **bitwise manipulation**?

```c
bool isAlarmSet(uint16_t data) {
    return (data >> 15) & 1;   // ✅ shifts bit 15 to bit 0 and masks
}
```
✅ **Correct: `return (data >> 15) & 1;`**
- `0x8000` = the MSB of a 16-bit value.
- Equivalent valid test: `return (data & 0x8000) != 0;` (also correct for a boolean "is set").
- **Wrong** distractor: `(data >> 16) & 1` (shifts the bit out → always 0); `data / 0x8000` is not bitwise.

---

# 📎 SINGLE-PAGE PDFs

| File | = Same as | Answer |
|------|-----------|--------|
| `4.pdf` | Paper B **Task 6** | **WCET = 2227 ns** (full working above) |
| `5.pdf` | (state-machine chart, scan illegible beyond "Given…") | 📐 Apply the **Paper C Task 6 / Paper B Task 9** chart method |
| `6.pdf` | state-machine chart (`E_eins`, `k=k*2`) | 📐 = Paper B **Task 9** method/template |
| `7.pdf` | Paper A **Task 9**, **x = 698** | binary `0000 0010 1011 1010` · −x `1111 1101 0100 0110` (0xFD46) · hex **0x02BA** |

---

# ✅ One-line Answer Key (quick revision)

**2022 Exam**
- T3 RT systems → **predictable + guaranteed response time**
- T4 timing hard to predict → **complexity (can't model all behaviours)**
- T6 fixed-point → resolution **0.125**; 14.5625 = **`1110.1001`**; `0101.1` = **5.5**; `1011.` = **−5**
- T9 x=698 → bin **`0000 0010 1011 1010`**, −x **`1111 1101 0100 0110`** (**0xFD46**), hex **0x02BA**
- T10 5th bit → ON `reg | (1<<4)`, OFF `reg &= ~(1<<4)`

**Older Exam**
- T6 WCET → **2227 ns** (Block A 2105 + B-ELSE 9 + C-THEN 113)
- T7 x=349 → bin **`0000 0001 0101 1101`**, −x **`1111 1110 1010 0011`** (**0xFEA3**), hex **0x015D**; range ±32767/−32768
- T8 3rd bit → ON `reg |= (1<<3)`, OFF `reg &= ~(1<<3)`

**MCQ set**
- T1 MBD → **understanding/visualization + faster dev**
- T2 RT must be → **deterministic + predictable**
- T3 undecidable → **halting problem (can't decide termination)**
- T4 event→response time → **Latency**
- T10 execution time → **time to complete execution**
- T11 problem graph → **determine total execution time**
- T12 WCET → **max over all scenarios/inputs**
- T13 WCET crucial → **meets timing, avoids missed deadlines/failures**
- T18 set4thBit → **`reg | 0x08`**
- T19 delete4thBit → **`reg & 0xF7`**
- T20 isAlarmSet → **`(data >> 15) & 1`**

---

*This file covers every question present in the `Question/` folder (2022 exam Tasks 2–11, older exam Tasks 1–9, MCQ set Tasks 1–13 & 18–20, and single-page PDFs 4–7). Questions whose answers depend on an printed diagram (scheduling graphs, state-machine charts) carry the 📐 mark and include the full solution method + the class-notes worked example. Numerical answers (two's-complement, fixed-point, WCET) were recomputed and verified against the lecture material in `README.md`.*
