# 🏥 DMV Unit VI: Medical Images, Data Reconstruction & Case Study Tools — Complete Answers

> **Subject:** Data Modeling & Visualization (417522)
> **Unit VI Syllabus:** Reconstruction, Visualization and Analysis of Medical Images — PET Images, Ultrasound Images, Magnetic Resonance Images, Conclusion and Discussion | Case Study: ER/Studio, Erwin Data Modeler, DbSchema Pro, Archi, SQL Database Modeler, LucidChart, Pgmodeler
> **Total questions covered:** All questions from Nov 2023, Nov 2024, Nov 2025, May 2026

---

## Subtopic 1: Data Reconstruction

### Q1. "Discuss Data Reconstruction and its types in data modeling and visualization." *(Nov 2023 — 7 marks, Nov 2025 — 6 marks)*

**Data Reconstruction** is the process of rebuilding, recovering, or recreating data from incomplete, corrupted, or transformed data sources. In the context of data modeling and visualization, it refers to techniques used to reconstruct meaningful representations (especially images and 3D models) from raw sensor data, projections, or partial observations.

#### Definition
Data reconstruction transforms raw acquired signals (e.g., X-ray projections, MRI frequency data, PET coincidence events) into usable images, models, or datasets that can be visualized and analyzed.

#### Why Data Reconstruction is Needed
1. Medical imaging devices don't directly capture images — they capture raw signals that must be mathematically reconstructed
2. Data may be incomplete, noisy, or corrupted during collection
3. Higher-dimensional structures must be built from lower-dimensional measurements
4. Data from multiple sources must be fused into a coherent whole

#### Types of Data Reconstruction

**1. Analytical Reconstruction**
- Uses mathematical formulas to directly compute the image from raw data
- Based on the **Fourier Slice Theorem** — connects projections to the frequency domain of the image
- **Filtered Back Projection (FBP)** is the most common analytical method

```
Projections → Apply Filter (Ramp filter) → Back-Project → Reconstructed Image
```

- **Advantages:** Fast, well-understood mathematically, deterministic
- **Disadvantages:** Sensitive to noise, requires complete data, streak artifacts
- **Used in:** CT scans, PET imaging

**2. Iterative Reconstruction**
- Uses repeated cycles of forward projection, comparison, and correction to converge on the best image
- Starts with an initial estimate and improves it iteratively

```
Initial Guess → Forward Project → Compare with Measured Data → 
Update Image → Repeat until convergence
```

- Common algorithms:
  - **ART** (Algebraic Reconstruction Technique)
  - **SIRT** (Simultaneous Iterative Reconstruction Technique)
  - **MLEM** (Maximum Likelihood Expectation Maximization)
  - **OSEM** (Ordered Subsets Expectation Maximization)

- **Advantages:** Better image quality, handles noise well, works with incomplete data
- **Disadvantages:** Computationally expensive, slower than analytical methods

**3. Statistical Reconstruction**
- Models the data acquisition process statistically (accounting for Poisson noise in photon counting)
- Maximizes the likelihood of observed data given the reconstructed image
- Incorporates prior knowledge (Bayesian methods)
- **Used in:** Low-dose CT, PET with limited counts

**4. Transform-Based Reconstruction**
- Uses mathematical transforms to convert data between domains
- **Fourier Transform:** Time/spatial domain ↔ Frequency domain (MRI)
- **Radon Transform:** Image ↔ Sinogram (CT)
- **Wavelet Transform:** Multi-resolution analysis
- Essential for MRI where data is collected in k-space (frequency domain)

**5. Model-Based Reconstruction**
- Incorporates a physical model of the imaging system
- Accounts for scanner geometry, detector response, scatter, attenuation
- Produces most accurate results but requires detailed system knowledge
- **Used in:** Advanced PET/SPECT, cone-beam CT

#### Comparison of Reconstruction Types

| Type | Speed | Quality | Noise Handling | Complexity |
|------|-------|---------|----------------|------------|
| **Analytical (FBP)** | Very fast | Good | Poor | Low |
| **Iterative (MLEM/OSEM)** | Slow | Very good | Good | High |
| **Statistical** | Slow | Excellent | Excellent | Very high |
| **Transform-based** | Fast | Good | Moderate | Moderate |
| **Model-based** | Very slow | Excellent | Excellent | Very high |

#### Application in Data Modeling & Visualization
- **Medical Imaging:** CT, MRI, PET image reconstruction from raw scanner data
- **3D Modeling:** Point cloud → 3D surface reconstruction
- **Data Recovery:** Rebuilding databases from backups or logs
- **Remote Sensing:** Satellite image reconstruction from radar/spectral data
- **Archaeology:** Reconstructing artifacts from fragments

---

### Q2. "Explain the various data reconstruction techniques used to assist data modeling and visualization." *(Nov 2024 — 9 marks, May 2026 — 8 marks)*

#### Data Reconstruction Techniques — Detailed

Data reconstruction techniques are mathematical and computational methods used to rebuild complete, accurate representations of data from raw measurements, projections, or incomplete observations. These techniques are fundamental to medical imaging, scientific visualization, and data modeling.

#### Technique 1: Filtered Back Projection (FBP)

**Concept:** Each projection (e.g., X-ray through the body at a specific angle) is "smeared back" across the image space, and a filter removes the blurring.

**Steps:**
1. Acquire projections at multiple angles (0°–180°)
2. Apply a ramp filter to each projection in the frequency domain
3. Back-project each filtered projection across the image grid
4. Sum all back-projections to get the final image

```
Step 1: Projections at θ = 0°, 1°, 2°, ..., 179°
Step 2: Apply ramp filter → Remove blurring
Step 3: Back-project each filtered projection
Step 4: Sum → Reconstructed cross-sectional image
```

**Application:** Standard CT reconstruction, traditional PET

#### Technique 2: Algebraic Reconstruction Technique (ART)

**Concept:** Treats reconstruction as solving a system of linear equations. Each ray through the object provides one equation.

**Steps:**
1. Model the image as a grid of unknown pixel values
2. Each measured projection = sum of pixel values along that ray
3. Solve the system iteratively (too many unknowns for direct solution)
4. Update pixel values one ray at a time

**Application:** Limited-angle CT, electron tomography

#### Technique 3: Maximum Likelihood Expectation Maximization (MLEM)

**Concept:** Finds the image most likely to have produced the observed measurements, assuming Poisson noise statistics.

