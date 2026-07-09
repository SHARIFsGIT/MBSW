# IT-MBS — Model-Based Software / Real-Time Software

## Complete Final-Exam Study Book (English + বাংলা)

> **Course:** IT-MBS — Model-based Software / Real-time Software — *"From system modelling to automated code generation — a model-based toolchain"*
> **Programme:** Master Embedded Systems Design (ESD), University of Applied Sciences Bremerhaven
> **Instructor:** Prof. Dr. Mathias Lindemann (mlindemann@hs-bremerhaven.de)
> **Semester:** Summer 2026 (SoSe26) · **Credits:** 6 ECTS · **Exam:** Written, 2 hours
>
> This single document is a **complete, line-by-line reconstruction of all 8 PDFs** in this folder (152 pages total). Every definition, formula, table, diagram, algorithm and worked example from the slides is reproduced and **explained in simple English and then taught again in Bangla**. After the per-lecture notes you will find **practice questions** and, at the very end, a **Master Summary / cheat-sheet / formula sheet / last-night revision notes**.
>
> If a slide was unclear, ambiguous or contains a likely typo, it is **flagged with ⚠️** and explained honestly instead of guessed.

---

## 🧭 Beginner's Orientation — Start Here

> নতুন? এই অংশটা একবার পড়ো। পুরো কোর্সের "big picture" আর বারবার আসা jargon গুলো সহজ ভাষায় বুঝিয়ে দেওয়া হয়েছে।

### The course in one sentence
You learn how to build **software for embedded, real-time systems** — the hidden computers inside cars, aircraft, factories and medical devices — using a **model-based approach**: you *draw a model* of the system on a computer, *simulate* it, and then **automatically generate the C code** that runs on the real chip.

বাংলায়: তুমি শিখবে কীভাবে গাড়ি, প্লেন, ফ্যাক্টরি, মেডিকেল ডিভাইসের ভেতরে লুকিয়ে থাকা ছোট কম্পিউটারের (embedded system) জন্য software বানাতে হয়। কোড হাতে হাতে লিখলে ভুল হয়, তাই আমরা আগে একটা **model** (ডায়াগ্রাম) আঁকি → কম্পিউটারে simulation করে দেখি → তারপর tool দিয়ে **automatically C code generate** করি যেটা আসল chip-এ চলবে।

### How the 8 documents connect (the through-line)

```
 WHAT are we building & why is it dangerous?     WHY build it with models?       HOW does a digital computer deal with TIME?
 VL_01 → VL_02 → VL_03                            VL_05                            VL_06
 ───────────────────────────                      ──────                            ──────
 Course intro, embedded systems,                  MBD workflow, requirements,      Clocks, drift, analog↔digital,
 hard/firm/soft real-time, accidents              code generation, MIL/SIL/PIL/HIL  sampling, Nyquist theorem
                                                  design patterns, RCP
                              │                              │                              │
                              └──────────────┬───────────────┴──────────────────────────────┘
                                             ▼
              How LONG can each task take?                       WHEN should each task run?
                 VL_10 (WCET Analysis)                            IT_MBS_Scheduling
                 ────────────────────────                          ─────────────────────────
                 Worst-case execution time,                       ASAP/ALAP schedules, mobility,
                 static timing analysis, paths                     bottlenecks, latency, binding

                                       │
                                       ▼
              VL_13 — REPETITORIUM = the EXAM BLUEPRINT (all topics + Bloom % weights)
```

- **VL_01–03:** *What* you build and *why getting it wrong is dangerous* (real fatal accidents).
- **VL_05:** *How* modern teams build it safely: model → simulate → auto-generate code, testing at every stage.
- **VL_06:** The *physics*: how a digital computer senses a continuous real world (sampling) and keeps time (clocks).
- **VL_10 + Scheduling:** The two questions that make it "real-time": *how long can a task take?* (WCET) and *in what order do tasks run?* (ASAP/ALAP).
- **VL_13:** The professor's own **exam review** listing every topic and the cognitive level (Remember/Understand/Apply/Analyze/Evaluate) the exam targets.

### The jargon, in plain English + বাংলা

| Term | Plain meaning | Everyday analogy / উদাহরণ |
|------|---------------|----------------------------|
| **Embedded system** | A small computer hidden inside a product that does *one* job. | ওয়াশিং মেশিন বা মাইক্রোওয়েভের ভেতরের chip — তুমি "কম্পিউটার" দেখো না, শুধু কাজ করে। |
| **Real-time (RT) system** | A computer whose answer is correct *only if it arrives on time*. | এয়ারব্যাগ crash-এর ঠিক সময়ে খুলতে হবে — এক সেকেন্ড দেরি = অকেজো। |
| **Hard / Firm / Soft RT** | How bad is "late"? Catastrophic / useless-but-harmless / degraded-but-OK. | Hard = এয়ারব্যাগ · Firm = live video call · Soft = একটু ধীর app. |
| **MBD (Model-Based Design)** | Design software by *drawing a model* and simulating it, not hand-coding first. | বাড়ি বানানোর আগে CAD-এ নকশা করে wind-test করা। |
| **RCP (Rapid Control Prototyping)** | Quickly trying a controller on real hardware to see if the idea works. | রেস্তোরাঁ খোলার আগে test kitchen. |
| **MIL/SIL/PIL/HIL** | Testing at ever-more-real levels: Model / Software / Processor / Hardware **in-the-loop**. | নাটকের rehearsal: পড়ে অভ্যাস (MIL) → costume পরে (SIL) → real stage-এ (PIL) → full show audience সহ (HIL). |
| **WCET** | Worst-Case Execution Time — the *safe upper bound* on how long a task can take. | "ট্রাফিক সবচেয়ে খারাপ হলেও অফিস যেতে সর্বোচ্চ ৪০ মিনিট"। |
| **ASAP / ALAP** | Schedule tasks As-Soon-As-Possible / As-Late-As-Possible. | পরীক্ষার প্রশ্ন করতে গিয়ে সব সহজ প্রশ্ন আগে ASAP করে শেষ করা। |
| **Latency / Mobility** | Latency = total time. Mobility = কতটুকু সময়ে task-কে সরানো যায়। | Train-এর slot — কিছু train একদম fixed (mobility 0 = critical), কিছু একটু আগে-পিছে করা যায়। |

### Bloom-taxonomy weight of the exam (from VL_13)
The exam is built to these cognitive levels — so **Apply (35 %)** and **Analyze (30 %)** dominate. You will not just *recite*; you will *compute* (WCET, ASAP, ALAP, mobility, fixed-point) and *analyze* (given a graph/code, find the worst path/critical tasks).

| Bloom level | % of exam | What it means |
|-------------|-----------|---------------|
| Remember | 10 % | Recall definitions |
| Understand | 20 % | Explain in your own words |
| Apply | 35 % | Use a method on a new problem |
| Analyze | 30 % | Break a system apart, find worst path / bottleneck |
| Evaluate | 5 % | Judge / compare |

---

## Table of Contents

