<a id="top"></a>

# 📔 MIS – Chapter 7: SDLC (Software Development Lifecycle)

> **Course:** Management Information Systems (MIS)
> **Topic:** SDLC phases and SDLC models (Waterfall, V, Iterative, Spiral, Agile, Prototype and more)

---

<a id="toc"></a>

## 📑 Table of Contents

1. [Section 1: Introduction to SDLC](#sec-1)
   - [1.1 What Is SDLC?](#t-sdlc)
   - [1.2 Why SDLC Is Important](#t-why)
2. [Section 2: Phases of SDLC](#sec-2)
   - [2.1 Overview of the 6 Phases](#t-phases)
   - [2.2 Planning and Requirements](#t-planning)
   - [2.3 Analysis](#t-analysis)
   - [2.4 Designing](#t-design)
   - [2.5 Development / Coding](#t-dev)
   - [2.6 Testing](#t-testing)
   - [2.7 Deployment and Maintenance](#t-deploy)
   - [2.8 Documents Made in SDLC (Quick Table)](#t-docs)
3. [Section 3: SDLC Models](#sec-3)
   - [3.1 Overview of the 9 Models](#t-models)
   - [3.2 Waterfall Model](#t-waterfall)
   - [3.3 V-Model](#t-vmodel)
   - [3.4 Iterative Model](#t-iterative)
   - [3.5 Spiral Model](#t-spiral)
   - [3.6 Agile Model](#t-agile)
   - [3.7 Prototype Model](#t-prototype)
   - [3.8 Fish, Big-Bang and RAD Models](#t-others)
   - [3.9 Comparison of SDLC Models](#t-compare)
4. [📝 Revision Sheet](#revision)
5. [❓ Important Questions](#questions)

---

<a id="sec-1"></a>

# 🧱 Section 1: Introduction to SDLC

<a id="t-sdlc"></a>

## 1.1 What Is SDLC?

**📌 Easy Definition:** **SDLC** = **Software Development Lifecycle**. A **set of planned activities** for developing any software product.

**📖 Explanation:** SDLC divides all the tasks of making software into **different phases**. Every team follows these phases step by step, so the final software is **accurate and meets all requirements**.

**🔑 Key Points:**
- Full form: **Software Development Lifecycle**
- A **planned set of activities** for software development
- Divides the work into **phases**
- Helps make software **accurate, perfect and requirement-satisfying**
- Also helps in **maintenance** of the software

**💡 Example:** Building a house: first plan, then design, then build, then check, then hand over. SDLC does the same for software.

> 🎓 **Exam Tip:** Definition-e **"planned activities"** ar **"phases"** keyword duto likhbe.

[⬆ Back to Contents](#toc)

---


---

<a id="t-why"></a>

## 1.2 Why SDLC Is Important

**🔑 Key Points:**
- Divides all tasks into **clear phases**, so the software is **most accurate and meets all requirements**
- Makes **maintenance** of the software easier
- **Without SDLC**, it is **tough for project managers to monitor progress** of the project

**💡 Example:** A project manager can say "we completed Design, now Coding is going on" only if phases are defined.

> 🎓 **Exam Tip:** Main reason: **monitoring progress + quality + maintenance**.

[⬆ Back to Contents](#toc)

---

<a id="sec-2"></a>

# 🔄 Section 2: Phases of SDLC

<a id="t-phases"></a>

## 2.1 Overview of the 6 Phases

**📌 Easy Definition:** SDLC has **6 stages**.

| # | Phase | One-Line Idea |
|---|-------|---------------|
| 1 | **Planning and Requirements** | Collect what the client wants and plan the project |
| 2 | **Analysis** | Prepare detailed requirement documents |
| 3 | **Designing** | Plan the software architecture |
| 4 | **Development / Coding** | Write the code |
| 5 | **Testing** | Find and fix defects |
| 6 | **Deployment and Maintenance** | Release the software and keep it updated |

> 🎓 **Exam Tip:** Memory: **P-A-D-D-T-D** → **P**lanning, **A**nalysis, **D**esign, **D**evelopment, **T**esting, **D**eployment and maintenance.

[⬆ Back to Contents](#toc)

---

<a id="t-planning"></a>

## 2.2 Planning and Requirements

**📌 Easy Definition:** The **first and most important phase** of SDLC. The **Business Analyst collects the client's requirements**.

**🔑 Key Points:**
- Done by the **Business Analyst**
- Requirements come from the **client**
- Information is used to plan:
  - **Basic project approach**
  - **Expenditure (cost)**
  - **Risk analysis**
  - **Technical analysis**
- Output document: **BRS (Business Requirement Specification)**

**💡 Example:** A university wants a result system. The analyst meets teachers and administrators, asks what they need, and estimates cost and risk.

> 🎓 **Exam Tip:** Output = **BRS**. Phase 1 is "most important" because wrong requirements = wrong software.

[⬆ Back to Contents](#toc)

---

<a id="t-analysis"></a>

## 2.3 Analysis

**📌 Easy Definition:** Turning the BRS into **detailed software requirements**.

**🔑 Key Points:**
- After requirement collection, the next step is to make **SRS (Software Requirement Specification)** based on **BRS**
- **SRS** contains **all the product requirements** to be designed and developed during the project
- Based on SRS, two more documents are made: **FRS** and **System Requirement Specification** (slide-e eta-o "SRS" likha ache)

| Document | Full Form | Meaning |
|----------|-----------|---------|
| **BRS** | Business Requirement Specification | Client's **business needs** (from phase 1) |
| **SRS** | Software Requirement Specification | **All product requirements** to build |
| **FRS** | Functional Requirement Specification | What the software **should do (functions)** |
| **System requirement specification** | (as given in slide) | **System-level** requirements |

> 📌 **Note:** Slide-e "System requirement specification" ke-o **SRS** bola hoyeche, tai SRS dui jaygay dui meaning-e ashche. Exam-e confusion hole **Software Requirement Specification** likhei SRS bujhao. Slide-e ekhane "BSR" likha, eta typo, ashole **BRS**.

> 🎓 **Exam Tip:** Flow: **BRS → SRS → FRS + System requirement spec**.

[⬆ Back to Contents](#toc)

---

<a id="t-design"></a>

## 2.4 Designing

**📌 Easy Definition:** Planning **how** the software will be built (its architecture).

**🔑 Key Points:**
- Based on the **requirements in SRS**, **product architecture** is proposed
- Document made: **DDS (Design Document Specification)**
- The **system architect** converts the design into:
  - **HLD (High-Level Design)**
  - **LLD (Low-Level Design)**
- This can be done by a **third-party application** if required

| Point | HLD | LLD |
|-------|-----|-----|
| Full form | High-Level Design | Low-Level Design |
| Shows | **Overall structure**, main modules, big picture | **Detailed design** of each module |
| Level | Overview | Detail |
| Example | "System has login, result, and payment modules" | "Login module: fields, checks, database table" |

> 📌 **Note:** Slide-e "LID" likha, eta typo, ashole **LLD**. HLD/LLD er definition slide-e khali chilo, ami standard bujhano diyechi.

> 🎓 **Exam Tip:** Output = **DDS**. Design-er duita level: **HLD and LLD**.

[⬆ Back to Contents](#toc)

---


<a id="t-dev"></a>

## 2.5 Development / Coding

**📌 Easy Definition:** The phase where programmers **write the actual code**.

**🔑 Key Points:**
- Coding starts **as per DDS**
- DDS helps to finish the project **without much hassle**
- Developers must follow **coding guidelines** set by the organization or manager
- Tools used: **compilers, interpreters, debuggers**
- **High-level languages** used: **C, C++, Pascal, Java, PHP**
- Language is chosen according to the **type of software**

**💡 Example:** A website → PHP/Java. A system program → C.

> 🎓 **Exam Tip:** Tools: **compiler, interpreter, debugger**. Input = **DDS**.

[⬆ Back to Contents](#toc)

---

<a id="t-testing"></a>

## 2.6 Testing

**📌 Easy Definition:** Checking the software to **find and fix defects** until it reaches the required quality.

**🔑 Key Points:**
- Defects are **reported, tracked, fixed and retested**
- Continues until the product reaches the **quality standards defined in SRS**
- Testing can be **manual**, **automated (using tools)**, or both

**💡 Example:** Tester finds that the "Forgot password" button does not work → reports bug → developer fixes → tester checks again.

> 🎓 **Exam Tip:** Cycle: **Report → Track → Fix → Retest**. Quality standard = **SRS**.

[⬆ Back to Contents](#toc)

---

<a id="t-deploy"></a>

## 2.7 Deployment and Maintenance

| Part | Meaning | Key Points |
|------|---------|------------|
| **Deployment** | Releasing the tested software | Once tested and ready, it is **released in the market** |
| **Maintenance** | Keeping the software updated after release | Client may want **updates or changes**; **user feedback** is resolved from time to time |

**💡 Example:** Deployment = launching the app on the Play Store. Maintenance = fixing bugs and adding new features later.

> 🎓 **Exam Tip:** Maintenance happens **after deployment**, based on **client changes and user feedback**.

[⬆ Back to Contents](#toc)

---

<a id="t-docs"></a>

## 2.8 Documents Made in SDLC (Quick Table)

| Phase | Document / Output |
|-------|-------------------|
| Planning and Requirements | **BRS** (Business Requirement Specification) |
| Analysis | **SRS** (Software Requirement Specification), **FRS** (Functional Requirement Specification), System requirement specification |
| Designing | **DDS** (Design Document Specification), **HLD** and **LLD** |
| Development | Source code (following DDS) |
| Testing | Defect reports, tested product |
| Deployment and Maintenance | Released product, updates |

> 🎓 **Exam Tip:** Eta table ta full mukhosto korle phases-er question easy hoye jabe.

[⬆ Back to Contents](#toc)

---

<a id="sec-3"></a>

# 🧩 Section 3: SDLC Models

<a id="t-models"></a>

## 3.1 Overview of the 9 Models

**📌 Easy Definition:** SDLC **models** are different ways (styles) to follow the SDLC phases. Each model has **a series of steps** to ensure success.

**🔑 The 9 Models:**
1. **Waterfall Model**
2. **V-Model**
3. **Iterative Model**
4. **Spiral Model**
5. **Agile Model**
6. **Fish Model**
7. **Big-Bang Model**
8. **RAD Model** (Rapid Application Development)
9. **Prototype Model**

> 🎓 **Exam Tip:** Memory: **W-V-I-S-A-F-B-R-P**.

[⬆ Back to Contents](#toc)

---

<a id="t-waterfall"></a>

## 3.2 Waterfall Model

**📌 Easy Definition:** A model where all phases follow **one after another**, like a waterfall flowing downward.

**📖 Explanation:** The output of one phase is the input of the next phase. Only after **100%** completion of a phase, the next starts. **We cannot go back.**

**🔑 Key Points:**
- Processes divided into **SDLC phases** (Planning and Requirement, Analysis, Designing, Development, Testing, Deployment and Maintenance)
- **Output of one phase = input of next phase** (sequential)
- Next phase starts **only when the previous is 100% complete**
- **Cannot go back** to any phase

| ✅ Advantages | ❌ Disadvantages |
|--------------|-----------------|
| **Simple and easy** to understand and use | If any change is needed, the **whole process must restart from the beginning** |
| **Easy to manage** because of its rigidness | **Not suitable for complex/large projects** |
| Phases are **completed one at a time** | Hard to change requirement once coding starts |
| Processes and results are **well documented** | |

**💡 Example:** If requirements change when the project is already in the coding phase, it becomes tough to go back and change it.

> 🎓 **Exam Tip:** Waterfall = **sequential, no going back, good documentation**. Figure: Requirement → Analysis → Design → Code → Test → Deploy (draw as downward steps).

[⬆ Back to Contents](#toc)

---

<a id="t-vmodel"></a>

## 3.3 V-Model

**📌 Easy Definition:** **V** stands for **Verification and Validation**. Testing is connected to **every phase**.

**📖 Explanation:** It is shaped like the letter **V**. The **left side** has **verification** phases, the **right side** has **validation** phases, and the **coding phase is at the bottom**, joining them.

**🔑 Key Points:**
- **V = Verification and Validation**
- **Left side = Verification**, **right side = Validation**, **bottom = Coding**
- **Testing is associated with every phase** of development

| Point | Verification | Validation |
|-------|-------------|------------|
| Meaning | **Reviewing without executing code**; checks whether the product development process meets specified requirements | **Testing after executing code** (functional and non-functional testing) |
| Includes | **Requirement analysis, System design, Architecture design, Module design** | **Unit testing, Integration testing, System testing, Acceptance testing** |
| Code run? | ❌ No | ✅ Yes |
| Side of V | Left | Right |
| Simple question | "Are we building the product **right**?" | "Are we building the **right** product?" |

| ✅ Advantages | ❌ Disadvantages |
|--------------|-----------------|
| **Simple and easy** to understand and use | **Not suitable for large and complex** projects |
| Works well for **small projects with well-understood requirements** | Once in testing stage, **difficult to go back and change functionality** (affects customer satisfaction) |
| **Every component is tested in parallel at each phase**, so fewer errors | |

> 🎓 **Exam Tip:** Verification = **review, no code run**. Validation = **testing, code run**. **V-shape diagram** draw korle full marks.
> 📌 **Note:** Last row-er "right product" question gulo standard bujhano, slide-e nai.

[⬆ Back to Contents](#toc)

---


<a id="t-iterative"></a>

## 3.4 Iterative Model

**📌 Easy Definition:** Like Waterfall, but **we can go back** to the previous (or any earlier) phase if changes are needed.

**📖 Explanation:** It is called the **advanced version of the Waterfall Model**. Because we do not restart from the beginning, it saves **time, cost and effort**.

**🔑 Key Points:**
- Similar to Waterfall, but **can go back to previous phase**
- Can access **all earlier phases**, not only the last one
- **Saves time, cost and effort**
- Also called **Advanced version of Waterfall**
- Diagram shows **change-request loops, feedback loops, verifying patches and forking updates to the next version**

| ✅ Advantages | ❌ Disadvantages |
|--------------|-----------------|
| **Easy to understand and execute** | **Requirement changes can cause over budget** |
| **Working functionality** can be developed **quickly and early** | **Project completion date is not confirmed** because requirements keep changing |
| **Less costly to change scope/requirements** | |
| **Testing and debugging are easy** in smaller iterations | |

**💡 Example:** Build a basic version of a mobile app first, then improve it version by version.

> 🎓 **Exam Tip:** Iterative = **Waterfall + going back**.

[⬆ Back to Contents](#toc)

---


<a id="t-spiral"></a>

## 3.5 Spiral Model

**📌 Easy Definition:** A model where the project **repeats 4 quadrants again and again** in a spiral (each loop is called a **spiral**), with special focus on **risk**.

**🔑 The 4 Quadrants:**

| # | Quadrant | What Happens |
|---|----------|--------------|
| 1 | **Objective determination and identifying alternative solutions** | Gather **business requirements** and understand **system requirements** through **continuous communication between customer and system analyst** |
| 2 | **Identifying and resolving risks** | **Calculate and identify all risks** and prepare solutions **before developing** |
| 3 | **Developing and verifying** | **Design, develop**, then the **testing team tests deeply** |
| 4 | **Reviewing and planning for the next phase** | Developed project is **shown to the client or manager**. If refinement is needed, it **starts again from quadrant 1**, making one spiral |

**📖 Explanation:** A software project **repeatedly passes through these phases in iterations called Spirals**.

**💡 Example:** A big banking software built in rounds: each round finds new risks (security, speed) and fixes them before moving ahead.

> 🎓 **Exam Tip:** Spiral = **4 quadrants + risk analysis + repeated loops**. Memory: **O-R-D-R** (Objectives, Risks, Develop, Review).

[⬆ Back to Contents](#toc)

---


<a id="t-agile"></a>

## 3.6 Agile Model

**📌 Easy Definition:** **Agile = fast.** Used when the **project deadline is short**. Work is divided into small parts called **iterations**.

**🔑 Key Points:**
- Tasks divided into **smaller parts (iterations)**, delivered from time to time
- A **working software build is delivered after each iteration**
- The **final build** has **all features** the customer needs
- **Customer interaction is the backbone** of Agile
- Each iteration repeats **requirement analysis** (Iteration 1, 2, 3 ...)

| ✅ Advantages | ❌ Disadvantages |
|--------------|-----------------|
| **Minimum resource** requirement | **Less documentation** may cause confusion and conflicts |
| **Fast project delivery** | **Transferring knowledge to new team members is hard** due to lack of documentation |
| **One-to-one communication** with client | **Depends heavily on customer interaction**. If customer is not clear, the team can go in the wrong direction |
| **Changes can be done frequently** | |
| **Little or no planning** required | |
| **Easy to manage** | |
| **Adaptive** software development methods | |

**💡 Example:** A startup releases a basic app in 2 weeks, then adds features every 2 weeks based on user feedback.

> 🎓 **Exam Tip:** Agile = **fast + iterations + customer involvement + less documentation**.

[⬆ Back to Contents](#toc)

---


<a id="t-prototype"></a>

## 3.7 Prototype Model

**📌 Easy Definition:** A **toy (dummy) model** of the project is made first, based on the client's requirement, to show the client.

**📖 Explanation:** If the client **accepts** the prototype, work goes to the next phases: **Designing, Developing, Testing, Deploying and Maintenance**. If the client wants changes, they are done **at an early stage**.

**🔑 Key Points:**
- First make a **prototype (dummy model)** from the client's requirement
- **Quick design → Build prototype → Client evaluates → Refine**
- After **acceptance**: Design, Coding, Testing, Deployment, Maintenance (called **iterative development**)
- Changes can be made **early**

| ✅ Advantages | ❌ Disadvantages |
|--------------|-----------------|
| **Customer satisfaction** | **Can take a long time** |
| **Reduces maintenance cost** | **Difficult if the customer is not clear about their idea** |
| **Reduces time and cost** because **defects are found much earlier** | |

**💡 Example:** Before building a full shopping app, make a few sample screens and show the client for approval.

> 🎓 **Exam Tip:** Prototype = **dummy model first → client acceptance → full development**.
> 📌 **Note:** Slide-er shesh ta ("difficult if the customer is not clear with their ide...") cut hoye gese, ami "idea" dhore nilam.

[⬆ Back to Contents](#toc)

---


<a id="t-others"></a>

## 3.8 Fish, Big-Bang and RAD Models

> 📌 **Note:** Tomar slide-e ei 3 ta model-er **shudhu naam** ache (list-e). Detail slide-e nai. Tai neeche **short standard definition** diyechi. Exam-e class-e ja pore thaka hoyeche seta follow koro.

| Model | Easy Meaning (standard) | Example |
|-------|------------------------|---------|
| **Fish Model** | Development and verification/validation activities run **in parallel**, with review at each stage. Shape looks like a fish. | Projects where documents and testing are checked together |
| **Big-Bang Model** | **Little or no planning.** Developers start coding directly with money and effort, and the product comes out at the end. | Small student or experimental projects |
| **RAD Model** (Rapid Application Development) | **Very fast development** using **reusable components and quick prototypes** instead of long planning. | Business app that must be ready quickly |

> 🎓 **Exam Tip:** **Big-Bang = no planning**. **RAD = fast + reusable components**. **Fish = parallel verification**.

[⬆ Back to Contents](#toc)

---


<a id="t-compare"></a>

## 3.9 Comparison of SDLC Models

| Model | Main Idea | Go Back? | Best For | Biggest Weakness |
|-------|-----------|----------|----------|------------------|
| **Waterfall** | Phases in sequence, 100% complete before next | ❌ No | Simple, small projects with fixed requirements | Change restarts everything; bad for large projects |
| **V-Model** | Verification (left) + Validation (right), testing at every phase | ❌ No | Small projects with clear requirements | Hard to change after testing starts |
| **Iterative** | Waterfall + can return to earlier phases | ✅ Yes | Projects where requirements may change | Budget and deadline uncertain |
| **Spiral** | 4 quadrants repeated, risk analysis | ✅ Yes (loops) | Risky, large projects | Needs strong risk handling |
| **Agile** | Short iterations, working build each time | ✅ Yes | Short deadline, changing needs | Less documentation, depends on customer |
| **Prototype** | Dummy model first, client accepts | ✅ Yes (refine) | Unclear requirements | Can take long if customer is unclear |

> 🎓 **Exam Tip:** Eta **most important table**. Exam-e "Differentiate Waterfall and Agile/Iterative" ashle ekhan theke likhte parba.

### 🔍 Waterfall vs Iterative vs Agile (Quick)

| Point | Waterfall | Iterative | Agile |
|-------|-----------|-----------|-------|
| Flexibility | Very low | Medium | **High** |
| Going back | ❌ Not allowed | ✅ Allowed | ✅ Frequent changes |
| Documentation | **Strong** | Medium | **Less** |
| Delivery | At the end | Early working functionality | **Working build after each iteration** |
| Customer involvement | Low | Medium | **Very high** |

[⬆ Back to Contents](#toc)

---

<a id="revision"></a>

# 📝 Revision Sheet (Quick Look)

### 🔑 One-Line Keywords

| Topic | Must-Remember |
|-------|---------------|
| SDLC | Software Development Lifecycle, planned activities in phases |
| Importance | Helps monitoring, quality, maintenance |
| 6 phases | Planning and Requirements, Analysis, Designing, Development, Testing, Deployment and Maintenance |
| Phase 1 | Most important; Business Analyst; output BRS |
| Analysis | SRS, FRS (and system requirement spec) |
| Design | DDS, HLD, LLD |
| Development | Coding per DDS; compilers, interpreters, debuggers; C, C++, Pascal, Java, PHP |
| Testing | Report, track, fix, retest; manual or automated |
| Maintenance | Client changes and user feedback after release |
| Waterfall | Sequential, no going back, 100% before next |
| V-Model | Verification (left), Validation (right), testing at each phase |
| Iterative | Advanced Waterfall, can go back |
| Spiral | 4 quadrants, risk analysis, spirals |
| Agile | Fast, iterations, customer interaction |
| Prototype | Dummy model first, client acceptance |
| Fish / Big-Bang / RAD | Parallel / no planning / rapid with reusable parts |

### 🧠 Memory Tricks

- **P-A-D-D-T-D** → 6 phases of SDLC
- **BRS → SRS → DDS** → document flow
- **W-V-I-S-A-F-B-R-P** → 9 models
- **O-R-D-R** → Spiral's 4 quadrants (Objectives, Risks, Develop, Review)
- **Verification = Review (no code)**, **Validation = Test (code run)**

### ⚠️ Commonly Confused

- BRS ≠ SRS ≠ FRS
- HLD ≠ LLD
- Verification ≠ Validation
- Waterfall (no going back) ≠ Iterative (can go back)
- Iterative ≠ Agile (Agile = shorter cycles, working build each time, high customer involvement)
- Prototype (dummy model first) ≠ Spiral (risk-driven loops)
- Deployment ≠ Maintenance

[⬆ Back to Contents](#toc)

---

<a id="questions"></a>

# ❓ Important Questions

### 📗 Short Questions

1. What is SDLC?
2. Why is SDLC important?
3. Name the six phases of SDLC.
4. What are BRS, SRS and FRS?
5. What are HLD and LLD?
6. What is the difference between verification and validation?
7. Why is it called the V-Model?
8. Why is the Iterative Model called the advanced version of Waterfall?
9. Name the four quadrants of the Spiral Model.
10. What does "Agile" mean?
11. What is a prototype?
12. Name the nine SDLC models.

### 📘 Broad Questions

1. Explain the **six phases of SDLC** with the documents made in each phase.
2. Explain the **Waterfall Model** with a diagram, advantages and disadvantages.
3. Explain the **V-Model**. Differentiate between verification and validation.
4. Explain the **Iterative Model** with advantages and disadvantages.
5. Explain the **Spiral Model** with its four quadrants.
6. Explain the **Agile Model** with advantages and disadvantages.
7. Explain the **Prototype Model** with advantages and disadvantages.
8. **Compare** Waterfall, Iterative and Agile models.
9. Which SDLC model is best for a **large, risky project**? Justify your answer.
10. Which SDLC model is best for a project with **short deadline and changing requirements**? Justify.

[⬆ Back to Top](#top)

---

<p align="center"><b>✨ End of Chapter 7 — Best of luck for your exam! ✨</b></p>