**Steps (EM Algorithm):**
1. **E-step (Expectation):** Forward-project the current image estimate to predict what the detectors would measure
2. **M-step (Maximization):** Compare predicted vs. actual measurements; compute correction ratios
3. Multiply current image by the correction factors
4. Repeat until convergence

**Application:** PET reconstruction (gold standard), SPECT, low-count imaging

#### Technique 4: Fourier Reconstruction

**Concept:** Exploits the relationship between spatial data and its frequency representation via the Fourier Transform.

**Steps:**
1. Collect data in the frequency domain (k-space in MRI)
2. Apply Inverse Fourier Transform to convert to spatial domain
3. Post-process (magnitude calculation, phase correction)

**Application:** MRI reconstruction (primary method), spectroscopy

#### Technique 5: Compressed Sensing Reconstruction

**Concept:** Recovers complete images from far fewer measurements than traditionally required, using sparsity constraints.

**Steps:**
1. Acquire under-sampled data (fewer measurements than Nyquist rate)
2. Exploit the fact that most images are sparse in some transform domain (e.g., wavelet)
3. Solve an optimization problem minimizing sparsity while matching measured data
4. Reconstruct the full image from limited data

**Application:** Fast MRI (reduce scan time), dynamic cardiac imaging, real-time imaging

#### Technique 6: Deep Learning Reconstruction

**Concept:** Uses trained neural networks to learn the mapping from raw/degraded data to high-quality images.

**Methods:**
- **U-Net:** Encoder-decoder architecture for image-to-image translation
- **GAN-based:** Generate realistic reconstructions
- **Unrolled networks:** Combine iterative algorithms with learned parameters

**Application:** Noise reduction in low-dose CT, super-resolution MRI, artifact removal

#### Summary Table of All Techniques

| Technique | Principle | Speed | Quality | Main Application |
|-----------|-----------|-------|---------|------------------|
| **FBP** | Filter + back-project | ⚡ Fast | Good | CT |
| **ART** | Algebraic equations | 🐢 Slow | Good | Limited-angle CT |
| **MLEM/OSEM** | Statistical likelihood | 🐢 Slow | Very good | PET, SPECT |
| **Fourier** | Frequency ↔ spatial | ⚡ Fast | Good | MRI |
| **Compressed Sensing** | Sparse optimization | Moderate | Very good | Fast MRI |
| **Deep Learning** | Neural networks | ⚡ Fast (inference) | Excellent | All modalities |

---

## Subtopic 2: PET Images

### Q1. "Write a short note on PET Images." *(Nov 2023 — 7 marks, Nov 2025 — 8 marks)*

### Q2. "Explain PET Images and its applications in data modeling and visualization." *(Nov 2024 — 9 marks)*

### Q3. "What are PET images? Explain the process of PET image formation." *(May 2026 — 9 marks)*

> [!IMPORTANT]
> PET Images appeared in ALL 4 papers — highest priority topic in Unit VI.

#### What is PET?

**PET (Positron Emission Tomography)** is a nuclear medicine imaging technique that produces 3D images of functional processes in the body. Unlike CT or MRI which show anatomy (structure), PET shows **metabolism and function** — how organs and tissues are working.

#### Principle of PET

PET imaging is based on detecting pairs of **gamma rays** emitted indirectly by a **positron-emitting radiotracer** (radioactive substance) introduced into the body.

#### Process of PET Image Formation

**Step 1: Radiotracer Injection**
- A biologically active molecule (e.g., glucose) is labeled with a positron-emitting radioisotope
- Most common tracer: **¹⁸F-FDG** (Fluorodeoxyglucose) — a glucose analogue
- Injected intravenously into the patient
- Wait 30–60 minutes for distribution

**Step 2: Positron Emission**
- The radioactive atom in the tracer undergoes **beta-plus decay**, emitting a positron (e⁺)
- The positron travels a short distance (1–2 mm) in tissue

**Step 3: Annihilation**
- The positron collides with an electron (e⁻) in nearby tissue
- Both particles are annihilated, producing **two gamma photons** (511 keV each)
- These photons travel in **exactly opposite directions** (180° apart)

```
Radiotracer → Positron emission → e⁺ + e⁻ → Annihilation
           → Two 511 keV gamma photons at 180°
```

**Step 4: Coincidence Detection**
- A ring of **scintillation detectors** surrounds the patient
- When two detectors on opposite sides register gamma photons within a narrow time window (~10 ns), it's recorded as a **coincidence event**
- The annihilation occurred somewhere along the **line of response (LOR)** connecting the two detectors

```
         Detector A
            ↑
    γ ←── ★ ──→ γ    (★ = annihilation point)
            ↓
         Detector B
```

**Step 5: Data Collection (Sinogram)**
- Millions of coincidence events are collected from all detector pairs
- Data is organized into a **sinogram** (angle vs. detector position)

**Step 6: Image Reconstruction**
- Mathematical algorithms (FBP, OSEM, MLEM) reconstruct a 3D image from the sinogram
- Corrections applied for:
  - **Attenuation** (gamma ray absorption by body tissue)
  - **Scatter** (photons changing direction)
  - **Random coincidences** (unrelated photons detected together)
  - **Dead time** (detector recovery time)

**Step 7: Image Display and Analysis**
- Reconstructed image shows the spatial distribution of the radiotracer
- Bright areas = high tracer uptake = high metabolic activity
- Displayed as color-coded cross-sectional slices (axial, coronal, sagittal)

#### PET Image Formation Diagram

```
   Patient injected        Positron emitted        Annihilation
   with ¹⁸F-FDG     →     from radiotracer   →    e⁺ + e⁻
                                                       ↓
                                              Two 511 keV γ rays
                                              (opposite directions)
                                                       ↓
                                              Coincidence detection
                                              by detector ring
                                                       ↓
                                              Millions of LORs
                                              collected
                                                       ↓
                                              Image reconstruction
                                              (OSEM / FBP)
                                                       ↓
                                              3D functional image
                                              (metabolic activity map)
```

#### Common PET Radioisotopes

| Isotope | Half-life | Application |
|---------|-----------|-------------|
| ¹⁸F (Fluorine-18) | 110 min | FDG for cancer, brain, heart |
| ¹¹C (Carbon-11) | 20 min | Neurological studies |
| ¹³N (Nitrogen-13) | 10 min | Cardiac perfusion |
| ¹⁵O (Oxygen-15) | 2 min | Blood flow studies |
| ⁶⁸Ga (Gallium-68) | 68 min | Neuroendocrine tumors |

