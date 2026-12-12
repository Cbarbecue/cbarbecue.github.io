---
layout: page
permalink: /cv/
title: cv
nav: true
nav_order: 3
description: Extended academic background, research experience, projects, technical skills, and campus engagement.
---

A condensed one-page version is available as a PDF: **[Download CV (PDF)](/assets/pdf/cv.pdf)**.

**Jump to:** [Experience](#research-and-industry-experience) · [Education](#education) · [Honors](#honors-and-fellowships) · [Projects](#selected-research-and-technical-projects) · [Technical Skills](#technical-skills) · [Engagement](#governance-inclusion-and-outreach) · [Languages & Interests](#languages-and-interests)

---

### Profile

I am a double master's student in **Quantum Engineering and Physics** in Strasbourg (Télécom Physique Strasbourg & University of Strasbourg), specializing in **levitated optomechanics** and **quantum sensing**. My work spans the full experimental and modeling stack—from optical bench alignment, AOM modulation, and low-latency FPGA feedback control to single-photon detection and statistical physics simulations.

* **Email:** [corentin.berhault@etu.unistra.fr](mailto:corentin.berhault@etu.unistra.fr)
* **LinkedIn:** [linkedin.com/in/corentin-berhault](https://www.linkedin.com/in/corentin-berhault)
* **Location:** Strasbourg, France

---

### Research and Industry Experience

#### Graduate Researcher in Levitated Optomechanics
**ISIS (*Institut de Science et d'Ingénierie Supramoléculaires*), [LIMACS](https://nano.isis.unistra.fr/) Team (CESQ–ISIS)** · Strasbourg, France  
*September 2026 – Present*

Leading and managing an independent experimental research project in levitated optomechanics and non-equilibrium thermodynamics across the full experimental lifecycle—from optical bench engineering and FPGA firmware to automated data acquisition and physical modeling.

* **Non-Equilibrium Optomechanics & *Mutual Linearity*:** Investigating non-equilibrium dynamics, nonreciprocal coupling, and mutual linearity in optically trapped nanoparticles. Modeling Langevin dynamics, estimating optical trap stiffness, and testing thermodynamic relations and bounds against experimental measurements.
* **FPGA & Real-Time Feedback Control:** Developing custom low-latency firmware for **Red Pitaya** boards using **Vivado** and **SystemVerilog (`.sv`)** to perform high-speed signal processing and closed-loop feedback control.
* **Optical Engineering, Detection & Laser Cooling:** Designing, aligning, and optimizing optical trapping and interferometric detection setups (heterodyne and homodyne position detection), including **AOM (Acousto-Optic Modulator) driving** and precision beam control. Implementing experimental protocols for Anti-Stokes laser cooling and ratiometric thermometry of up-converting nanoparticles (UCNPs — YLF:Er,Yb).
* **Data Acquisition & Project Ownership:** Building end-to-end software pipelines for automated instrument control, high-frequency data acquisition, and statistical analysis, while managing the project roadmap and collaborating with PhD researchers, postdocs, and professors to validate physical models.

#### Quantum Engineering & Sensing Intern
**QT Sense** · Groningen, Netherlands  
*May 2026 – August 2026*

Dual-focus R&D internship combining nanoscale quantum sensing physics with high-precision thermal hardware engineering for biological and chemical sensing environments.

* **All-Optical & Bimodal Quantum Thermometry:** Investigated an all-optical thermometry method based on the **Debye–Waller Factor (DWF)** and evaluated its integration into an existing **<i>T</i><sub>1</sub> relaxometry** platform to enable simultaneous thermal and magnetic noise characterization. Designed a dual-channel optical protocol to algorithmically separate electromagnetic charge-state artifacts from genuine intracellular thermal signals.
* **Computational Nanophysics:** Developed a **Core-Shell Elastic Network Model (ENM)** and **Monte Carlo** statistical simulations in Python to analyze phonon dispersion and particle-to-particle material variability in 70 nm fluorescent nanodiamonds.
* **Thermal Hardware Engineering:** Developed the thermal design of a micro-well plate incubator tailored to strict quantum sensing constraints, ensuring high thermal stability for biological and chemical samples throughout sensing cycles.

#### R&D Intern
**UBERTONE** · Schiltigheim, France  
*June 2025 – July 2025*

* Contributed to the production, testing, and quality control of ultrasonic Doppler velocimetry instruments used for fluid flow measurement.

---

### Education

#### MSc in Physics — Quantum Technologies European Program (QTEP)
**Université de Strasbourg · ITI QMat Interdisciplinary Graduate School** · Strasbourg, France  
*2026 – 2027*

* **Fellowship:** Admitted into the QMat Interdisciplinary Graduate School as an M2 student and awarded the merit-based **Q-Master Fellowship** (co-funded by ITI QMat, QuantEdu, and the European DigiQ / Digital Europe initiatives).
* **Curriculum & Training:** Multidisciplinary training bridging fundamental and applied quantum sciences (physics, chemistry, mathematics), materials science, nanotechnology, and numerical modeling, with hands-on access to cleanrooms, optical and electron microscopy, and specialized quantum physics laboratories.

#### MSc in Engineering (*Diplôme d'Ingénieur*) — Quantum Science & Technologies Track
**Télécom Physique Strasbourg** · Strasbourg, France  
*2024 – 2027*

* **Academic Standing:** Ranked **1st** in the Quantum Science & Technologies track (Spring semester 2026).
* **Physics Coursework:** Advanced Quantum Mechanics, Quantum Information & Sensing, Statistical Physics, Light–Matter Interaction, Analytical Physics.
* **Engineering Coursework:** Probability & Stochastic Processes, Signal Analysis, Thermodynamics, Control Theory, Electronics.

#### Preparatory Classes for *Grandes Écoles* (CPGE, MPSI–MP)
**Lycée Alain-Fournier** · Bourges, France  
*2022 – 2024*

* Intensive two-year undergraduate curriculum in advanced mathematics and physics preparing for France's national engineering entrance examinations (*concours*).

---

### Honors and Fellowships

* **Q-Master Excellence Fellowship** *(June 2026 – Present)* — Merit-based scholarship co-funded by ITI QMat, QuantEdu, and the European DigiQ initiative, Université de Strasbourg.
* **1st Rank, Quantum Science & Technologies Track** *(Spring 2026)* — Télécom Physique Strasbourg.

---

### Selected Research and Technical Projects

#### Quantum Key Distribution & Entangled Photons *(Guided Research Project)*
**IPCMS (*Institut de Physique et Chimie des Matériaux de Strasbourg*)** · *April 2026*

One-week experimental project bridging quantum cryptographic protocol logic with physical single-photon hardware.

* **BB84 Protocol Implementation:** Physically simulated the BB84 protocol using a Thorlabs demonstration kit, transmitting polarization-encoded classical light pulses to generate a symmetric key and detecting an eavesdropper via the induced **Quantum Bit Error Rate (QBER)**.
* **Genuine Single-Photon Generation:** Addressed classical laser vulnerabilities such as Photon-Number-Splitting (PNS) attacks by generating entangled photon pairs via **Spontaneous Parametric Down-Conversion (SPDC)** in a nonlinear crystal.
* **SPAD Characterization:** Characterized **Single-Photon Avalanche Diodes (SPADs)** operating in Geiger mode, analyzing the Poissonian statistics of detection events to map the thermal dark-count noise floor required for secure telecom-wavelength communication.

#### 3D Quantum Mechanics Educational Tool: Hydrogen Wavefunctions
**Personal / Academic Project** · *February 2026 – March 2026*

* Built an interactive Python-based 3D visualization tool to help physics students develop geometric intuition for atomic orbitals and hydrogen wavefunctions.
* Went beyond static probability clouds by implementing **Bohmian mechanics (pilot-wave theory)** to compute and visualize electron probability flows and trajectories inside quantum states.

#### 2D Flow Simulation around Simple Profiles
**Engineering Project** · *March 2025*

* Modeled 2D fluid dynamics and fluid–structure interactions around simple profiles using numerical flow simulations, exploring design trade-offs in aeronautics and civil engineering applications.

---

### Technical Skills

* **Experimental Optics & Hardware:** Optical bench design & alignment, optical tweezers, interferometric detection (heterodyne & homodyne), AOM driving & beam modulation, laser operation, optomechanical systems, Geiger-mode SPADs, thermal hardware design, micro-soldering, electrical testing, PCB fabrication.
* **FPGA, Embedded & Control:** FPGA development, SystemVerilog (`.sv`), Vivado, Red Pitaya, real-time low-latency feedback loops, state-space modeling, LabVIEW, Simulink (MATLAB).
* **Programming, Simulation & Modeling:** Python *(proficient)*; C, C++, MATLAB *(advanced)*; Langevin dynamics, Elastic Network Models (ENM), Monte Carlo simulations, COMSOL Multiphysics, BARAMFlow, AutoCAD.

---

### Governance, Inclusion, and Outreach

* **Student Union Secretary & Board Representative** *(Télécom Physique Strasbourg)* — Managed internal union operations, team coordination, and campus life logistics, and represented student perspectives on the institutional board.
* **Trained Representative against SGBV** — Trained peer representative on preventing and addressing sexual and gender-based violence.
* **STEM Diversity Mentor** — Mentored young women across two editions of *Robotech Girl's Day* to promote representation in engineering and robotics.

---

### Languages and Interests

* **Languages:** French *(native)*, English *(fluent)*, German *(intermediate)*.
* **Outside the Lab:** Cycling, multi-instrumentalist, photography.
