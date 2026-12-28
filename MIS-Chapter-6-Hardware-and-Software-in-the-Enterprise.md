<a id="top"></a>

# 📓 MIS – Chapter 6: Hardware and Software in the Enterprise

> **Course:** Management Information Systems (MIS)
> **Book:** Essentials of Management Information Systems, 6e (Prentice Hall)

---

<a id="toc"></a>

## 📑 Table of Contents

1. [Chapter Objectives & Management Challenges](#sec-0)
2. [Section 1: Computer Hardware and IT Infrastructure](#sec-1)
   - [1.1 Hardware Components of a Computer System](#t-components)
   - [1.2 Bit and Byte](#t-bit)
   - [1.3 Central Processing Unit (CPU)](#t-cpu)
   - [1.4 Primary Storage (RAM & ROM)](#t-primary)
   - [1.5 Microprocessors and RISC](#t-micro)
   - [1.6 Sequential vs Parallel Processing](#t-parallel)
   - [1.7 Secondary Storage Technology](#t-secondary)
   - [1.8 Storage Networking (DAS, NAS, SAN)](#t-storage-net)
   - [1.9 Input Devices](#t-input)
   - [1.10 Output Devices](#t-output)
   - [1.11 Batch vs Online Processing](#t-batch)
   - [1.12 Interactive Multimedia](#t-multimedia)
3. [Section 2: Categories of Computers and Computer Systems](#sec-2)
   - [2.1 Classifying Computers](#t-classify)
   - [2.2 Distributed, Centralized & Client/Server Computing](#t-cs)
   - [2.3 Network Computers, Peer-to-Peer & Grid Computing](#t-nc)
4. [Section 3: Types of Software](#sec-3)
   - [3.1 System Software vs Application Software](#t-types)
   - [3.2 System Software & Operating Systems](#t-sys)
   - [3.3 Operating System Capabilities](#t-os-cap)
   - [3.4 PC Operating Systems & GUI](#t-pcos)
   - [3.5 Window on Management: The Case for Linux](#t-linux)
   - [3.6 Application Programming Languages](#t-langs)
   - [3.7 Fourth-Generation Languages](#t-4gl)
   - [3.8 Categories of 4GL](#t-4gl-cat)
   - [3.9 Object-Oriented Programming](#t-oop)
   - [3.10 Java](#t-java)
   - [3.11 HTML, XML and XHTML](#t-html)
   - [3.12 Application Software Packages & Productivity Software](#t-productivity)
   - [3.13 Software for Enterprise Integration and E-Business](#t-eai)
   - [3.14 Web Services, Web Server, Application Server](#t-webservices)
5. [Section 4: Managing Hardware and Software Assets](#sec-4)
   - [4.1 Capacity Planning & Scalability](#t-capacity)
   - [4.2 Total Cost of Ownership (TCO)](#t-tco)
   - [4.3 Rent or Build: Technology Service Providers](#t-rent)
   - [4.4 Chapter 6 Case Study: Zurich North America](#t-zurich)
6. [📝 Revision Sheet](#revision)
7. [❓ Important Questions](#questions)

---

<a id="sec-0"></a>

## 🎯 Chapter Objectives & Management Challenges

### Objectives (Ei chapter theke ki shikhbo)

1. What **processing and storage capability** our organization needs.
2. What **arrangement of computers** would best benefit the organization.
3. What **software and software tools** we need, and **criteria to select** software.
4. What **new software technologies** are available and their benefits.
5. How to **acquire and manage** hardware and software assets.

### Management Challenges (2 Challenges)

| # | Challenge | Meaning |
|---|-----------|---------|
| 1 | **Centralization vs decentralization debate** | Should computing be controlled by one central place or spread to many departments? |
| 2 | **Application backlog** | Many requested applications are **waiting to be developed**, because IS staff cannot build them fast enough |

[⬆ Back to Contents](#toc)

---


<a id="sec-1"></a>

# 🖥️ Section 1: Computer Hardware and Information Technology Infrastructure

<a id="t-components"></a>

## 1.1 Hardware Components of a Computer System

**📌 Easy Definition:** The physical parts of a computer that **input, process, store and output** data (Figure 6-1).

**🔑 Key Points:**
- **Input devices** → **CPU** → **Primary storage** → **Secondary storage** → **Output devices**
- Plus **communication devices** to connect to networks

**💡 Example:** Keyboard (input) → CPU (processing) → RAM (primary storage) → hard disk (secondary storage) → monitor (output).

> 🎓 **Exam Tip:** Figure 6-1 draw korte parle full marks.

[⬆ Back to Contents](#toc)

---
<a id="t-bit"></a>

## 1.2 Bit and Byte

**📌 Easy Definition:**
- **Bit** = **Binary digit**, represents **0 or 1**.
- **Byte** = a string of **eight bits**.

| Point | Bit | Byte |
|-------|-----|------|
| Full form | Binary digit | Group of 8 bits |
| Value | 0 or 1 | Stores **one number, symbol, character, or part of a picture** |
| Example | `1` | `01000001` (letter "A") |

**📖 Explanation (Figure 6-2):** Computers understand only **0 and 1**. Every letter or number is converted into a byte.

> 🎓 **Exam Tip:** **1 Byte = 8 bits**.

[⬆ Back to Contents](#toc)

---

<a id="t-cpu"></a>

## 1.3 Central Processing Unit (CPU)

**📌 Easy Definition:** The **brain** of the computer. It **controls the other parts** of the computer.

**🔑 Two Main Parts:**
- **Arithmetic-Logic Unit (ALU):** performs the **principal logical and mathematical operations**
- **Control Unit:** **coordinates other parts**, such as **reading a stored program**

**💡 Example:** When you add 5 + 3 in a calculator app, ALU calculates it, control unit manages the steps.

> 🎓 **Exam Tip:** CPU = **ALU + Control Unit**.

[⬆ Back to Contents](#toc)

---

<a id="t-primary"></a>

## 1.4 Primary Storage (RAM and ROM)

**📌 Easy Definition:** Memory **located near the CPU** that holds data and programs currently in use (Figure 6-3: CPU and primary storage).

**🔑 Key Points:**
- Stores **all or part of the active software program**
- Stores the **operating system software**
- Stores the **data the program is using**
- Made of **semiconductors**

| Point | RAM | ROM |
|-------|-----|-----|
| Full form | **Random Access Memory** | **Read-Only Memory** |
| Use | **Short-term, temporary** storage | **Semiconductor memory chips with program instructions** |
| Data after power off | **Lost** | **Kept** |
| Example | Open apps and files while working | Start-up instructions of a computer |

> 🎓 **Exam Tip:** RAM = **temporary**. ROM = **permanent instructions**.

[⬆ Back to Contents](#toc)

---
<a id="t-micro"></a>

## 1.5 Microprocessors and RISC

**📌 Easy Definition:** A **microprocessor** is a **semiconductor chip** that integrates **memory, logic and control circuits** for the **entire CPU**.

**🔑 Speed of a microprocessor depends on:**
1. **Number of bits processed at one time**
2. **Amount of data that can be moved between devices**
3. **Cycle speed (MHz)**

**RISC (Reduced Instruction Set Computing):** **increases speed**; used for **scientific and workstation computing**.

> 🎓 **Exam Tip:** 3 speed factors mone rakho: **Bits, Data movement, Cycle speed (MHz)**.

[⬆ Back to Contents](#toc)

---

<a id="t-parallel"></a>

## 1.6 Sequential vs Parallel Processing

**📌 Easy Definition:**
- **Sequential** = one instruction at a time.
- **Parallel** = **multiple CPUs work together** on the same problem (Figure 6-4).

| Point | Sequential Processing | Parallel Processing |
|-------|----------------------|---------------------|
| CPUs | One CPU | **Multiple CPUs** |
| Instructions | One at a time | **More than one at a time** |
| Speed | Slower | Faster |
| Example | One cashier serving a queue | Many cashiers serving the same queue |

**Massively parallel computers:** use **hundreds or thousands of processing chips**.

> 🎓 **Exam Tip:** Keyword: **"simultaneously on the same problem."**

[⬆ Back to Contents](#toc)

---

<a id="t-secondary"></a>

## 1.7 Secondary Storage Technology

**📌 Easy Definition:** Storage used for **relatively long-term storage of data outside the CPU**.

| Type | Examples |
|------|----------|
| **Magnetic disk** | Floppies, **hard disks**, **RAID** |
| **Optical disk** | **CD-ROM, CD-RW, DVD** |
| **Magnetic tape** | Tape cartridges (used for backup and **batch** systems) |

**💡 Example:** Your files stay in the hard disk even after the computer is switched off.

| Point | Primary Storage | Secondary Storage |
|-------|----------------|-------------------|
| Location | **Near CPU** | **Outside CPU** |
| Speed | Very fast | Slower |
| Duration | Temporary | **Long-term** |
| Example | RAM | Hard disk, CD, tape |

> 🎓 **Exam Tip:** RAID = **Redundant Array of Independent (Inexpensive) Disks**, a group of disks working together (textbook-er full form).

[⬆ Back to Contents](#toc)

---

<a id="t-storage-net"></a>

## 1.8 Storage Networking

**📌 Easy Definition:** Ways to connect storage devices with computers over a network.

| Type | Full Form | Easy Meaning |
|------|-----------|--------------|
| **DAS** | Direct-Attached Storage | Storage directly connected to **one computer/server** |
| **NAS** | Network-Attached Storage | Storage attached to a **network** so many users can share files |
| **SAN** | **Storage Area Network** | A **high-speed, separate network** connecting many storage devices and servers (Figure 6-5) |

> 📌 **Note:** Slide-e shudhu 3 ta naam ache. Meaning gulo standard textbook er.

> 🎓 **Exam Tip:** SAN-er figure (6-5) mone rakho. SAN = **dedicated storage network**.

[⬆ Back to Contents](#toc)

---

<a id="t-input"></a>

## 1.9 Input Devices

**📌 Easy Definition:** Devices used to **enter data** into the computer.

| # | Device | Easy Meaning | Example |
|---|--------|--------------|---------|
| 1 | **Keyboard and mouse** | Typing and pointing | Everyday PC |
| 2 | **Touch screen** | Touch the display | ATM, tablet |
| 3 | **Optical character recognition (OCR)** | Reads **printed characters** by light | Scanning a printed form into text |
| 4 | **Magnetic ink character recognition (MICR)** | Reads characters printed in **magnetic ink** | **Bank cheques** |
| 5 | **Pen-based input** | Write with a stylus | Tablet pen |
| 6 | **Digital scanner** | Converts paper/image into digital | Document scanner |
| 7 | **Audio input** | Voice and sound | Microphone, voice command |
| 8 | **Sensors** | Collect data from environment | Temperature sensor |
| 9 | **Radio-frequency identification (RFID)** | Uses **radio waves** to read tags | Product tag in a shop, toll card |

> 🎓 **Exam Tip:** **MICR = bank cheque**. **RFID = radio tag**.

[⬆ Back to Contents](#toc)

---

<a id="t-output"></a>

## 1.10 Output Devices

**📌 Easy Definition:** Devices that **show or deliver results**.

**🔑 Key Points:**
- **Cathode-ray tube (CRT)** (monitor)
- **Printers**
- **Audio output** (speakers)

[⬆ Back to Contents](#toc)

---

<a id="t-batch"></a>

## 1.11 Batch Processing vs Online Processing

**📌 Easy Definition:**
- **Batch** = collect transactions in a group, then process **later**.
- **Online** = process transactions **immediately**.

| Point | Batch Processing | Online Processing |
|-------|-----------------|-------------------|
| Meaning | **Accumulates and stores transactions** in a group until time to process | Transactions **processed immediately** |
| Storage | Uses **tape** | Uses **disk** |
| Found in | **Older systems** for **occasional reporting** | Modern systems |
| Speed of result | Delayed | Instant |
| Example | Monthly payroll run | ATM withdrawal |

> 🎓 **Exam Tip:** **Batch = tape + delayed**. **Online = disk + immediate**.

[⬆ Back to Contents](#toc)

---

<a id="t-multimedia"></a>

## 1.12 Interactive Multimedia

**📌 Easy Definition:** Combining **sound, video or animation, graphics and text** in one computer-based application.

**🔑 Key Points:**
- **Streaming technology** (play while downloading)
- **New compression standards: MP3 (MPEG3)** make files smaller

**💡 Example:** Watching a YouTube video or an online lecture.

[⬆ Back to Contents](#toc)

---

<a id="sec-2"></a>

# 🗂️ Section 2: Categories of Computers and Computer Systems

<a id="t-classify"></a>

## 2.1 Classifying Computers

| Type | Meaning (from slide) | Example/Use |
|------|---------------------|-------------|
| **Mainframe** | **Largest computer**; handles **massive amounts of data**; for large business, scientific, military use | Big banks, government |
| **Midrange computer** | **Smaller, less expensive** minicomputers or servers; for smaller organizations or managing networks | Medium company |
| **Minicomputer** | Used in systems for **universities, factories, research labs** | University lab system |
| **Server** | **Manages internal company networks or Web sites** | Web server |
| **Personal computer (PC)** | **Portable or desktop microcomputer** | Laptop, desktop |
| **Workstation** | **More powerful desktop** for **computation-intense tasks** | CAD, 3D design |
| **Supercomputer** | **Sophisticated, powerful** computer for **rapid complex calculations** | **Weapons research, weather forecasting** |

> 🎓 **Exam Tip:** Size order: **Supercomputer / Mainframe > Midrange (Mini, Server) > Workstation > PC**. **Midrange = Minicomputer + Server**.

[⬆ Back to Contents](#toc)

---

<a id="t-cs"></a>

## 2.2 Distributed, Centralized and Client/Server Computing

**📌 Easy Definition:** Different ways to arrange computer processing in a network.

| Type | Meaning | Example |
|------|---------|---------|
| **Centralized processing** | Done by **one large central computer** | Old bank mainframe with dumb terminals |
| **Distributed processing** | Processing work is **distributed among multiple computers** | Many branch computers working together |
| **Client/server computing** | **Splits processing between "clients" and "servers"** on a network (Figures 6-6, 6-7) | Your browser (client) asks a web server for a page |

| Point | Centralized | Client/Server |
|-------|------------|---------------|
| Processing | One big computer | Shared between client and server |
| Control | Strong central control | Distributed |
| Flexibility | Low | High |

> 🎓 **Exam Tip:** Connects with **Management Challenge 1: centralization vs decentralization**. **Client = requests**, **Server = provides**.

[⬆ Back to Contents](#toc)

---

<a id="t-nc"></a>

## 2.3 Network Computers, Peer-to-Peer and Grid Computing

| Type | Meaning | Example |
|------|---------|---------|
| **Network computer (NC)** | **Simplified desktop computer** that **does not store data permanently** | Thin client in an office |
| **Peer-to-peer (P2P) computing** | **Distributed processing** that links computers through the **Internet or private networks** | File-sharing between users |
| **Grid computing** | Applies the **computational resources of many networked computers** to solve **one large, complex problem** | Many computers jointly analyze scientific data |

> 🎓 **Exam Tip:** Grid = **many computers, one big problem**. NC = **no permanent storage**.

[⬆ Back to Contents](#toc)

---

<a id="sec-3"></a>

# 💿 Section 3: Types of Software

<a id="t-types"></a>

## 3.1 System Software vs Application Software

**📌 Easy Definition:** A **software program** is a **series of statements or instructions** to the computer. There are **two major types** (Figure 6-8).

| Point | System Software | Application Software |
|-------|----------------|----------------------|
| Meaning | **Generalized programs that manage the computer's resources** | **Programs written for or by users** to perform a **specific task** |
| Purpose | Run and control the computer | Solve user's business/personal tasks |
| Example | Operating system, utility programs | MS Word, payroll software |

> 🎓 **Exam Tip:** System = **manage computer**. Application = **do user's work**.

[⬆ Back to Contents](#toc)

---

<a id="t-sys"></a>

## 3.2 System Software and PC Operating Systems

**📌 Three kinds of system software:**

| Type | Meaning | Example |
|------|---------|---------|
| **Operating system software** | **Manages the computer system and resources**; controls **memory, input, output and task scheduling** | Windows, Linux |
| **Computer language translation programs** | **Compile source code** of high-level language programs (C, FORTRAN) **into object code (machine language)** the computer can execute | Compiler |
| **Utility programs** | Perform **routine, repetitive tasks** such as **copying, clearing primary storage** | Backup, disk cleanup |

> 🎓 **Exam Tip:** Translation: **Source code → Object code**.

[⬆ Back to Contents](#toc)

---

<a id="t-os-cap"></a>

## 3.3 Operating System Capabilities

| Capability | Meaning |
|------------|---------|
| **Multiprogramming** | **Concurrent use of the CPU by multiple programs** |
| **Virtual storage** | **Breaks programs into smaller portions** and reads them **as needed**, so big programs run in small memory |
| **Time-sharing** | Allows **many users to share CPU time** |
| **Multiprocessing** | **Links two or more CPUs to work in parallel** in a single computer system |

> 🎓 **Exam Tip:** **Time-sharing = many users**. **Multiprogramming = many programs**. **Multiprocessing = many CPUs**. Eta confusing, careful!

[⬆ Back to Contents](#toc)

---

<a id="t-pcos"></a>

## 3.4 PC Operating Systems and GUI

**🔑 Key Points:**
- Software written for **one OS generally cannot run on another**
- **Graphical User Interface (GUI)** = **dominant model** for user interface in operating systems and applications (icons, windows, mouse)

**Leading PC Operating Systems (from slide):**
- **Windows XP**, **Windows 2000**, **Windows Server 2003**, **Windows 98/ME**, **Windows CE**
- **Unix**, **Linux**, **Mac OS**, **DOS**

> 🎓 **Exam Tip:** **Linux and Unix** = widely used for **servers**. **Windows CE** = small devices.

[⬆ Back to Contents](#toc)

---

<a id="t-linux"></a>

## 3.5 Window on Management: The Case for Linux

**📌 Questions from slide:** Should a company choose **Linux** for major business applications? What are the **management benefits**? What **business and technology issues** must be considered?

**📖 How to answer (point-wise):**
- ✅ **Management benefits:** low or **no license cost**, reliable and **stable**, **flexible** (source code is open), good for **servers**, **less dependence** on one vendor
- ⚠️ **Business issues:** fewer ready-made business applications, **need for trained staff**, **support** may depend on third parties
- ⚠️ **Technology issues:** compatibility with existing systems, **migration effort**, hardware drivers
- **Conclusion:** Linux is a good choice for **server and cost-sensitive** needs, if the company has skilled staff.

> 📌 **Note:** Slide-e shudhu question ache. Answer ta general concept theke.

[⬆ Back to Contents](#toc)

---

<a id="t-langs"></a>

## 3.6 Application Programming Languages

| Language | Description (from slide) |
|----------|--------------------------|
| **Machine language** | **First generation; binary** |
| **Assembly language** | **Second generation; close to machine language; system software** |
| **C** | **Operating systems; application software** |
| **C++** | **Object-oriented; application software** |
| **COBOL** | **Business administration; alphanumeric processing** |
| **Visual Basic** | **Visual tool; Windows applications** |
| **FORTRAN** | **Processing numeric data; scientific and engineering programs** |
| **BASIC** | **Used for teaching** |
| **Pascal** | **Used primarily for teaching programming** |

> 🎓 **Exam Tip:** Mone rakho: **COBOL = business**, **FORTRAN = science/engineering**, **BASIC and Pascal = teaching**, **C = operating systems**, **C++ = object-oriented**, **Visual Basic = Windows apps**.

[⬆ Back to Contents](#toc)

---

<a id="t-4gl"></a>

## 3.7 Fourth-Generation Languages (4GL) and Contemporary Tools

**📌 Easy Definition:** Languages that let **end users develop applications with minimal or no help** from programmers. They are **less procedural**.

| Term | Meaning |
|------|---------|
| **Fourth-generation languages** | Enable **end users** to develop applications with **minimal or no assistance** |
| **Procedural languages** | Require a **sequence of steps** (how to do it) |
| **Nonprocedural languages** | Specify the **task**, **not the details of the sequence** (what to do) |
| **Natural languages** | **Nonprocedural languages resembling human speech** |
| **Query languages** | **Software tools to give online answers** to information requests |

| Point | Procedural | Nonprocedural |
|-------|-----------|---------------|
| Focus | **How** to do it (step by step) | **What** to do |
| Programmer work | More | Less |
| Example | COBOL, C | SQL (query language) |

> 🎓 **Exam Tip:** Procedural = **how**. Nonprocedural = **what**.

[⬆ Back to Contents](#toc)

---

<a id="t-4gl-cat"></a>

## 3.8 Categories of Fourth-Generation Languages

| Category | What It Does | Examples (slide) |
|----------|--------------|------------------|
| **PC software tools** | General-purpose packages | **WordPerfect, Microsoft Access** |
| **Query language** | **Retrieves data** stored in databases or files | **SQL** |
| **Report generator** | Retrieves data, with **more formatting control** | **Crystal Reports** |
| **Graphics language** | Retrieves data and shows in **graphics format** | **SAS Graph, Systat** |
| **Application generator** | **Preprogrammed modules** | **FOCUS, Microsoft FrontPage** |
| **Application software package** | **Commercial software** replacing the need for custom in-house software | **PeopleSoft HCM, SAP R/3** |
| **Very high-level programming language** | Generates code with **fewer instructions**; **productivity tool for programmers** | **APL, Nomad2** |

> 🎓 **Exam Tip:** 7 categories. **SQL = query language**. **SAP R/3 = application software package**.

[⬆ Back to Contents](#toc)

---

<a id="t-oop"></a>

## 3.9 Object-Oriented Programming (OOP)

**📌 Easy Definition:** Programming that **combines data and methods (procedures) into one object**.

**🔑 Key Points:**
- **Objects** are **independent, reusable building blocks**
- Based on the concepts of **class** and **inheritance** (Figure 6-9)

| Concept | Easy Meaning | Example |
|---------|--------------|---------|
| **Object** | Data + methods together | A "Car" with color (data) and drive() (method) |
| **Class** | A **template** that defines objects | "Vehicle" class |
| **Inheritance** | A **subclass gets features** of its parent class | "Car" inherits from "Vehicle" |

> 🎓 **Exam Tip:** OOP keywords: **Object, Class, Inheritance, Reusable**.

[⬆ Back to Contents](#toc)

---

<a id="t-java"></a>

## 3.10 Java

**📌 Easy Definition:** An **object-oriented, platform-independent** programming language.

**🔑 Key Points:**
- **Object-oriented**
- **Platform-independent** (runs on any OS)
- **Robust**; handles **data, graphics, video, sound**
- Can create **"applets"** (small programs often used on the Web)
- **Weakness:** Java applications tend to **run slower** than "native" programs

> 🎓 **Exam Tip:** Strength = **platform independence**. Weakness = **slower speed**.

[⬆ Back to Contents](#toc)

---

<a id="t-html"></a>

## 3.11 HTML, XML and XHTML

| Term | Full Form | Meaning |
|------|-----------|---------|
| **HTML** | Hypertext Markup Language | **Page description language** that creates **Web pages and hypermedia documents** |
| **XML** | eXtensible Markup Language | **Describes the structure of a document**; gives a **standard format for data exchange** |
| **XHTML** | Extensible HTML | **Reformulates HTML using XML document-type definitions** |

| Point | HTML | XML |
|-------|------|-----|
| Focus | **Display** of data | **Structure and meaning** of data |
| Use | Make web pages | **Exchange data** between systems |

> 🎓 **Exam Tip:** HTML = **display**. XML = **data structure and exchange**.

[⬆ Back to Contents](#toc)

---

<a id="t-productivity"></a>

## 3.12 Application Software Packages and Productivity Software

| Software | Meaning (from slide) | Example |
|----------|---------------------|---------|
| **Word processing** | **Create, format, print** documents (Figure 6-10) | MS Word |
| **Desktop publishing** | **Professional-quality documents** with more formatting and design | Brochure/magazine design |
| **Spreadsheets** | **Display data in a grid** for recalculating numerical data (Figure 6-11) | MS Excel |
| **Data management software** | **Store and manipulate data** in lists and databases (Figure 6-12) | MS Access |
| **Presentation graphics** | **Professional-quality graphics and multimedia presentations** | PowerPoint |
| **Integrated software packages and suites** | **Combine two or more applications**; easy data transfer | MS Office |
| **E-mail software** | **Computer exchange of messages** | Outlook, Gmail |
| **Web browsers** | **Access and display Web and Internet resources** | Chrome, Firefox |
| **Groupware** | **Support activities of workgroups** | Shared calendars, team collaboration tools |

> 🎓 **Exam Tip:** **Groupware = teamwork**. **Suite = many apps combined**.

[⬆ Back to Contents](#toc)

---

<a id="t-eai"></a>

## 3.13 Software for Enterprise Integration and E-Business

**📌 Easy Definition:** Software that **connects different systems** so the whole business works together.


| Term | Meaning |
|------|---------|
| **Enterprise software** | **Integrates multiple business processes** |
| **Legacy system** | A system **in place for a long time** (old but still important) |
| **Middleware** | Software that **connects two disparate (different) systems** |
| **Enterprise application integration (EAI) software** | **Middleware that creates a hub** connecting applications and application clusters (Figure 6-13: EAI vs traditional integration) |

**💡 Example:** A company's old accounting system (legacy) is connected to a new web store using middleware.

| Point | Traditional Integration | EAI Software |
|-------|------------------------|--------------|
| Connection | Each system connected **point-to-point** (many links) | All systems connect to **one central hub** |
| Cost/effort | High, complex | Lower, simpler |

> 🎓 **Exam Tip:** Legacy + Middleware + EAI = **linked concepts**. EAI = **hub**.

[⬆ Back to Contents](#toc)

---

<a id="t-webservices"></a>

## 3.14 Web Services, Web Server and Application Server

| Term | Meaning |
|------|---------|
| **Web services** | **Universal standards using Internet technology** for **exchanging data between systems** |
| **Web server** | **Manages requests for Web pages** on the computer where they are stored |
| **Application server** | **Middleware** that handles **application operations between the user and back-end business systems** |

**📖 Multitiered architecture (Figure 6-14):** **Client (browser) → Web server → Application server → Back-end systems/databases**.

### 🪟 Window on Technology: Application Integration to the Rescue

**📌 Questions from slide:** How can **EAI and Web services** provide value? What **management, organization and technology issues** should be considered?

**📖 How to answer (point-wise):**
- ✅ **Value:** connects old and new systems without rebuilding, saves cost and time, faster information flow, supports e-business
- ⚠️ **Management issues:** cost, need for clear integration plan, vendor choice
- ⚠️ **Organization issues:** staff training, changes in work processes, resistance to change
- ⚠️ **Technology issues:** compatibility with legacy systems, security, standards

> 📌 **Note:** Slide-e shudhu question ache, answer general concept.

> 🎓 **Exam Tip:** **Web server = handles web page requests**. **Application server = handles business logic**.

[⬆ Back to Contents](#toc)

---

<a id="sec-4"></a>

# 🛠️ Section 4: Managing Hardware and Software Assets

<a id="t-capacity"></a>

## 4.1 Hardware Requirements for E-Commerce: Capacity Planning and Scalability

| Term | Meaning | Example |
|------|---------|---------|
| **Capacity planning** | Process of **predicting when a hardware system becomes saturated** (full) | Predicting website overload before Eid sale |
| **Scalability** | Ability of a computer, product or system to **expand to serve more users without breaking down** | Website handles 10 times more visitors on sale day |

> 🎓 **Exam Tip:** Capacity planning = **predict**. Scalability = **grow without crashing**.

[⬆ Back to Contents](#toc)

---

<a id="t-tco"></a>

## 4.2 Total Cost of Ownership (TCO) of Technology Assets

**📌 Easy Definition:** The **full cost** of owning a technology, including **direct and indirect costs**, not only the purchase price.

**🔑 Key Points:**
- Includes **both direct and indirect costs**
- **Hardware and software acquisition = only about 20% of TCO**
- **TCO for a PC may run to three times the original purchase price**
- **Hidden costs** can make **distributed architecture more expensive than centralized mainframes**

**🔑 TCO Cost Components (9):**

| # | Component |
|---|-----------|
| 1 | **Hardware acquisition** |
| 2 | **Software acquisition** |
| 3 | **Installation** |
| 4 | **Training** |
| 5 | **Support** |
| 6 | **Maintenance** |
| 7 | **Infrastructure** |
| 8 | **Downtime** |
| 9 | **Space and energy** |

**💡 Example:** A PC costs 50,000 BDT. Over its life, with training, repair, electricity, downtime and support, the total may reach about 150,000 BDT.

> 🎓 **Exam Tip:** **20%** ar **three times** number duto must mukhosto. Memory: **H-S-I-T-S-M-I-D-S**.

[⬆ Back to Contents](#toc)

---
<a id="t-rent"></a>

## 4.3 Rent or Build Decisions: Using Technology Service Providers

**📌 Easy Definition:** Instead of buying and building everything, a firm can **rent services** from outside providers.

| Provider | Meaning (from slide) | Example |
|----------|---------------------|---------|
| **Storage service provider (SSP)** | Provides **online access to storage devices and SAN technology** | Renting online storage space |
| **Application service provider (ASP)** | **Delivers applications over networks on a subscription basis** (Figure 6-15) | Renting accounting software monthly |
| **Management service provider (MSP)** | **Manages applications, systems, security, storage, Web sites and system performance** | Outsourcing IT management |
| **Business continuity provider** | Defines **procedures for recovery from system malfunctions and disaster recovery** | Backup site for emergencies |
| **Utility computing** | Model where companies **pay only for resources used** in a specific time period | Like electricity bill, pay for what you use |

**✅ Why rent?** Lower start-up cost, less need for in-house IT staff, easy to scale.
**⚠️ Why careful?** Less control, depend on provider, security concern.

> 🎓 **Exam Tip:** ASP = **software on subscription**. Utility computing = **pay-per-use**. Model of ASP (Figure 6-15) draw korte parle bhalo.

[⬆ Back to Contents](#toc)

---

<a id="t-zurich"></a>

## 4.4 Chapter 6 Case Study: Zurich North America Hunts Down Its IT Assets

**📌 Case Questions (from slide):**
1. Evaluate Zurich North America using the **value chain** and **competitive forces models**. Why did **IT asset management** become so important?
2. Why did Zurich have problems **managing its hardware and software assets**? How **serious** were they? What **management, organization and technology factors** caused them?
3. How did Zurich **solve** its asset management problem? What **managerial and technology tools** did it use?

**📖 How to answer (general points):**
- **Q1:** Zurich is an **insurance company**, so IT supports **primary activities** (policy sales, claims) and **support activities**. Under **competitive forces**, strong IT gives an advantage against rivals, so **tracking IT assets** saves cost and avoids waste.
- **Q2:** Problems: **no clear record** of what hardware/software it owned, **decentralized buying**, **extra licenses** or **missing licenses**, higher **TCO**. Causes: *Management* (weak control and policy), *Organization* (many separate units/departments), *Technology* (no central tracking tool).
- **Q3:** Solution: **central inventory/asset tracking system**, clear **policies and processes**, **audit** of all assets, better **purchasing control**.

> 📌 **Note:** Tomar slide-e case-er text nai, shudhu 3 ta question ache, ar Q3 shesh e cut hoye gese. Upore answer gulo general concept (TCO, value chain, competitive forces) diye. Class-e case-er detail thakle seta diye replace koro.

[⬆ Back to Contents](#toc)

---

<a id="revision"></a>

# 📝 Revision Sheet (Quick Look)

### 🔑 One-Line Keywords

| Topic | Must-Remember |
|-------|---------------|
| Bit / Byte | Binary digit (0 or 1) / 8 bits |
| CPU | ALU + Control unit |
| RAM / ROM | Temporary memory / Read-only program instructions |
| RISC | Reduced instruction set, faster, for workstations |
| Parallel processing | Many CPUs, same problem, at once |
| Secondary storage | Magnetic disk, Optical disk, Magnetic tape |
| Storage networking | DAS, NAS, SAN |
| MICR | Bank cheque reading |
| RFID | Radio-frequency identification tag |
| Batch | Tape, delayed |
| Online | Disk, immediate |
| Computer types | Mainframe, Midrange (Mini, Server), PC, Workstation, Supercomputer |
| Client/server | Processing split between client and server |
| NC | Network computer, no permanent storage |
| Grid computing | Many computers, one big problem |
| System software | OS, translators, utilities |
| OS capabilities | Multiprogramming, Virtual storage, Time-sharing, Multiprocessing |
| GUI | Graphical User Interface |
| 4GL | End users build apps with little help |
| OOP | Object, Class, Inheritance |
| Java | Object-oriented, platform-independent, slower |
| HTML / XML | Display / Data structure and exchange |
| Middleware | Connects two different systems |
| EAI | Middleware hub for applications |
| Capacity planning | Predict when hardware gets saturated |
| Scalability | Grow without breaking down |
| TCO | Direct + indirect; acquisition only 20% |
| SSP / ASP / MSP | Storage / Application / Management service provider |
| Utility computing | Pay only for what you use |

### 🧠 Memory Tricks

- **ALU + CU** → CPU parts
- **R-R** → **R**AM = **R**ecent/temporary, **R**OM = **R**ead-only
- **D-N-S** → DAS, NAS, SAN
- **M-V-T-M** → Multiprogramming, Virtual storage, Time-sharing, Multiprocessing
- **O-C-I** → OOP: Object, Class, Inheritance
- **S-A-M** → Storage, Application, Management service providers


### ⚠️ Commonly Confused

- Bit ≠ Byte
- RAM ≠ ROM
- Primary storage ≠ Secondary storage
- Batch ≠ Online processing
- Sequential ≠ Parallel processing
- Time-sharing (many users) ≠ Multiprogramming (many programs) ≠ Multiprocessing (many CPUs)
- Procedural ≠ Nonprocedural languages
- HTML ≠ XML
- Web server ≠ Application server
- Capacity planning ≠ Scalability
- System software ≠ Application software

[⬆ Back to Contents](#toc)

---

<a id="questions"></a>

# ❓ Important Questions

### 📗 Short Questions

1. What is a bit? What is a byte?
2. What are the parts of the CPU?
3. Differentiate between RAM and ROM.
4. What is parallel processing?
5. What is SAN?
6. Differentiate between batch and online processing.
7. What is client/server computing?
8. What is grid computing?
9. Differentiate between system software and application software.
10. What is GUI?
11. What is a fourth-generation language?
12. What is object-oriented programming?
13. What is middleware? What is EAI?
14. What is TCO?
15. What is utility computing?

### 📘 Broad Questions

1. Describe the **hardware components** of a computer system with a diagram.
2. Explain **primary and secondary storage technologies** with examples.
3. Explain the **input and output devices** used in business.
4. Classify **computers** with their uses.
5. Explain **centralized, distributed and client/server** computing. Discuss the **centralization vs decentralization** debate.
6. Describe **types of software** and the functions of **operating systems** (multiprogramming, virtual storage, time-sharing, multiprocessing).
7. Explain **programming language generations** and **fourth-generation languages** with categories.
8. Explain **object-oriented programming** and **Java**. Compare **HTML and XML**.
9. Describe **application software packages and productivity software**.
10. What is **enterprise application integration**? Explain **middleware, web services and application servers**.
11. Explain **capacity planning, scalability and TCO**. Why is TCO higher than purchase price?
12. Explain **rent or build decisions** using technology service providers.
13. Should a company select **Linux**? Discuss the benefits and issues.
14. Discuss the **Zurich North America** case: problems and solutions in IT asset management.

[⬆ Back to Top](#top)

---

<p align="center"><b>✨ End of Chapter 6 — Best of luck for your exam! ✨</b></p>