#### Applications of PET in Data Modeling & Visualization

**1. Cancer Detection and Staging:**
- Cancer cells consume more glucose → higher FDG uptake → bright spots on PET
- Used for detecting tumors, checking if cancer has spread (metastasis), and monitoring treatment response

**2. Cardiology:**
- Assess myocardial viability — distinguish dead tissue from hibernating (recoverable) tissue
- Evaluate blood flow to the heart muscle

**3. Neurology:**
- Diagnose Alzheimer's disease (reduced brain metabolism)
- Locate seizure focus in epilepsy
- Study brain function and neurotransmitter systems

**4. Treatment Monitoring:**
- Compare PET scans before and after chemotherapy/radiation
- Quantify changes in metabolic activity

**5. Research:**
- Drug development — track where drugs go in the body
- Study metabolic pathways
- Neuroscience research — brain activation studies

**6. Data Visualization Aspects:**
- **Color mapping:** Metabolic activity mapped to color scale (hot colors = high activity)
- **Fusion imaging:** PET overlaid on CT/MRI for anatomical reference (PET/CT, PET/MRI)
- **3D rendering:** Volume rendering of tracer distribution
- **Quantitative analysis:** SUV (Standardized Uptake Value) calculation for objective comparison

#### Advantages and Limitations

| Advantages | Limitations |
|------------|------------|
| Shows function, not just structure | Radiation exposure to patient |
| Detects disease early (before structural changes) | Expensive equipment and tracers |
| Whole-body scanning possible | Limited spatial resolution (~4-5 mm) |
| Quantitative measurements (SUV) | Short half-life requires nearby cyclotron |
| Can monitor treatment response | Long scan time (20-40 minutes) |

---

## Subtopic 3: Ultrasound Images

### Q1. "Explain ultrasound images and its applications in data modeling and visualization." *(Nov 2023 — 6 marks, Nov 2025 — 5 marks)*

### Q2. "Write a short note on Ultrasound Images." *(Nov 2024 — 9 marks)*

#### What is Ultrasound Imaging?

**Ultrasound imaging** (also called **sonography** or **ultrasonography**) is a medical imaging technique that uses high-frequency sound waves (1–20 MHz) to create real-time images of internal body structures. It works on the principle of **echo detection** — sound waves are sent into the body, and the echoes reflected from tissue boundaries are used to form images.

#### Principle of Ultrasound

```
Transducer emits sound pulse → Pulse travels into body → 
Hits tissue boundary → Part reflects back (echo) → 
Transducer detects echo → Time delay = depth → 
Echo strength = tissue type → Image formed
```

**Key Physics:**
- **Frequency:** 1–20 MHz (higher = better resolution but less penetration)
- **Speed of sound in tissue:** ~1540 m/s (assumed constant)
- **Depth calculation:** Depth = (Speed × Time) / 2
- **Reflection** occurs at boundaries between tissues with different acoustic impedance (density × speed of sound)

#### How Ultrasound Images are Formed

**Step 1:** A **transducer** (probe) containing piezoelectric crystals is placed on the skin with coupling gel

**Step 2:** The transducer emits short pulses of high-frequency sound waves into the body

**Step 3:** Sound waves travel through soft tissue and reflect at boundaries (e.g., organ surfaces, fluid-tissue interfaces)

**Step 4:** Reflected echoes return to the transducer and are converted to electrical signals

**Step 5:** The system measures:
- **Time delay** → determines depth of the reflecting structure
- **Echo amplitude** → determines brightness (strong echo = bright, weak = dark)
- **Direction** → determines lateral position

**Step 6:** A 2D image is built line by line as the transducer sweeps across the area

#### Modes of Ultrasound

| Mode | Description | Display | Application |
|------|-------------|---------|-------------|
| **A-mode** (Amplitude) | Single beam; amplitude vs. depth | 1D graph | Eye measurements |
| **B-mode** (Brightness) | 2D cross-section; brightness = echo strength | 2D grayscale image | Most common — organs, fetus |
| **M-mode** (Motion) | Single beam over time; shows motion | Time vs. depth | Heart valve movement |
| **Doppler** | Detects blood flow; frequency shift | Color overlay | Blood vessels, heart |
| **3D/4D** | Volume acquisition; 4D = real-time 3D | 3D rendered image | Fetal imaging |

#### Applications in Data Modeling & Visualization

**1. Obstetrics (Pregnancy):**
- Fetal development monitoring
- Gestational age estimation
- Detecting abnormalities
- 3D/4D fetal visualization

**2. Cardiology (Echocardiography):**
- Heart chamber size and function
- Valve movement (M-mode)
- Blood flow patterns (Doppler)
- Ejection fraction calculation

**3. Abdominal Imaging:**
- Liver, kidney, gallbladder, pancreas
- Detecting tumors, cysts, stones
- Guiding needle biopsies

**4. Musculoskeletal:**
- Tendon and ligament injuries
- Joint inflammation
- Muscle tears

**5. Vascular:**
- Carotid artery stenosis (Doppler)
- Deep vein thrombosis (DVT)
- Peripheral artery disease

**6. Data Visualization Aspects:**
- **Real-time imaging** — unique among imaging modalities (30+ frames/sec)
- **B-mode grayscale** — most common visualization mode
- **Color Doppler** — velocity mapped to color (red = toward, blue = away)
- **3D volume rendering** — surface and volume renderings from 3D data
- **Quantitative measurements** — distances, areas, volumes from images

#### Advantages and Limitations

| Advantages | Limitations |
|------------|------------|
| No ionizing radiation (safe) | Cannot penetrate bone or air (lungs) |
| Real-time imaging | Operator-dependent quality |
| Portable and inexpensive | Limited field of view |
| Non-invasive | Lower resolution than CT/MRI |
| Excellent for soft tissue | Cannot image deep structures well |
| Safe during pregnancy | Image quality affected by obesity |
| Can guide procedures (biopsies) | Artifacts (shadowing, reverberation) |

---

## Subtopic 4: Magnetic Resonance Images (MRI)

### Q1. "Write a short note on Magnetic Resonance Images." *(Nov 2023 — 7 marks, Nov 2024 — 9 marks, Nov 2025 — 8 marks)*

> [!IMPORTANT]
> MRI appeared in 3 out of 4 papers — high priority topic.

#### What is MRI?

**Magnetic Resonance Imaging (MRI)** is a medical imaging technique that uses strong magnetic fields, radio waves, and gradient fields to generate detailed images of organs and tissues. MRI provides excellent soft tissue contrast without using ionizing radiation.

