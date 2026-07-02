# 📘 IT-MBS — Model-Based Software / Real-Time Software

### Comprehensive Study Guide for the Final Exam
**Course:** IT-MBS — Model-based Software / Real-time Software (From System Modelling to Automated Code Generation)
**Programme:** Master Embedded Systems Design (ESD), University of Applied Sciences Bremerhaven
**Instructor:** Prof. Dr. Mathias Lindemann · **Semester:** Summer 2026 (SoSe26)
**Credits:** 6 ECTS · **Exam:** Written, 2 hours

> This README is a complete, line-by-line reconstruction of all 7 PDFs in this folder (140 slides total). It is organised lecture-by-lecture, then closes with a **one-page formula sheet** and a **list of likely exam questions**. Use it as your single revision document.

> 🆕 **First time with this material?** Start with the **[Beginner's Orientation](#-beginners-orientation--start-here)** just below — it explains the big picture and the recurring jargon in plain English before you dive into the lecture notes.

---

## 🧭 Beginner's Orientation — Start Here

> **New to this material?** This short orientation gives you the big picture, explains the jargon you'll meet on every page, and shows how the lectures connect. Read it once, then go lecture by lecture.

### The course in one sentence
You learn how to build **software for embedded, real-time systems** — the hidden computers inside cars, aircraft, factories, and medical devices — using a **model-based** approach: you draw a model of the system on a computer, simulate it, and then *automatically generate the C code* that runs on the actual chip.

### The big story (how the 7 lectures connect)

A lot of beginner confusion comes from not seeing the through-line. Here it is:

```
 What kind of system is this?          Why build it with models?          How does time work?
 VL_02, VL_03                          VL_05                              VL_06
 ──────────────                        ─────                              ──────
 Definitions, hard/firm/soft,          MBD workflow, requirements,        Clocks, sampling,
 block diagrams, accidents             code generation, in-the-loop tests Nyquist, analog ↔ digital
                                       (MIL/SIL/PIL/HIL)

            │                                   │                                  │
            └───────────────────────┬───────────┴──────────────────────────────────┘
                                    ▼
                How long can each task take?        When should each task run?
                     VL_10 (WCET)                    IT_MBS_Scheduling
                ────────────────────                ─────────────────────
                Worst-case execution time,          ASAP/ALAP schedules, mobility,
                static analysis                     bottlenecks, binding
```

- **Lectures 2–3** tell you *what* you're building and *why it's dangerous to get it wrong* (real accidents).
- **Lecture 5** tells you *how* modern teams build it safely: model → simulate → auto-generate code, testing at every stage.
- **Lecture 6** is the physics of it: how a digital computer senses a *continuous* real world (sampling) and keeps *time* (clocks).
- **Lectures 10 + Scheduling** answer the two questions that make it "real-time": *how long can a task take?* and *in what order do tasks run?*

### The jargon, in plain English

You'll meet these acronyms again and again. Here they are up front:

| Term | Plain meaning | Everyday analogy |
|------|---------------|------------------|
| **Embedded system** | A small computer hidden inside a product that does *one* job. | The chip inside a washing machine or microwave — you never see "a computer," it just works. |
| **Real-time (RT) system** | A computer whose answer is *only correct if it arrives on time*. | An airbag must deploy *during* the crash — one second late is useless. |
| **Hard / firm / soft RT** | How bad is "late"? Catastrophic / useless-but-harmless / degraded-but-OK. | Airbag (hard) · live video call (firm) · a slightly slow app (soft). |
| **MBD (Model-Based Design)** | You design the software by *drawing a model* and simulating it, instead of writing code by hand first. | Like sketching a building in CAD and testing it for wind before pouring concrete. |
| **RCP (Rapid Control Prototyping)** | Quickly trying a controller on real hardware to see if your idea works. | A test kitchen before opening the restaurant. |
| **MIL / SIL / PIL / HIL** | Testing at progressively more "real" levels: **M**odel, **S**oftware, **P**rocessor, **H**ardware **in-the-loop**. | Rehearsing a play: read-through (MIL) → in costume (SIL) → on the real stage (PIL) → full show with audience & lights (HIL). |
| **Fixed-point scaling** | Doing math with *whole numbers* instead of decimals, because cheap chips lack floating-point hardware. | Counting in whole cents (integer) instead of dollars-and-cents (decimal). |
| **WCET** | The *guaranteed maximum* time a piece of code could ever take. | The worst-possible commute you plan for — not the average. |
| **Scheduling** | Deciding *when* each task runs and on *which* resource. | A kitchen deciding the order of dishes so everything arrives hot and on time. |
| **Deadline** | The latest allowed moment a task may finish. | "The train leaves at 8:00." |
| **Sampling / Nyquist** | Measuring a continuous signal often enough to reconstruct it perfectly. | The wagon-wheel-goes-backwards effect in old films = sampling too slowly. |

> 💡 **If you remember nothing else:** "real-time" does **not** mean "fast" — it means **predictable and on time**. That single idea explains most of the course.

### How to use this guide
1. Skim this orientation once.
2. Go lecture by lecture; the **📖 Plain language** boxes explain the hard parts.
3. Finish with the **Formula & Cheat Sheet** and **Likely Exam Questions**.
4. The two highest-value exam skills are the **WCET worked example (§10.8)** and the **ASAP/ALAP scheduling problem (§S.7–§S.10)** — practise those by hand.

---

## 📑 Table of Contents

| # | Lecture | Source PDF | Core Topic |
|---|---------|-----------|------------|
| 1 | **Introduction** | `VL_01` | Course organisation, grading, learning outcomes |
| 2 | **Real-Time & Embedded Systems I** | `VL_02` | Definitions, motivation, accidents, concept of time, deadlines |
| 3 | **Real-Time & Embedded Systems II** | `VL_03` | Hard/Firm/Soft tasks, system block diagrams, history & classification |
| 5 | **Software Requirements & Model-Based Design** | `VL_05` | SRS, IEEE life cycle, MBD workflow, ROI, fixed-point, design patterns |
| 6 | **Time, Clocks & Signals** | `VL_06` | RT properties, temporal order, clocks/drift, A/D–D/A, sampling theorem |
| 10 | **Worst-Case Execution Time (WCET) Analysis** | `VL_10` | Timing correctness, metrics, static WCET, worked example |
| – | **Task Scheduling for Embedded RT Software** | `IT_MBS_Scheduling` | Problem/resource graphs, ASAP/ALAP, mobility, list scheduling, binding |

➡️ Jump to the **[Beginner's Orientation](#-beginners-orientation--start-here)**, the **[Exam Formula & Cheat Sheet](#-exam-formula--cheat-sheet)**, or the **[Likely Exam Questions](#-likely-exam-questions)**.

---

## 🎓 Lecture 1 — Introduction (`VL_01`)

### 1.1 Course Identity
- **Title:** Model-based Software / Real-time Software **IT-MBS** — *From system modelling to automated code generation — a model-based toolchain.*
- **Instructor:** Prof. Dr. Mathias Lindemann — `mlindemann@hs-bremerhaven.de` — Office Bd Z, room Z 1030 — Tel. 0471-4823-157. Online meetings possible.
- **Lab Technician / IT Support:** Kai Wolfram — `kwolfram@hs-bremerhaven.de` — Office Bd C, C4 — Tel. 0471-4823-156.

### 1.2 Information & Communication
- Learning platform **ELLI** → `http://elli.hs-bremerhaven.de`
  - Path: *Magazin » Lehre & Studium » Studiengänge » Embedded Systems Design » ESD S26 » IT-MBS …*
- **All** course communication runs through ELLI: lab groups, lecture slides, lab exercises, exam & test info, email.
- Pass key for course material: **`IT-MBS_SS26-ESD`**
- Direct course link: `https://elli.hs-bremerhaven.de/goto.php/crs/429068`
- News from Department 1 (Infobox on ELLI): `http://www1.hs-bremerhaven.de/fb1/spplan/`
- If you lack access to the Bremerhaven UAS email server → fill in the **ZBRV** access form.
- **Join only one** lab group.

### 1.3 Workload Estimation (6 Credit Points)
> **1 credit point = 30 h student effort** → 6 CP = 180 h.

| Category | Hours |
|----------|-------|
| **Presence — Class** (14 × 1.5 h) | 21 h |
| **Presence — Lab** (14 × 1.5 h) | 21 h |
| Preparation & wrap-up (14 × 1.5 h) | 21 h |
| Library & reading (14 × 2 h) | 28 h |
| Exam preparation | 20 h |
| Project work | 60 h |
| Organisation | 9 h |
| **Total** | **180 h** |

### 1.4 Proof of Performance & Examinations
- **Written exam — 2 h, graded** → determines the module grade.
- **Study course work — ungraded (pass/fail)**.

### 1.5 Grading Distribution (course work)

| Component | Weight | Details |
|-----------|--------|---------|
| **Project Report** | **70 %** | Team of 3–4; software documentation as a wiki on ELLI; ~36 000 characters ≈ 5000 words ≈ 20 DIN-A4 pages; **submission 07 July 2026** |
| **Presentation** | **30 %** | 15 min presentation incl. product demo + 10 min Q&A; **date 08 July 2026** |

### 1.6 German University Grading System & ECTS (slide 11 — exact table)

**Percentage → German grade ("Fach-Note"):**

| Percentage | German Grade |
|-----------|--------------|
| 100 – 95 | 1,0 |
| 95 – 90 | 1,3 |
| 90 – 85 | 1,7 |
| 85 – 80 | 2,0 |
| 80 – 75 | 2,3 |
| 75 – 70 | 2,7 |
| 70 – 65 | 3,0 |
| 65 – 60 | 3,3 |
| 60 – 55 | 3,7 |
| 55 – 50 | 4,0 |
| 50 – 25 | 5,0 |
| under 25 | 5,0 |

**Equivalent ECTS grades & definitions:**

| ECTS | Label |
|------|-------|
| **A** | Excellent |
| **B** | Very Good |
| **C** | Good |
| **D** | Satisfactory |
| **E** | Sufficient |
| **FX** | Fail |
| **F** | Fail |

**Grade definitions (1–5):**
- **1 = very good** — an outstanding performance.
- **2 = good** — significantly exceeds average requirements.
- **3 = satisfactory** — meets average requirements.
- **4 = sufficient** — despite deficiencies, still meets the requirements.
- **5 = insufficient** — due to significant deficiencies, no longer meets the requirements.

### 1.7 IT-MBS Honor Codex (after Stanford University)
- Indicate on your submission any assistance received.
- **Do not** share actual program code with other students.
- **Do not** look at solutions/program code from other years.
- Be prepared to explain any program code you submit.
- Do not give code to other students if they ask; do not ask to copy code from them.
  → *"Discuss together but program on your own."*
- Source: `http://csmajor.stanford.edu/HonorCode.shtml`

### 1.8 Prior Knowledge & Tools
- Everybody welcome.
- Strong use of **MATLAB/Simulink** and **ANSI C**.
- Prior knowledge of these tools is **good but not required**.

### 1.9 Learning Outcomes & Competences
By the end of the course you can:
- Analyse specifications of embedded software projects; realise and verify them.
- Design and simulate **executable models** → **Rapid Control Prototyping (RCP)**.
- Employ modular structure & create software architectures for embedded systems.
- Implement software modules.
- **Automated code generation.**
- **Fixed-point scaling** of algorithms.
- Efficient modelling and simulation of data for testing → **SIL / PIL / HIL testing**.
- Automated testing of software modules and failure diagnosis.
- Create software in small project teams.
- Understand real-time applications.
- Know basic design and architecture patterns for control.

### 1.10 Literature
- Elicia White, *Making Embedded Systems*, O'REILLY, 2011.
- I. Bertolotti, G. Manduchi, *Real-Time Embedded Systems, Open-Source Operating Systems Perspective*, O'REILLY, 2012.
- Sen M. Kuo, Bob H. Lee, Wenshun Tian, *Real-Time Digital Signal Processing*, WILEY, 2006.
- Thomas Eisenlöffel, *Embedded Software entwickeln*, dpunkt.Verlag, 2012.
- E. A. Lee, P. Varaiya, *Structure and Interpretation of Signals and Systems*, UC Berkeley, 2011.
- Jeff Magee, Jeff Kramer, *Concurrency: State Models & Java Programs*, Wiley, 1999.
- **Giorgio C. Buttazzo, *Predictable Scheduling Algorithms*, Springer, 2011.** ← core scheduling reference.

### 1.11 Links
- `https://www.embedded.com`
- MathWorks MAB guidelines: `https://de.mathworks.com/solutions/mab-guidelines.html`
- `https://de.mathworks.com/help/simulink/mab-modeling-guidelines.html`
- `https://de.mathworks.com/solutions/embedded-systems.html`

---

## 🧮 Lecture 2 — Embedded & Real-Time Systems I (`VL_02`)

### 2.1 What is an Embedded System?
- An **electro-mechanical system designed to perform a specific function.**
- Hardware and software are **highly specialised** to their application (embedded into a technical context).
- Designed for **control, monitoring and signal processing** in: household, telecommunication, medical equipment, industrial, consumer products.
- **98 % of all microprocessors** are components of embedded systems.
- Must **react within precise time constraints** to events in the environment.
- **Correct behaviour depends on the value of the computation AND on the time at which results are produced.**

### 2.2 Applications (examples)
Chemical plant control · control of complex production processes · railway switching systems · automotive applications · flight control systems · environmental acquisition & monitoring · telecommunication systems · medical systems · industrial automation · robotics · space missions · consumer electronic devices · multimedia systems · smart toys · virtual reality.

### 2.3 Motivation — why careful engineering matters
- Real-time computers running the application are **embedded into the system to be controlled.**
- Classical real-time software was often built by:
  - Writing large portions of code in **assembly language**
  - Programming timers
  - Writing low-level device drivers
  - Manipulating **task and interrupt priorities**
- **Consequences:** tedious programming, difficult code understanding, difficult maintainability, difficult verification of time constraints.
- Control software produced by **empirical techniques can be highly unpredictable.**
- Consequences of a failure can be **catastrophic** — injuring people or causing serious environmental damage.
- A **high percentage of accidents are caused by software bugs or runtime errors** in the control system.

### 2.4 Famous Accidents (know these examples — exam-favourite)

| Accident (year) | Root cause |
|-----------------|-----------|
| **Toyota Unintended Acceleration** (2009–2010) | Software bugs causing unintended acceleration via faulty **electronic throttle control (ETC)**. |
| **Therac-25 Radiation Therapy** (1985–1987) | **Race conditions** + inadequate software testing → fatal radiation overdoses. |
| **Mars Climate Orbiter Loss** (1999) | **Unit mismatch** (Imperial vs. Metric) in navigation software → spacecraft destruction. |
| **Ariane 5 Rocket Explosion** (1996) | **Integer overflow** during launch sequence → rocket self-destruction. |
| **Boeing 737 MAX** (2018–2019) | **MCAS** software malfunction causing automated nose-down inputs → two fatal crashes. |

### 2.5 Significant Laws (humorous but quoted in the lecture)

| Law | Statement |
|-----|-----------|
| **Murphy's constant** | *"If something can go wrong, it will go wrong."* (E. Murphy, 1949) |
| **Johnson's first law** | Damage to an object is proportional to its value. |
| **Green's law** | If a system stops working, it will do it at the worst possible time. |
| **Green's corollary** | If a system is designed to tolerate a set of faults, there will always exist an idiot skilled enough to cause a non-tolerated fault. |
| **Troutman postulates** | 1. Any software bug will tend to maximise the damage. 2. The worst software bug will be discovered 6 months after the field test. |
| **Sodd's second law** | Sooner or later, the worst possible combination of circumstances will happen. |
| **Sodd's corollary** | A system must **always be designed to resist the worst possible combination of circumstances.** Dummies are always more skilled than the measures taken to keep them from harm. |

### 2.6 The Concept of Time in Real-Time Computing
- **Definition of time:** correctness of results depends on **timing**, not just logical outcomes; timing of result production is crucial.
- **Meaning of "real":** system reactions must match external events in real time; internal system time must align with external environmental time.
- **Common misinterpretation:** real-time is often wrongly associated with being **"fast."** *"Fast"* is relative and doesn't capture the essential characteristics.
- **Source:** G. Buttazzo, *Hard Real-Time Computing Systems.*

**Generic control-loop reference (slide 9):**
```
ENVIRONMENT ──► Sensory System ──► Control ──► Actuation System ──► ENVIRONMENT
        ▲                                                         │
        └─────────────────────────────────────────────────────────┘
```

### 2.7 Real-Time as an Environment-Dependent Concept
- Effective real-time operation depends on the **pace of events in the environment.**
- Example: slow animals (turtles) can effectively respond to their environment; fast animals (flies, mice) can still be overwhelmed by anomalously fast events.
- **Predictability vs. speed:** real-time systems prioritise **meeting individual timing constraints** rather than merely maximising average response times.
- Example of failure from disregarding environmental dynamics: **Ariane 5.**

### 2.8 Impact of Time in Computing Systems
- Time is a **critical dimension** in real-time systems.
- Real-time performance relies on **timely reactions to external events.**
- **Objective of *fast* computing:** minimise the **average response time** of a set of tasks.
- **Objective of *real-time* computing:** meet the **individual timing requirement of each task.**
- **Rather than being fast, a real-time system must be predictable.**

> 📖 **Plain language:** "Real-time" is often misread as "very fast." It really means **on time and predictable**. A system that usually responds in 1 ms but *sometimes* takes 50 ms is a *bad* real-time system; one that reliably takes 8 ms *every single time* is a *good* one.
> *Analogy:* a train that always arrives exactly on schedule is more useful than a sports car that is usually fast but occasionally stuck for an hour. **Reliability of timing beats raw speed.**

### 2.9 Deadlines & Real-Time System Types (★ core definition)
A real-time task is characterised by a **deadline** — the maximum time within which it must complete. In critical applications, **a result produced after the deadline is not only late but wrong.**

| Type | Definition |
|------|-----------|
| **Hard** | Producing results after the deadline may cause **catastrophic consequences** on the controlled system. |
| **Firm** | Results after the deadline are **useless**, but cause **no damage.** |
| **Soft** | Results after the deadline still have **some utility**, but cause **performance degradation.** |

> 📖 **Plain language:** The label simply answers *"how badly does being late hurt?"*
> *Analogy:* **Hard** = an airbag fires too late → people die. **Firm** = a video call drops a frame → it's gone forever, but nobody is hurt. **Soft** = your phone takes an extra second to open an app → annoying, but still useful.

---

## 🧩 Lecture 3 — Real-Time & Embedded Systems II (`VL_03`)

### 3.1 Quiz — Classify Tasks: Hard / Firm / Soft
The following list appears as a quiz; the answers (slides 4 & 5) are given below.

**Examples of HARD real-time tasks:**
- Sensory data acquisition
- Data filtering and prediction
- Detection of critical conditions
- Data fusion and image processing
- Actuator servoing
- Low-level control of critical system components
- Action planning for systems that tightly interact with the environment

**Examples of FIRM real-time tasks:**
- Video playing
- Audio/video encoding and decoding
- On-line image processing
- Sensory data transmission in distributed systems

**Examples of SOFT real-time tasks:**
- The command interpreter of the user interface
- Handling input data from the keyboard
- Displaying messages on the screen
- Representation of system state variables
- Graphical activities
- Saving report data

> *(A good rule of thumb for the exam: anything life-/mission-critical or sensor/actuator-adjacent = **hard**; multimedia where a dropped frame is useless but harmless = **firm**; user-interface / cosmetic = **soft**.)*

### 3.2 System Block Diagrams (4 canonical structures)

**(a) Generic control system**
`Input → Controller → System ⇄ Environment` (a simple feedback loop where the System and Environment interact bidirectionally).

**(b) Feedback (closed-loop) control system**
The **System** is a dashed box containing **Plant + Actuators + Sensors.**
```
Input ──► (⊕ error) ──► Controller ──► Plant ──► Actuators ──► ENVIRONMENT
                         ▲                                                   │
                         └──────── feedback ── Sensors ◄─────────────────────┘
```
The controller compares the **Input (reference)** with the **feedback (measured output)** to form an **error signal**, which drives the Plant. This is **closed-loop control.**

**(c) Monitoring system** *(no control, no feedback)*
```
ENVIRONMENT ──► Sensors ──► Real-Time System ──► Display ──► USER
```
It only **observes** the environment and **reports** to the user; it does **not** act on the environment.

**(d) Open-loop control system** *(control but no feedback)*
```
Sensory Input ┐
              ├─► Real-Time System ──► Actuators ──► ENVIRONMENT
User Input    ┘
```
It controls the environment based on sensory/user inputs but **does not measure the result** — there is **no feedback loop.**

| System | Acts on environment? | Has feedback? |
|--------|:----:|:----:|
| Monitoring | ❌ (only reports) | ❌ |
| Open-loop | ✅ | ❌ |
| Feedback (closed-loop) | ✅ | ✅ |

> 📖 **Plain language:** **Feedback (closed-loop)** means the system *looks at the result of its own action and corrects itself*. Most real control systems are closed-loop. The key distinguishing question is always: *does it act on the world?* and *does it check the result?*
> *Analogy:* **Cruise control** is closed-loop (it measures your speed and nudges the throttle to match the target). A **toaster** is open-loop (it runs for a fixed time and never checks if the bread is actually done). A **home weather station** is monitoring-only (it just watches and reports, never acts).

### 3.3 Embedded System vs. PC

| Property | **Embedded System** | **PC** |
|----------|---------------------|--------|
| Hardware/Software | Special-purpose | Generic HW + various application SW |
| Operating system | May or may not have one | General-purpose OS |
| Design target | Specific application | Various applications |
| Programmability | **Cannot** be changed by end-user | Freely programmable by end-user |
| Execution behaviour | Mostly **deterministic** | Often **non-deterministic** |
| Real-time | Often **hard real-time** required | Real-time performance less important |

### 3.4 History & Classification of Embedded Systems
**History:**
- First recognised modern embedded system: the **Apollo Guidance Computer** (MIT, for the lunar expedition).
- **June 1963.**
- **36 K words** fixed memory, **2 K words** erasable.
- **2.048 MHz** clock, **11 instructions**, **16-bit** word logic.
- **5000 ICs** used in the design.

**Modern classification (4 dimensions):**
1. **Generation:** 8 / 16 / 32 bit, SoC (System-on-Chip).
2. **Complexity & performance:** small / medium / large.
3. **Deterministic behaviour:** deterministic / non-deterministic; **hard / soft.**
4. **Triggering:** **event-triggered / time-triggered.**

---

## ⚙️ Lecture 5 — Software Requirements & Model-Based Design (`VL_05`)

### 5.1 MBD Enables Continuous Integration & Agile Development
- **Continuous integration & testing (infinity-loop / DevOps figure):**
  - **Development (incl. Agile)** cycle: **PLAN → DESIGN → BUILD → TEST.**
  - Central bridge: **CONTINUOUS INTEGRATION / CONTINUOUS DELIVERY.**
  - **Operations & Maintenance** cycle: **DEPLOY → OPERATE → MONITOR.**
- **Agile practices figure:** iterative simulation loop ("REAL VIRTUAL SIMULATION") asking three questions:
  1. *"Viable system?"* (innermost)
  2. *"Suitable controller?"*
  3. *"Works in different situations?"* (outermost)
  - Linear pipeline beneath: **System Simulation → RCP → HIL → (delivery arrow).**
  - Agile phases: **Backlog → Definition of Ready → Definition of Done → Delivery.**

### 5.2 Software Requirements Specification (SRS)
- Great products need great software → efficient software needs a **well-structured architecture** → a robust/flexible architecture is based on **requirements** → requirements & specifications are the basis for all software projects.
- **Requirements** = what the **customer needs** / what a product **must fulfil.**
- **Specifications** = what the product / software **does.**
- ➡️ *Perform a requirements analysis and follow the specification!*

**IEEE Software Life Cycle standards (memorise the abbreviations):**

| Abbr. | Standard | IEEE |
|-------|----------|------|
| **SQA** | Software Quality Assurance | IEEE 730 |
| **SCM** | Software Configuration Management | IEEE 828 |
| **STD** | Software Test Documentation | IEEE 829 |
| **SRS** | Software Requirements Specification | IEEE 830 |
| **V & V** | Software Verification & Validation | IEEE 1012 |
| **SDD** | Software Design Description | IEEE 1016 |
| **SPM** | Software Project Management | IEEE 1058 |
| **SUD** | Software User Documentation | IEEE 1063 |

### 5.3 SRS Outline (after A. Stellmann, *Applied Software Project Management*, 2005)
1. **Introduction** — Purpose · Scope · System Overview (incl. charts) · References.
2. **Definitions.**
3. **Use Cases.**
4. **Functional Requirements.**
5. **Non-Functional Requirements** (non-behavioural / software attributes) — e.g. availability, efficiency, flexibility, integrity, performance, reliability, reusability, robustness, scalability, usability.

**Important elements of a System Performance Specification:** Interfaces (System, User, Hardware, Software, Communication) · Memory constraints · Product functions · User characteristics · Functional requirements · Non-functional requirements · Performance · Design constraints (standards compliance).

### 5.4 Properties of a Good SRS
Correctness · Unambiguous · Completeness · Consistency · Ranking for importance · Verifiable · Modifiable · Traceability.

### 5.5 Challenges for Modern Software Development
- Early identification of system-level problems (**feasibility**).
- Link requirements to design → **early verification.**
- Simulate system behaviour **before prototypes exist** → **executable designs.**
- Continuous testing and verification.
- Ahead of schedule → **Time-to-Market (TtM).**
- *(Causes for embedded systems being late — VDC Embedded SW Strategic Market Intelligence Report.)*

### 5.6 Development Costs & ROI: MBD vs. Non-MBD
*(Survey of 564 developers — EmbeddedMarket forecasters.)*

**By industry:**

| Industry | MBD cost | Non-MBD cost | MBD advantage |
|----------|---------:|-------------:|--------------:|
| Telecom / Datacom | $3,224,478 | $6,279,861 | **94.9 %** |
| Auto / Transportation | $2,270,597 | $3,151,078 | 38.8 % |
| Industrial Automation | $1,605,783 | $1,593,047 | −0.8 % |
| Medical | $1,265,059 | $2,269,310 | 79.4 % |

**By world market:**

| Region | MBD cost | Non-MBD cost | MBD advantage |
|--------|---------:|-------------:|--------------:|
| North America | $3,153,452 | $3,921,519 | 24.4 % |
| Europe | $2,722,134 | $3,744,894 | 37.6 % |
| Asia | $3,374,067 | $10,189,266 | **202 %** |

### 5.7 Success Factors & MBD Workflow
- **Classic SW Development → MBD & Code Generation → RCP & Integration of Continuous Testing.**
- Benefits of MBD & code-gen: work with models from concept to implementation; early verification & test reusability; traceable & testable requirements (executable design); **decrease of development time (TtM).**

**MBD Process Workflow (V-model compliant, A/B/C samples):**

| Phase | Activities |
|-------|-----------|
| **A-sample** (Algorithm design, RCP) | Rapid changes; HW/SW/digital prototyping; online debugging; quick build-up & changes; graphical documentation; **early developer test (MIL)**; requirement linking & traceability |
| **CodeGen** | Scaling of model into **fixed point** (C knowledge needed); developer testing (**SIL, PIL**); integrated **MISRA & ISO** checks; implementation on target µC |
| **B-sample** | Vehicle test data |
| **Software design** | Re-run code on RCP |
| **C-sample** (Series Code) | V-model compliant |
| **Target-independent function code** | ANSI-C / VHDL |
| **Software / VHDL on target → Released software / VHDL on target** | Series integration |
| **Target-dependent base software** | HW-specific glue |
| **Function: Living Spec.** | Model stays the living specification |

**The MBD / RCP & Product-Maturity matrix (QUALITY diagram, slide 16):**
- Vertical axis: **QUALITY** (Q-U-A-L-I-T-Y).
- Horizontal axes: **CHANGE** ↓ (gets harder/costlier), **COSTS** ↑, **PRODUCT MATURITY** → (A → B → C).
- Phases left→right: **Functional design → Prototyping & Requirement engineering → Proof of concept → Functional validation with A-sample → … → Released software on target.**
- Green arrow = **Intensive customer support.**
- **Take-away:** early changes are cheap, late changes are expensive — so find errors early via simulation (MIL/SIL/PIL/HIL). MBD raises quality and lowers cost across A/B/C samples.

> 📖 **Plain language — the four "in-the-loop" tests (very exam-relevant, easy to confuse):** As you move your model toward the real product, you test it at each level, swapping one *simulated* part for a *real* part at a time:
> - **MIL — Model-In-the-Loop:** test the *model* against a *model* of the environment. Everything is simulation. (Cheapest, earliest.)
> - **SIL — Software-In-the-Loop:** the *auto-generated code* runs on your PC; the environment is still simulated.
> - **PIL — Processor-In-the-Loop:** the code runs on the *actual target chip* (still on your desk, no real hardware attached yet).
> - **HIL — Hardware-In-the-Loop:** the code runs on the real chip, wired to *real electronics/hardware*; only the outside world is faked by a fast simulator.
>
> *Analogy:* rehearsing a play — **MIL** is a read-through, **SIL** is a run in costume, **PIL** is on the real stage, **HIL** is the full show with audience and working lights. Each step catches errors the previous one couldn't.

### 5.8 Advantages of Model-Based Design (seamless path prototype → series code)

| Classic (drawbacks) | MBD (advantages) |
|---------------------|------------------|
| Requirements & Spec: **Text documents** → prevent rapid iteration | **Executable specification** |
| Design: **Physical prototypes** → incomplete, expensive | Complete system & environment model; block-diagram description; early req. validation |
| Implementation: **Manual coding** → unlinked tools, human errors | Incremental design system→impl.; accurate HW-specific simulation (**MIL**); find flaws before impl.; no manual coding errors |
| Test & Verification: **Incomplete testing** → errors found late | **Automatic target code generation**; improved testability (**SIL, PIL, HIL**); continuous test & verification; early error detection; **re-use of test suite**; real-time simulation |

### 5.9 Common Tasks in MBD & Design-Pattern Triggers
- **Fixed-Point Scaling:** prepare model for µC (8/16/32 bit); separate calculation from control; consider hardware constraints.
- **Module Structure Design:** intuitive system modelling; enable continuous testing; early verification (MIL, SIL, PIL, HIL).
- **Question:** *What are appropriate design patterns & guidelines for these tasks? When are design patterns required?*

### 5.10 Integrating MBD Functions into Base Software
- **Start:** separate development of **"Base Software"** and **"Model-Based Designed functions."**

| Base Software | MBD Functions |
|---------------|---------------|
| Related interfaces (LIN, CAN, PWM, IOs, …) | Model functions |
| Software architecture & time-slice model | Model functional architecture |
| Module test | Verify with **MIL, SIL, PIL**; verify with **RCP**; generate target code |

- **End:** Integration of MBD functions into Base Software → **Automated series code generation (ANSI-C).**
- Example target controller: **78K0R 1805 (UPD78F1805MCA-CAB-G)** — **RAM 2048 Byte, ROM 32 KB.**

### 5.11 Benefits of MBD (RCP & product maturity)
Concept & specification available during concept phase · code size & µC performance known early · elimination of coding failures · change management via agreed specification · optimised Time-to-Market · reusable algorithm code for target hardware.

### 5.12 Programming-Language Popularity (slides 17–20)
- **TIOBE Index, April 2021** (top 10): C 14.32 % · Java 11.23 % · Python 11.03 % · C++ 7.14 % · C# 4.91 % · Visual Basic 4.55 % · JavaScript 2.44 % · Assembly 2.32 % · PHP 1.84 % · SQL 1.83 %.
- **Embedded systems usage ("C rules the world", cnx-software; N=880 in 2017 / N=1217 in 2015):** C **56 %** (2017) / 66 % (2015) · C++ 22 % / 19 % · Assembly 4 % / 3 % · Python 3 % / 2 % · Java, C#, LabVIEW, MATLAB ≈ 2 %.
- **IEEE Spectrum — Language Rank for Jobs 2020 (top, normalised):** Python 1 · Java 0.588 · C++ 0.538 · C 0.4641 · JavaScript 0.4638 · C# 0.3973 · SQL 0.3397 · Go 0.2157 · TypeScript 0.1794 · …
- **IEEE Spectrum 2023 (embedded-tinted ranking):** Python 100.0 · **C 98.0** · C++ 85.2 · Assembly 66.6 · Arduino 61.7 · C# 59.5 · Rust 50.2 · Ada 47.8 · D 46.0 · Forth 38.9.
  → **"C rules the world"** of embedded systems, hence the course's focus on **ANSI C** code generation.

### 5.13 Module Structure Design — Real-Time Controller (Standard Pattern for Event-Driven Systems)
Separation of concerns:
```
Physical Environment (Plant Dynamics, Mechanics, Electronics)
        │  Sensor ▲ / Actuator ▼
   ┌────┴─────────────────┴────┐
   │  Controller Logic  ◄──────┤   ← event-driven processing, modal/control logic
   │  Numerical Calculation     │   ← arithmetic (fixed-point scaled)
   └────────────────────────────┘
        Control Signals / Numeric Signals
```
**Enables:** event-driven processing of signals · **separation of control and calculation** · stepwise modelling & integration · in-the-loop module testing (**SIL, PIL, HIL**).

### 5.14 Hierarchical Structures (modelling guidelines)
- Two examples shown (Top Layer + Controller A, Structure Layer).
- **Description with sample time.**
- **Signal flow from left to right** — **except the feedback controller.**
- Inputs (1–4) → block(s) → Outputs (1–4).

### 5.15 Fixed-Point Scaling Design Pattern
- **Modeling guideline for Simulink/Stateflow: separate calculation from control.**
- Use **Stateflow** for **modal logic** — where the control function at the current time depends on a combination of **past and present logical conditions.**
- If a function primarily involves **complicated logical operations → use Stateflow.**
- If the primary nature is **numerical** but with some **simple logical operations** to support the arithmetic → **implement the simple logic within Simulink** (embedded simple math + embedded simple logic).
- ➡️ *This ensures efficient fixed-point scaling of the numeric model parts.*

> 📖 **Plain language — fixed-point scaling:** Cheap microcontrollers often **cannot do floating-point math** (no decimal point in hardware). So instead of computing `3.14`, you multiply everything up into whole numbers, do the math with integers, then divide back down. *Scaling* means choosing how many digits to reserve for the integer part vs. the fraction part.
> *Analogy:* working only in *cents* (integers) instead of *dollars-and-cents* (decimals). You trade a little precision and some bookkeeping for the ability to run fast on cheap hardware.

### 5.16 Design Patterns in MBD
- Provide a **hands-on solution to recurring problems & common tasks.**
- **Problems:** direct control of tasks/subsystems with complex logic; manual creation of common flow-graph structures; redeveloping known models repeatedly; different implementations reduce readability.
- **Solution:** built-in design patterns in the **Simulink/Stateflow library.**
- **Benefit:** create common flow-graph patterns quickly, easily & in a standard format; increased **readability, traceability & testability**; reuse of patterns.

### 5.17 Summary — Advantages vs. Drawbacks of MBD

| **Advantages** | **Drawbacks** |
|----------------|---------------|
| Quick build-up of algorithms & prototypes | High costs for tooling (~41 k€ per seat) |
| High modularity & transparency | Complex tool chain |
| Early functional validation (MIL, test data) | Extra step: floating-point → fixed-point model |
| Seamless way to generate code from the algorithm | High costs for standard RCP environments (MABx ≈ 14 k€) |
| Test & design in one environment (MIL, SIL, PIL) | |
| Requirements linkage | |

---

## ⏱️ Lecture 6 — Properties of RT Systems, Time, Clocks & Signals (`VL_06`)

### 6.1 Typical Properties of Real-Time Systems
- **Embedded:** component of a larger HW/SW system; controls a technical system.
- **Interaction with external environment** (mostly non-human): **sensors** monitor, **actuators** control.
- **Reactive:** often **event-driven**; must react to external stimuli; reaction is often **state-dependent.**
- **Timing constraints:** input data & events must be processed within given **deadlines.**
- **Concurrent:** several control activities executed really simultaneously (parallel) or **interleaved** in time.
- **Distributed:** runs on **multiple nodes (processors) connected by a network.**

### 6.2 Embedded System (detailed characteristics)
> *(Almost) all RT systems are embedded systems, but **not every embedded system is an RT system.***

- A technical system in which a software-controlled computing system is embedded.
- Usually **monitors, controls or regulates** a technical process.
- Usually **not visible from the outside** (no PC with keyboard/screen).
- Often **not freely programmable** (fortunately).
- User interfaces are often very special or **missing completely.**
- **Development platform ≠ target platform** (mostly different).
- Hardware resources are often **very limited** (costs, energy, weight, space, …).

### 6.3 Concurrent Tasks & Scheduling (first introduction)
RT systems must perform computations/tasks **concurrently.** For **single-core processors** an order for task execution must be defined → **Scheduling.**
- **Non-preemptive scheduling:** a started task **cannot be interrupted** (even if more urgent tasks are waiting).
- **Preemptive scheduling:** a started task **can be interrupted/displaced** by a more urgent task.

### 6.4 Time and Order
- RT systems process **physical information in relation to time** (unit: **second [s]**; e.g. speed in m/s).
- Global time in **cyber-physical** RT systems must be based on the metric of the **physical second.**
- In distributed systems, nodes must process events in the **same consistent order** (ideally the temporal order in which they occur).
- A **global time base** is necessary to establish a consistent temporal order for **time-stamps of events.**

### 6.5 Temporal Order (Kopetz-style model)
- Newtonian real time = a directed **timeline** of an infinite, dense, ordered set `{T_i}` of **instants** (points in time).
- The section between two instants is a **duration d.**
- **Events e** take place at an instant; events have **no duration** (they indicate *when* something happens).
- Events at the same instant are **simultaneous.**
- **Instants are totally ordered.**

### 6.6 Digital Physical Clocks
- A physical oscillation mechanism periodically increases a **counter** to measure time.
- Typical crystal-oscillator frequencies: **kHz, MHz.** CPUs/phones need **GHz.**
- Precise frequency multiplication is needed → **Phase-Locked Loop (PLL):** a circuit that synchronises the output oscillator's frequency with a **reference signal** using their **phase difference.**
- A **reference clock** in perfect sync with the international time standard is required.
- Duration between two events e1, e2 is measured by counting **microticks** of the reference clock.

### 6.7 Clock Drift (★ formula + table)
Clocks deviate from the reference clock over time if not resynchronised. Drift rates vary due to **temperature** and **ageing of the crystal.** Resonator data sheets define the maximum drift rate.

**Drift rate:**

$$\rho = \left| \frac{f_k}{f_z} - 1 \right|$$

- `f_k` = clock frequency · `f_z` = reference clock frequency.

| Clock Type | Drift Rate [s/s] |
|-----------|-----------------:|
| Quartz | 10⁻⁵ |
| Pendulum | 10⁻⁶ |
| Atom | 1.5 × 10⁻¹⁴ |
| Atom (laser-cooled) | 10⁻¹⁵ |

> 📖 **Plain language — clock drift:** No two clocks tick at *exactly* the same rate. Over time they drift apart — and cheap quartz crystals drift more when they get hot or old. In a system spread across several computers, this means two machines may quietly disagree about *when* something happened.
> *Analogy:* two wristwatches set to the same second will slowly disagree over the months — unless you occasionally re-sync them. Atomic clocks are the "radio time signal" that barely ever drifts.

### 6.8 Time Standards (three relevant ones)
- **Epoch** = the origin of a time base.
- **TAI — International Atomic Time:** defines the second as **9 192 631 770 periods** of a specified transition of the **cesium-133 atom.** Epoch: **1 January 1958, 00:00 GMT.** TAI is a **chronoscopic** timescale (no discontinuities).
- **UTC — Universal Time Coordinated:** replaced **GMT** in **1972.** **Not chronoscopic** — uses **leap seconds** (one-second adjustments) to stay close to mean solar time.
- **UNIX / POSIX Time:** seconds since **1 January 1970 (UTC)**, **not** counting leap seconds.

### 6.9 Fundamental Limits of Time Measurement
- The time-stamp of an event observed by two nodes can differ by **one tick** → may cause **wrong temporal order.**
- The true duration `d` of an observed interval may be **±2 ticks** wrong.

### 6.10 Example — High-Speed Printing
- Paper runs at up to **100 km/h.**
- All printing stations (different colours) must be synchronised so deviation between prints is **< 1 µm.**
- Rollers can be coupled **mechanically by shafts**, but **better:** precise timing via **synchronised clocks** in each station.

### 6.11 Analog vs. Digital Signals (★ definitions)
- **Analog signal** = **continuous-time + continuous amplitude.**
- **Digital signal** = **discrete-time + discrete amplitude.**
- **Analog signals** matter because we must interface with the **real world**, which is analog by nature.
- **Digital signals** matter because they enable **Digital Signal Processing (DSP)**, which has practical & performance advantages.

### 6.12 Analog vs. Digital Systems
- **Analog system** = analog input + analog output.
  - *Advantages:* easy to interface to the real world; no A/D or D/A converters; speed not dependent on clock rate.
- **Digital system** = digital input + digital output.
  - *Advantages:* **re-configurability** via software; greater control over accuracy/resolution; **predictable & reproducible** behaviour.

### 6.13 Analog-to-Digital Conversion (3 stages)
Pipeline: **Sampler → Quantizer → Coder.**

```
Analog signal xₐ(t) ──[Sampler]──► Discrete-time signal x(n)
                                              │
                                        [Quantizer]
                                              ▼
                                   Quantized signal xq(n)
                                              │
                                          [Coder]
                                              ▼
                                  Digital signal  0 1 0 1 1 …
```

1. **Sampling** — conversion from continuous-time to discrete-time by taking samples at discrete instants. **Uniform sampling:** `x(n) = xₐ(nT)`, where `T` is the **sampling period** and `n ∈ ℤ`.
2. **Quantization** — conversion from discrete-time continuous-valued to discrete-time **discrete-valued.** **Quantization error:** `eq(n) = xq(n) − x(n)` for all `n ∈ ℤ`.
3. **Coding** — representation of each discrete value `xq(n)` by a **b-bit binary sequence.** Example mapping (3-bit):

| Value | Code | | Value | Code |
|:--:|:--:|---|:--:|:--:|
| 0 | 000 | | 4 | 100 |
| 1 | 001 | | 5 | 101 |
| 2 | 010 | | 6 | 110 |
| 3 | 011 | | 7 | 111 |

### 6.14 The Sampling Theorem (Nyquist–Shannon) (★ exam formula)
> If the highest frequency contained in an analog signal `xₐ(t)` is `Fmax = B` and the signal is sampled at a rate **`Fs > 2·Fmax = 2B`**, then `xₐ(t)` can be **exactly recovered** from its samples using the interpolation function

$$g(t) = \frac{\sin(2\pi B t)}{2\pi B t} \quad\text{(sinc function)}$$

- **`FN = 2B = 2·Fmax`** is the **Nyquist rate.**
- **Sampling period:** `T = 1/Fs = 1 / (sampling frequency).`
- **Band-limited interpolation:** `xₐ(t) = Σₙ xₐ(nT)·g(t − nT) = Σₙ x(n)·g(t − nT)`, where `xₐ(nT) = x(n)`.
- ⚠️ Sampling below the Nyquist rate causes **aliasing** (irreversible distortion).

> 📖 **Plain language — the sampling theorem:** To digitize a real-world signal (sound, temperature, position…) without *losing* information, you must sample it **more than twice as fast** as its fastest change. Sample too slowly and a fast signal *disguises itself* as a slow one (**aliasing**) — and once that happens you can never recover the truth.
> *Analogy:* the **wagon-wheel effect** in old films — wheel spokes appear to spin *backwards* because the camera (24 frames/s) samples too slowly for the fast-spinning wheel. The wheel isn't really reversing; the sampling *lied* to you. That lie is aliasing.

### 6.15 Digital-to-Analog Conversion (reconstruction)
- **Common interpolation approaches:** band-limited (sinc) interpolation · **zero-order hold** · **linear interpolation** · higher-order (e.g. **splines**).
- In practice, a **"cheap" interpolation plus a smoothing (reconstruction) filter** is used.

### 6.16 A Practical DSP System
```
Analog ──[Anti-aliasing Filter]──[Sample & Hold]──► A/D ──► DSP ──► D/A ──► [Reconstruction Filter] ──► Analog
signal                                                                               (smoothed) signal
```
- A real DSP system does **not** use idealised A/D & D/A models.
- **Anti-aliasing filter:** ensures the analog input has **no frequency components above half the sampling frequency** (to obey the sampling theorem). ⚠️ **This process is irreversible.**
- Intermediate signals: **sampled-data signal**, **cts-time dst-amp "staircase" signal**, **digital signal**.

---

## ⏳ Lecture 10 — Worst-Case Execution Time (WCET) Analysis (`VL_10`)

### 10.1 Where WCET Fits in the Course (the pipeline)
```
Model-Based Design ──► Code Generation / Implementation ──► WCET Analysis ──► Scheduling (ASAP/ALAP) ──► Schedulability Analysis
"What should it do?"      "How is it implemented?"           "How long can     "When should it        "Will all deadlines
                                                              it take?"          execute?"              be met?"
```
> **Main message:** *Scheduling is not meaningful without execution-time bounds. WCET provides the execution times `Cᵢ` used by schedulers and schedulability tests.*

### 10.2 Learning Outcomes
- Explain why **timing correctness is part of functional correctness** in RT systems.
- Distinguish **BCET, average execution time, WCET.**
- Explain **measurement-based** vs. **static** timing analysis.
- Perform a **manual static WCET analysis** for small programs.
- Identify **loop bounds, branches, early returns** and the **worst-case execution path.**
- Use WCET values as execution times for scheduling problems.

### 10.3 Real-Time Systems: Timing Correctness (★ definition)
> *A real-time system is correct only if it produces the correct result within the required time.*

| Concept | Meaning |
|---------|---------|
| **Functional correctness** | Does the software compute the right **value**? |
| **Temporal correctness** | Is the result produced before the **deadline**? |
| **Real-time correctness** | **Both** conditions hold simultaneously. |

➡️ **A correct result too late = wrong system behaviour.**

### 10.4 Task Timing Model (parameters used by schedulers)

| Symbol | Meaning | Used for |
|--------|---------|----------|
| **Cᵢ** | Worst-case execution time | Processor demand |
| **Tᵢ** | Period / minimum inter-arrival time | Activation rate |
| **Dᵢ** | Relative deadline | Timing constraint |
| **Rᵢ** | Response time | Schedulability check |

**Schedulability question:** `Rᵢ ≤ Dᵢ` for all tasks.

### 10.5 Execution-Time Metrics (★)
`BCET ≤ Average ≤ WCET`

| Metric | Meaning |
|--------|---------|
| **BCET** (Best-Case Execution Time) | Shortest possible execution time. |
| **Average** | Mean / typical execution time over observed runs. |
| **WCET** (Worst-Case Execution Time) | **Safe upper bound** over **all feasible** executions. |

**Why average is not enough (example):** runs of 4, 5, 4, 6, 5, 22 ms → average **7.7 ms** looks safe under a **10 ms** deadline, but the worst observed case **22 ms** **misses the deadline.** *A task can look safe on average and still miss a deadline.*

> 📖 **Plain language — why WCET matters:** A real-time system must *guarantee* its deadline is met **in the worst case**, not just usually. Plan with the *average* time and you'll be fine 99 times out of 100 — and cause a catastrophe on the hundredth.
> *Analogy:* when designing a bridge you size it for the **heaviest** truck plus the worst storm, not the *average* load. WCET is that worst-case load for a piece of code.

### 10.6 Two Approaches to Determine WCET

| Approach | Idea | Problem / Goal |
|----------|------|----------------|
| **Measurement-based** timing analysis | Run the program on the target and measure execution time for many test cases. | The **true worst-case path may not be triggered.** |
| **Static** timing analysis | Analyse program structure & timing model **without executing** all input cases. | Goal: derive a **safe upper bound.** |

> **In safety-critical systems, *"not observed"* does not imply *"impossible."***

### 10.7 Manual Static WCET Procedure
1. Split program into **basic blocks.**
2. **Count operations** in each block.
3. Determine **loop bounds.**
4. Evaluate **conditional branches.**
5. Select the **worst-case execution path.**
6. **Sum block execution times.**

$$WCET = \max_{\text{over all feasible paths}} \left( \sum \text{operation\_count} \times \text{operation\_time} \right)$$

**Basic block** = a sequence of instructions executed sequentially **without internal branches or jumps.** Execution time is computed **locally**, then combined along paths of the **control-flow graph** (Start → IF → Then/Else → Join).

### 10.8 ★ Worked Example — full manual WCET (the key exam problem)

**Program:**
```
FUNCTION f(int a, int b, int c) {
    LOOP FROM 1 TO 100
        a = a * 2;
        a = a + 7;
    END LOOP;
    IF (c < 0) THEN
        a = 2 * a;
        RETURN a;
    ELSE
        a = c + 2;
    END IF;
    IF (b < 0) THEN
        b = 3 * 3;
    ELSE
        b = 10;
    END IF;
    LOOP FROM 1 TO b
        a = a + a;
    END LOOP
    RETURN a;
}
```
**Operation costs:** `+` 2 ns · `*` 10 ns · `IF` 5 ns · `LOOP` 5 ns · `RETURN` 10 ns · `:=` 2 ns.

**Counting rules (critical!):**
- A loop *"LOOP FROM 1 TO 50"* runs **50 times.**
- The **LOOP operation occurs each iteration AND once more after the last iteration** → for N iterations there are **N+1** LOOP operations.
- A **RETURN** statement **stops the function.**

**Block decomposition:** A = `LOOP 1..100`; B = `IF (c<0)`; C = `IF (b<0)`; D = `LOOP 1..b`. *The WCET path is not necessarily the branch with the largest local cost.*

**Step 2 — Block A (fixed loop), per iteration: `*`,`+`,two `:=`:**
| Operation | Count | Time |
|-----------|------:|------|
| LOOP | 101 | 101 × 5 |
| `*` | 100 | 100 × 10 |
| `+` | 100 | 100 × 2 |
| `:=` | 200 | 200 × 2 |

`T_A = 101·5 + 100·10 + 100·2 + 200·2 = 505 + 1000 + 200 + 400 = 2105 ns`
*(Common error: using 100 instead of 101 LOOP operations.)*

**Step 3 — Block B:**
| Path | Local time | Effect |
|------|-----------|--------|
| THEN | `IF + * + := + RETURN` = 5+10+2+10 = **27 ns** | Function **terminates** |
| ELSE | `IF + + + :=` = 5+2+2 = **9 ns** | Execution **continues** |

➡️ **WCET uses the ELSE path** (9 ns) because the THEN path **returns early.** Feasibility condition for continuation: **`c ≥ 0`.**

**Step 4 — Block C + D (the trickiest part):**
| Branch | New `b` | Final-loop time | Branch + loop + return |
|--------|--------:|-----------------|------------------------|
| THEN (`b = 3*3 = 9`) | 9 | `10·5 + 9·4 + 10 = 96 ns` | `5 + 12 + 96 = 113 ns` |
| ELSE (`b = 10`) | 10 | `11·5 + 10·4 + 10 = 105 ns` | `5 + 2 + 105 = 112 ns` |

➡️ **Choose THEN (113 ns)** — only **1 ns** worse, but still the **WCET path.**
*(`12` = the `b = 3*3` assignment: `*`(10)+`:=`(2); `10·5` because 9 iterations ⇒ 10 LOOP ops.)*

**Step 5 — Total WCET:**

| Contribution | Time |
|--------------|-----:|
| Block A (fixed loop) | 2105 ns |
| Block B (ELSE path) | 9 ns |
| Block C + D (THEN, `b=9`) | 113 ns |
| **Total WCET** | **2227 ns** |

`WCET = 2105 + 9 + 113 = 2227 ns`
Worst-case input condition: **`c ≥ 0` AND `b ≥ 0`** before the second IF. *(Note: at the `b<0` check the THEN branch sets `b=9` ≥ 0, so the second loop runs 9 times.)*

**Sanity check — compare all feasible paths:**

| Path condition | Description | Total time |
|----------------|-------------|-----------:|
| `c < 0` | A → first IF THEN → RETURN | `2105 + 27 = 2132 ns` |
| `c ≥ 0, b < 0` | A → IF ELSE → 2nd IF THEN → `b=9` loop | `2105 + 9 + 113 = 2227 ns` ✅ **max** |
| `c ≥ 0, b ≥ 0` | A → IF ELSE → 2nd IF ELSE → `b=10` loop | `2105 + 9 + 112 = 2226 ns` |

➡️ Worst case is feasible and unique in this model: **2227 ns.**

### 10.9 Common Mistakes in Manual WCET Analysis
- Counting only loop iterations and **forgetting the final loop-control operation** (N+1 rule).
- Choosing a branch because it is **locally longer** although it **returns early.**
- Ignoring that an **assignment after an arithmetic operation** is a **separate operation** in this model.
- **Not checking** whether a worst-case path is **feasible** for some input values.
- Using **average or measured** execution time as if it were WCET.

### 10.10 Limitations of the Simple Timing Model
The worked example assumes **fixed operation times** (didactic, not sufficient for modern processors):

| Layer | Effects |
|-------|---------|
| **Microarchitecture** | Caches, pipelines, branch prediction, out-of-order execution |
| **Platform effects** | Interrupts, DMA, memory hierarchy, bus arbitration |
| **System effects** | Multicore interference, shared resources, OS jitter |

➡️ *In practice, WCET is a **safe upper bound**, not merely the longest measured run.*

### 10.11 From WCET to Scheduling (bridge)

| Task | WCET Cᵢ | Role |
|------|--------:|------|
| Sensor | 2 ms | Read physical input |
| Controller | 3 ms | Compute control law |
| Actuator | 1 ms | Write output |

Total processor demand = 2 + 3 + 1 = **6 ms.** *Scheduling question: in which order, at which start times, and under which deadline constraints should these execute?*

**Teaser for the next lecture (small graph A(2) → B(3),C(1) → D(2)):** *When can B/C/D start? What is the earliest completion? Which task has mobility?* → **WCET answers "how long"; scheduling answers "when."**

### 10.12 Summary
- RT systems require **both functional and temporal correctness.**
- **WCET** = safe upper bound on task execution time.
- **Static WCET analysis** evaluates feasible execution paths and determines the **worst-case path** via **basic blocks, loops and branches.**
- **Loops, branches and early returns** typically dominate manual WCET calculations.
- WCET values provide the **task durations** required for scheduling & schedulability analysis.

---

## 📅 Scheduling for Task Graphs (`IT_MBS_Scheduling`)

### S.1 Why Scheduling?
In embedded/real-time software we must answer: **When is each operation executed?** — under **data dependencies + resource constraints + timing constraints.**

Typical design questions:
- What is the **minimum possible latency**?
- Which operation is **critical**?
- Which resource is the **bottleneck**?
- Can the design **meet a real-time deadline**?

### S.2 Learning Outcomes
1. Represent computation as a **problem graph** with **precedence constraints.**
2. Interpret a **resource graph** and exclusive resource usage.
3. Construct an **ASAP** schedule and determine its **latency.**
4. Construct an **ALAP** schedule for a given latency.
5. Compute **mobility** and identify **critical tasks.**
6. Explain the ideas of **list scheduling** and **binding.**

### S.3 Problem Graph (precedence constraints)
A **problem graph** is a directed **acyclic** graph `G = (V, E)` where:
- **nodes `Tᵢ ∈ V`** are tasks/operations,
- **edges `(Tᵢ, Tⱼ) ∈ E`** are precedence constraints.

**Meaning of an edge `Tᵢ → Tⱼ`:** *`Tⱼ` may start only after `Tᵢ` has finished.* For task duration `cᵢ` and start time `sᵢ`:

$$s_j \geq s_i + c_i \quad \text{for all } T_i \to T_j.$$

**Walking through a problem graph:**
- The drawing position is **not** part of the model — use a **topological order** (consider a task only after all predecessors).
- At time `t`, the **ready set** is `R(t) = { Tᵢ | all predecessors of Tᵢ are completed at t }`.
- If several tasks are ready, their horizontal drawing position is irrelevant — a **stated tie-breaking rule** is required, e.g. `T1 ≺ T2 ≺ T3 ≺ …`.

### S.4 Resource Graph (resource requirements)
A **resource graph** describes which task requires which resource type.
- **Example types:** arithmetic unit A · communication bus B · memory port C · CPU core · HW accelerator · sensor · actuator.
- **Exclusive resource:** executes **at most one task at a time.** For one exclusive resource of type `r`:

$$[s_i, s_i + c_i) \cap [s_j, s_j + c_j) = \varnothing \quad \text{for } T_i, T_j \text{ on the same resource type.}$$

### S.5 The Scheduling Problem
**Given:** task graph `G = (V, E)` · task durations `cᵢ` · resource requirements `rᵢ` · resource capacities.
**Find:** start times `sᵢ` such that `sⱼ ≥ sᵢ + cᵢ` for all `Tᵢ → Tⱼ` **and** resource capacities are not exceeded.

**Schedule latency:**

$$L = \max_i (s_i + c_i)$$

### S.6 ASAP Scheduling (As-Soon-As-Possible)
A task is scheduled at the **earliest feasible start time**, considering precedence and resource availability.

Without resource constraints:

$$s_i^{ASAP} = \max_{T_j \in pred(T_i)} \left( s_j^{ASAP} + c_j \right); \qquad s_i^{ASAP} = 0 \text{ for source tasks.}$$

With exclusive resources, the actual start may be **later** (resource occupied).

**ASAP algorithm:**
1. Set `t = 0`.
2. Determine the ready set `R(t)`.
3. Assign ready tasks to compatible free resources as early as possible.
4. On conflict, apply a fixed **priority rule** (tie-break).
5. Advance `t` to the next task completion.
6. Repeat until all tasks are scheduled.

**Tie-breaking convention:** if several ready tasks compete for a resource → **smallest task index first** (unless stated otherwise).

### S.7 ★ Worked Example — the full ASAP/ALAP/Mobility problem

**Problem & resource graph (all resources exclusive):**

Precedence constraints:
```
T2 → T3,   T2 → T4,   T3 → T7,
T4 → T6,   T4 → T7,
T1 → T5,   T5 → T6,   T6 → T7
```

Resource types & execution times:

| Task | Resource | Duration |
|------|----------|---------:|
| T1, T4, T5, T6, T7 | A | 3 |
| T2, T3 | B | 4 |

Assumption: **one exclusive A and one exclusive B.**

**ASAP — step by step:**

| Time | Decision |
|------|----------|
| t = 0 | Ready: T1, T2. Schedule **T1 on A** and **T2 on B**. |
| t = 3 | T1 finished → T5 ready. **T5 on A.** |
| t = 4 | T2 finished → T3, T4 ready. **T3 on B**; A occupied. |
| t = 6 | T5 finished → **T4 on A.** |
| t = 9 | T4 finished → T6 ready → **T6 on A.** |
| t = 12 | T6 finished → T7 ready → **T7 on A.** |

**ASAP result:**

| Task | Resource | Duration | Start | Finish |
|------|----------|---------:|------:|-------:|
| T1 | A | 3 | 0 | 3 |
| T2 | B | 4 | 0 | 4 |
| T5 | A | 3 | 3 | 6 |
| T3 | B | 4 | 4 | 8 |
| T4 | A | 3 | 6 | 9 |
| T6 | A | 3 | 9 | 12 |
| T7 | A | 3 | 12 | 15 |

`L_ASAP = max(sᵢ + cᵢ) = 15.`
➡️ **Observation:** Resource A is continuously occupied from t=0 to t=15 ⇒ **A is the bottleneck.**

### S.8 Latency
`L = maxᵢ (sᵢ + cᵢ)` = completion time of the last task.
- **Interpretation:** total execution time of the graph / **makespan**; relevant for **throughput** and **real-time feasibility.**
- For a deadline `D`, the schedule is **feasible only if `L ≤ D`.**

### S.9 ALAP Scheduling (As-Late-As-Possible)
For a **fixed target latency `L`**, tasks are scheduled **as late as possible** without violating precedence/resource constraints.

Without resource constraints:

$$s_i^{ALAP} = \min_{T_j \in succ(T_i)} \left( s_j^{ALAP} \right) - c_i; \qquad s_i^{ALAP} = L - c_i \text{ for sink tasks.}$$

**ALAP algorithm (given target latency `L`):**
1. Start with **sink tasks**; schedule each as late as possible before `L`.
2. Move **backwards** through the graph.
3. A task must **finish before all its successors start.**
4. Respect **exclusive resource usage.**
5. Repeat until all tasks scheduled.
- ALAP is usually computed for a given feasible latency, e.g. `L = L_ASAP`.

**ALAP for the example (`L = 15`, backward reasoning):**
- T7: latest slot **[12, 15)**.
- T6 → T7: T6 **[9, 12)**.
- T4, T5 → T6: both must finish by 9; A is exclusive ⇒ T5 and T4 **cannot overlap**.
- T2 → T4 forces T4 to start no earlier than after T2 finishes.

**ALAP result:**

| Task | Resource | Duration | Start | Finish |
|------|----------|---------:|------:|-------:|
| T1 | A | 3 | 0 | 3 |
| T2 | B | 4 | 2 | 6 |
| T5 | A | 3 | 3 | 6 |
| T4 | A | 3 | 6 | 9 |
| T3 | B | 4 | 8 | 12 |
| T6 | A | 3 | 9 | 12 |
| T7 | A | 3 | 12 | 15 |

`L_ALAP = 15.`
➡️ **Remark:** ALAP schedules under resource constraints **need not be unique** — the tie-breaking rule must be stated.

### S.10 Mobility (★)
Mobility of task `Tᵢ`:

$$M_i = s_i^{ALAP} - s_i^{ASAP}$$

- **`Mᵢ = 0`** → task is **critical** for the selected latency.
- **`Mᵢ > 0`** → task has **scheduling freedom** (can be shifted without increasing latency).
- Used as a **priority measure in list scheduling:** *smaller mobility ⇒ higher priority.*

**Mobility table (example):**

| Task | ASAP start | ALAP start | Mobility |
|------|-----------:|-----------:|---------:|
| T1 | 0 | 0 | **0** |
| T2 | 0 | 2 | 2 |
| T3 | 4 | 8 | 4 |
| T4 | 6 | 6 | **0** |
| T5 | 3 | 3 | **0** |
| T6 | 9 | 9 | **0** |
| T7 | 12 | 12 | **0** |

➡️ **Critical tasks (M=0): T1, T4, T5, T6, T7.** · **Flexible tasks (M>0): T2, T3.**

> 📖 **Plain language — the whole scheduling picture:** You have a set of tasks that depend on each other, and limited hardware to run them on. **ASAP** = "start everything the instant you're allowed to" → gives the **fastest possible** finish (the *latency*). **ALAP** = "start everything as late as you can *without* making the finish any later" → reveals how much *slack* each task has. That slack is **mobility**. A task with **mobility 0 is critical** — it can't slip even one moment without delaying the whole system.
> *Analogy:* cooking a multi-course meal. **ASAP** = chop everything the moment you can. **ALAP** = you realise the salad *can* wait 4 minutes (mobility 4), but the sauce *must* start now or dinner is late (mobility 0 — critical). Your **bottleneck** is the single hob (resource) that's busy the entire time.

### S.11 List Scheduling
A **priority-based heuristic.** At each step, collect all **ready tasks** in a list and select the next according to a **priority rule.**

**Typical priority rules:**
- smallest task index first
- longest processing time first
- shortest processing time first
- **smallest mobility first**
- longest path to sink first

➡️ *Efficient and widely used, but **not generally optimal.***

**List-scheduling algorithm:**
1. Initialise the ready list with all **source tasks.**
2. Select the **highest-priority** task from the ready list.
3. Assign it to the **earliest compatible free resource.**
4. When a task finishes, check whether successors become ready.
5. Insert newly ready tasks into the ready list.
6. Continue until all tasks scheduled.
- Common priority: `min Mᵢ` (smaller mobility first).

### S.12 Binding
- **Scheduling** decides **when** a task executes.
- **Binding** decides on **which concrete resource** it executes.

| Design step | Question | Example |
|-------------|----------|---------|
| **Allocation** | Which resources exist? | two adders, one multiplier |
| **Scheduling** | When is a task executed? | T1 starts at t = 0 |
| **Binding** | Which concrete resource? | T1 ↦ A1 |

- If only **one** resource of a type exists, binding is **trivial**; if several exist, binding becomes a **design decision.**

### S.13 Sanity Checks for Hand Schedules
1. Every task appears **exactly once.**
2. Every **precedence constraint** is satisfied.
3. No **exclusive resource** is used by two tasks at the same time.
4. The **latency equals the finish time of the last task.**
5. The **total busy time of each resource type is a lower bound on latency.**
   - For the example: `Σ cᵢ on A = 5 × 3 = 15 ⇒ L ≥ 15`. The computed schedule has `L = 15` ⇒ **latency-optimal.**

### S.14 In-Class Exercise (likely exam format)
For a new small task graph:
1. Identify **source and sink** tasks.
2. Determine the **ready set** step by step.
3. Compute an **ASAP schedule.**
4. Determine the **schedule latency.**
5. Compute an **ALAP schedule** for that latency.
6. Compute the **mobility** of every task.
7. Identify **bottleneck resources** and **critical tasks.**
- *Required convention:* if tasks compete for one resource → **smallest task index first.**

### S.15 Summary (key conceptual distinction)
**ASAP** = schedule as early as possible · **ALAP** = as late as possible (for fixed `L`) · **Latency** `L = maxᵢ(sᵢ + cᵢ)` · **Mobility** `Mᵢ = sᵢ^{ALAP} − sᵢ^{ASAP}` · **List scheduling** = ready list + priority rule + resources · **Binding** = mapping tasks to concrete resources.

> **Scheduling = *when*? · Binding = *where*?**

---

## 🧾 Exam Glossary (key terms to memorise)

| Term | One-line definition |
|------|---------------------|
| **Embedded system** | Electro-mechanical system with specialised HW/SW embedded into a technical context, performing a specific function. |
| **Real-time system** | Correctness depends on **both** the result **and** the time it is produced. |
| **Hard / Firm / Soft RT** | Late = catastrophic / useless-but-harmless / degraded-but-useful. |
| **Deadline** | Max time within which a task must complete; late result may be *wrong*. |
| **Deterministic** | Same inputs ⇒ same behaviour, every time (embedded ≠ PC). |
| **Event- vs. time-triggered** | Reacts to external events / runs on a fixed time grid. |
| **Preemptive / non-preemptive** | Running task can / cannot be interrupted by a more urgent one. |
| **Concurrent / Distributed** | Several activities interleaved or parallel / on multiple networked nodes. |
| **Feedback (closed-loop)** | Output measured by sensors & fed back to controller to form an error. |
| **WCET / BCET** | Worst-case / best-case execution time; WCET = safe upper bound. |
| **Static vs. measurement-based TA** | Analyse structure (safe bound) / measure on target (may miss worst path). |
| **Basic block** | Straight-line code with no internal jumps; WCET summed along CFG paths. |
| **Cᵢ, Tᵢ, Dᵢ, Rᵢ** | WCET, period/inter-arrival, relative deadline, response time. |
| **ASAP / ALAP / Mobility / Latency** | Earliest start / latest start (fixed L) / M=ALAP−ASAP start / L=max(sᵢ+cᵢ). |
| **Critical task** | Mobility = 0 (cannot slip without delaying the whole graph). |
| **Binding vs. Scheduling** | Where a task runs / when it runs. |
| **Nyquist rate** | `FN = 2·Fmax`; sample at `Fs > 2·Fmax` to avoid aliasing. |
| **Sampling / Quantization / Coding** | The 3 A/D stages. |
| **Clock drift ρ** | `\|fₖ/f_z − 1\|`; quartz ≈ 10⁻⁵ s/s. |
| **MIL / SIL / PIL / HIL** | Model / Software / Processor / Hardware-in-the-Loop testing. |
| **RCP** | Rapid Control Prototyping. |
| **Fixed-point scaling** | Adapting model arithmetic to integer µC (8/16/32-bit). |
| **MISRA-C / MAB** | Safety coding standard for C / MathWorks modelling guidelines. |

---

## 📐 Exam Formula & Cheat Sheet

```
═══════════════════════════════════════════════════════════════════════
 REAL-TIME / SCHEDULING
   Precedence:        sj ≥ si + ci            (Ti → Tj)
   Exclusive res.:    [si, si+ci) ∩ [sj, sj+cj) = ∅
   Latency:           L  = max_i (si + ci)
   Feasibility:       L ≤ D
   ASAP:              si = max_{pred} (sj + cj);  sources → 0
   ALAP:              si = min_{succ} (sj) − ci;   sinks → L − ci
   Mobility:          Mi = si(ALAP) − si(ASAP)
   Schedulability:    Ri ≤ Di   for all tasks

 WCET
   WCET = max_over_feasible_paths ( Σ op_count × op_time )
   Loop of N iters ⇒ (N + 1) LOOP operations

 SIGNALS
   Sampling:          x(n) = xa(nT),   T = 1/Fs
   Quantization err.: eq(n) = xq(n) − x(n)
   Nyquist rate:      FN = 2·Fmax = 2B ;   need Fs > 2B
   Sinc interpolation:g(t) = sin(2πBt) / (2πBt)
   Bandlimited:       xa(t) = Σ_n x(n)·g(t − nT)

 CLOCKS
   Drift rate:        ρ = | fk/fz − 1 |
   Measurement error: timestamp ± 1 tick ;  duration ± 2 ticks

 ECTS / WORKLOAD
   1 CP = 30 h ; 6 CP = 180 h
   Grade: 1.0 (best) … 4.0 (pass) … 5.0 (fail); ECTS A–F
═══════════════════════════════════════════════════════════════════════
```

---

## ❓ Likely Exam Questions

1. **Define a real-time system.** Why is *"being fast"* not the defining property? *(→ predictability, individual deadlines.)*
2. **Distinguish hard / firm / soft** real-time and give two examples of each. *(→ §2.9, §3.1.)*
3. **Compare embedded systems vs. PCs** on at least 5 dimensions. *(→ §3.3.)*
4. **Draw the four block diagrams** (generic, feedback/closed-loop, monitoring, open-loop) and state which have feedback. *(→ §3.2.)*
5. **Name famous accidents** and the software root cause of each (Toyota/ETC, Therac-25/race condition, Mars Climate Orbiter/unit mismatch, Ariane 5/integer overflow, 737 MAX/MCAS). *(→ §2.4.)*
6. **List the 8 properties of a good SRS** and the IEEE software life-cycle standards. *(→ §5.4, §5.2.)*
7. **Advantages vs. drawbacks of MBD.** Give the ROI argument. *(→ §5.17, §5.6.)*
8. **Explain MIL / SIL / PIL / HIL** and where each fits in the A/B/C-sample workflow. *(→ §5.7.)*
9. **Why separate calculation from control?** When do you use Stateflow vs. Simulink? *(→ §5.15.)*
10. **Compute clock drift** `ρ` and explain drift, TAI vs. UTC (leap seconds) vs. UNIX time. *(→ §6.7, §6.8.)*
11. **State the sampling theorem**, the Nyquist rate, and what happens if you violate it (aliasing). *(→ §6.14.)*
12. **Explain the A/D pipeline** (Sampler → Quantizer → Coder) with the quantization-error formula. *(→ §6.13.)*
13. **Why is average execution time not enough?** Give the 22 ms example. *(→ §10.5.)*
14. **Measurement-based vs. static WCET** — which gives a *safe* bound and why? *(→ §10.6.)*
15. **Perform a manual WCET analysis** of a small program (loops with N+1 rule, early RETURN, branch feasibility). *(→ §10.8 — practise this exact style.)*
16. **Given a task graph:** compute ASAP & ALAP schedules, latency, mobility, and identify critical tasks / bottleneck. *(→ §S.7–§S.10 — the single most important computation.)*
17. **Lower bound on latency** = total busy time of the bottleneck resource. Prove optimality. *(→ §S.13.)*
18. **List-scheduling priority rules** and the **scheduling-vs-binding** distinction (*when? vs. where?*). *(→ §S.11, §S.12.)*
19. **Tie-breaking:** smallest index first; explain why ALAP under resources need not be unique. *(→ §S.6, §S.9.)*
20. **Sanity checks** for a hand-computed schedule. *(→ §S.13.)*

---

## ✅ Final Revision Checklist

- [ ] Embedded vs. RT definitions; 98 % of µPs are embedded.
- [ ] Hard/Firm/Soft + task classification quiz.
- [ ] 4 block diagrams; embedded vs. PC table.
- [ ] Accidents × 5 + the "laws."
- [ ] SRS outline + 8 properties + IEEE standards (730/828/829/830/1012/1016/1058/1063).
- [ ] MBD workflow A→B→C samples; MIL/SIL/PIL/HIL; ROI numbers.
- [ ] Fixed-point & "separate calculation from control"; Stateflow vs. Simulink.
- [ ] Analog vs. digital signals/systems; A/D stages; sampling theorem + Nyquist.
- [ ] Clocks, drift formula & table, TAI/UTC/UNIX, ±2-tick limit.
- [ ] WCET: BCET≤Avg≤WCET; static vs. measured; **worked example = 2227 ns**.
- [ ] Scheduling: ASAP/ALAP/mobility/latency; **worked example L = 15**; critical tasks T1,T4,T5,T6,T7; bottleneck A.
- [ ] List scheduling & binding; sanity checks; lower bound = Σ c on bottleneck.

> **Study tip:** the two highest-yield computations on the exam are the **WCET worked example (§10.8)** and the **ASAP/ALAP/mobility scheduling problem (§S.7–§S.10)**. Practise both by hand until the N+1 loop rule and the mobility formula are automatic.

---
*Compiled from all 7 PDFs (140 slides) of IT-MBS SoSe26. Every slide is represented above. Good luck with your final exam! 🎯*