- [Beginner's Orientation](#-beginners-orientation--start-here)
- [PDF 1 — VL_01: Introduction (Course Organisation)](#pdf-1--vl_01-introduction)
- [PDF 2 — VL_02: Embedded Systems, Real-Time Concepts & Time](#pdf-2--vl_02-embedded-systems--real-time-concepts)
- [PDF 3 — VL_03: Task Classification, Block Diagrams, History](#pdf-3--vl_03-task-classification--block-diagrams)
- [PDF 4 — VL_05: Model-Based Design (MBD), Requirements, Code Generation](#pdf-4--vl_05-model-based-design-mbd)
- [PDF 5 — VL_06: Real-Time Properties, Clocks, Signals, Sampling](#pdf-5--vl_06-real-time-properties--signals--sampling)
- [PDF 6 — IT_MBS_Scheduling: ASAP / ALAP / Mobility / Binding](#pdf-6--it_mbs_scheduling-task-graph-scheduling)
- [PDF 7 — VL_10: Worst-Case Execution Time (WCET) Analysis](#pdf-7--vl_10-worst-case-execution-time-wcet-analysis)
- [PDF 8 — VL_13: Repetitorium (Exam Blueprint)](#pdf-8--vl_13-repetitorium--exam-blueprint)
- [Master Summary — Cheat Sheet, Formula Sheet, Last-Night Revision](#-master-summary--cheat-sheet--formula-sheet)

---

# PDF 1 — VL_01: Introduction

## Overview
VL_01 is the **course-organisation lecture**. It contains almost no exam-technical content; it tells you *who* teaches, *what* you will learn, *how* you are graded, and *which tools/books* you need. Still, a few facts (ECTS workload, grading split, the list of learning outcomes, the tools used) are worth knowing because they frame the whole course and occasionally appear as a "soft" exam warm-up question.

### What is it? / বাংলা ব্যাখ্যা
প্রথম ক্লাসে স্যার বলেছেন: এই কোর্স কী শেখাবে, পরীক্ষা কীভাবে হবে, কোন tool লাগবে। মূল technical জিনিস পরের lecture থেকে শুরু — কিন্তু এখানে দেওয়া learning-outcome list-টা গুরুত্বপূর্ণ কারণ সেটাই exam-এর scope নির্দেশ করে।

### Key facts / table

| Item | Detail |
|------|--------|
| Instructor | Prof. Dr. Mathias Lindemann, Bd Z, room Z 1030 |
| Lab/IT support | Kai Wolfram, Bd C, C4 |
| Platform | ELLI (elli.hs-bremerhaven.de), pass-key `IT-MBS_SS26-ESD` |
| Credits | **6 ECTS** ⇒ 6 × 30 h = **180 h total workload** |
| Presence | Class 14 × 1.5 h = 21 h + Lab 14 × 1.5 h = 21 h |
| Self-work | Prep 21 h · Library 28 h · Exam prep 20 h · **Project 60 h** · Organisation 9 h |
| Exam | **Written, 2 hours, graded** (gives the module grade) |
| Coursework | Ungraded (pass/fail): **Project Report 70 % + Presentation 30 %** |
| Project report | Team of 3–4, ~36 000 chars / ~5000 words / ~20 pages A4, due **07 Jul 2026** |
| Presentation | 15 min + 10 min Q&A, on **08 Jul 2026** |
| Tools used heavily | **MATLAB/Simulink** and **ANSI C** (prior knowledge helpful but not required) |

> **1 credit point = 30 h student effort** — this conversion is the kind of detail professors like to slip into an MCQ.

### Learning Outcomes (the real syllabus)
By the end of the course you can:
- Analyse specifications of embedded software and **realise + verify** them.
- Design and simulate **executable models → Rapid Control Prototyping (RCP)**.
- Use a **modular structure** and create software architectures for embedded systems.
- Implement software modules and use **automated code generation**.
- Apply **fixed-point scaling** of algorithms.
- Efficiently model/simulate test data → **SIL/PIL/HIL testing**.
- Do **automated testing** and failure diagnosis.
- Work in small project teams.
- Understand **real-time applications** and basic control **design/architecture patterns**.

### Honor Codex (Stanford-style)
- Report any assistance you received.
- Do **not** share actual program code with other students.
- Do **not** look at solutions from other years.
- Be ready to **explain** any code you submit.
- "Discuss together but program on your own."

### Recommended literature
- Elicia White, *Making Embedded Systems* (O'Reilly, 2011)
- Bertolotti & Manduchi, *Real-Time Embedded Systems — Open-Source OS Perspective* (O'Reilly, 2012)
- Kuo, Lee & Tian, *Real-Time Digital Signal Processing* (Wiley, 2006)
- Eisenlöffel, *Embedded Software entwickeln* (dpunkt, 2012)
- Lee & Varaiya, *Structure and Interpretation of Signals and Systems* (UC Berkeley, 2011)
- Magee & Kramer, *Concurrency: State Models & Java Programs* (Wiley, 1999)
- **Buttazzo, *Predictable Scheduling Algorithms*** (Springer, 2011) ← the source of many VL_02/03 figures
- Links: embedded.com, MathWorks MAB-guidelines & embedded-systems pages.

### Exam tips (VL_01)
- Most likely "soft" questions: *6 ECTS = how many hours?* → 180 h. *1 ECTS = ?* → 30 h.
- *Which tools?* → MATLAB/Simulink + ANSI C.
- *Grading split of coursework?* → 70 % report / 30 % presentation.

### Practice Questions (VL_01)
- **MCQ:** 1 ECTS point equals (a) 15 h (b) **30 h ✓** (c) 60 h (d) 90 h.
- **Short:** Name the two main software tools used in IT-MBS.
- **Short:** What are the two graded components of the coursework and their weights?
- **Conceptual:** Why is "automated code generation" a learning outcome — what problem does it solve?

---

# PDF 2 — VL_02: Embedded Systems & Real-Time Concepts

## Overview
VL_02 establishes the **foundation vocabulary** of the whole course: *what is an embedded system*, *why building their software is hard and dangerous*, *what "real-time" really means* (it is **not** the same as "fast"), and the **deadline-based classification** of real-time tasks into **Hard / Firm / Soft**. This is high-yield exam material — definitions and the hard/firm/soft distinction appear every year.

---

## Topic 2.1 — What is an Embedded System?

### What is it?
An **embedded system** is an **electro-mechanical system designed to perform a specific function**. Its hardware and software are **highly specialised** to one application (it is *embedded into* a technical context).

Key characteristics from the slide:
- Designed for **control, monitoring and signal processing** in household, telecom, medical, industrial and consumer products.
- **98 % of all microprocessors** are components of embedded systems.
- Must **react within precise time constraints** to events in the environment.
- **Correct behaviour depends on BOTH the value of the computation AND the time** at which results are produced.

### বাংলা ব্যাখ্যা
Embedded system মানে এমন একটা ছোট কম্পিউটার যেটা কোনো একটা **নির্দিষ্ট কাজ** করার জন্য বানানো, আর সেটা থাকে অন্য একটা বড় machine-এর ভেতরে লুকিয়ে (embed করে)। যেমন গাড়ির ইঞ্জিন কন্ট্রোল, ওয়াশিং মেশিন, পেসমেকার। পিসির মতো এটা সব কাজ করে না — শুধু একটা কাজ, কিন্তু সেই কাজটা **ঠিক সময়ে** করতে হয়। পৃথিবীর প্রায় **৯৮% মাইক্রোপ্রসেসর** আসলে embedded system-এই আছে (তোমার ল্যাপটপ/ফোনের বাইরে)।

### Why is it important? / Real-world analogy
A general-purpose PC can be late and still be "correct enough"; an embedded controller that is late can **kill people** (airbag, pacemaker, flight control). Analogy: a chef cooking dinner can be 5 minutes late; the **airbag's brain must think in milliseconds**.

### Examples of applications (full slide list)
Chemical plant control · control of complex production processes · railway switching · automotive · flight control · environmental monitoring · telecom · medical systems · industrial automation · robotics · space missions · consumer electronics · multimedia · smart toys · virtual reality.

---

## Topic 2.2 — Motivation: why is real-time software hard?

### What is it?
Real-time computers are **embedded into the system they control**. Historically this software was written with **large portions of assembly language**, manual timer programming, hand-written low-level drivers and manual priority juggling.

**Consequences of the old hand-crafted approach:**
- Tedious programming
- Difficult code understanding
- Difficult software maintainability
- **Difficult verification of time constraints**
- Empirical/hand-tuned control software → **highly unpredictable**
- Failure consequences can be **catastrophic** (injury, environmental damage)

### বাংলা ব্যাখ্যা
আগেকার দিনে real-time software মানুষ হাতে assembly language-এ লিখত, নিজে নিজে timer আর driver সাজাত। ফল: কোড বোঝা কঠিন, বদলানো কঠিন, আর **সবচেয়ে খারাপ — কখন কাজ শেষ হবে সেটা verify করা প্রায় অসম্ভব**। ফলে software হয়ে যায় unpredictable, আর একবার ভুল হলে দুর্ঘটনা। এই সমস্যা সমাধানেই আমরা এখন **model-based** পদ্ধতি শিখছি — যাতে আগে simulation করে নিশ্চিত হওয়া যায়।

---

## Topic 2.3 — Accidents: real examples (high-yield for exam)

A high percentage of accidents are caused by **software bugs or runtime errors** in the control system. Memorise these case studies — they are the professor's favourite "motivation" examples.

| Accident | Year | Root cause (software) | Lesson |
|----------|------|-----------------------|--------|
| **Toyota Unintended Acceleration** | 2009–2010 | Software bugs in the **electronic throttle control (ETC)** → unintended acceleration. | Even consumer-grade embedded SW can be deadly. |
| **Therac-25** radiation therapy | 1985–1987 | **Race conditions** + inadequate testing → fatal radiation overdoses. | Concurrency bugs (race conditions) kill. |
| **Mars Climate Orbiter** | 1999 | **Unit mismatch** — Imperial vs Metric in navigation software → spacecraft destroyed. | Spec/interface errors matter. |
| **Ariane 5** rocket | 1996 | **Integer overflow** during launch → rocket self-destructed. | Data-type/range errors; reusing code without checking assumptions. |
| **Boeing 737 MAX** | 2018–2019 | **MCAS** software malfunction → automated nose-down → two fatal crashes. | Single sensor dependency; SW safety design. |

> **Memory trick:** "T-T-M-A-B" → **T**oyota, **T**herac, **M**ars, **A**riane, **B**oeing.
> **Fault type trick:** Toyota=throttle bug, **Therac=race condition**, **Mars=units**, **Ariane=integer overflow**, Boeing=MCAS.

---

## Topic 2.4 — Significant Laws (the "humorous" engineering laws)

The slide lists semi-serious laws that express a real engineering truth: **design for the worst case**.

| Law | Statement | Engineering meaning |
|-----|-----------|---------------------|
| **Murphy's constant** | "If something can go wrong, it will go wrong." (Murphy, 1949) | Assume failure will happen. |
| **Johnson's first law** | Damage to an object is proportional to its value. | The expensive part fails first. |
| **Green's law** | If a system is designed to be tolerant to a set of faults, there will always exist an idiot skilled enough to cause a non-tolerated fault. | Fault-tolerance has limits. |
| Green's **Corollary** | Dummies are always more skilled than the measures taken to keep them from harm. | Never underestimate misuse. |
| **Troutman postulates** | 1. Any software bug tends to **maximise the damage**. 2. The **worst** bug is discovered **6 months after field test**. | Late bugs are the worst. |
| **Sodd's second law** | Sooner or later, the **worst possible combination of circumstances** will happen. | Design must resist the worst combination. |
| Sodd's **Corollary** | A system must **always** be designed to resist the worst possible combination of circumstances. | → This is the real takeaway: **design for worst case**, exactly the spirit of WCET and worst-case scheduling later. |

> **বাংলা:** সব নিয়মের মূল কথা একটাই — "সবচেয়ে খারাপ যে অবস্থা হতে পারে, সেটার জন্যই design করতে হবে।" এটাই পরে **WCET (worst-case execution time)** আর **worst-case scheduling**-এ কাজে লাগবে।

---

## Topic 2.5 — The Concept of Time (the heart of "real-time")

### Definition (from the slide)
- **Definition of Time in Real-Time Computing:** the **correctness** of results depends on **timing**, not just logical outcomes. *Timing of results production is crucial.*
- **Meaning of "Real":** system reactions must **match external events in real time**; internal system time must **align with external environmental time**.
- **Common Misinterpretation:** real-time systems are wrongly associated with being **"fast."** But "fast" is relative and does **not** capture the essential real-time characteristics.

### বাংলা ব্যাখ্যা
"Real-time" মানে **"fast" নয়** — অনেকেই এই ভুল করে। Real-time মানে হলো: কাজের ফল **ঠিক সময়ে** আসতে হবে, সময়ের সাথে সাথে। একটা কচ্ছপ (turtle) ধীর হতে পারে কিন্তু তার পরিবেশের সাথে ঠিকঠাক কাজ করলে সে real-time-এ আছে। একটা মাছি দ্রুত, কিন্তু অস্বাভাবিক দ্রুত কিছু হলে সেও over-whelmed হয়ে যায়। অর্থাৎ real-time = পরিবেশের tempo-র সাথে মিল, শুধু "fast" নয়।

### Diagram: the control loop (Buttazzo, source of this figure)
The slide (VL_02 p.9, *Source: G. Buttazzo, Hard Real-Time Computing Systems*) shows the classic 4-block loop:

```
                 ┌─────────────────┐
                 │   ENVIRONMENT   │   (the physical world being controlled)
                 └────────┬────────┘
            sense          │          actuate
        ┌──────────────────┘ └──────────────────┐
        ▼                                       ▼
┌───────────────┐   measurement    ┌─────────────────┐  command   ┌──────────────────┐
│    SENSORY    │ ───────────────▶ │     CONTROL     │ ─────────▶ │    ACTUATION     │
│    SYSTEM     │                  │     SYSTEM      │            │      SYSTEM      │
└───────────────┘                  └─────────────────┘            └──────────────────┘
```

**Reading the arrows:** the **Environment** is sensed by the **Sensory System** (sensors) → measurements go to the **Control System** (CPU decides what to do) → commands go to the **Actuation System** (motors/valves) → which acts back on the **Environment**. This closed loop is *every* embedded control system.

### Why is it important?
Every later topic (sampling, deadlines, WCET, scheduling) exists to guarantee that this loop reacts **at the right time**.

---

## Topic 2.6 — Real-Time as an Environment-Dependent Concept

- Effective real-time operation depends on the **pace of events in the environment**.
- *Example:* slow animals (turtles) can still respond effectively; fast animals (flies, mice) can be **overwhelmed by anomalously fast events**.
- Designing real-time systems requires consideration of **environmental timing characteristics** (the Ariane 5 failure disregarded environmental dynamics).
- **Predictability vs. Speed:** real-time systems prioritise **meeting individual timing constraints**, **not** maximising average response time.

### বাংলা ব্যাখ্যা
Real-time system ঠিকমতো কাজ করছে কি না, সেটা নির্ভর করে **পরিবেশ কত দ্রুত ঘটনা ঘটাচ্ছে** তার উপর। কচ্ছপ ধীরে চলে কিন্তু তার দুনিয়ায় ঠিক আছে; মাছি দ্রুত কিন্তু হঠাৎ অনেক বেশি দ্রুত কিছু হলে সে পারবে না। তাই real-time-এ চেষ্টা থাকে **predictable** হওয়ার — প্রতিটা task তার নির্দিষ্ট সময়সীমায় (deadline) শেষ হবে কিনা, সেটা গ্যারান্টি দেওয়া। "Average fast" হওয়া যথেষ্ট নয়।

---

## Topic 2.7 — Fast Computing vs. Real-Time Computing (key contrast)

| Objective of **fast** computing | Objective of **real-time** computing |
|----------------------------------|--------------------------------------|
| **Minimise the average response time** of a set of tasks. | **Meet the individual timing requirement of each task.** |
| Goal: throughput / overall speed. | Goal: **predictability** of each deadline. |

> The single sentence to memorise: **"Rather than being fast, a real-time computing system must be **predictable**."**

### বাংলা
Fast computing-এ লক্ষ্য — *average* response time কমানো (যত বেশি কাজ সেটি পারে)। Real-time computing-এ লক্ষ্য — *প্রতিটা* task তার deadline-এর আগে শেষ হবে, এই **গ্যারান্টি** দেওয়া। তাই real-time = predictable, শুধু fast নয়।

---

## Topic 2.8 — Deadline & Real-Time System Types (Hard / Firm / Soft) ★★★

### What is a deadline?
A **real-time task** is characterised by a **deadline** = the **maximum time within which it must complete execution**. In critical applications, a result produced **after** the deadline is not only late — it is **wrong**.

### The three types (memorise verbatim — these exact definitions are exam gold)

| Type | Definition (if the result is produced **after** the deadline…) | উদাহরণ |
|------|--------------------------------------------------------------|---------|
| **Hard** | …it may cause **catastrophic consequences** on the system under control. | Airbag, pacemaker, flight control, nuclear reactor. |
| **Firm** | …it is **useless** to the system, but causes **no damage**. | Late video frame is dropped (no point showing it). |
| **Soft** | …it still has **some utility**, though it causes **performance degradation**. | A slightly slow UI, streaming with minor lag. |

### বাংলা ব্যাখ্যা (একদম গেঁথে বুঝিয়ে)
- **Hard real-time:** deadline miss মানে = দুর্ঘটনা, প্রাণহানি। যেমন এয়ারব্যাগ ১ সেকেন্ড দেরিতে খুললে কাজই নেই, উল্টে ক্ষতি।
- **Firm real-time:** deadline miss মানে = ফল আর কাজে লাগে না, কিন্তু কোনো ক্ষতি নেই। যেমন live video-র একটা frame পেছনে এলে সেটা drop করে দেওয়া হয়।
- **Soft real-time:** deadline miss মানে = এখনো কিছুটা কাজে লাগে, শুধু performance একটু কমে। যেমন একটু ধীর app.

### Boxed definitions
> 📌 **HARD** = late ⇒ catastrophic. **FIRM** = late ⇒ useless but harmless. **SOFT** = late ⇒ degraded but still useful.

### Common mistakes
- Thinking "real-time = fast" (WRONG; it means predictable + on-time).
- Confusing **firm** and **soft**: firm → result is *thrown away* (0 value); soft → result still has *some* value.
- Forgetting that in **hard** RT, a late result is considered **wrong** (not just late).

### Exam tips
- You will almost certainly be asked to **classify a list of tasks** as hard/firm/soft (this exact quiz appears in VL_03).
- Definition-style question: *"A real-time task is hard if…"* → reproduce the catastrophic-consequences wording.

### Key points
- Deadline = max time to finish.
- Hard = catastrophe · Firm = useless · Soft = degraded.
- Real-time ≠ fast; real-time = predictable + meets *each* individual deadline.

### Practice Questions (VL_02)
- **MCQ:** Real-time means the system must be (a) fast (b) cheap (c) **predictable ✓** (d) small.
- **Classify (quiz from VL_03):** airbag servoing? hard. keyboard input? soft. video playing? firm.
- **Short:** Define deadline. Distinguish hard, firm and soft RT with one example each.
- **Long:** Explain why "average execution time" is not sufficient to guarantee real-time behaviour, using the fast-vs-real-time table.
- **Case:** Ariane 5 — name the fault type and the lesson.
- **Conceptual:** Why does a turtle satisfy "real-time" in its environment while a fly may not?

---

# PDF 3 — VL_03: Task Classification, Block Diagrams & History

## Overview
VL_03 turns the Hard/Firm/Soft theory of VL_02 into a **classification quiz** with concrete task examples, then introduces the **standard control-system block diagrams** (generic, feedback, monitoring, open-loop), compares **embedded systems vs PCs**, and ends with the **history and classification** of embedded systems. This is very exam-friendly: classification lists and block-diagram sketches recur.

---

## Topic 3.1 — Classify the Tasks: Hard, Firm, or Soft? ★★★ (the quiz)

The slide gives a list of tasks and asks you to classify each. Below is the **full answer key** (taken from the next two slides, which give the canonical hard/firm/soft examples).

### Hard real-time tasks (deadline miss ⇒ catastrophe)
- Sensory data acquisition
- Data filtering and prediction
- Detection of critical conditions
- Data fusion and image processing
- Actuator servoing
- Low-level control of critical system components
- Action planning for systems that tightly interact with the environment

### Firm real-time tasks (late result is useless but harmless)
- Video playing
- Audio/video encoding and decoding
- On-line image processing
- Sensory data transmission in distributed systems

### Soft real-time tasks (late result still has some value)
- The command interpreter of the user interface
- Handling input data from the keyboard
- Displaying messages on the screen
- Representation of system state variables
- Graphical activities
- Saving report data

### বাংলা ব্যাখ্যা (কীভাবে বুঝবে কোনটা কোন ধরন)
- **Hard:** যেগুলো ব্যর্থ হলে সরাসরি ক্ষতি/দুর্ঘটনা — sensor পড়া, critical condition detect করা, actuator চালানো, low-level control। এগুলো ঠিক সময়ে হতেই হবে।
- **Firm:** যেগুলো দেরি হলে আর দরকার নেই (drop করে দাও), কিন্তু ক্ষতি নেই — video frame, audio encode, image processing live, sensor data transmit।
- **Soft:** একটু দেরি হলেও চলবে, শুধু experience একটু খারাপ — keyboard input, screen-এ message, GUI command, report save, ছবি আঁকা।

> **Exam strategy:** ask "does a miss cause *damage* (hard), *waste* (firm), or just *annoyance* (soft)?"

---

## Topic 3.2 — System Block Diagrams ★★★

The slide (VL_03 p.6–7) shows the **four canonical architectures**. Below each is recreated in ASCII and fully explained. (The figures are derived from Buttazzo.)

### (a) Generic control system
```
        Input
          │
          ▼
    ┌───────────┐        ┌─────────┐        ╭──────────────╮
    │ CONTROLLER│───────▶│ SYSTEM  │◀──────▶│ ENVIRONMENT  │
    └───────────┘        └─────────┘        ╰──────────────╯
          ▲                   │
          └───────────────────┘
               (system reports back)
```
- **Controller** receives the *Input*, sends a command to the **System**.
- The **System** interacts with the **Environment** (both ways).
- The System can report back to the Controller.
- It is the simplest abstraction of *controller + plant + environment*.

### (b) Feedback control system (closed loop) ★
```
   Input ──▶ ⊕ ──▶ [CONTROLLER] ──▶ [PLANT] ──▶ [ACTUATORS] ──▶ ╭ENVIRONMENT╮
              ▲                                          │                      │
              │                                          │                      │
              │            ┌───────────┐                 │                      │
              └─ (−) ◀──── │ [SENSORS] │ ◀───────────────┴──────────────────────┘
                          └───────────┘                feedback (measured output)
        (dashed box "SYSTEM" encloses PLANT + ACTUATORS + SENSORS)
```
**Component meanings:**
- **Controller** — computes the control action from the *error* = (Input − measured output).
- **Plant** — the physical system to be controlled (e.g., a motor).
- **Actuators** — convert the controller's electrical command into a physical action (motor torque).
- **Sensors** — measure the actual output and feed it back (the **feedback** arrow) to the comparator ⊕.
- **Environment** — the external physical world the actuators affect and the sensors observe.
- The **feedback** path closes the loop; that is why it is "closed-loop / feedback" control.

> বাংলা: Feedback system-এ sensor আসল অবস্থা মাপে → controller desired (Input) আর actual-এর পার্থক্য (error) দেখে → plant-কে ঠিক করতে নির্দেশ দেয়। এই **closed loop**-ই feedback control. যেমন cruise control: গাড়ির আসল গতি (sensor) আর desired গতির তফাৎ দেখে accelerator ঠিক করা।

### (c) Monitoring system
```
   ╭ENVIRONMENT╮ ──▶ [SENSORS] ──▶ [PROCESSING / ANALYSIS] ──▶ [OUTPUT / DISPLAY / LOG / ALARM]
   ╰────────────╯
```
- The environment is **sensed**, the data is **processed/analysed**, and the result is shown/logged/alarmed.
- **No actuator acts back on the environment** → it *observes*, it does not *control*. (e.g., a weather station, a patient monitor.)

### (d) Open-loop control system (no feedback)
```
   Input/Setpoint ──▶ [CONTROLLER] ──▶ [ACTUATOR] ──▶ [PLANT] ──▶ Output
                                                              (NO feedback path back)
```
- The controller drives the actuator/plant **without measuring** the result.
- Cheaper/simpler, but **cannot correct disturbances** — if the plant drifts, the controller never knows.
- Example: a basic toaster (timer-based, no toast-colour sensor).

### Open-loop vs Feedback (exam contrast)

| Feature | Open-loop | Feedback (closed-loop) |
|---------|-----------|------------------------|
| Sensor measuring output? | **No** | **Yes** |
| Can correct disturbances? | No | **Yes** |
| Accuracy | Lower | Higher |
| Complexity / cost | Lower | Higher |

---

## Topic 3.3 — Embedded System vs PC (comparison table)

| Aspect | **Embedded System** | **PC (General Purpose)** |
|--------|---------------------|--------------------------|
| Hardware/software | **Special-purpose** hardware & software | Combination of generic hardware + various application software |
| Operating system | **May or may not** contain an OS | **General-purpose OS** |
| Designed for | A **specific application** | **Various** applications |
| End-user programmable? | Software **cannot** be changed by end-user | Applications are **freely programmable** by end-user |
| Execution behaviour | Mostly **deterministic** | Often **not deterministic** |
| Real-time | **Hard real-time often required** | Real-time performance **less important** |

### বাংলা ব্যাখ্যা
Embedded system = একটা কাজের জন্য, deterministic, ইউজার কোড বদলাতে পারে না, প্রায়ই hard real-time। PC = general-purpose, নানা app চালায়, ইউজার যা খুশি install করে, behaviour deterministic নয়, real-time খুব জরুরি নয়।

---

## Topic 3.4 — History & Classification of Embedded Systems

### History (the famous first)
- The **first recognised modern embedded system** is the **Apollo Guidance Computer**, developed by **MIT for the lunar expedition**, **June 1963**.
  - 36 K words fixed memory, 2 K words erasable memory
  - 2.048 MHz clock, **11 instructions**, **16-bit word** logic
  - 5000 ICs used in the design.

### Modern classification (4 axes)
1. **Generation:** 8 / 16 / 32-bit, **SoC** (System-on-Chip).
2. **Complexity & performance:** small / medium / large.
3. **Deterministic behaviour:** deterministic / non-deterministic · hard / soft.
4. **Triggering:** **event-triggered** vs **time-triggered**.

> বাংলা: embedded system-কে চারভাবে ভাগ করা যায় — generation (8/16/32-bit, SoC), complexity (ছোট/মাঝারি/বড়), deterministic কিনা (hard/soft), আর trigger কীভাবে হয় (event নাকি time)।

### Exam tips (VL_03)
- Be ready to **draw any of the 4 block diagrams** and label every box + arrow.
- "First modern embedded system?" → **Apollo Guidance Computer, MIT, 1963**.
- "Open-loop vs closed-loop?" → presence of **feedback/sensor**.
- The classification quiz (Topic 3.1) is almost guaranteed as a matching/short question.

### Practice Questions (VL_03)
- **MCQ:** The first modern embedded system was the (a) ENIAC (b) **Apollo Guidance Computer ✓** (c) Arduino (d) 8051.
- **MCQ:** Which task is **soft** real-time? (a) actuator servoing (b) detecting critical conditions (c) **keyboard handling ✓** (d) low-level control.
- **Short:** Sketch a feedback control loop and label controller, plant, actuator, sensor, environment.
- **Short:** Give two differences between an embedded system and a PC.
- **Long:** Explain open-loop vs closed-loop control with one example each and state which can reject disturbances and why.
- **Classify:** video playing (firm), saving report data (soft), sensory data acquisition (hard).

---

# PDF 4 — VL_05: Model-Based Design (MBD)

## Overview
VL_05 is the **"how modern teams build embedded software"** lecture. It motivates **Model-Based Design (MBD)**, explains **Software Requirements Specifications (SRS)** and the IEEE software-engineering standards, shows the **cost/ROI evidence** for MBD, walks through the **MBD workflow from A-sample to series code (C-sample)**, introduces **Rapid Control Prototyping (RCP)** and the **cost-of-change curve**, and finishes with **module-structure design**, **fixed-point design patterns (Stateflow vs Simulink)** and **design patterns**. This is concept-dense and very exam-relevant (MIL/SIL/PIL/HIL, requirements vs specifications, advantages/drawbacks of MBD).

---

## Topic 4.1 — Why MBD? (the motivation chain)

The slide states a chain of reasoning:
> Great products need great software → efficient software needs a well-structured architecture → a robust & flexible architecture is based on requirements → **requirements and specifications are the basis for all software projects** → perform requirements analysis and follow the specification.

### বাংলা ব্যাখ্যা
ভালো product চাইলে ভালো software দরকার → সেটার জন্য সুন্দর architecture → সেটার জন্য solid requirements → তাই সব প্রজেক্টের ভিত্তিই হলো **requirements + specification**। এই lecture-এ আমরা দেখবো কীভাবে MBD এই পুরো চেইনকে দ্রুত আর নিরাপদ করে।

---

## Topic 4.2 — Requirements vs Specifications ★★★ (must-know distinction)

| Term | Meaning | বাংলা |
|------|---------|--------|
| **Requirements** | What the **customer needs** / what a product **must fulfil**. | গ্রাহক কী চায় / product-কে কী পূরণ করতে হবে। |
| **Specifications** | What the product / software **does** (the formal description). | product আসলে কী করে — formal বিবরণ। |

> সহজ কথায়: **Requirements = "কী দরকার"** (need); **Specification = "সেটা কীভাবে/কী করে হবে"** (description of behaviour). VL_13 explicitly lists this as an exam skill: *"Explain the difference between requirements and specifications."*

---

## Topic 4.3 — IEEE Software Life Cycle Standards

The slide lists the standard **IEEE software-engineering documents**. Know the acronyms + what each governs:

| Acronym | Full name | IEEE std | Governs |
|---------|-----------|----------|---------|
| **SQA** | Software Quality Assurance | IEEE 730 | Quality processes |
| **SCM** | Software Configuration Management | IEEE 828 | Version/control of changes |
| **STD** | Software Test Documentation | IEEE 829 | How tests are documented |
| **SRS** | Software Requirements Specification | **IEEE 830** | The requirements doc |
| **V&V** | Verification & Validation | IEEE 1012 | Verification + validation |
| **SDD** | Software Design Description | IEEE 1016 | The design doc |
| **SPM** | Software Project Management | IEEE 1058 | Project plan |
| **SUD** | Software User Documentation | IEEE 1063 | User docs |

> **Number trick:** 730(SQA) · 828(SCM) · 829(STD) · **830(SRS)** · 1012(V&V) · 1016(SDD) · 1058(SPM) · 1063(SUD). The exam-favourite number is **IEEE 830 = SRS**.

---

## Topic 4.4 — SRS Outline (the standard structure of an SRS)

```
1. Introduction
   • Purpose          • Scope          • System Overview (incl. charts)          • References
2. Definitions
3. Use Cases
4. Functional Requirements
5. Non-Functional Requirements  (a.k.a. non-behavioural requirements / software attributes)
   e.g. availability, efficiency, flexibility, integrity, performance,
        reliability, reusability, robustness, scalability, usability
```
*(Source: A. Stellmann, "Applied Software Project Management", 2005.)*

### Important elements of a System Performance Specification
Interfaces (system, user, hardware, software, communication) · Memory constraints · Product functions · User characteristics · Functional requirements · Non-functional requirements · Performance · **Design constraints (standards compliance)**.

### Properties of a good SRS (★ exam list)
A well-written SRS must be:
1. **Correct**
2. **Unambiguous**
3. **Complete**
4. **Consistent**
5. **Ranked for importance**
6. **Verifiable**
7. **Modifiable**
8. **Traceable**

> **Mnemonic (CU-C-CR-VMT):** Correct, Unambiguous, Complete, Consistent, Ranked, Verifiable, Modifiable, Traceable. বাংলায় মনে রাখো: SRS হবে সঠিক, স্পষ্ট, পূর্ণ, ধারাবাহিক, গুরুত্বানুসারে সাজানো, যাচাইযোগ্য, পরিবর্তনযোগ্য, trace করা যায় এমন।

### Functional vs Non-Functional (quick contrast)
- **Functional requirement** — *what* the system must **do** (e.g., "measure temperature every 10 ms").
- **Non-functional requirement** — *how well* it must do it (performance, reliability, usability, etc.).

---

## Topic 4.5 — Challenges for Modern Software Development

- **Early identification** of system-level problems (**feasibility**).
- **Link requirements to design** → early verification.
- **Simulate system behaviour before prototypes exist** → executable designs.
- **Continuous testing and verification**.
- Ahead of the schedule → **Time to Market**.

> Embedded systems are often **late**; the slide cites a VDC (Embedded SW Strategic Market Intelligence) report on causes for lateness. MBD directly attacks these causes (early simulation, continuous testing).

---

## Topic 4.6 — Development Costs & ROI: MBD vs Non-MBD (data tables)

The slide presents **survey data from EmbeddedMarket forecasters (564 developers)** comparing average development cost with and without MBD.

### By industry

| Industry | MBD cost | Non-MBD cost | MBD advantage |
|----------|---------:|-------------:|--------------:|
| Telecom / Datacom | $3,224,478 | $6,279,861 | **94.9 %** |
| Auto / Transportation | $2,270,597 | $3,151,078 | **38.8 %** |
| Industrial Automation | $1,605,783 | $1,593,047 | **−0.8 %** ⚠️ |
| Medical | $1,265,059 | $2,269,310 | **79.4 %** |

### By world region

| Region | MBD cost | Non-MBD cost | MBD advantage |
|--------|---------:|-------------:|--------------:|
| North America | $3,153,452 | $3,921,519 | 24.4 % |
| Europe | $2,722,134 | $3,744,894 | 37.6 % |
| Asia | $3,374,067 | $10,189,266 | **202 %** |

### বাংলা ব্যাখ্যা / interpretation
- MBD সাধারণত সস্তা (কম development cost) — বিশেষ করে Telecom (94.9%), Medical (79.4%), Asia (202%).
- ⚠️ **Industrial Automation (−0.8 %)** ব্যতিক্রম: সেখানে MBD একটু বেশি খরচ — কারণ সেই domain-এ tooling cost বেশি আর project ছোট/পরিচিত। এই negative value-টা exam-এ "trick" হিসেবে আসতে পারে।
- সবচেয়ে বড় সাশ্রয় **Asia (202%)** আর **Telecom (94.9%)**-এ।

---

## Topic 4.7 — Success Factors for Modern SW Development

The slide compares three approaches:

| Approach | Key points |
|----------|-----------|
| **Classic SW Development** | (the baseline — slow, manual) |
| **MBD & Code Generation** | • Work with **models from concept to implementation** • **Early verification** + test reusability • **Traceable & testable requirements** (executable design) • Decrease of development time (**Time-to-Market**) |
| **RCP & Integration of Continuous Testing** | rapid prototyping on real HW + continuous testing |

---

## Topic 4.8 — Advantages of MBD: "A seamless way from prototypes to series code" ★★★

This is a **key slide** mapping each lifecycle phase to its **classic problem** and the **MBD solution**:

| Phase | Classic (bad) way | MBD (good) way |
|-------|-------------------|----------------|
| **Requirements & Spec** | Text documents → prevent rapid iteration | **Executable specification**; complete system & environment model; block-diagram description; **early requirement validation** |
| **Design** | Physical prototypes → incomplete, expensive | **Incremental** design system-level→implementation; **accurate simulation of HW-specific components (MIL)**; find design flaws before implementation; no code generation required |
| **Implementation** | Manual coding → unlinked tools, human errors | **Automatic target code generation**; **no manual coding errors** |
| **Test & Verification** | Incomplete testing → errors found late | **Improved testability (SIL, PIL, HIL)**; continuous test & verification; **early error detection**; reuse of test suite; **real-time simulation** |

> বাংলা: প্রতিটা phase-এ MBD classic method-এর দুর্বলতা দূর করে — spec হয় **executable** (চালানো যায়), design-এ **simulation (MIL)**, implementation-এ **automatic code generation**, test-এ **SIL/PIL/HIL** আর continuous testing। ফলে error ধরা যায় **আগেই**, development দ্রুত হয়।

---

## Topic 4.9 — MBD Workflow: A-sample → B-sample → C-sample (series code) ★★

The slide (VL_05 p.13) shows the **V-model-compliant MBD workflow** with three maturity samples and the activities attached to each:

```
 ┌──────────────────────────────────────────────────────────────────────────────┐
 │  A-SAMPLE                 B-SAMPLE                 C-SAMPLE (Series Code)     │
 │  (early)                  (with vehicle data)      (V-model compliant)        │
 ├──────────────────────────────────────────────────────────────────────────────┤
 │ Algorithm design          Software design            Re-run code on RCP        │
 │   • RCP: rapid changes     • Re-run code on RCP       → Series production code │
 │   • HW/SW/digital proto.   • vehicle test data          (ANSI-C)              │
 │   • Online debugging       • vehicle test data                                 │
 │   • Quick build & changes                                                       │
 │   • Graphical documentation                                                     │
 │   • Early developer test (MIL)                                                  │
 │   • Req. linking & traceability                                                 │
 │                                                                                 │
 │  CodeGen (between A and B):                                                    │
 │    • Scaling of model into FIXED POINT (needs C knowledge)                     │
 │    • Developer testing (SIL, PIL)                                              │
 │    • Integrated MISRA & ISO checks                                             │
 │    • Implementation on target µC                                               │
 └──────────────────────────────────────────────────────────────────────────────┘
```

### Reading it
- **A-sample:** algorithm is designed; **RCP (Rapid Control Prototyping)** lets you change things fast, debug online, and do an **early developer test = MIL**.
- **CodeGen step (A→B):** the model is **scaled to fixed-point** (because the µC uses integer math), tested with **SIL & PIL**, checked against **MISRA & ISO** standards, and implemented on the **target microcontroller**.
- **B-sample:** software design refined, code re-run on RCP, validated with **real vehicle test data**.
- **C-sample:** the final **series (production) code**, **V-model compliant**.

> বাংলা: প্রথমে A-sample — algorithm design + RCP + MIL test। তারপর CodeGen — fixed-point করা, SIL/PIL test, MISRA/ISO check, target µC-তে implement। তারপর B-sample (vehicle data সহ), শেষে C-sample = series production code (V-model compliant)।

---

## Topic 4.10 — Common Tasks in MBD (the two recurring jobs)

| Task | Why it is needed |
|------|------------------|
| **Fixed-Point Scaling** | Prepare the model for a µC (8/16/32-bit) → **separate calculation from control**, consider HW constraints. |
| **Module Structure Design** | Intuitive system modelling, enable continuous testing, early verification (MIL/SIL/PIL/HIL). |

> The lecture then asks: *"What are appropriate design patterns and guidelines for these tasks?"* → answered in Topics 4.13–4.15.

---

## Topic 4.11 — Integrating MBD functions into Base Software

The recommended strategy: **separate** the development of **Base Software** and **Model-Based functions**, then **integrate** at the end.

| Base Software (hand-written, target-dependent) | Model-Based Designed functions |
|------------------------------------------------|--------------------------------|
| Related **interfaces** (LIN, CAN, PWM, IOs, …) | Model functions |
| **Software architecture & time-slice model** | Model functional architecture |
| Module test | Verify with **MIL, SIL, PIL** |
| | Verify with **RCP** |
| | **Generate target code** |

End step: **integration of MBD functions into Base Software** → automated series code generation (**ANSI-C**).

**Example target controller** mentioned: `78K0R 1805 (UPD78F1805MCA-CAB-G)` — RAM 2048 Byte, ROM 32 KB. (A small 8/16-bit-class µC — shows how tight the resources are.)

---

## Topic 4.12 — Rapid Control Prototyping (RCP) & Product Maturity; the Cost-of-Change curve ★★

The slide (VL_05 p.16) shows the classic **"Change Costs vs Product Maturity"** idea (the same idea as Boehm's curve): **changes are cheap early and expensive late**, and RCP/MBD front-loads the work so most changes happen while they are still cheap.

```
 QUALITY
   ▲
   │                                   ┌─────────────►  Released software on target
   │                              ┌────┘                (Released VHDL on target)
   │                         ┌────┘  Target-dependent base software
   │                    ┌────┘
   │               ┌────┘     Target-independent function code (ANSI/VHDL)
   │          ┌────┘
   │     ┌────┘     Functional validation with A-sample
   │┌────┘     Proof of concept / Functional design
   │      Prototyping & Requirement engineering / Quotation
   │  "Living Spec."  Function ── Intensive customer support ──▶
   │
   └────────────────────────────────────────────────────────────────▶ PRODUCT MATURITY
                                           (time / maturity increases →)

   CHANGE COSTS rise steeply as the product matures  (changes late ⇒ expensive)
```

**Phases on the maturity axis (in order):**
Quotation → Prototyping & Requirement engineering → Functional design / Proof of concept → Functional validation with **A-sample** → Target-independent function code (**ANSI/VHDL**) → Software/VHDL on target → **Released** software/VHDL on target → Target-dependent base software.
The **"Living Specification"** + **Function** curve runs on top, sustained by **Intensive customer support**.

### বাংলা ব্যাখ্যা (গুরুত্বপূর্ণ)
প্রোডাক্ট mature হওয়ার সাথে সাথে **change এর খরচ বাড়ে** — শুরুতে (concept phase) একটা বদল কম খরচে হয়, কিন্তু production-এর কাছে একই বদল অনেক দামি। তাই RCP/MBD দিয়ে **আগে** (যখন সস্তা) algorithm বানিয়ে validate করা হয় — "Living Specification" আর "Intensive customer support" পুরো ধাপে বজায় রাখা হয়।

---

## Topic 4.13 — Programming Languages for Embedded Systems

- **"C rules the world."** C dominates embedded development.
- The slide shows the **TIOBE index (April 2021)** popularity chart and **IEEE Spectrum language rankings for jobs (2020 and 2023)**. The consistent message: **C, then C++, Python, Java** remain top; C is especially dominant in embedded/real-time because it is **close to the hardware, efficient, and widely supported by compilers** (including the auto-code generator).
- This is why the course uses **ANSI C** as the code-generation target.

---

## Topic 4.14 — Module Structure Design: the Real-Time Controller pattern ★

The slide (VL_05 p.21) shows the **standard module split** for an event-driven controller:

```
        ┌───────────────┐   control     ┌──────────────────────┐   numeric    ┌─────────────────┐
        │  CONTROLLER   │ ──signals───▶ │   NUMERICAL          │ ──signals──▶ │  PHYSICAL       │
        │   LOGIC       │               │   CALCULATION        │              │  ENVIRONMENT    │
        │ (when/what)   │               │   (math)             │              │                 │
        └───────────────┘               └──────────────────────┘              └─────────────────┘
              ▲                                                              │  Plant Dynamics,
              │                                                              │  Mechanics,
              │            ┌──────────┐   numeric    ┌──────────┐             │  Electronics
              └────────────│ ACTUATOR │ ◀─────────── │          │ ◀───────────┘
                 control   └──────────┘             │  SENSOR  │   numeric
                signals                              └──────────┘   signals
```

**What the pattern enables:**
- **Event-driven processing** of signals.
- **Separation of control (logic) and calculation (math)** — *this is the design idea reused in fixed-point scaling.*
- **Stepwise modelling and integration.**
- **In-the-loop module testing** (SIL, PIL, HIL).

> বাংলা: একটা real-time controller-কে ভাগ করো — **Controller Logic** (কখন কী করতে হবে) আর **Numerical Calculation** (আসল অংক)। Sensor থেকে numeric signal আসে, logic decide করে, calculation করে, actuator-কে control signal যায়। এই **separation**-ই পরে fixed-point scaling-এ কাজে লাগে — numeric part আলাদা করে scale করা যায়।

---

## Topic 4.15 — Hierarchical Structures (modelling guideline)

The slide shows two example **hierarchical** block-diagram structures with rules:
- **Top Layer** → **Structure Layer** (subsystems within subsystems).
- **Signal flow is from left to right** (standard convention) — **except** the feedback controller, where the feedback arrow goes right-to-left.
- Each block carries a **sample time** (a number labelling how often it runs).

> This connects to the **time-slice model** mentioned for base software (Topic 4.11): each module runs at its own fixed rate.

---

## Topic 4.16 — Fixed-Point Scaling Design Patterns (Stateflow vs Simulink) ★★

The **modelling guideline: separate calculation from control.** Choose the right tool for each part:

| When the function… | Use… | Why |
|--------------------|------|-----|
| is **modal logic** — the control function depends on a **combination of past & present logical conditions** (complicated logic, state machines) | **Stateflow** | Stateflow is built for state/transition logic. |
| is primarily **numerical** but has a few **simple logical operations** supporting the arithmetic | **Simulink** (embed the simple logic as blocks) | Keeps the math in Simulink, where **fixed-point scaling works cleanly**. |

The benefit: *"This ensures an efficient fixed-point scaling of the numeric model parts."*

### The two embedded blocks shown
- **Embedded simple math operation** → goes in Simulink (numeric path).
- **Embedded simple logic operation** → small logic stays in Simulink; *complex* logic → Stateflow.

> বাংলা (গুরুত্বপূর্ণ): জটিল **logic / state machine** হলে **Stateflow** ব্যবহার করো; মূলত **অঙ্ক/math** আর সামান্য logic হলে **Simulink**। এতে **numeric part আলাদা** থাকে, তাই fixed-point scaling পরিষ্কারভাবে করা যায়।

---

## Topic 4.17 — Design Patterns in MBD

**Problem (recurring tasks that cost time):**
- Direct control of tasks/subsystems with complex logic.
- Manual creation of common flow-graph structures.
- Re-developing a known model over and over.
- Different implementations reduce readability.

**Solution:** **Built-in design patterns** in the Simulink/Stateflow library.

**Benefit:**
- Create common flow-graph patterns **quickly, easily, in a standard format**.
- Increased **readability, traceability, testability**.
- **Reuse** of patterns.

---

## Topic 4.18 — Summary: Advantages vs Drawbacks of MBD ★★★

### Advantages
- Quick build-up of algorithms and prototypes.
- **High modularity and transparency.**
- **Early functional validation** (MIL, test data).
- **Seamless way to generate code** out of the algorithm.
- **Test and design in one environment** (MIL, SIL, PIL).
- **Requirements linkage** (traceability).

### Drawbacks
- **High tooling costs** (complete tooling ≈ €41 000 per seat; standard RCP environment **MABx ≈ €14 000**).
- **Complex tool chain.**
- **Extra step** to go from **floating-point** model to **fixed-point** model.
- High costs for standard RCP environments.

### বাংলা সারাংশ
MBD-র সুবিধা: দ্রুত prototype, modularity, আগেই validation (MIL), automatic code gen, এক environment-এ test+design (MIL/SIL/PIL), requirements traceability। অসুবিধা: tool খরচ বেশি (~41k€/seat), tool chain জটিল, **floating-point → fixed-point** করতে একটা extra step লাগে।

---

## Topic 4.19 — MIL / SIL / PIL / HIL (consolidated, exam-critical) ★★★

These four are the backbone of MBD testing. They were introduced across VL_05; here is the consolidated definition you must know cold.

| Level | Full name | What is "in the loop" | Where it runs | Faithfulness |
|-------|-----------|------------------------|---------------|--------------|
| **MIL** | **Model**-In-the-Loop | The **Simulink model** itself | On your PC (simulation) | Lowest — fastest, earliest |
| **SIL** | **Software**-In-the-Loop | The **generated C code**, compiled for the PC | PC (compiled code) | Code is real, hardware is not |
| **PIL** | **Processor**-In-the-Loop | The **generated code on the real target µC** (but I/O simulated) | Target µC | Real processor, simulated I/O |
| **HIL** | **Hardware**-In-the-Loop | The **real ECU/hardware** connected to a real-time simulator that emulates the plant | Real ECU + HIL simulator | Highest — closest to production |

> **One-liner:** MIL = model · SIL = code on PC · PIL = code on chip · HIL = real box with simulated world.
> বাংলা: MIL (model পিসিতে) → SIL (C কোড পিসিতে) → PIL (কোড আসল chip-এ, I/O simulated) → HIL (আসল ECU + real-time simulator)। বাম থেকে ডানে যেমন যাচ্ছো, তেমন আরো **realistic** আর **ধীর/দামি**।

### Exam tips (VL_05)
- "Requirements vs specifications" — almost guaranteed.
- "IEEE 830?" → SRS. Name 3 properties of a good SRS.
- "Order MIL/SIL/PIL/HIL by realism" → MIL < SIL < PIL < HIL.
- "Stateflow vs Simulink — when?" → complex modal logic = Stateflow; numeric = Simulink.
- "A drawback of MBD?" → tooling cost / floating→fixed-point extra step.
- ROI question: which industry had *negative* MBD advantage? → Industrial Automation (−0.8 %).

### Practice Questions (VL_05)
- **MCQ:** IEEE 830 is the standard for (a) SDD (b) **SRS ✓** (c) V&V (d) SCM.
- **MCQ:** Which test runs the generated code on the *real* µC? (a) MIL (b) SIL (c) **PIL ✓** (d) none.
- **MCQ:** For complex modal/state logic you should use (a) Simulink (b) **Stateflow ✓** (c) hand C (d) MATLAB script.
- **Short:** Difference between a requirement and a specification; one example each.
- **Short:** List 4 properties of a good SRS.
- **Short:** Order MIL, SIL, PIL, HIL from least to most realistic and state what is "in the loop" at each.
- **Long:** Explain the MBD workflow from A-sample to C-sample; mention where fixed-point scaling and MISRA/ISO checks happen.
- **Long:** State three advantages and three drawbacks of MBD.
- **Numerical:** From the ROI table, by how much is MBD cheaper than non-MBD in Telecom? (Answer: 94.9 % cheaper.)

---

# PDF 5 — VL_06: Real-Time Properties, Clocks, Signals & Sampling

## Overview
VL_06 is the **"physics & signal"** lecture. It covers (1) the **typical properties of real-time systems**, (2) **concurrency and preemption**, (3) the **formal model of time** (instants, durations, events, clocks), (4) **clock drift** and **time standards** (TAI/UTC/UNIX), (5) **analog vs digital signals & systems**, and (6) the full **Analog↔Digital conversion pipeline** including the **Sampling Theorem (Nyquist)**. This is the most **math/formula-heavy** lecture — expect a sampling-theorem calculation and a clock-drift question.

---

## Topic 5.1 — Typical Properties of Real-Time Systems

A real-time system has these characteristic properties:

| Property | Meaning |
|----------|---------|
| **Embedded component** | It is part of a larger HW/SW system and **controls a technical system**. |
| **Interaction with external environment (mostly non-human)** | **Sensors** monitor the environment; **actuators** control it. |
| **Reactive** | Often **event-driven**; it reacts to external stimuli; the reaction is often **state-dependent**. |
| **Timing constraints** | Input data and events must be processed within given **deadlines**. |
| **Concurrent** | Several control activities run **really simultaneously (parallel)** or **interleaved** in time. |
| **Distributed** | A distributed RT system runs on **multiple nodes (processors) connected by a network**. |

> বাংলা: real-time system সাধারণত embedded, পরিবেশের সাথে sensor/actuator দিয়ে কাজ করে (প্রায়ই non-human), event-driven/reactive, নির্দিষ্ট deadline-এর মধ্যে কাজ করে, একসাথে অনেকগুলো (concurrent) কাজ করে, আর অনেক সময় কয়েকটা node-এ **distributed** থাকে।

---

## Topic 5.2 — Embedded System characteristics (recap, deeper)

- A technical system in which a software-controlled computing system is embedded.
- It usually **monitors, controls or regulates** a technical process.
- The computing system is usually **not visible** from the outside (no PC/keyboard/screen).
- Embedded systems are often **(fortunately) not freely programmable**.
- User interfaces are often **very special or missing** completely.
- **Development platform ≠ target platform** (you develop on a PC, run on a µC).
- Hardware resources are often **very limited** (cost, energy, weight, space).

> Note from VL_02/03: **(Almost) all RT systems are embedded systems, but not every embedded system is an RT system.**

---

## Topic 5.3 — Concurrent Tasks & Scheduling (preemptive vs non-preemptive) ★

RT systems must perform computations **concurrently**. On a **single-core** processor an order of task execution must be defined → **Scheduling**.

| Strategy | Definition |
|----------|-----------|
| **Non-preemptive scheduling** | A started task **cannot be interrupted** any more — even if more urgent tasks are waiting. |
| **Preemptive scheduling** | A started task **can be interrupted/displaced** by a more urgent task. |

### বাংলা ব্যাখ্যা
এক core-এ অনেক task একসাথে চালাতে গেলে ঠিক করতে হয় কে আগে চলবে — এটাই scheduling। **Non-preemptive:** একবার task শুরু হলে আর থামানো যায় না (জরুরি task অপেক্ষা করুক)। **Preemptive:** চলতে থাকা task-কে থামিয়ে জরুরি task-কে আগে চালানো যায়। এটা scheduling chapter-এর (IT_MBS_Scheduling আর VL_06 এর পরের lectures) ভিত্তি।

> Analogy: non-preemptive = একবার ফোন ধরলে অন্য call আসলেও রাখবে না; preemptive = জরুরি call এলে বর্তমান call hold করে জরুরিটা ধরবে।

---

## Topic 5.4 — Time & Order

- RT systems process physical information **in relation to time** (unit: **second [s]**, e.g. speed in m/s).
- In **cyber-physical** RT systems the **global time** must be based on the metric of the **physical second**.
- In **distributed systems**, nodes must process events in the **same consistent order** (ideally the temporal order in which they occurred).
- A **global time base** is necessary to establish a consistent temporal order for the **time-stamps of events**.

---

## Topic 5.5 — Temporal Order (formal model of time)

- Newtonian real time is modelled as a **directed timeline** = an infinite, **dense, ordered set {Tᵢ} of instants** (points in time).
- A **duration d** is the section of the timeline **between two instants**.
- **Events e** take place *at an instant* of time.
  - Events have **no duration** — they indicate *when* something happens.
- Events at the same instant are called **simultaneous**.
- **Instants are totally ordered.**

> বাংলা: time-কে একটা সরলরেখা (timeline) ধরা যায় যেখানে অসংখ্য **instant** (বিন্দু) আছে। দুটো instant-এর মাঝখানের অংশ = **duration**। **Event** ঘটে একটা instant-এ, event-এর নিজস্ব কোনো duration নেই। একই instant-এর event = simultaneous। Instant-গুলো সম্পূর্ণভাবে order করা যায় (totally ordered)।

---

## Topic 5.6 — Digital Physical Clocks & PLL

- A digital physical clock uses a **physical oscillation mechanism** that periodically increases a counter to measure time.
- Crystal-oscillator frequencies are typically **kHz, MHz**; CPUs/phones need **GHz**-range clocks.
- To reach GHz, the crystal frequency must be **precisely multiplied** → a **Phase-Locked Loop (PLL)** is used.
  - A **PLL** synchronises the frequency of an oscillator's output with a **reference signal** by means of the **phase difference** of the two signals.
- For synchronisation a **reference clock** is needed that is in perfect sync with the **international standard of time**.
- The **duration between two events e₁, e₂** is measured by counting the **microticks** of the reference clock.

---

## Topic 5.7 — Clock Drift ★★★ (formula + table — verify the formula!)

Clocks **deviate** from the reference clock over time if **not resynchronised**. Drift rates vary due to **ambient temperature** and **ageing of the crystal**. Data sheets of resonators define the **maximum drift rate**.

### Formula (reconstructed from the slide layout; verified against the page)

$$\boxed{\;\rho \;=\; \left|\,\dfrac{f_k}{f_z} - 1\,\right|\;}$$

- **ρ** = drift rate (dimensionless, but expressed in **[s/s]**)
- **f_k** = clock frequency (the clock under test)
- **f_z** = reference clock frequency

**How to read it:** ρ is the *relative* deviation of the clock's frequency from the reference. If the clock is perfectly on time, f_k = f_z ⇒ ρ = 0. The bigger the ratio departs from 1, the bigger ρ.

> ⚠️ **Note on extraction:** the slide renders this formula with an absolute-value bar and a fraction; the textual extraction was garbled (`ρ = |fk++/+fz++A+1+|`). Layout-level reconstruction confirms **ρ = |f_k / f_z − 1|**. (If your professor wrote a different exact form in class, use that — but this is the standard relative-drift form and matches the table.)

### Drift-rate table (exactly as on the slide)

| Clock type | Drift rate ρ [s/s] |
|------------|-------------------:|
| Quartz | **10⁻⁵** |
| Pendulum | **10⁻⁶** |
| Atom (caesium) | **1.5 · 10⁻¹⁴** |
| Atom (laser-cooled) | **10⁻¹⁵** |

> ⚠️ **Observation worth noting:** the slide lists the **Pendulum (10⁻⁶)** as having a *smaller* drift than **Quartz (10⁻⁵)**, which is counter-intuitive for a casual reader (a good mechanical pendulum clock is often cited near 10⁻⁶, a typical quartz near 10⁻⁵–10⁻⁶). Report the slide's numbers; do not "correct" them on the exam.
> বাংলা: atomic clock সবচেয়ে নিখুঁত (drift ~10⁻¹⁴/10⁻¹৫), quartz ~10⁻⁵। সংখ্যা যত ছোট, clock তত নিখুঁত।

---

## Topic 5.8 — Time Standards (TAI / UTC / UNIX) ★

A time-base origin is called an **epoch**. Three standards matter for (distributed) RT systems:

| Standard | Definition | Epoch | Chronoscopic? |
|----------|-----------|-------|---------------|
| **TAI** (International Atomic Time) | The **second** = duration of **9,192,631,770 periods** of a specified radiation transition of the **caesium-133 atom**. | **1 January 1958, 00:00 GMT** | **Yes** (no discontinuities) |
| **UTC** (Coordinated Universal Time) | Replaced **GMT** in **1972**. | — | **No** — uses **leap seconds** (one-second adjustments) to stay close to mean solar time |
| **UNIX / POSIX time** | **Seconds since 1 January 1970 (UTC)**, **not counting leap seconds**. | **1 Jan 1970** | No (leap seconds ignored) |

> বাংলা: TAI = atomic clock ভিত্তিক, একদম continuous (chronoscopic), 1958 থেকে। UTC = প্রতিদিনের সময় (GMT-এর বদলে 1972 সাল থেকে), কিন্তু **leap second** যোগ করে তাই continuous নয়। UNIX/POSIX = 1970 সালের ১ জানুয়ারি থেকে সেকেন্ড গোনা, leap second গোনে না।

**Memorise the magic number:** the atomic second = **9 192 631 770** periods of the Cs-133 transition.

---

## Topic 5.9 — Fundamental Limits of Time Measurement

- The **time-stamp of an event** observed by **two nodes** of a distributed system can **differ by one tick**.
  - This may lead to a **wrong temporal order** of the events.
- The **true duration d** of an observed interval may be **±2 ticks** wrong.

> বাংলা: distributed system-এ দুটো node একই event-এর timestamp এক tick পর্যন্ত আলাদা মাপতে পারে → event-গুলোর সঠিক order নষ্ট হতে পারে। আর কোনো interval-এর আসল duration ±2 tick পর্যন্ত ভুল হতে পারে। এটাই digital time measurement-এর fundamental limit।

---

## Topic 5.10 — Example: High-Speed Printing (why precise time matters)

- Paper runs at speeds up to **100 km/h**.
- All printing stations (different colours) must be **synchronised** so the deviation between individual prints is **< 1 µm**.
- Station rollers *can* be synchronised by coupling them mechanically with shafts.
- **Better:** precise timing via **synchronised clocks** in each station.

> বাংলা: দ্রুত প্রিন্টিং-এ রঙের স্টেশনগুলো এত নিখুঁতভাবে মিলিয়ে চলতে হয় যে পার্থক্য ১ মাইক্রোমিটারের কম হবে — shaft দিয়ে mechanical sync-এর চেয়ে **synchronised clock** দিয়ে করাই ভালো। এটা clock sync-এর প্রয়োজনীয়তা দেখায়।

---

## Topic 5.11 — Analog vs Digital Signals ★★

| Type | Time | Amplitude | Picture |
|------|------|-----------|---------|
| **Analog signal** | **continuous-time** | **continuous amplitude** | a smooth curve x(t) |
| **Digital signal** | **discrete-time** | **discrete amplitude** | stems (lollipops) x[n] at integer n |

```
 Analog (continuous-time, continuous-amplitude)        Digital (discrete-time, discrete-amplitude)
        x(t)                                                       x[n]
         │  /\   /\                                                  │
         │ /  \ /  \      smooth curve                               │   •      •
         │/    \    \                                                │   |      |
    ─────┴─────────\─────────────► t            ─────┬─────•────•─────•─────► n
                   \  /                                              |        
                    \/                                              •        
```
- **Analog signals** matter because **the real world is analog** — we must interface with it.
- **Digital signals** matter because they enable **Digital Signal Processing (DSP)**, which has practical/performance advantages.

> বাংলা: **Analog** = সময় আর মান দুটোই continuous (মসৃণ রেখা)। **Digital** = সময় discrete (নির্দিষ্ট মুহূর্তে), মানও discrete (কয়েকটা level)। বাস্তব দুনিয়া analog, কিন্তু কম্পিউটার প্রসেস করে digital — তাই দুটোর মধ্যে convert করতে হয় (ADC/DAC)।

### Analog vs Digital systems

| System | Inputs / outputs | Advantages |
|--------|------------------|-----------|
| **Analog system** | analog in + analog out | easy to interface to the real world; **no A/D or D/A converters** needed; speed not dependent on clock rate |
| **Digital system** | digital in + digital out | **re-configurability** via software; greater control over **accuracy/resolution**; **predictable & reproducible** behaviour |

---

## Topic 5.12 — Analog-to-Digital Conversion (the pipeline) ★★★

The A/D converter has **three stages in series**: **Sampler → Quantizer → Coder**.

```
 xa(t)        Sampler         x(n)        Quantizer        xq(n)        Coder         digital
 Analog  ───────────────▶  Discrete-time  ───────────────▶  Quantized  ──────────────▶  bit stream
 signal                     signal                            signal                     0 1 0 1 1 ...
                       (cts-time cts-amp)              (dst-time cts-amp)          (dst-time dst-amp)
                       → dst-time cts-amp              → dst-time dst-amp          → binary
```

### Stage 1 — Sampling
- Conversion from **continuous-time** to **discrete-time** by taking "samples" at discrete time instants.
- **Uniform sampling:** `x(n) = xa(nT)`, where **T** = sampling period and **n ∈ ℤ**.

### Stage 2 — Quantization
- Conversion from **discrete-time continuous-valued** to **discrete-time discrete-valued**.
- **Quantization error:** `eq(n) = xq(n) − x(n)` for all n ∈ ℤ.
  - (The difference between the quantised value and the true sampled value — always present because amplitude levels are finite.)

### Stage 3 — Coding
- Representation of each discrete value **xq(n)** by a **b-bit binary sequence**.
- Example: if `xq(n) ∈ {0,1,…,7}`, a 3-bit coder maps each level to binary:

| Value | Code |  | Value | Code |
|------:|:----:|--|------:|:----:|
| 0 | `000` |  | 4 | `100` |
| 1 | `001` |  | 5 | `101` |
| 2 | `010` |  | 6 | `110` |
| 3 | `011` |  | 7 | `111` |

> বাংলা (পাইপলাইন): xa(t) কে প্রথমে **sample** করো (নির্দিষ্ট সময়ে মাপো) → x(n); তারপর **quantize** করো (নিকটতম discrete level-এ নাও) → xq(n) আর এখানে **quantization error** eq(n)=xq(n)−x(n) তৈরি হয়; সবশেষে **code** করো (binary bit-এ রূপান্তর)।

---

## Topic 5.13 — The Sampling Theorem (Nyquist) ★★★ (do the calculation!)

> **If the highest frequency contained in an analog signal xa(t) is F_max = B, and the signal is sampled at a rate F_s > 2·F_max = 2B, then xa(t) can be exactly recovered from its sample values** using the interpolation function
> $$g(t) = \dfrac{\sin(2\pi B t)}{2\pi B t}$$

**Definitions & symbols:**
- **F_max = B** = highest (maximum) frequency in the signal.
- **F_s** = sampling frequency (rate).
- **F_N = 2B = 2·F_max** = the **Nyquist rate**.
- **T = 1/F_s** = sampling period.

**The rule:** you must sample **faster than the Nyquist rate** (F_s > 2B) to recover the signal exactly. If you sample too slowly (**aliasing**), high frequencies "fold back" and corrupt the signal.

### Bandlimited interpolation (reconstruction)
With T = 1/F_s, the original signal is reconstructed as:

$$x_a(t) = \sum_{n=-\infty}^{\infty} x_a(nT)\,g(t-nT) = \sum_{n=-\infty}^{\infty} x(n)\,g(t-nT)$$

where `xa(nT) = x(n)`. This is **bandlimited interpolation** (a sum of shifted sinc functions).

### Worked example (typical exam calc)
> A signal has maximum frequency 4 kHz. What is the minimum sampling rate to avoid aliasing, and the Nyquist rate?

- B = F_max = 4 kHz.
- Nyquist rate F_N = 2B = **8 kHz**.
- Sampling must satisfy **F_s > 8 kHz** (strictly greater; in practice 2× plus margin).

> বাংলা: signal-এর সর্বোচ্চ frequency B হলে, সংকেতটা নষ্ট না করে recover করতে **sampling rate F_s > 2B** হতে হবে। এই **2B-কে Nyquist rate** বলে। যদি এর কমে sample করো, high frequency গুলো alias হয়ে (ভুল frequency) ফিরে আসবে।

---

## Topic 5.14 — Digital-to-Analog Conversion (reconstruction/interpolation)

Going back from digital samples x[n] to a continuous signal uses **interpolation**. Common approaches:
- **Bandlimited interpolation** (the sinc method above — ideal).
- **Zero-order hold** (keep each sample's value until the next — produces a **staircase** signal).
- **Linear interpolation** (connect samples with straight lines).
- **Higher-order interpolation** (e.g., splines).

In practice, a **"cheap" interpolation (e.g., zero-order hold) plus a smoothing (reconstruction) filter** is used.

```
 Zero-order hold (staircase):          Linear interpolation:
   x[n]                                   x[n]
    │   •─┐                                 │   •
    │   |  •─┐                              │  / \
    │   |  |  •                             │ /   •
    ────┴──┴──┴──► t         vs            ─┴─────┴──► t
    (blocky steps)                          (straight segments)
```

> বাংলা: digital → analog করতে sample-গুলোর মাঝে মান ভরাট করতে হয় (interpolation)। Ideal = sinc/bandlimited; সস্তা = zero-order hold (সিঁড়ির মতো) বা linear; সবশেষে একটা smoothing filter দিয়ে মসৃণ করা হয়।

---

## Topic 5.15 — A Complete DSP System ★★

A real DSP system does **not** use the idealised A/D and D/A blocks; it adds **analog filters and a sample-and-hold**:

```
 Analog      ┌──────────────┐  ┌────────────┐  ┌─────┐   ┌─────┐  ┌──────────────┐  Analog
 signal ───▶│ ANTI-ALIASING│─▶│ SAMPLE &   │─▶│ A/D │──▶│ DSP │──▶│   D/A        │─▶┌──────────────┐─▶ signal
            │   FILTER     │  │   HOLD     │  │     │   │     │   │              │  │ RECONSTRUCTION│
            └──────────────┘  └────────────┘  └─────┘   └─────┘   └──────────────┘  │    FILTER     │
                                                                                      └──────────────┘
```

**The three extra blocks and why they exist:**

| Block | Job | Why |
|-------|-----|-----|
| **Anti-aliasing filter** (analog, *before* sampling) | Remove frequencies **above F_s/2** from the input. | To **obey the sampling theorem** (prevent aliasing). ⚠️ **This process is irreversible** — once removed, those frequencies are gone. |
| **Sample & Hold** | Capture and hold each sample's value steady while the A/D converts. | The quantiser needs a *constant* voltage during conversion. |
| **Reconstruction filter** (analog, *after* D/A) | Smooth the staircase D/A output. | Removes the high-frequency image/step artifacts → clean analog signal. |

> বাংলা (গুরুত্বপূর্ণ): real DSP system-এ ideal A/D-D/A নেই। **Sample করার আগে** একটা **anti-aliasing filter** দেওয়া হয় যেটা F_s/2 এর বেশি frequency কেটে দেয় (sampling theorem মানতে) — এটা **irreversible**। তারপর **sample & hold** value স্থির রাখে, A/D convert করে, DSP প্রসেস করে, D/A আবার analog করে, শেষে **reconstruction filter** দিয়ে staircase-কে মসৃণ করে।

---

## Topic 5.16 — Continuous vs Discrete systems (VL_13 ties this back)

VL_13 lists "continuous vs discrete systems" as exam content. Quick summary building on VL_06:
- **Continuous system** — operates on **continuous-time** signals (analog control, differential equations).
- **Discrete system** — operates on **discrete-time** (sampled) signals (digital control, difference equations).
- A real-time embedded controller is typically **discrete**: it samples the analog world at fixed instants (sampling period T) and computes a control action each cycle.

---

## Important formulas box (VL_06)

> 📐 **Sampling theorem:** `F_s > 2·F_max = 2B`; Nyquist rate `F_N = 2B`; `T = 1/F_s`.
> 📐 **Uniform sampling:** `x(n) = xa(nT)`, n ∈ ℤ.
> 📐 **Quantization error:** `eq(n) = xq(n) − x(n)`.
> 📐 **Interpolation kernel (sinc):** `g(t) = sin(2πBt)/(2πBt)`.
> 📐 **Bandlimited reconstruction:** `xa(t) = Σ_n x(n)·g(t − nT)`.
> 📐 **Clock drift:** `ρ = |f_k/f_z − 1|` [s/s].
> 🔢 **Atomic second:** `9 192 631 770` periods of Cs-133.

### Common mistakes
- Writing `F_s ≥ 2B` instead of **`F_s > 2B`** (strictly greater; some texts allow = but the slide uses >).
- Forgetting that the **anti-aliasing filter is irreversible**.
- Confusing the **Nyquist rate (2B)** with the **sampling frequency F_s** (F_s must *exceed* the Nyquist rate).
- Mixing up **quantization** (amplitude discretisation) with **sampling** (time discretisation).

### Exam tips (VL_06)
- **Sampling-theorem calculation** is near-certain: given B, find F_N and the minimum F_s.
- **Clock drift formula + table** — be ready to write ρ = |f_k/f_z − 1| and quote atomic drift ~10⁻¹⁴.
- **TAI second** = 9 192 631 770 Cs periods; **UTC** uses leap seconds; **UNIX** from 1970.
- **ADC pipeline order:** Sampler → Quantizer → Coder; and the full DSP loop with anti-aliasing + reconstruction filters.
- **Preemptive vs non-preemptive** — one-line definitions.

### Practice Questions (VL_06)
- **MCQ:** To sample a signal with max frequency 5 kHz without aliasing, F_s must exceed (a) 5 kHz (b) **10 kHz ✓** (c) 2.5 kHz (d) 20 kHz.
- **MCQ:** Quantization error is (a) xq − x ✓ (b) xa − xq (c) x − xa (d) T·x.
- **MCQ:** The atomic second is defined by (a) quartz (b) pendulum (c) **Cs-133 ✓** (d) hydrogen.
- **MCQ:** Which standard uses leap seconds? (a) TAI (b) **UTC ✓** (c) UNIX (d) POSIX.
- **Short:** Define preemptive vs non-preemptive scheduling.
- **Short:** Name the three stages of an A/D converter and what each does.
- **Short:** What is the purpose of the anti-aliasing filter and why is it placed before sampling?
- **Numerical:** A signal has B = 3 kHz. Find the Nyquist rate and a valid sampling frequency.
- **Numerical:** A quartz clock has drift rate 10⁻⁵. Roughly how many seconds does it drift per day? (Hint: 86 400 s/day × 10⁻⁵ ≈ 0.86 s/day.)
- **Long:** Draw a complete DSP system, label every block, and explain the role of the anti-aliasing and reconstruction filters.

---

# PDF 6 — IT_MBS_Scheduling: Task-Graph Scheduling

## Overview
This self-contained module answers the central real-time design question: **"When is each operation executed?"** under **data dependencies + resource constraints + timing constraints**. It teaches you to model computation as a **problem graph (DAG)** plus a **resource graph**, then to compute **ASAP** and **ALAP** schedules, **latency**, **mobility** (to find critical tasks), and finally **list scheduling** and **binding**. There is a **fully worked numerical example** that you should be able to reproduce on the exam.

### Learning outcomes (stated in the PDF)
1. Represent computation as a **problem graph** with **precedence constraints**.
2. Interpret a **resource graph** and **exclusive resource usage**.
3. Construct an **ASAP** schedule and determine its **latency**.
4. Construct an **ALAP** schedule for a given latency.
5. Compute **mobility** and identify **critical tasks**.
6. Explain the ideas of **list scheduling** and **binding**.

---

## Topic 6.1 — Why scheduling?

In embedded/real-time software we must answer **when each operation runs**, subject to:
- **data dependencies** (B can't start before A finishes),
- **resource constraints** (only one multiplier, one bus, …),
- **timing constraints** (a deadline).

**Typical design questions:** What is the **minimum possible latency**? Which **operation is critical**? Which **resource is the bottleneck**? Can the design **meet a real-time deadline**?

---

## Topic 6.2 — Problem Graph (precedence constraints) ★

A **problem graph** is a **Directed Acyclic Graph (DAG)** `G = (V, E)`:
- **nodes T_i ∈ V** are tasks/operations,
- **edges (T_i, T_j) ∈ E** are **precedence constraints**.

**Meaning of an edge** `T_i → T_j`: **T_j may start only after T_i has finished.**

For a task **duration c_i** and **start time s_i**, the precedence constraint is the inequality:

$$\boxed{\;s_j \;\ge\; s_i + c_i \qquad \text{for all } T_i \to T_j\;}$$

> বাংলা: কাজগুলোকে একটা **DAG** (চক্রহীন নির্দেশিত লেখচিত্র) দিয়ে দেখানো হয়। তীর `T_i → T_j` মানে **T_j, T_i শেষ হওয়ার পরেই শুরু হতে পারবে**। সংখ্যায়: T_j-এর শুরু s_j ≥ s_i + c_i (i-এর শুরু + i-এর সময়)।

---

## Topic 6.3 — How to walk through a problem graph

- The **drawing position** (left/right/up/down) is **not** part of the mathematical model — only the arrows matter.
- Use a **topological order**: a task may be considered only after **all its predecessors** have been considered.
- At time t, the **ready set** is:
  $$R(t) = \{\,T_i \mid \text{all predecessors of } T_i \text{ are completed at } t\,\}.$$
- If several tasks are ready at the same time, you must apply a **stated tie-breaking rule**, e.g. `T_1 ≺ T_2 ≺ T_3 ≺ …` (smallest index first).

---

## Topic 6.4 — Resource Graph & Exclusive Resources

A **resource graph** describes **which task requires which resource type**. Example resource types: arithmetic unit **A**, communication bus **B**, memory port **C**, CPU core, HW accelerator, sensor, actuator.

**Exclusive resource:** can execute **at most one task at a time**. For one exclusive resource of type r, any two tasks T_i, T_j mapped to it must **not overlap in time**:

$$\boxed{\;[s_i,\, s_i+c_i)\ \cap\ [s_j,\, s_j+c_j)\ =\ \varnothing\;}$$

(intervals are half-open: a task finishing exactly when another starts is allowed.)

> বাংলা: কোনো task কোন resource লাগবে সেটা resource graph-এ থাকে। **Exclusive resource** একসাথে একটাই task চালাতে পারে — তাই একই resource-এ চালানো দুটো task-এর সময় overlapping হতে পারবে না (half-open interval: একটা শেষে আরেকটা শুরু — চলবে)।

---

## Topic 6.5 — The Scheduling Problem (formal statement)

**Given:**
- task graph G = (V, E),
- task durations c_i,
- resource requirements r_i,
- resource capacities.

**Find** start times s_i such that:
- `s_j ≥ s_i + c_i` for all `T_i → T_j` (precedence), **and**
- resource capacities are not exceeded (exclusivity).

**Schedule latency:**
$$\boxed{\;L \;=\; \max_{i}\,(s_i + c_i)\;}$$
= the completion time of the **last** task (the makespan).

---

## Topic 6.6 — ASAP Scheduling ★★★

**ASAP = As-Soon-As-Possible.** A task is scheduled at the **earliest feasible start time**, respecting precedence and resource availability.

**Without resource constraints:**

$$\boxed{\;s_i^{ASAP} \;=\; \max_{T_j \in pred(T_i)}\bigl(s_j^{ASAP} + c_j\bigr)\;}$$

- For **source** tasks (no predecessors): `s_i^{ASAP} = 0`.
- **With exclusive resources**, the actual start may be **later** because the required resource is occupied.

### ASAP algorithm (6 steps)
1. Set t = 0.
2. Determine the ready set R(t).
3. Assign ready tasks to **compatible free resources** as early as possible.
4. If there is a conflict, apply a **fixed priority rule**.
5. Advance t to the **next task-completion time**.
6. Repeat until all tasks are scheduled.

**Tie-breaking convention:** if several ready tasks compete for a resource, **choose the smallest task index first** (unless stated otherwise).

---

## Topic 6.7 — Worked Example (full reproduction) ★★★★

**Given** a software architecture. **All resources are exclusive.**

### (a) Precedence constraints (problem graph edges)
```
T2 → T3,  T2 → T4,  T3 → T7,
T4 → T6,  T4 → T7,
T1 → T5,  T5 → T6,
T6 → T7
```
So sources (no predecessors) = **{T1, T2}**; sink (no successors) = **T7**.

### (b) Resource graph + execution times
| Task | Resource | Duration |
|------|----------|---------:|
| T1, T4, T5, T6, T7 | **A** | 3 |
| T2, T3 | **B** | 4 |

Assumption: **one exclusive resource A** and **one exclusive resource B**.

### ASAP schedule — step-by-step
| Time | Scheduling decision |
|------|---------------------|
| t = 0 | Ready: **T1, T2**. Schedule **T1 on A** and **T2 on B**. |
| t = 3 | T1 finished. Ready: **T5**. Schedule **T5 on A**. |
| t = 4 | T2 finished. Ready: **T3, T4**. Schedule **T3 on B**; **A is occupied** (by T5) so T4 waits. |
| t = 6 | T5 finished. Schedule **T4 on A**. |
| t = 9 | T4 finished. **T6** now ready. Schedule **T6 on A**. |
| t = 12 | T6 finished. **T7** now ready. Schedule **T7 on A**. |

### ASAP schedule — result table
| Task | Resource | Duration | Start | Finish |
|------|----------|---------:|------:|-------:|
| T1 | A | 3 | 0 | 3 |
| T2 | B | 4 | 0 | 4 |
| T5 | A | 3 | 3 | 6 |
| T3 | B | 4 | 4 | 8 |
| T4 | A | 3 | 6 | 9 |
| T6 | A | 3 | 9 | 12 |
| T7 | A | 3 | 12 | 15 |

$$L^{ASAP} = \max_i(s_i + c_i) = \mathbf{15}.$$

**Observation:** Resource A is **continuously occupied from t = 0 to t = 15** → **A is the bottleneck.**

### Why is A the bottleneck? (lower-bound check)
Total work on A = T1+T4+T5+T6+T7 = **5 × 3 = 15**. So latency can never go below 15. Since we achieved 15, **the schedule is latency-optimal**.

> বাংলা (কাজ): A-তে মোট কাজ ৫×৩=১৫, তাই latency কখনো 15-এর কম হতে পারে না। আমরা 15 পেয়েছি → schedule optimal। A-ই bottleneck কারণ সে 0–15 পর্যন্ত একটানা ব্যস্ত; B-তে ফাঁকা সময় আছে।

---

## Topic 6.8 — Latency (concept)

- Latency L = completion time of the last task = `max_i (s_i + c_i)`.
- Interpretations: **total execution time** of the graph, the **makespan**, relevant for **throughput** and **real-time feasibility**.
- For a deadline **D**, the schedule is **feasible only if `L ≤ D`**.

---

## Topic 6.9 — ALAP Scheduling ★★

**ALAP = As-Late-As-Possible.** For a **fixed target latency L**, tasks are scheduled **as late as possible** without violating precedence or resource constraints.

**Without resource constraints:**

$$\boxed{\;s_i^{ALAP} \;=\; \min_{T_j \in succ(T_i)}\bigl(s_j^{ALAP}\bigr) \;-\; c_i\;}$$

- For **sink** tasks: `s_i^{ALAP} = L − c_i`.
- **With exclusive resources**, conflicts must again be resolved by a **stated priority rule**.
- ALAP is usually computed for a given feasible latency, e.g. `L = L^{ASAP}`.

### ALAP algorithm (6 steps)
1. Start with the **sink** tasks.
2. Schedule each sink **as late as possible before L**.
3. Move **backwards** through the graph.
4. A task must **finish before all its successors start**.
5. Respect **exclusive resource** usage.
6. Repeat until all tasks are scheduled.

---

## Topic 6.10 — ALAP schedule for the example (L = 15)

**Backward reasoning:**
- T7: latest slot **[12, 15)**.
- T6 → T7: T6 latest slot **[9, 12)**.
- T4, T5 → T6: both must finish by **9**.
- Resource A is exclusive → **T5 and T4 cannot overlap**.
- T2 → T4 forces T4 to start **no earlier than after T2 finishes**.

**Result on A:** T1:[0,3), T5:[3,6), T4:[6,9), T6:[9,12), T7:[12,15).

### ALAP schedule — result table
| Task | Resource | Duration | Start | Finish |
|------|----------|---------:|------:|-------:|
| T1 | A | 3 | 0 | 3 |
| T2 | B | 4 | 2 | 6 |
| T5 | A | 3 | 3 | 6 |
| T4 | A | 3 | 6 | 9 |
| T3 | B | 4 | 8 | 12 |
| T6 | A | 3 | 9 | 12 |
| T7 | A | 3 | 12 | 15 |

`L^{ALAP} = 15`.

> **Remark:** ALAP schedules under resource constraints **need not be unique** — the **tie-breaking rule must be stated**. (Notice T2 and T3 now start later than in ASAP — that is the whole point of ALAP.)

> বাংলা: ALAP-এ আমরা **পিছন থেকে** হিসাব করি — T7 যত দেরিতে শুরু করা যায় (L=15 এর মধ্যে) ততদেরি, তারপর T6, T4, T5…। এখানে দেখো T2 এখন start = 2 (ASAP-এ ছিল 0) — অর্থাৎ ALAP-এ task গুলো পিছিয়ে বসানো হয়েছে। কিন্তু resource conflict থাকায় একাধিক সমাধান সম্ভব, তাই tie-breaking rule বলে দিতে হয়।

---

## Topic 6.11 — Mobility ★★

$$\boxed{\;M_i \;=\; s_i^{ALAP} \;-\; s_i^{ASAP}\;}$$

| Value | Meaning |
|-------|---------|
| **M_i = 0** | task is **critical** for the selected latency (no slack). |
| **M_i > 0** | task has **scheduling freedom** (can be shifted without increasing latency). |
| **large M_i** | task can be shifted a lot. |

**Mobility as a priority in list scheduling:** **smaller mobility ⇒ higher priority.**

### Mobility table for the example
| Task | ASAP start | ALAP start | Mobility M_i |
|------|-----------:|-----------:|-------------:|
| T1 | 0 | 0 | **0** |
| T2 | 0 | 2 | **2** |
| T3 | 4 | 8 | **4** |
| T4 | 6 | 6 | **0** |
| T5 | 3 | 3 | **0** |
| T6 | 9 | 9 | **0** |
| T7 | 12 | 12 | **0** |

- **Critical tasks** (M = 0): **T1, T4, T5, T6, T7.**
- **Flexible tasks** (M > 0): **T2 (M=2), T3 (M=4).**

> বাংলা: Mobility = (ALAP start) − (ASAP start)। **০** হলে task-টা critical — এটাকে সরালে latency বাড়বে। T2 আর T3-এর mobility আছে, অর্থাৎ এদের একটু আগে-পিছে করা যায়। list scheduling-এ **mobility যত কম, priority তত বেশি**।

---

## Topic 6.12 — List Scheduling

A **priority-based heuristic**. **Basic idea:** at each step, collect all ready tasks in a **list** and select the next task by a **priority rule**.

**Typical priority rules:**
- smallest task index first,
- longest processing time first,
- shortest processing time first,
- **smallest mobility first** (most common),
- longest path to sink first.

> List scheduling is **efficient and widely used**, but **not generally optimal**.

### List-scheduling algorithm
1. Initialise the ready list with all **source** tasks.
2. Select the **highest-priority** task from the ready list.
3. Assign it to the **earliest compatible free resource**.
4. When a task finishes, check whether **successors become ready**.
5. Insert newly ready tasks into the ready list.
6. Continue until all tasks are scheduled.
- Common priority: **min M_i** (tasks with smaller mobility first).

---

## Topic 6.13 — Binding vs Scheduling vs Allocation (the three design steps) ★★

| Design step | Question | Example |
|-------------|----------|---------|
| **Allocation** | **Which resources exist?** | two adders, one multiplier |
| **Scheduling** | **When** is a task executed? | T1 starts at t = 0 |
| **Binding** | **Which concrete resource**? | T1 → A1 |

- If only **one** resource of a type exists, **binding is trivial**.
- If **several** resources of the same type exist, **binding becomes a design decision**.

> বাংলা (গুরুত্বপূর্ণ পার্থক্য): **Allocation = কী কী resource আছে**; **Scheduling = কখন চলবে**; **Binding = কোন নির্দিষ্ট resource-এ চলবে**। পরীক্ষায় প্রায়ই জিজ্ঞাসা হয়: *"Scheduling = When? Binding = Where?"*

---

## Topic 6.14 — Sanity checks (use these to verify a hand schedule)

1. **Every task appears exactly once.**
2. **Every precedence constraint is satisfied.**
3. **No exclusive resource is used by two tasks at the same time.**
4. **The latency equals the finish time of the last task.**
5. The **total busy time of each resource type is a lower bound on latency.**

For the example: Σ c_i on resource A = 5 × 3 = 15 ⇒ **L ≥ 15**. We got L = 15 ⇒ **latency-optimal.**

---

## Topic 6.15 — Summary box

```
 ASAP       : schedule tasks as early as possible
 ALAP       : schedule tasks as late as possible for fixed L
 Latency    : L = max_i (s_i + c_i)
 Mobility   : M_i = s_i^ALAP − s_i^ASAP
 List sched.: ready list + priority rule + resources
 Binding    : mapping tasks to concrete resources

 KEY DISTINCTION:
   Scheduling = WHEN ?       Binding = WHERE ?
```

---

## Mini worked example (the VL_10 "board teaser" task graph) — solve it yourself

Graph: A(2) → {B(3), C(1)} → D(2). (A is source, D is sink; A feeds B and C, both feed D.) Durations in parentheses.

**ASAP:**
- A: start 0, finish 2.
- B: start 2, finish 5. C: start 2, finish 3.
- D: start max(5, 3) = 5, finish **7**.
- Earliest completion = **7**.
- Mobility: C can be delayed. ALAP with L = 7: D ends 7 → starts 5; B must end by 5 → B ASAP=ALAP=2 (M=0); C must end by 5 → C can start as late as 5−1 = 4 ⇒ M_C = 4−2 = **2**.
- **Critical (M=0): A, B, D. Flexible: C (M=2).**

Answers to the teaser questions: B starts at 2 · C starts at 2 · D starts at 5 · earliest completion 7 · **C has mobility.**

---

## Important formulas box (Scheduling)

> 📐 **Precedence:** `s_j ≥ s_i + c_i`.
> 📐 **Exclusivity:** `[s_i, s_i+c_i) ∩ [s_j, s_j+c_j) = ∅`.
> 📐 **Latency:** `L = max_i (s_i + c_i)`.
> 📐 **ASAP:** `s_i = max_{j∈pred(i)} (s_j + c_j)`; source → 0.
> 📐 **ALAP:** `s_i = min_{j∈succ(i)} (s_j) − c_i`; sink → `L − c_i`.
> 📐 **Mobility:** `M_i = s_i^{ALAP} − s_i^{ASAP}` (0 ⇒ critical).
> 📐 **Lower bound:** `L ≥ Σ c_i` on the bottleneck resource.

### Common mistakes
- Using **100 instead of 101** LOOP operations (off-by-one) — same trap appears in WCET.
- Forgetting that **ALAP needs a stated latency L** (usually L = L^ASAP).
- Claiming an ASAP schedule is sub-optimal without the **lower-bound sanity check**.
- Confusing **scheduling (when)** with **binding (where)**.
- Forgetting the **half-open interval** `[start, finish)` (a task may start exactly when another ends).

### Exam tips (Scheduling)
- You will **almost certainly** be given a small task graph and asked for **ASAP, latency, ALAP, mobility, critical tasks, bottleneck**. Practise the worked example until it's automatic.
- Always **state your tie-breaking rule**.
- End with the **lower-bound sanity check** (Σ work on bottleneck vs L) to justify optimality.
- "Scheduling = when, binding = where" is a guaranteed short-answer.

### Practice Questions (Scheduling)
- **MCQ:** Mobility of a critical task is (a) large (b) **0 ✓** (c) negative (d) undefined.
- **MCQ:** "Which concrete resource executes a task?" is the question of (a) scheduling (b) allocation (c) **binding ✓** (d) latency.
- **Short:** Define latency and the feasibility condition for a deadline D.
- **Short:** State the ASAP and ALAP recurrence formulas.
- **Numerical (the worked example):** Re-derive L^ASAP and the mobility table from the problem graph (Topic 6.7–6.11).
- **New numerical:** Graph A(2)→B(3),C(1)→D(2). Find ASAP start of each task, latency, and which task has mobility. (Answers: A0,B2,C2,D5; L=7; C has M=2.)
- **Long:** Explain list scheduling and why it is heuristic, not optimal.
- **Long:** Explain the difference between allocation, scheduling and binding with one example each.

---

# PDF 7 — VL_10: Worst-Case Execution Time (WCET) Analysis

## Overview
VL_10 answers **"How long *can* a task take?"** — the **upper bound** on execution time that every scheduler and schedulability test needs. It teaches the **timing-correctness** idea (functional **and** temporal correctness), the **BCET/Average/WCET** metrics, the two methods (**measurement-based** vs **static** timing analysis), and a **full hand-worked static WCET example** in which you split a program into basic blocks, count operations, handle loops/branches/early-returns, pick the **worst-case feasible path**, and sum the times. This is a **very high-yield exam topic** (a code-snippet WCET computation is explicitly listed in VL_13).

### Where WCET fits in the course
```
 Model-Based        Code Generation        WCET Analysis       Scheduling        Schedulability
 Design            / Implementation                            (ASAP/ALAP)        Analysis
 ─────────         ──────────────────        ─────────────       ──────────        ─────────────
 What should       How is it                 How long can        When should       Will all
 the system do?    implemented?              it take?            it execute?       deadlines be met?
```
**Main message:** *scheduling is not meaningful without execution-time bounds.* WCET provides the **C_i** values used by schedulers and schedulability tests.

### Learning outcomes
- Explain why **timing correctness is part of functional correctness**.
- Distinguish **BCET, average execution time, WCET**.
- Explain **measurement-based** vs **static** timing analysis.
- **Perform a manual static WCET** for small programs.
- Identify **loop bounds, branches, early returns, worst-case path**.
- Use WCET values as execution times for scheduling.

---

## Topic 7.1 — Timing Correctness ★

A real-time system is correct **only if** it produces the correct result **within the required time**.

| Concept | Question |
|---------|----------|
| **Functional correctness** | Does the software compute the **right value**? |
| **Temporal correctness** | Is the result produced **before the deadline**? |
| **Real-time correctness** | **Both** conditions must hold **simultaneously**. |

> **"A correct result too late = wrong system behaviour."**
> বাংলা: real-time system-এ শুধু সঠিক উত্তর হলেই হবে না — **সময়মতো** আসতে হবে। সঠিক উত্তর দেরিতে এলে সেটাও **ভুল behaviour** গণ্য হবে।

---

## Topic 7.2 — Task Timing Model ★

For scheduling, each task **τ_i** is represented by timing parameters:

| Symbol | Meaning | Used for |
|--------|---------|----------|
| **C_i** | **Worst-case execution time** | Processor demand |
| **T_i** | **Period** or minimum **inter-arrival time** | Activation rate |
| **D_i** | **Relative deadline** | Timing constraint |
| **R_i** | **Response time** | Schedulability check |

**Schedulability question:** `R_i ≤ D_i` for **all** tasks.

---

## Topic 7.3 — Execution-Time Metrics ★

| Metric | Definition |
|--------|-----------|
| **BCET** (Best-Case Execution Time) | **Shortest** possible execution time. |
| **Average** | Mean / typical time over observed runs. |
| **WCET** (Worst-Case Execution Time) | **Safe upper bound** over **all feasible** executions. |

```
 BCET  ≤  Average  ≤  WCET
  │          │          │
  │          │          └── safe upper bound (what schedulers MUST use)
  │          └── typical
  └── fastest
```

### Why average is NOT enough (the killer example)
| Run | 1 | 2 | 3 | 4 | 5 | 6 |
|-----|--:|--:|--:|--:|--:|--:|
| Time | 4 ms | 5 ms | 4 ms | 6 ms | 5 ms | **22 ms** |

- **Average = 7.7 ms**, **deadline = 10 ms** → looks *safe*.
- But the **worst observed case = 22 ms** → **misses the deadline**.

> **Lesson:** *a task can look safe on average and still miss a deadline.* This is exactly why we need **WCET**, not the average.

> বাংলা: average time দিয়ে real-time guarantee দেওয়া যায় না। উদাহরণে average 7.7 ms (deadline 10 ms) দেখে মনে হবে ঠিক আছে, কিন্তু একটা run-এ 22 ms লেগেছে — deadline miss। তাই আমরা **সবচেয়ে খারাপ অবস্থা (worst case)**-এর safe upper bound বা **WCET** ব্যবহার করি।

---

## Topic 7.4 — Two approaches to determine WCET

| Method | Idea | Problem / Goal |
|--------|------|----------------|
| **Measurement-based timing analysis** | Run the program on the target and **measure** execution time for many test cases. | **Problem:** the *true* worst-case path may **never be triggered** by your tests. |
| **Static timing analysis** | **Analyse the program structure + timing model** *without* executing all input cases. | **Goal:** derive a **safe upper bound**. |

> **Key principle (safety-critical):** *"Not observed does not imply impossible."* বাংলা: শুধু কারণ তুমি একটা খারাপ case test-এ দেখোনি, তার মানে এই নয় যে সেটা ঘটবে না। তাই নিরাপত্তার জন্য **static analysis** দিয়ে safe upper bound বের করা হয়।

---

## Topic 7.5 — Manual Static WCET: the procedure (6 steps)

1. **Split the program into basic blocks.**
2. **Count operations** in each block.
3. **Determine loop bounds.**
4. **Evaluate conditional branches.**
5. **Select the worst-case execution path.**
6. **Sum block execution times.**

$$\boxed{\;\text{WCET} \;=\; \max_{\text{over all feasible paths}}\ \Bigl(\sum\ \text{operation\_count} \times \text{operation\_time}\Bigr)\;}$$

### Basic blocks
A **basic block** = a sequence of instructions executed **sequentially without internal branches/jumps**.

```
a = a * 2;
a = a + 7;        ← one basic block (straight-line; time computed locally)
```
**Why basic blocks?** Their execution time can be computed **locally**, then combined along **paths** in the **control-flow graph**.

**Control-flow graph view:** `Start → IF → {Then | Else} → Join`.

---

## Topic 7.6 — Worked WCET Example ★★★★★ (reproduce this)

### The program (pseudo-code)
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

### Operation costs
| Operation | Time |
|-----------|-----:|
| `+` | 2 ns |
| `*` | 10 ns |
| `IF` | 5 ns |
| `LOOP` | 5 ns |
| `RETURN` | 10 ns |
| `:=` (assignment) | 2 ns |

**Counting rules (read carefully):**
- A loop **"LOOP FROM 1 TO 50"** runs **50 times**.
- The **`LOOP` operation occurs once per iteration AND once after the last iteration** (the final check that exits the loop). → for N iterations, **N+1 LOOP ops**.
- A **`RETURN`** stops the function.

### Block decomposition
| Block | Code region | Key decision |
|-------|-------------|--------------|
| **A** | `LOOP 1..100` | Fixed iteration count |
| **B** | `IF (c < 0)` | The THEN branch **returns immediately** |
| **C** | `IF (b < 0)` | Branch decides the **final loop bound** |
| **D** | `LOOP 1..b` | Worst case **depends on b** |

> **WCET path is NOT necessarily the branch with the largest local cost.** (The THEN branch of B is *locally* bigger but returns early.)

---

### Block A — fixed loop (the fixed part)
`LOOP FROM 1 TO 100 { a = a*2; a = a+7; }`

| Operation | Count | Time |
|-----------|------:|------|
| `LOOP` | 101 | 101 × 5 |
| `*` | 100 | 100 × 10 |
| `+` | 100 | 100 × 2 |
| `:=` | 200 | 200 × 2 |

**T_A = 101·5 + 100·10 + 100·2 + 200·2 = 505 + 1000 + 200 + 400 = 2105 ns.**

> ⚠️ **Common error:** using **100** instead of **101** `LOOP` operations (forgetting the final exit check). This is the single most common mistake.

### Block B — first conditional
```
IF (c < 0) THEN  a = 2*a;  RETURN a;     ← THEN returns immediately
ELSE            a = c + 2;                ← ELSE continues
```
| Path | Local time | Effect |
|------|-----------:|--------|
| THEN | IF + * + := + RETURN = 5 + 10 + 2 + 10 = **27 ns** | Function **terminates** |
| ELSE | IF + (+) + (:=) = 5 + 2 + 2 = **9 ns** | Execution **continues** |

> **WCET path uses the ELSE path** — because the THEN path returns early (so it can't lead to the overall maximum). Feasibility condition to continue on the WCET path: **c ≥ 0**.

### Block C — determines the final loop bound
```
IF (b < 0) THEN  b = 3 * 3;   // b becomes 9
ELSE            b = 10;
LOOP FROM 1 TO b { a = a + a; }
RETURN a;
```
| Branch | New b | Final-loop time (LOOP + `a+a`) | Branch + loop + RETURN |
|--------|------:|--------------------------------|------------------------|
| THEN (b=9) | 9 | LOOP: 10·5; `a+a`: per iter = `+`(2) + `:=`(2) = 4 → 9·4; RETURN 10 ⇒ **10·5 + 9·4 + 10 = 96 ns** | IF(5) + `3*3`(*10 + :=2 = 12) + 96 = **5 + 12 + 96 = 113 ns** |
| ELSE (b=10) | 10 | LOOP: 11·5; `a+a`: 10·4; RETURN 10 ⇒ **11·5 + 10·4 + 10 = 105 ns** | IF(5) + `10`(:= 2) + 105 = **5 + 2 + 105 = 112 ns** |

> **Choose THEN (b=9): it is only 1 ns worse (113 vs 112), so it is the WCET path for this block.**

### Step 5 — Complete WCET result

| Contribution | Time |
|--------------|-----:|
| Block A: fixed loop | 2105 ns |
| Block B: ELSE path | 9 ns |
| Block C + D: THEN path, b = 9 | 113 ns |
| **Total WCET** | **2227 ns** |

$$\boxed{\;\text{WCET} = 2105 + 9 + 113 = \mathbf{2227\ ns}\;}$$

**Worst-case input condition for this path:** **c ≥ 0 and b ≥ 0** before the second IF (so we go ELSE in B, and the THEN b=9 path in C). 

### Sanity check — compare feasible paths
| Path condition | Path | Total time |
|----------------|------|-----------:|
| c < 0 | A → first IF **THEN** → RETURN | 2105 + 27 = **2132 ns** |
| c ≥ 0, b < 0 | A → first IF ELSE → second IF THEN → b = 9 loop | 2105 + 9 + 113 = **2227 ns** ← **max** |
| c ≥ 0, b ≥ 0 | A → first IF ELSE → second IF ELSE → b = 10 loop | ⚠️ 2105 + 9 + 112 = **2226 ns** |

> ⚠️ **Likely typo in the slide:** the last row is printed as "**2405** + 9 + 112 = 2226 ns", but Block A is **2105 ns** on every path, and 2105 + 9 + 112 = **2226** (the printed "2405" appears to be a typo for 2105). The arithmetic **2226 ns** is correct and confirms that the **2227 ns** path (c ≥ 0, b < 0) is the unique worst case by just **1 ns**.

> বাংলা (পুরো worked example): প্রোগ্রামকে block A/B/C/D-তে ভাগ করো। A (fixed loop 100) = 2105 ns (LOOP 101 বার, ভুল করো না)। B-তে THEN 27 ns কিন্তু সে RETURN করে, তাই পুরো worst case-এ যেতে হলে ELSE (9 ns) নিতে হবে (শর্ত c≥0)। C-তে b<0 হলে b=9 → 113 ns; b≥0 হলে b=10 → 112 ns। তাই worst path = A(2105) + B-ELSE(9) + C-THEN b=9(113) = **2227 ns**, যেটা 2226 থেকে মাত্র 1 ns বেশি। শর্ত: c≥0 আর প্রথম IF-এর পর b<0 (যাতে দ্বিতীয় IF THEN হয়, b=9 হয়)।

---

## Topic 7.7 — Common Mistakes in Manual WCET
- Counting only loop iterations and **forgetting the final loop-control operation** (→ use N+1 LOOP ops).
- Choosing a branch because it is **locally longer**, although it **returns early** (THEN in Block B).
- Ignoring that an **assignment after an arithmetic op is a separate operation** in this model.
- **Not checking feasibility** — a worst-case path must be reachable for *some* input.
- Using **average or measured** time as if it were WCET.

---

## Topic 7.8 — Limitations of the Simple Timing Model

The worked example assumes **fixed operation times** — didactically useful but **not enough for modern processors**.

| Source | Effects |
|--------|---------|
| **Microarchitecture** | **Caches, pipelines, branch prediction, out-of-order execution.** |
| **Platform effects** | Interrupts, DMA, memory hierarchy, bus arbitration. |
| **System effects** | **Multicore interference**, shared resources, OS jitter. |

> In practice, WCET is a **safe upper bound**, **not merely the longest measured run**.

> বাংলা: আমাদের হাতে-হাতে হিসাবটা সরল — ধরে নিয়েছি প্রতিটা operation-এর fixed time আছে। কিন্তু আসল আধুনিক processor-এ **cache, pipeline, branch prediction** আর **multicore interference** থাকায় একই instruction-এর সময় বদলায়। তাই বাস্তবে WCET একটা **safe upper bound**, শুধু "সবচেয়ে দীর্ঘ measured run" নয়।

---

## Topic 7.9 — From WCET to Scheduling

| Task | WCET C_i | Role |
|------|---------:|------|
| Sensor | 2 ms | Read physical input |
| Controller | 3 ms | Compute control law |
| Actuator | 1 ms | Write output |

**Total processor demand:** 2 + 3 + 1 = **6 ms**.

**Scheduling question:** *in which order, at which start times, and under which deadline constraints* should these tasks execute? → WCET answers **"how long"**; scheduling answers **"when"** (next lecture).

---

## Important formulas box (WCET)

> 📐 **WCET** = max over feasible paths of ( Σ operation_count × operation_time ).
> 📐 **Loop with N iterations** ⇒ **N + 1** LOOP operations.
> 📐 **Ordering:** BCET ≤ Average ≤ WCET.
> 📐 **Schedulability:** R_i ≤ D_i for all tasks.

### Exam tips (VL_10)
- A **code-snippet WCET computation** is essentially guaranteed (it's in VL_13). Master the worked example.
- Watch the **N+1 LOOP** trap and the **early-return** trap.
- Always **state the worst-case input condition** (e.g., c ≥ 0, b < 0).
- Cross-check with the **feasible-paths table**; the difference is sometimes just **1 ns**.
- Know **why average is not enough** (the 22 ms outlier).
- Static vs measurement: *"not observed ≠ impossible."*

### Practice Questions (VL_10)
- **MCQ:** A loop "1 TO 50" produces how many LOOP operations? (a) 50 (b) **51 ✓** (c) 49 (d) 100.
- **MCQ:** For schedulability we use (a) BCET (b) average (c) **WCET ✓** (d) median.
- **MCQ:** "Not observed ≠ impossible" argues for (a) measurement-based (b) **static ✓** analysis.
- **Short:** Define functional, temporal and real-time correctness.
- **Short:** Why is average execution time unsafe for hard real-time?
- **Numerical (the worked example):** Re-derive T_A, the Block B/C times, and the total WCET = 2227 ns.
- **Numerical (variant):** If the loop ran 1 TO 200 instead, recompute T_A (answer: 201·5 + 200·10 + 200·2 + 400·2 = 4205 ns).
- **Long:** Explain the 6-step static WCET procedure and list three limitations on modern processors.
- **Conceptual:** Why must the WCET path be *feasible*? Use the worked example's c≥0 condition.

---

# PDF 8 — VL_13: Repetitorium (Exam Blueprint)

## Overview
VL_13 ("Repetitorium" = revision) is the professor's **own exam blueprint**. It lists every exam topic with the **skills** you must demonstrate and the **content** covered, plus a **Bloom-taxonomy weight** table telling you how the exam is distributed across cognitive levels. **Read this as the table of contents of the exam itself.** If a topic is listed here, expect a question on it.

---

## Topic 8.1 — Bloom Taxonomy weights

| Bloom level | Target % | What you must do |
|-------------|---------:|------------------|
| **Remember** | 10 % | Recall facts/definitions |
| **Understand** | 20 % | Explain in your own words |
| **Apply** | 35 % | Use a method on a **new** problem |
| **Analyze** | 30 % | Decompose, find worst path / bottleneck |
| **Evaluate** | 5 % | Judge / compare |

> **Take-away:** ~**65 %** of the exam is **Apply + Analyze** — i.e. *doing computations* (WCET, ASAP/ALAP, mobility, fixed-point, sampling) and *breaking systems apart*. Pure memorising (Remember) is only **10 %**.

---

## Topic 8.2 — The eight exam topics (skills + content)

Below, each block reproduces the VL_13 list verbatim and points you to where this study book covers it. ⚠️ marks topics whose **detailed lecture slides are NOT among the 8 PDFs in this folder** (they belong to lectures VL_04 / VL_07–09 / VL_11–12, which were not provided). For those I add a **concise standard primer** so the exam blueprint is fully addressed — clearly labelled as supplementary.

### ① Model-based Development (MBD) — covered in [PDF 4 (VL_05)](#pdf-4--vl_05-model-based-design-mbd)
**Skills:** Explain advantages of MBD · Assign tasks to phases in MBD · Know difference between MBD and non-MBD.
**Content:** Elements of MBD in V-model · Development phases & typical tasks · Simulation, RCP, **MIL/SIL/PIL/HIL**.

### ② Real-Time (RT) Systems — covered in [PDF 2 (VL_02)](#pdf-2--vl_02-embedded-systems--real-time-concepts) & [PDF 5 (VL_06)](#pdf-5--vl_06-real-time-properties--signals--sampling)
**Skills:** Explain hard/soft RT · Understand properties of RT behaviour · Explain difference to non-RT · Explain difference between continuous and discrete systems.
**Content:** Hard/Soft real-time · Properties & characteristics of RT systems · Events · **Deadlines, Latency, Mobility** · Continuous and discrete signals and systems · RT applications.

### ③ Requirements — covered in [PDF 4 (VL_05)](#pdf-4--vl_05-model-based-design-mbd)
**Skills:** Explain difference between requirements and specifications · Create requirements and set specifications.
**Content:** System elements · System architecture · Use cases.

### ④ Testing — covered in [PDF 4 (VL_05)](#pdf-4--vl_05-model-based-design-mbd) (MIL/SIL/PIL/HIL)
**Skills:** Define test strategy · Create test cases · Set acceptance criteria · Create a **test harness** for a Simulink model · Explain MIL/SIL/PIL/HIL · **Perform** MIL/SIL/HIL.
**Content:** Test strategy (what/how/when) · Test harness · MIL/SIL/PIL/HIL test.
> *Primer:* A **test harness** = the wrapper (inputs/test vectors + expected outputs + comparison) that drives a Simulink model automatically and reports pass/fail. **Acceptance criteria** = the measurable conditions the output must satisfy for the test to pass.

### ⑤ Finite State Machines (FSM) & Stateflow ⚠️ *(detailed slides not in folder — primer below)*
**Skills:** Create an FSM for a given problem · Explain the function of a given FSM (flow chart) · Use **Stateflow** to model an FSM.
**Content:** FSM · States, Transitions · Stateflow.

#### ⚠️ Primer — FSM & Stateflow (standard material; not reconstructed from a missing PDF)
- **FSM (Finite State Machine):** a model where the system is always in **one of a finite set of states**; it moves between states on **transitions** triggered by **events/inputs**, optionally guarded by **conditions** and producing **actions/outputs**.
- Core elements: **states** (incl. a **default/initial state**), **transitions** (with **label = event[condition]/action**), and **outputs**.
- **Moore vs Mealy:**
  - **Moore machine** — output depends **only on the current state**.
  - **Mealy machine** — output depends on **state AND input** (faster, fewer states, but more sensitive to input glitches).
- **Stateflow** is the MathWorks tool (inside Simulink) for drawing FSMs as **state-transition charts**; it generates C code and is the standard way to implement **modal/control logic** (matches VL_05's "use Stateflow for complex logic").
- *Examples:* a traffic-light controller (states = Red/Green/Yellow), a microwave (Idle/Cooking/Pause), a button-debouncer.

> বাংলা: FSM = কয়েকটা **state**-এর মডেল; event এলে এক state থেকে আরেকটায় **transition** হয়। **Moore**-এ output শুধু state-এর উপর, **Mealy**-তে state+input-এর উপর। **Stateflow** হলো Simulink-এর ভেতরে FSM আঁকার tool।

### ⑥ Bit operations & fixed-point numbers ⚠️ *(detailed slides not in folder — primer below)*
**Skills:** Understand binary-point fixed-point representation · Compute **range & resolution** for given word size and fractional bits · Convert **decimal → binary fixed-point** and **binary fixed-point → decimal/hex**.
**Content:** Binary representation · **2's complement** · Integers, fractions · Binary-point fixed-point · Range, resolution · Fixed-point conversion.

#### ⚠️ Primer — Fixed-point numbers (standard material)
A **fixed-point** number fixes the **binary point** at a constant position inside a word of **W bits** with **F fractional bits** (and the rest integer/sign bits). This is how integer-only µCs do real-number arithmetic (links to VL_05 "floating → fixed-point" step).

**Resolution (step size):** Δ = 2^(−F) — the smallest representable difference.

**Range (signed, two's complement, W bits, F fractional):**
$$\bigl[\,-2^{W-F-1}\ ,\ \ 2^{W-F-1} - 2^{-F}\,\bigr]$$

**Conversions:**
- Decimal → stored integer: `I = round( value × 2^F )`.
- Stored integer → decimal: `value = I × 2^(−F)`.
- Stored integer → binary: write `I` in **two's complement** over W bits, then place the binary point F bits from the right.

**Worked example (W = 8 bits, F = 4, signed):**
- Resolution Δ = 2^(−4) = **0.0625**.
- Integer bits = W − F − 1 = 3 ⇒ range = [−2^3, 2^3 − 2^(−4)] = **[−8.0000, +7.9375]**.
- Encode **2.5**: I = round(2.5 × 16) = **40** = `0010 1000`₂ → with point F=4 from right → `0010.1000` = 2 + 0.5 = 2.5 ✓.
- Encode **−1.25**: I = round(−1.25 × 16) = **−20**; two's complement of 20 in 8 bits: 20 = `0001 0100`, invert = `1110 1011`, +1 = `1110 1100` → `1110.1100` = −1.25 ✓.

> বাংলা: fixed-point-এ binary point একটা নির্দিষ্ট জায়গায় থাকে। F-টা fractional bit, বাকিগুলো integer/sign। **Resolution = 2^(−F)**; **signed range = [−2^(W−F−1), 2^(W−F−1) − 2^(−F)]**। decimal→fixed: মানকে 2^F দিয়ে গুণ করে round; fixed→decimal: 2^(−F) দিয়ে গুণ। negative হলে **two's complement** নাও।

### ⑦ Task Scheduling — covered in [PDF 6 (Scheduling)](#pdf-6--it_mbs_scheduling-task-graph-scheduling)
**Skills:** Explain ASAP/ALAP · Name primary benefits · Explain & analyze a **problem graph** · Design a schedule (ASAP/ALAP) · Compute **latency** · Compute **mobility**.
**Content:** Problem graph · Exclusive & non-exclusive resources · Resource allocation & utilisation · ASAP · Latency, mobility · ALAP.

### ⑧ WCET Analysis — covered in [PDF 7 (VL_10)](#pdf-7--vl_10-worst-case-execution-time-wcet-analysis)
**Skills:** Explain WCET · Analyse execution scenarios of a code snippet · **Perform WCET analysis and calculate WCET**.
**Content:** Execution scenarios · WCET analysis.

### ⑨ Concurrency in RT Systems ⚠️ *(detailed slides not in folder — primer below)*
**Skills:** Explain concurrency · Understand concurrent code execution & advantages · Give examples · Explain typical problems · Name **synchronization mechanisms**.
**Content:** Concurrency, Parallelism · Program/thread/process/task · **Deadlocks, Race Conditions** · **Critical sections** · Synchronization: **mutex, semaphore, condition variables (flags)**.

#### ⚠️ Primer — Concurrency (standard material)
- **Concurrency vs Parallelism:** *concurrency* = dealing with many tasks at once (interleaved, design concept); *parallelism* = actually doing them at the same instant (needs multiple cores).
- **Program / Process / Thread / Task:** a *program* is static code; a *process* is a running program with its own memory; a *thread* is a unit of execution sharing memory inside a process; in RT contexts a *task* is the schedulable unit (has timing params C_i, T_i, D_i).
- **Race condition:** the result depends on the **unpredictable timing/interleaving** of two tasks sharing data (Therac-25 was caused by this).
- **Deadlock:** tasks **each hold a resource the other needs** and wait forever (circular wait).
- **Critical section:** the code region that accesses **shared data** — must be **protected** so only one task enters at a time.
- **Synchronization mechanisms:**
  - **Mutex** (mutual exclusion) — lock that lets **one** task into a critical section.
  - **Semaphore** — counter that allows up to **N** tasks into a section (or signals "resource available").
  - **Condition variable / flag** — a task **waits** until another **signals** a condition became true.

> বাংলা: **Concurrency** = অনেক কাজ একসাথে সামলানো (interleave হতে পারে); **Parallelism** = সত্যিই একই সময়ে একাধিক কাজ (multiple core লাগে)। Shared data-তে interleaving ভুল ফল দিলে **race condition**; কেউ কারো resource ছাড়ছে না এবং সবাই অপেক্ষা করলে **deadlock**। shared-data অংশ = **critical section**, যা **mutex/semaphore** দিয়ে রক্ষা করা হয়।

---

### Practice Questions (VL_13 — whole-course self-test)
These mix every topic; use them as a final mock quiz.
- **MCQ:** The largest share of the exam is which two Bloom levels? (a) Remember+Understand (b) **Apply+Analyze ✓** (c) Evaluate only (d) Remember only.
- **MCQ:** Which topic is NOT in the detailed slides of this folder? (a) WCET (b) Scheduling (c) **FSM/Stateflow ✓** (d) MBD.
- **Short:** List the 9 exam topics from memory; for each, name the lecture that covers it.
- **Short:** State the Bloom weight of each level (Remember…Evaluate).
- **Apply (Scheduling):** Re-derive the mobility table for the worked example.
- **Apply (WCET):** Re-compute the WCET of the code snippet = 2227 ns.
- **Apply (fixed-point):** W=8, F=4 → give range, resolution, and encode 2.5.
- **Apply (signals):** B = 6 kHz → Nyquist rate and a valid F_s.
- **Analyze:** Given a task list, classify each as hard/firm/soft.
- **Analyze:** Given a small DAG, identify source, sink, critical tasks, bottleneck.

---

## Topic 8.3 — Coverage honesty note ⚠️
The **8 PDFs provided** cover topics ①–④ and ⑦–⑧ **completely** (MBD, RT systems, requirements, testing, scheduling, WCET). Topics ⑤ (FSM/Stateflow), ⑥ (fixed-point numbers) and ⑨ (concurrency) are **listed in the VL_13 exam blueprint but their detailed lecture slides are not in this folder** — they belong to the missing lectures (VL_04, VL_07–09, VL_11–12). The primers above give you the **essential, exam-actionable** core of those topics using standard material; **if you have those lecture PDFs elsewhere, study them too** for full detail.

---
---

# 🏆 Master Summary — Cheat Sheet, Formula Sheet & Last-Night Revision

> এক নজরে পুরো কোর্স। পরীক্ষার আগের রাতে এই অংশটা বারবার পড়ো।

## A. One-line essence of every PDF

| PDF | One-line essence |
|-----|------------------|
| **VL_01** | Course organisation: 6 ECTS (180 h), 2-h written exam, tools = MATLAB/Simulink + ANSI C. |
| **VL_02** | Embedded system = specialised computer; real-time ≠ fast, = **predictable**; tasks are **Hard/Firm/Soft** by the cost of being late. |
| **VL_03** | Classify tasks; 4 block diagrams (generic/feedback/monitoring/open-loop); embedded vs PC; first embedded = Apollo Guidance Computer (1963). |
| **VL_05** | **MBD**: executable spec → simulate (MIL) → auto code-gen → test (SIL/PIL/HIL); requirements ≠ specifications; Stateflow=logic, Simulink=math. |
| **VL_06** | Clocks drift (ρ=|f_k/f_z−1|); time standards TAI/UTC/UNIX; **sample at F_s>2B (Nyquist)**; ADC = Sample→Quantize→Code; full DSP loop needs anti-aliasing + reconstruction filters. |
| **Scheduling** | Problem DAG + resources → **ASAP** (earliest) / **ALAP** (latest); **L=max finish**; **M=s_ALAP−s_ASAP** (0⇒critical); scheduling=when, binding=where. |
| **VL_10** | **WCET** = safe upper bound; static analysis over basic blocks; **N+1 LOOP ops**; worst-case path must be *feasible*; worked example = **2227 ns**. |
| **VL_13** | Exam blueprint: Apply 35% + Analyze 30% dominate; 9 topics listed. |

## B. Frequently confused concepts (don't mix these up!)

| Confusion | Correct distinction |
|-----------|---------------------|
| **Real-time vs fast** | Real-time = **predictable** + meets **each** deadline; fast = low **average**. |
| **Hard vs Firm vs Soft** | Hard = **catastrophe**; Firm = **useless** (drop it); Soft = **degraded** (still usable). |
| **Requirements vs Specifications** | Requirements = what the **customer needs**; Spec = what the product **does**. |
| **MIL vs SIL vs PIL vs HIL** | model(PC) < code(PC) < code(**chip**) < real **ECU**+simulator. |
| **Stateflow vs Simulink** | Stateflow = **complex/state logic**; Simulink = **numeric math**. |
| **Open-loop vs closed-loop** | Closed-loop **has a sensor/feedback**; open-loop does **not**. |
| **Scheduling vs Binding vs Allocation** | **When** / **Where** / **Which resources exist**. |
| **ASAP vs ALAP** | ASAP = **earliest** (forwards, sources=0); ALAP = **latest** for fixed L (backwards, sink=L−c). |
| **Sampling vs Quantization** | Sampling = **time** discretisation; Quantization = **amplitude** discretisation. |
| **Nyquist rate vs F_s** | F_N = 2B is the **limit**; you must sample **F_s > 2B**. |
| **BCET vs WCET** | BCET = best; WCET = **safe upper bound** (what schedulers use). |
| **Mobility 0 vs >0** | 0 = **critical** (no slack); >0 = **flexible**. |

## C. 📐 Master Formula Sheet

### Real-time & scheduling
```
 Precedence:        s_j  ≥  s_i + c_i                      (edge T_i → T_j)
 Exclusivity:       [s_i, s_i+c_i) ∩ [s_j, s_j+c_j) = ∅
 Latency:           L  =  max_i (s_i + c_i)
 Feasible deadline: L ≤ D
 ASAP (no res):     s_i = max_{j∈pred(i)} (s_j + c_j)   ; source → 0
 ALAP (no res):     s_i = min_{j∈succ(i)} (s_j) − c_i    ; sink → L − c_i
 Mobility:          M_i = s_i^ALAP − s_i^ASAP             ; 0 ⇒ critical
 Lower bound:       L ≥ Σ c_i  on the bottleneck resource
 Schedulability:    R_i ≤ D_i  for all tasks
```

### WCET
```
 WCET = max over feasible paths ( Σ op_count × op_time )
 Loop of N iterations  ⇒  N + 1  LOOP operations
 BCET  ≤  Average  ≤  WCET
```

### Signals / sampling / clocks
```
 Sampling theorem:  F_s  >  2·F_max = 2B     (F_N = 2B = Nyquist rate)
 Sampling period:   T = 1/F_s
 Uniform sampling:  x(n) = xa(nT),  n ∈ ℤ
 Quantization err:  eq(n) = xq(n) − x(n)
 Sinc kernel:       g(t) = sin(2πBt) / (2πBt)
 Bandlimited rec.:  xa(t) = Σ_n x(n)·g(t−nT)
 Clock drift:       ρ = | f_k / f_z  − 1 |   [s/s]
 Atomic second:     9 192 631 770  periods of Cs-133
```

### Fixed-point (signed, two's complement, W bits, F fractional)
```
 Resolution:   Δ = 2^(−F)
 Range:        [ −2^(W−F−1) ,  2^(W−F−1) − 2^(−F) ]
 Encode:       I = round( value × 2^F )
 Decode:       value = I × 2^(−F)
```

## D. 🧠 Mnemonics & memory tricks

- **Hard/Firm/Soft** = "Catastrophe / Useless / Degraded".
- **Accidents** = **T-T-M-A-B**: Toyota(ETC), Therac(race), Mars(units), Ariane(int-overflow), Boeing(MCAS).
- **IEEE 830 = SRS** (the one number to know).
- **MIL→SIL→PIL→HIL** = Model → Software → Processor → Hardware (each step more real).
- **Scheduling** = WHEN, **Binding** = WHERE, **Allocation** = WHAT EXISTS.
- **Loop trap** = N iterations ⇒ **N+1** LOOP ops.
- **Atomic second magic number** = 9 192 631 770 (Cs-133).
- **SRS properties** = CU-CC-R-VMT (Correct, Unambiguous, Complete, Consistent, Ranked, Verifiable, Modifiable, Traceable).
- **Bloom** = Remember 10 / Understand 20 / Apply 35 / Analyze 30 / Evaluate 5.

## E. 🪤 Common exam traps

1. **Real-time = fast?** → NO, = predictable.
2. **F_s ≥ 2B?** → use **>** (slide says strictly greater).
3. **100 LOOP ops for a 100-loop?** → NO, **101**.
4. **Average time safe for hard RT?** → NO (22 ms outlier example).
5. **WCET path = locally longest branch?** → NOT necessarily (early returns — Block B THEN).
6. **Pick the branch with bigger local cost in WCET?** → check feasibility + early return first.
7. **ALAP unique under resources?** → NO, state tie-break.
8. **Industrial Automation MBD advantage positive?** → NO, **−0.8 %** (the trick row).
9. **Anti-aliasing filter reversible?** → NO, **irreversible**.
10. **Mobility 0 means flexible?** → NO, 0 = **critical**.

## F. 🗺️ Concept map

```
                       EMBEDDED SYSTEM (one job, deterministic, often hard-RT)
                                     │
        ┌────────────────────────────┼─────────────────────────────┐
        ▼                            ▼                             ▼
  Real-time types              Time & signals               How we build it (MBD)
  Hard/Firm/Soft              Clocks drift ρ               Executable spec
  (deadline miss cost)        TAI/UTC/UNIX                 → simulate (MIL)
        │                    Analog vs Digital             → auto code-gen (ANSI C)
        │                    ADC: Sample→Quantize→Code     → test SIL/PIL/HIL
        │                    Nyquist: Fs>2B                Requirements ≠ Spec
        │                    DSP: anti-alias + reconstruct       │
        │                                                          │
        └────────────────────────┬─────────────────────────────────┘
                                 ▼
                    Two real-time questions
        ┌──────────────────────┴───────────────────────┐
        ▼                                              ▼
  WCET (how LONG?)                            SCHEDULING (WHEN?)
  BCET≤Avg≤WCET                              Problem DAG + resources
  static analysis, basic blocks              ASAP / ALAP
  N+1 loop ops                               L = max finish
  worst feasible path                        M = mobility (0⇒critical)
  example = 2227 ns                          scheduling=when, binding=where
```

## G. ✅ Revision checklist (tick before the exam)

- [ ] I can define embedded system, real-time, and explain "real-time ≠ fast".
- [ ] I can classify any task as hard/firm/soft with a reason.
- [ ] I can draw all 4 block diagrams (generic, feedback, monitoring, open-loop).
- [ ] I can state requirements vs specifications and 4+ SRS properties.
- [ ] I can order MIL/SIL/PIL/HIL and say what's "in the loop".
- [ ] I can explain the MBD workflow A→B→C-sample and where fixed-point happens.
- [ ] I know Stateflow (logic) vs Simulink (math).
- [ ] I can write ρ = |f_k/f_z − 1| and the drift table.
- [ ] I know TAI/UTC/UNIX + the Cs-133 second number.
- [ ] I can do a Nyquist calc (F_s > 2B) and name the ADC stages.
- [ ] I can draw the DSP loop with anti-aliasing + reconstruction filters.
- [ ] I can compute ASAP, ALAP, latency, mobility, find critical tasks + bottleneck.
- [ ] I can do a static WCET calc (N+1 loops, worst feasible path) — reproduce 2227 ns.
- [ ] I can convert fixed-point (range/resolution, dec↔binary).
- [ ] I can define FSM (Moore/Mealy) and concurrency terms (race, deadlock, mutex).

## H. 🌙 Last-night revision (the 30-minute sprint)

1. **5 min** — re-read **Section B (confusions)** + **Section E (traps)**.
2. **10 min** — redo the **Scheduling worked example** (ASAP table, L=15, mobility table) on paper.
3. **10 min** — redo the **WCET worked example** (T_A=2105, B-ELSE=9, C-THEN=113 → 2227 ns).
4. **3 min** — write the **formula sheet (Section C)** from memory.
5. **2 min** — say aloud: **MIL/SIL/PIL/HIL**, **Hard/Firm/Soft**, **Stateflow/Simulink**, **scheduling/binding/allocation**.

> বাংলা শেষ কথা: পরীক্ষায় সবচেয়ে বেশি Apply+Analyze (65%)। তাই **Scheduling আর WCET-এর হাতে-কলমে হিসাব অবশ্যই অনুশীলন করো** — শুধু পড়লে হবে না। Hard/Firm/Soft আর MIL/SIL/PIL/HIL এই দুটো definition একদম গেঁথে রাখো। সব ঠিক থাকবে — good luck! 🍀

---

*End of study book. This README reconstructs all 8 PDFs (VL_01, VL_02, VL_03, VL_05, VL_06, IT_MBS_Scheduling, VL_10, VL_13_Summary) of the IT-MBS SoSe26 course. Topics ⑤ FSM/Stateflow, ⑥ fixed-point and ⑨ concurrency are primers filling the VL_13 exam blueprint (their detailed slides are not in the provided folder).*