#### Principle of MRI

MRI is based on the principle of **Nuclear Magnetic Resonance (NMR)** — the behavior of hydrogen nuclei (protons) in a magnetic field.

**Key Physics:**
1. **Hydrogen atoms** are abundant in the body (water, fat)
2. Each hydrogen proton has a **magnetic moment** (spins like a tiny magnet)
3. Normally, proton spins are randomly oriented → no net magnetization

#### How MRI Works — Step by Step

**Step 1: Alignment**
- Patient is placed in a strong **static magnetic field** (B₀) — typically 1.5T or 3T
- Hydrogen protons align parallel or anti-parallel to B₀
- Slight excess of parallel protons → net **longitudinal magnetization** (M₀)

**Step 2: Excitation**
- A **radiofrequency (RF) pulse** at the **Larmor frequency** is applied
- Larmor frequency: $f = \gamma \times B_0$ (where γ = 42.58 MHz/T for hydrogen)
- Protons absorb energy and **tip away** from alignment → magnetization rotates into the **transverse plane**

**Step 3: Relaxation and Signal**
- When RF pulse stops, protons **relax** back to equilibrium
- During relaxation, they emit RF signals detected by **receiver coils**
- Two relaxation processes occur simultaneously:

| Process | Description | Time Constant |
|---------|-------------|---------------|
| **T1 relaxation** (Longitudinal) | Recovery of longitudinal magnetization | T1 (varies by tissue) |
| **T2 relaxation** (Transverse) | Decay of transverse magnetization | T2 (varies by tissue) |

**Step 4: Spatial Encoding**
- **Gradient coils** create spatial variations in the magnetic field
- Three gradients (x, y, z) encode spatial information:
  - **Slice selection gradient** — selects which slice to image
  - **Phase encoding gradient** — encodes position in one direction
  - **Frequency encoding gradient** — encodes position in perpendicular direction
- Each location has a unique combination of frequency and phase

**Step 5: Data Collection (k-space)**
- Signals are collected in the **frequency domain** (k-space)
- k-space is a 2D matrix of complex numbers
- Center of k-space = contrast/signal level
- Periphery of k-space = edges/details

**Step 6: Image Reconstruction**
- **Inverse Fourier Transform** converts k-space data to spatial domain image
- Result: Cross-sectional image with different tissues shown as different intensities

#### MRI Image Contrasts

| Weighting | Bright (High Signal) | Dark (Low Signal) | Clinical Use |
|-----------|---------------------|-------------------|--------------|
| **T1-weighted** | Fat, gadolinium | Water, CSF | Anatomy, post-contrast |
| **T2-weighted** | Water, CSF, edema | Fat, cortical bone | Pathology, edema |
| **PD-weighted** | High proton density | Low proton density | Joint imaging |
| **FLAIR** | Edema/lesions | CSF suppressed | Brain lesions |
| **DWI** | Restricted diffusion | Free diffusion | Stroke (acute) |

#### Diagram — MRI Process

```
Strong Magnet (B₀)         RF Pulse              Relaxation
   ↓                         ↓                      ↓
Protons align     →    Protons excited     →    Signal emitted
(net magnetization)    (tip to transverse)      (T1 & T2 decay)
                                                     ↓
                                              Gradients encode
                                              spatial location
                                                     ↓
                                              k-space data collected
                                                     ↓
                                              Inverse FFT
                                                     ↓
                                              MRI Image
```

#### Applications

**1. Neuroimaging:**
- Brain tumors, strokes, multiple sclerosis
- Functional MRI (fMRI) — brain activity mapping

**2. Musculoskeletal:**
- Ligament/tendon tears (ACL, meniscus)
- Joint pathology, bone marrow edema

**3. Cardiac:**
- Heart structure and function
- Myocardial viability, congenital defects

**4. Abdominal:**
- Liver lesions, kidney masses
- MRCP (bile duct imaging)

**5. Spine:**
- Disc herniation, spinal cord compression
- Spinal tumors

**6. Data Visualization Aspects:**
- **Multi-planar viewing:** Axial, sagittal, coronal slices
- **3D volume rendering:** Surface and volume reconstructions
- **Diffusion tensor imaging (DTI):** Visualize white matter tracts (tractography)
- **fMRI activation maps:** Color-coded brain activity overlaid on anatomy

#### Advantages and Limitations

| Advantages | Limitations |
|------------|------------|
| No ionizing radiation | Expensive (equipment + maintenance) |
| Excellent soft tissue contrast | Long scan times (20-60 min) |
| Multi-planar imaging | Claustrophobic for patients |
| Can image in any plane | Cannot image patients with certain implants |
| Functional imaging (fMRI) | Loud noise during scanning |
| No bone artifacts | Motion artifacts (patient must be still) |
| Multiple contrast mechanisms | Not suitable for emergencies (slow) |

---

## Subtopic 5: ER/Studio

### Q1. "Explain ER/Studio with its applications." *(Nov 2023 — 6 marks, Nov 2024 — 9 marks)*

### Q2. "Write a short note on ER/Studio." *(May 2026 — 8 marks)*

> [!IMPORTANT]
> ER/Studio appeared in ALL 4 papers — highest priority tool topic.

#### What is ER/Studio?

**ER/Studio** (by IDERA, formerly Embarcadero) is a professional **data modeling and database design tool** used to create, manage, and document database architectures. It provides visual modeling capabilities for designing logical and physical data models for enterprise databases.

#### Key Features of ER/Studio

**1. Data Modeling:**
- **Logical Data Model:** Technology-independent, business-focused model showing entities, attributes, relationships without database-specific details
- **Physical Data Model:** Database-specific model with tables, columns, indexes, constraints, data types mapped to a target DBMS (Oracle, SQL Server, MySQL, PostgreSQL)
- **Automatic conversion** from logical to physical model

**2. Forward and Reverse Engineering:**
- **Forward Engineering:** Generate DDL (Data Definition Language) scripts from the model → create database
- **Reverse Engineering:** Connect to an existing database → automatically generate the data model
- Supports schema comparison and synchronization

**3. Visual ER Diagram Editor:**
- Drag-and-drop entity creation
- Visual relationship drawing (1:1, 1:N, M:N)
- Color-coded entities by subject area
- Automatic layout and alignment
- Zoom, pan, and navigation for large models

**4. Data Dictionary / Documentation:**
- Maintains metadata for every entity, attribute, and relationship
- Business definitions, data types, constraints, default values
- Auto-generate HTML or PDF documentation
- Glossary management for consistent naming

**5. Collaboration and Version Control:**
- **Repository (Team Server):** Centralized storage for shared models
- Check-in/check-out workflow for concurrent editing
- Version history and change tracking
- Role-based access control

**6. Data Lineage and Impact Analysis:**
- Track where data comes from and where it flows
- Analyze the impact of proposed changes before implementing
- Understand dependencies between tables, views, and procedures

**7. Multi-Platform Support:**
- Supports 30+ database platforms:
  - Oracle, SQL Server, MySQL, PostgreSQL
  - DB2, Teradata, MongoDB, Snowflake
  - Azure SQL, Amazon Redshift
- Model once → deploy to multiple platforms

**8. Naming Standards and Validation:**
- Enforce naming conventions across the organization
- Validate models against best practices
- Domain management (reusable data types)
- Automated quality checks

#### Architecture of ER/Studio

```
┌────────────────────────────────────────────┐
│              ER/Studio Desktop              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐ │
│  │ Logical   │  │ Physical │  │ Diagram  │ │
│  │ Model     │→ │ Model    │→ │ Editor   │ │
│  └──────────┘  └──────────┘  └──────────┘ │
│        ↕              ↕                     │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐ │
│  │ Data      │  │ Forward/ │  │ Report   │ │
│  │ Dictionary│  │ Reverse  │  │ Generator│ │
│  │           │  │ Engineer │  │          │ │
│  └──────────┘  └──────────┘  └──────────┘ │
│        ↕                                    │
│  ┌──────────────────────────┐              │
│  │  Team Server (Repository) │              │
│  │  Version Control + Collab │              │
│  └──────────────────────────┘              │
└────────────────────────────────────────────┘
              ↕              ↕
         Database 1     Database 2
         (Oracle)       (SQL Server)
```

#### Applications of ER/Studio

**1. Enterprise Database Design:**
- Design and maintain large-scale enterprise databases
- Model complex schemas with hundreds of entities
- Standardize data models across the organization

**2. Data Warehouse Modeling:**
- Design star and snowflake schemas for data warehouses
- Dimensional modeling (fact tables, dimension tables)
- ETL (Extract-Transform-Load) design support

**3. Database Migration:**
- Reverse-engineer existing database → modify model → forward-engineer to new platform
- Cross-platform migration (e.g., Oracle to PostgreSQL)

**4. Medical Data Modeling:**
- Design healthcare databases (patient records, lab results, imaging data)
- Model HL7/FHIR data structures
- Ensure HIPAA compliance through proper data organization

**5. Regulatory Compliance:**
- Document data models for auditing (SOX, GDPR, HIPAA)
- Track data lineage for regulatory requirements
- Maintain complete data dictionaries

**6. Collaboration in Teams:**
- Multiple DBAs and architects working on the same model
- Merge changes, resolve conflicts
- Maintain consistent standards across team

**7. Legacy System Understanding:**
- Reverse-engineer undocumented legacy databases
- Create visual documentation for knowledge transfer
- Plan modernization efforts

#### Advantages of ER/Studio

| Advantage | Description |
|-----------|-------------|
| **Visual modeling** | Intuitive drag-and-drop interface |
| **Multi-DBMS** | Supports 30+ database platforms |
| **Collaboration** | Team Server for shared models |
| **Documentation** | Auto-generate comprehensive reports |
| **Standards** | Enforce naming conventions and quality |
| **Bidirectional** | Forward and reverse engineering |
| **Impact analysis** | Understand change consequences |
| **Scalable** | Handles enterprise-scale models |

---

### Q3. "How can tools like ER/Studio, Erwin Data Modeler, and DbSchema Pro aid in structuring and analyzing medical imaging data?" *(Nov 2025 — 9 marks)*

#### Combined Answer — ER/Studio, Erwin, and DbSchema Pro for Medical Imaging Data

Medical imaging generates enormous volumes of structured and unstructured data (patient info, scan parameters, image files, diagnoses). Database modeling tools help organize this data efficiently.

#### ER/Studio for Medical Imaging Data
*(See detailed features above)*
- Design **Patient-Imaging databases** with entities: Patient, Study, Series, Image, Report
- Model **DICOM** (Digital Imaging and Communications in Medicine) data structure
- Create relationships between imaging data and clinical records
- Generate documentation for HIPAA compliance auditing

#### Erwin Data Modeler

**Erwin Data Modeler** (by Quest Software, formerly CA Technologies) is an industry-leading data modeling tool.

**Key Features:**
- **Logical and Physical Modeling:** Similar to ER/Studio — entity-relationship diagrams, automatic L-to-P conversion
- **Erwin Mart (Repository):** Centralized model management and collaboration
- **Standards Templates:** Pre-built templates for healthcare, finance, government
- **API and Automation:** Erwin API for scripted model generation and validation
- **Data Governance Integration:** Connects with Erwin Data Intelligence Suite for cataloging, governance, and lineage
- **Macro Language:** Built-in scripting for automation and custom validations

**For Medical Imaging:**
- Design PACS (Picture Archiving and Communication System) databases
- Model radiology workflow: Order → Schedule → Acquire → Store → Report
- Template-based healthcare schemas accelerate design

#### DbSchema Pro

**DbSchema Pro** is a universal **visual database designer** that works with any database having a JDBC driver.

**Key Features:**
- **Visual Layout Designer:** Drag-and-drop schema design with auto-arrange
- **Interactive Diagrams:** Click-to-explore navigation, virtual foreign keys
- **Schema Synchronization:** Compare and sync model with live database
- **Random Data Generator:** Generate test data for development
- **SQL Editor and Query Builder:** Visual query construction
- **Documentation:** Auto-generate HTML5 interactive documentation
- **Wide DBMS Support:** SQL and NoSQL databases (MongoDB, Cassandra)

**For Medical Imaging:**
- Design imaging databases with visual diagrams
- Generate sample patient/imaging data for testing
- Compare development and production schemas
- Document database structure for clinical team understanding

#### How These Tools Aid Medical Imaging Data

| Capability | ER/Studio | Erwin | DbSchema Pro |
|------------|-----------|-------|-------------|
| **Data Modeling** | ✅ Enterprise-grade | ✅ Enterprise-grade | ✅ Lightweight |
| **DICOM Schema** | ✅ Design patient-image relationships | ✅ Healthcare templates | ✅ Visual design |
| **Compliance** | ✅ HIPAA documentation | ✅ Governance integration | ✅ Schema docs |
| **Team Collaboration** | ✅ Team Server | ✅ Erwin Mart | ⚠️ Limited |
| **Migration** | ✅ Multi-DBMS | ✅ Multi-DBMS | ✅ JDBC-based |
| **Data Lineage** | ✅ Impact analysis | ✅ Data Intelligence | ❌ No |
| **Cost** | 💰 Expensive | 💰 Expensive | 💲 Affordable |
| **Learning Curve** | Steep | Steep | Easy |

#### Practical Medical Imaging Database Schema Example

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│ PATIENT  │───→│  STUDY   │───→│  SERIES  │───→│  IMAGE   │
│──────────│    │──────────│    │──────────│    │──────────│
│ PatientID│    │ StudyID  │    │ SeriesID │    │ ImageID  │
│ Name     │    │ Date     │    │ Modality │    │ FilePath │
│ DOB      │    │ Referring│    │ BodyPart │    │ Rows     │
│ Gender   │    │ Doctor   │    │ Protocol │    │ Columns  │
│ MRN      │    │ Accession│    │ #Images  │    │ BitsStrd │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
                      │
                      ↓
                ┌──────────┐
                │  REPORT  │
                │──────────│
                │ ReportID │
                │ Findings │
                │ Diagnosis│
                │ Radiologst│
                └──────────┘
```

All three tools can design and maintain this schema visually, generate the SQL to create it, and keep documentation current.

---

## Subtopic 6: DbSchema Pro / SQL Database Modeler

### Q1. "Explain DbSchema Pro Modeler in data modeling and visualization." *(Nov 2023 — 4 marks)*

**DbSchema Pro** is a universal visual database management and design tool that works with any relational or NoSQL database through JDBC/ODBC connectivity.

#### Key Features
- **Visual Schema Editor:** Drag-and-drop tables, columns, and relationships
- **Interactive HTML5 Documentation:** Generate browsable documentation from schema
- **Schema Comparison & Synchronization:** Compare model with live database; generate migration scripts
- **Virtual Foreign Keys:** Define relationships even when not enforced in the database (useful for data warehouses)
- **Random Data Generator:** Populate tables with realistic test data following constraints
- **SQL Editor with Visual Query Builder:** Build complex queries visually
- **Relational Data Browse:** Navigate between related records visually
- **Layout Automation:** Auto-arrange complex schemas for readability

#### Applications
1. **Rapid Prototyping:** Quickly design database schemas visually
2. **Documentation:** Generate and share interactive schema documentation
3. **Testing:** Generate test data for development and QA
4. **Migration:** Compare schemas across environments (dev → staging → production)
5. **Education:** Visual learning tool for understanding database concepts

---

### Q2. "Explain SQL Database Modeler in data modeling and visualization." *(Nov 2023 — 4 marks)*

**SQL Database Modeler** (also called **SQL DBM**) is a web-based, cloud-hosted database design and modeling tool. It allows users to create ER diagrams and generate SQL DDL directly in the browser.

#### Key Features
- **Cloud-Based:** No installation required; accessible from any browser
- **Visual ER Diagram Editor:** Create entities, define attributes, draw relationships
- **DDL Generation:** Automatically generate CREATE TABLE, ALTER TABLE SQL scripts
- **Collaboration:** Share models via links; multiple users can work simultaneously
- **Multi-DBMS Support:** PostgreSQL, MySQL, SQL Server, Oracle, Snowflake, BigQuery
- **Version History:** Track changes and revert to previous versions
- **Import/Export:** Import from SQL scripts; export diagrams as PNG/SVG

#### Applications
1. **Quick Database Design:** Browser-based tool for rapid schema design
2. **Team Collaboration:** Share models with team without software installation
3. **SQL Learning:** Visual tool helps beginners understand table relationships
4. **Documentation:** Export clean ER diagrams for project documentation
5. **Cloud Database Design:** Native support for cloud databases (Snowflake, BigQuery, Redshift)

#### SQL Database Modeler vs DbSchema Pro

| Feature | SQL Database Modeler | DbSchema Pro |
|---------|---------------------|-------------|
| **Platform** | Cloud/Web-based | Desktop application |
| **Installation** | None required | Requires installation |
| **Collaboration** | Built-in (real-time) | Limited |
| **DBMS Support** | Major RDBMS + Cloud | Any JDBC database |
| **Test Data** | ❌ | ✅ Random data generator |
| **Schema Sync** | Limited | Full comparison + sync |
| **Cost** | Free tier available | Paid license |
| **Offline Use** | ❌ | ✅ |

---

## Subtopic 7: LucidChart

### Q1. "Explain LucidChart and its use in data visualization and database modeling. Mention advantages of LucidChart over traditional ER diagram tools." *(May 2026 — 9 marks)*

#### What is LucidChart?

**LucidChart** is a web-based **diagramming and visual collaboration platform** that allows users to create flowcharts, ER diagrams, UML diagrams, network diagrams, mind maps, and more. It is widely used for database modeling, process visualization, and team collaboration.

#### Key Features

**1. Visual Diagramming:**
- Drag-and-drop interface with extensive shape libraries
- Pre-built templates for ER diagrams, UML, flowcharts, org charts
- Auto-formatting and smart connectors
- Customizable styles, colors, and themes

**2. Database Modeling Capabilities:**
- Create Entity-Relationship (ER) diagrams visually
- Define entities, attributes, primary keys, foreign keys
- Draw relationships (1:1, 1:N, M:N) with cardinality notation
- **Import from SQL:** Paste DDL to auto-generate ER diagram
- **Import from Database:** Connect to live database to reverse-engineer schema
- Supports Crow's Foot and Chen notation

**3. Real-Time Collaboration:**
- Multiple users editing simultaneously (like Google Docs)
- Comments and @mentions on diagram elements
- Share via link with view/edit permissions
- Presentation mode for walkthroughs

**4. Integration Ecosystem:**
- **Google Workspace:** Embed in Docs, Sheets, Slides
- **Atlassian:** Jira, Confluence integration
- **Slack, Microsoft Teams:** Share and preview diagrams
- **GitHub:** Link diagrams to code repositories
- **AWS, Azure, GCP:** Cloud architecture diagrams with official icons

**5. Data Visualization:**
- **Data linking:** Connect shapes to external data (spreadsheets, databases)
- **Conditional formatting:** Auto-color shapes based on data values
- **Dynamic diagrams:** Diagrams update when linked data changes
- Process flow visualization with swimlanes

#### Use in Data Visualization

1. **System Architecture Diagrams:** Visualize how databases, services, and applications connect
2. **Data Flow Diagrams (DFD):** Show how data moves through a system
3. **Process Mapping:** Visualize ETL pipelines, data processing workflows
4. **Dashboard Wireframes:** Design dashboard layouts before implementation
5. **Network Topology:** Visualize data network infrastructure

#### Use in Database Modeling

1. **Conceptual Modeling:** High-level entity-relationship diagrams for stakeholder communication
2. **Logical Modeling:** Detailed ER diagrams with attributes and relationships
3. **Schema Documentation:** Visual documentation of existing database schemas
4. **Migration Planning:** Diagram current and target schemas side by side
5. **SQL Generation:** Export ER diagrams as SQL DDL scripts

#### Advantages of LucidChart over Traditional ER Diagram Tools

| Advantage | LucidChart | Traditional Tools (ER/Studio, Erwin) |
|-----------|-----------|--------------------------------------|
| **Accessibility** | Web-based — any browser, any device | Desktop installation required |
| **Collaboration** | Real-time multi-user editing | Check-in/check-out model |
| **Learning Curve** | Very easy, intuitive | Steep learning curve |
| **Cost** | Free tier; affordable plans | Expensive enterprise licenses |
| **Setup Time** | Instant (no installation) | Installation + configuration |
| **Sharing** | Share via link | Export and send files |
| **Integrations** | 100+ app integrations | Limited integrations |
| **Versatility** | ER + flowcharts + UML + network + more | Primarily database modeling |
| **Templates** | 1000+ templates | Limited templates |
| **Updates** | Automatic (cloud) | Manual updates |

| Advantage of Traditional Tools | Why |
|--------------------------------|-----|
| **Forward/Reverse Engineering** | Direct database connection for DDL generation |
| **Enterprise Features** | Data governance, lineage, impact analysis |
| **Multi-DBMS Physical Models** | Detailed physical model generation for specific DBMS |
| **Validation** | Naming standards, model quality checks |
| **Performance** | Better for very large models (1000+ tables) |

#### When to Use LucidChart vs Traditional Tools

| Scenario | Recommended Tool |
|----------|-----------------|
| Quick conceptual ER diagram | **LucidChart** |
| Team brainstorming on schema | **LucidChart** |
| Enterprise database design | **ER/Studio or Erwin** |
| Client presentation | **LucidChart** |
| Database migration project | **ER/Studio or Erwin** |
| Educational purposes | **LucidChart** |
| HIPAA/SOX compliance documentation | **ER/Studio or Erwin** |

---

## Subtopic 8: Medical Image Case Study / Analysis

### Q1. "Discuss a case study where medical image visualization and database modeling played a crucial role in diagnosis or treatment." *(Nov 2025 — 6 marks)*

#### Case Study: PACS-Integrated Radiology Department

**Background:**
A large hospital radiology department handles 500+ imaging studies daily (CT, MRI, Ultrasound, X-ray, PET). The challenge: efficiently store, retrieve, visualize, and report on massive volumes of medical images while ensuring quick access for diagnosis.

**Problem Statement:**
- Paper-based film storage was slow, error-prone, and physically bulky
- Finding prior studies for comparison took 30-60 minutes
- Images were often lost or misfiled
- No standardized reporting workflow
- Radiologists had to physically travel to view films

**Solution: PACS (Picture Archiving and Communication System)**

**Database Modeling Component:**
Using **ER/Studio**, the team designed a database with:

```
PATIENT (1) ──→ (N) STUDY (1) ──→ (N) SERIES (1) ──→ (N) IMAGE
                     │
                     ↓
                REPORT ←── RADIOLOGIST
                     │
                     ↓
              CLINICAL_ORDER ←── REFERRING_PHYSICIAN
```

- **DICOM standard** structured the data model
- Hierarchical: Patient → Study → Series → Image
- Metadata: modality, body part, protocol, acquisition parameters
- Relationships to clinical orders and reports

**Medical Image Visualization Component:**
- **DICOM Viewer** for 2D slice viewing (axial, coronal, sagittal)
- **3D Volume Rendering** for surgical planning (CT angiography)
- **Window/Level adjustment** for contrast optimization
- **MPR (Multi-Planar Reconstruction)** from volumetric data
- **Comparison tools** — side-by-side current vs. prior studies

**Results:**
| Metric | Before PACS | After PACS |
|--------|-------------|------------|
| Study retrieval time | 30-60 minutes | < 5 seconds |
| Film loss rate | 5-10% | 0% |
| Report turnaround | 24-48 hours | 2-4 hours |
| Storage space | Large film library room | Server rack |
| Remote access | Not possible | Any workstation/mobile |

**Conclusion:**
The combination of proper database modeling (ER/Studio) and medical image visualization (PACS viewer) transformed the radiology workflow, enabling faster diagnosis, better patient care, and reduced costs.

---

### Q2. "Write a short note on Analysis of Medical Images." *(May 2026 — 8 marks)*

#### Analysis of Medical Images

**Medical Image Analysis** is the application of computational techniques to extract clinically relevant information from medical images. It bridges the gap between raw image data and clinical decision-making.

#### Key Components of Medical Image Analysis

**1. Image Preprocessing:**
- **Noise reduction:** Filtering (Gaussian, median, bilateral)
- **Contrast enhancement:** Histogram equalization, CLAHE
- **Normalization:** Standardize intensity values
- **Registration:** Align images from different scans/time points

**2. Segmentation:**
- **Purpose:** Identify and delineate specific structures (organs, tumors, vessels)
- **Methods:**
  - Thresholding (simple intensity-based)
  - Region growing
  - Active contours (snakes)
  - Atlas-based segmentation
  - **Deep Learning:** U-Net, V-Net for automatic segmentation

**3. Feature Extraction:**
- **Morphological:** Size, shape, volume, surface area of structures
- **Texture:** Patterns within regions (GLCM, Haralick features)
- **Intensity:** Mean, variance, histogram features
- **Radiomics:** High-dimensional feature extraction for quantitative analysis

**4. Classification and Detection:**
- **CAD (Computer-Aided Detection):** Flag suspicious regions for radiologist review
- **Deep Learning classifiers:** CNN-based detection of tumors, fractures, pneumonia
- **Screening:** Automated analysis of mammograms, chest X-rays, retinal images

**5. Quantitative Measurement:**
- Tumor volume measurement and growth tracking
- Cardiac ejection fraction from MRI
- Bone mineral density from DEXA scans
- Brain volume changes (atrophy measurement)

#### Applications

| Application | Modality | Analysis Type |
|-------------|----------|---------------|
| Cancer detection | CT, MRI, PET | Segmentation + Classification |
| Brain mapping | fMRI | Activation analysis |
| Cardiac function | Echo, MRI | Motion analysis, EF calculation |
| Fracture detection | X-ray, CT | Classification |
| Retinal screening | Fundus photo | Deep learning classification |
| Lung nodule analysis | CT | Detection + Size measurement |

#### Role in Clinical Decision-Making
1. **Early detection** of diseases before symptoms appear
2. **Quantitative tracking** of disease progression or treatment response
3. **Surgical planning** using 3D reconstructions
4. **Reducing diagnostic errors** through computer-aided second opinions
5. **Enabling precision medicine** through radiomics and molecular imaging

---

## Subtopic 9: Additional Tools (Archi, Pgmodeler)

> [!NOTE]
> These tools are in the syllabus but have NOT been directly asked in papers. Including brief notes for completeness.

### Archi

**Archi** is an open-source **enterprise architecture modeling tool** based on the ArchiMate standard.

- **Purpose:** Model enterprise architectures — business, application, technology layers
- **Features:** Visual diagrams, model validation, HTML report generation, Jasper Reports export
- **Use in DMV:** Visualize how data flows across enterprise systems; model the relationship between business processes and databases
- **Cost:** Free and open-source
- **Platform:** Cross-platform (Java-based)

### Pgmodeler

**Pgmodeler (PostgreSQL Database Modeler)** is an open-source tool specifically designed for **PostgreSQL** database modeling.

- **Purpose:** Visual design and management of PostgreSQL databases
- **Features:**
  - ER diagram creation specific to PostgreSQL
  - Forward and reverse engineering with PostgreSQL
  - Schema comparison and diff generation
  - SQL code generation with PostgreSQL-specific features (ENUM, ARRAY, JSON, RANGE types)
  - Database administration (create, drop, alter objects)
- **Advantage over generic tools:** Supports all PostgreSQL-specific data types and features
- **Cost:** One-time license fee (affordable)
- **Limitation:** Only works with PostgreSQL (not other DBMS)

---

## 📊 Comparison of All Case Study Tools

| Tool | Type | Cost | DBMS Support | Key Strength |
|------|------|------|-------------|-------------|
| **ER/Studio** | Desktop | 💰 Expensive | 30+ DBMS | Enterprise data modeling + governance |
| **Erwin** | Desktop | 💰 Expensive | 30+ DBMS | Healthcare templates + data intelligence |
| **DbSchema Pro** | Desktop | 💲 Moderate | Any JDBC | Visual design + test data generation |
| **SQL Database Modeler** | Cloud | 💲 Free tier | Major RDBMS + Cloud | Browser-based, no install |
| **LucidChart** | Cloud | 💲 Moderate | Diagram only | Collaboration + versatile diagramming |
| **Pgmodeler** | Desktop | 💲 Low | PostgreSQL only | Full PostgreSQL support |
| **Archi** | Desktop | Free | N/A (architecture) | Enterprise architecture modeling |

---

## 📝 Exam Tips for Unit VI

> [!TIP]
> **Guaranteed Questions:** Data Reconstruction, PET Images, and ER/Studio appeared in ALL 4 papers. These are free marks — prepare detailed answers.

> [!TIP]
> **Medical Imaging Pattern:** One question always covers PET + Ultrasound + MRI (usually "write short notes"). The alternative question covers Data Reconstruction. Prepare BOTH sides.

> [!TIP]
> **Tool Questions Pattern:** ER/Studio is always asked. The companion tool varies: DbSchema Pro (2023), Erwin (2025), LucidChart (May 2026). Prepare ER/Studio thoroughly + 2 other tools.

### Quick-Reference Summary

| Topic | Key Points to Remember |
|-------|----------------------|
| **Data Reconstruction** | FBP, Iterative (MLEM/OSEM), Fourier, Statistical, Model-based |
| **PET** | Positron → annihilation → 2 gamma rays at 180° → coincidence detection → reconstruction |
| **Ultrasound** | Sound waves → echo → time delay = depth → B-mode 2D image |
| **MRI** | Strong magnet → RF pulse → T1/T2 relaxation → k-space → Fourier transform → image |
| **ER/Studio** | Logical + Physical models, Forward/Reverse engineering, Team Server, 30+ DBMS |
| **Erwin** | Similar to ER/Studio + Data Intelligence Suite + Healthcare templates |
| **DbSchema Pro** | Universal JDBC, visual design, test data generator, HTML5 docs |
| **LucidChart** | Cloud-based, real-time collaboration, easy, 100+ integrations |
| **Pgmodeler** | PostgreSQL-specific, open-source |
| **Archi** | ArchiMate enterprise architecture, open-source |

---

## ✅ All Unit VI Questions Covered

| # | Question | Source | ✅ |
|---|----------|--------|---|
| 1 | Data Reconstruction and its types | Nov 2023/2025, 7/6m | ✅ |
| 2 | Data reconstruction techniques | Nov 2024/May 2026, 9/8m | ✅ |
| 3 | PET Images (short note) | Nov 2023/2025, 7/8m | ✅ |
| 4 | PET Images and applications | Nov 2024, 9m | ✅ |
| 5 | PET image formation process | May 2026, 9m | ✅ |
| 6 | Ultrasound Images and applications | Nov 2023/2025, 6/5m | ✅ |
| 7 | Ultrasound Images (short note) | Nov 2024, 9m | ✅ |
| 8 | Magnetic Resonance Images (short note) | Nov 2023/2024/2025, 7-9m | ✅ |
| 9 | ER/Studio with applications | Nov 2023/2024, 6/9m | ✅ |
| 10 | ER/Studio (short note) | May 2026, 8m | ✅ |
| 11 | ER/Studio + Erwin + DbSchema Pro for medical imaging | Nov 2025, 9m | ✅ |
| 12 | DbSchema Pro Modeler | Nov 2023, 4m | ✅ |
| 13 | SQL Database Modeler | Nov 2023, 4m | ✅ |
| 14 | LucidChart — use and advantages over traditional tools | May 2026, 9m | ✅ |
| 15 | Medical image visualization case study | Nov 2025, 6m | ✅ |
| 16 | Analysis of medical images | May 2026, 8m | ✅ |
