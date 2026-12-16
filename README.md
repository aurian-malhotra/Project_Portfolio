# Project Portfolio
Showcasing technical projects in Aerospace Engineering

## About Me
Hi, I'm Aurian Malhotra. I graduated from UC Davis in June 2026 with a B.S. in Aerospace Engineering, and I'm looking for entry-level GNC and flight dynamics roles, with aerodynamics and CFD as a secondary interest. My work centers on dynamics and control: a quadrotor simulator and attitude controller I'm building from first principles, spacecraft attitude control and relative-motion analysis from my senior design projects, and aircraft stability and control. This repository collects those projects, along with CAD, CFD, structural and circuits work from coursework and an internship.

### 🔹 Personal Projects

**Quadrotor GNC: Python 6-DOF Simulator, Attitude Control Design, and F450 Build (in progress)**

*Overview*
- Built a 17-state nonlinear 6-DOF quadrotor simulator in Python from first principles (quaternion attitude, gyroscopic coupling, first-order motor lag, Quad X torque mixer), predicting every test result by hand before running it
- Designing the attitude controller from requirements: bandwidth matched to ArduPilot's attitude response, with the rate-loop crossover and PI zero chosen from Bode analysis; a C++ implementation through pybind11 is planned
- Implemented and validated a cascaded attitude controller on all three axes in an earlier MATLAB/Simulink 6-DOF model
- Building the physical F450 quadrotor on ArduPilot in parallel (not yet flown)

📂 **Files:** [Repository with code, handwritten derivations, and the MATLAB/Simulink model](https://github.com/aurian-malhotra/quad-gnc)

### 🔹 Industry Projects

**Fixture Assembly for Drone Charging Station as an Asylon Robotics Intern**

*Overview*
- Designed and modeled a heavy-duty fixture assembly in CATIA V6 to support a 600 lb payload (1000 lb tested) for Asylon's autonomous drone charging station, enabling 360° rotation and 4ft vertical lift
- Engineered custom components, including mounting plates, shafts, and bearing assemblies, and performed structural and deformation analyses to ensure strength, stability, and manufacturability
- Resolved key design challenges involving center of gravity, load distribution, fastening methods, and tipping prevention, supported by extensive independent research and collaboration with engineers and suppliers

📂 **Files:** [[For a full technical breakdown of the design process, challenges, and CAD images, see detailed report]](https://github.com/aurian-malhotra/Project_Portfolio/blob/main/Fixture%20Assembly%20Description.pdf)

### 🔹 UC Davis Projects

**EAE 143A - Space Vehicle Design: CPOD Proximity Inspection Redesign**

*Overview*

Our team reverse-engineered NASA's CPOD (CubeSat Proximity Operations Demonstrator) and developed a proposed redesign redefining the mission as a proximity inspection demonstrator near the ISS. The project culminated in a Critical Design Review (CDR) covering all subsystems with supporting engineering analysis.

My role was GNC/ADCS lead. My contributions include:
- Designed an LVLH-frame inspection circuit using Clohessy-Wiltshire trajectory families (along-track drift, ellipse, cusp final approach) and performed delta-V budget analysis to verify feasibility against the propulsion system
- Conducted subsystem trade study on desaturation architecture, recommending a dedicated magnetorquer over a thruster-based approach to preserve the full translational delta-V budget for inspection maneuvers
- Modeled all four environmental disturbance torques (gravity gradient, aerodynamic drag, solar radiation pressure, magnetic) including eclipse and sun geometry for SRP; estimated momentum accumulation and total impulse requirements to size the desaturation system
- Developed a MATLAB rigid-body ADCS simulation: quaternion attitude propagation (RK4), PD reaction wheel control, disturbance torque injection, gyro and star tracker noise modeling, and SGP4 orbit propagation with ISS TLE data. Quaternion dynamics and momentum accumulation behavior are validated; desaturation logic is the active extension.
- Developed independent MATLAB astrodynamics simulations covering SGP4 orbit propagation, ECI/ECEF/LVLH frame transforms, ground station access analysis, and spacecraft power and mode management across multi-day mission timelines

📂 **Files:**[[Reports and Posters]](https://drive.google.com/drive/folders/122uyYj-iIja-oWaaDRDucEn27BrpPdn8)

**EAE 143B - Space Mission Design: ODIN, Heliocentric Inspection of ESA's Solar Orbiter**

*Overview*

Our team designed ODIN, a mission to inspect ESA's Solar Orbiter in its heliocentric orbit. My role was GNC/ADCS lead. My contributions include:
- Designed the post-injection heliocentric orbit that trails Solar Orbiter 20 km along-track, initialized FreeFlyer from JPL Horizons elements, and validated the propagation against Horizons ephemerides
- Solved each inspection's approach and departure as a two-impulse rendezvous with the Clohessy-Wiltshire state transition matrix in MATLAB, re-evaluating the mean motion at each maneuver epoch with both inspections timed near aphelion; the 589 m/s approach that closes the gap opened by the Venus flyby became the largest term in the delta-V budget
- Simulated stationkeeping at a 250 m radial hold point with a PD controller under two-body dynamics for both spacecraft, bounding the cost at about 0.016 m/s per 14-day inspection
- Planned end-of-life disposal: a 3 cm/s prograde burn at periapsis that drifts ODIN into a heliocentric graveyard orbit, opening about 1,000 km of separation from Solar Orbiter in the first year

📂 **Files:**[[Reports and Posters]](https://drive.google.com/drive/folders/1mKC43_SW2JdGN8005ldxALRMoMoGmLSc) My work in these files: Section 6 (Concept of Operations and trajectory analysis) of the CDR report, Section 6 of the PDR report, slides 40 to 42 of the CDR presentation, and the Guidance, Navigation, and Control section of the design showcase poster.

**EAE 198 - Compressible Aerodynamics: Oblique Shock Wave Analysis Over a Supersonic Wedge**

*Overview*
- Solved the theta-beta-M relation numerically in MATLAB to predict oblique shock wave angles over a two-dimensional wedge across nine flow conditions (M = 2, 2.5, 3; theta = 5°, 10°, 15°)
- Simulated supersonic flow using ANSYS Fluent with a density-based solver and second-order upwind scheme, extracting shock angles from Mach number contour plots for comparison against theory
- Extracted quantitative shock angle measurements from Schlieren photography of supersonic wind tunnel experiments using a pixel-coordinate method, achieving agreement within 2° of analytical values across most conditions
- Co-plotted all three methods on a theta-beta-M diagram and performed qualitative comparison of Schlieren images against CFD Mach contours across all nine cases, validating both computational setup and measurement technique

📂 **Files:**[[Project Report]](https://github.com/aurian-malhotra/Project_Portfolio/blob/main/EAE%20198%20Project.pdf)

**EAE 133 - Finite Element Methods in Aerospace Structures**

*Overview*
- Performed linear static and bending analyses using MSC Patran/Nastran, including model setup, meshing strategy selection, boundary condition definition, and load case development.
- Validated FEA results against analytical beam theory (Euler-Bernoulli) to evaluate stress distributions, deflections, and structural safety margins.
- Investigated mesh convergence, element type selection, and modeling assumptions to assess numerical accuracy and structural failure predictions

📂 **Files:**[[Lab Reports Throughout the Course]](https://drive.google.com/drive/folders/1aZxzooyGjoPaopelanVgP2GJlfkk0Jd2)

**EME 165 - Heat Transfer: 2D Numerical Conduction Analysis of a Lightsaber Thermal System**

*Overview*
- Built a 2D steady-state numerical conduction model in MATLAB to analyze heat transfer within a composite lightsaber system
- Derived and solved nodal energy balance equations to map temperature distribution across the core and handle
- Visualized thermal gradients with contour plots and evaluated heat transfer to the user under varying convection conditions

📂 **Files:** [[Contains derivations, numerical solutions, and final results of the 2D conduction analysis]](https://github.com/aurian-malhotra/Project_Portfolio/blob/main/EME%20165%20Heat%20Transfer%20Project.pdf)

**EAE 129 - Stability and Control of Aerospace Vehicles: Simulation and Analysis of Aircraft Dynamic Characteristics**

*Overview:*
- Built the linearized longitudinal state-space model (A and B matrices) of a fighter-class aircraft in MATLAB from its stability derivatives
- Identified the short-period mode (damping ratio 0.30, natural frequency 1.46 rad/s) and the phugoid (0.22, 0.14 rad/s) from the eigenvalues, and cross-checked both with reduced-order approximations
- Simulated the response to an initial pitch disturbance and to a unit elevator step, showing the fast, well-damped short period and the slow, lightly damped phugoid
- Rated the longitudinal flying qualities Level 1 (Class IV, Category B) against standard handling-quality criteria

📂 **Files:** [[MATLAB scripts, simulation results, stability analysis report.]](https://github.com/aurian-malhotra/Project_Portfolio/blob/main/EAE%20129%20Final%20Project%20Report.pdf) 

**EAE 129 - Stability and Control of Aerospace Vehicles: Static Stability Analysis of a UAV**

*Overview:*
- Estimated the lift, pitching-moment, and elevator-control derivatives of the Aggie UAV from wind tunnel data at three elevator deflections (elevator pitching-moment derivative of -0.012/deg)
- Derived the trim relation between elevator deflection and angle of attack, and located the neutral point to compute the static margin two ways
- Showed the UAV is statically stable but close to neutral, and recommended changes to the CG location, horizontal tail area, and elevator size to improve stability and pitch authority
  
📂 **Files:** [MATLAB scripts, Aerodynamic Data, and stability calculations.](https://github.com/aurian-malhotra/Project_Portfolio/blob/main/EAE%20129%20Midterm%20Report.pdf)

**ENG 003 - Intro to Engineering Design: Soil Moisture Sensor**

*Overview:*
- Modeled and designed a soil moisture sensor using 3D CAD Modeling (Onshape).
- Developed a circuit layout for environmental monitoring.
- Analyzed sensor response to varying moisture levels.

📂 **Files:** [3D models, circuit designs, sensor analysis report.](https://github.com/aurian-malhotra/Project_Portfolio/blob/main/ENG%203%20Poster.pdf)

**ENG 004 - Engineering Graphics in Design: Desk Lamp CAD Modeling**

*Overview:*
- Designed a detailed 3D model of a desk lamp using SolidWorks.
- Created and assembled multiple components, including an immovable on/off switch.
- Applied engineering design principles to ensure realistic functionality and manufacturability.

📂 **Files:** [Project Report.](https://github.com/aurian-malhotra/Project_Portfolio/blob/main/ENG%204%20Final%20Report%20-%20Desk%20Lamp.pdf)

**Electronic Circuits and Systems (Circuits II)**
In ENG 100, I gained hands-on experience with analog and digital circuits, focusing on both signal processing and circuit design. A key component of the course was learning how to use important electrical engineering equipment such as the digital multimeter, waveform function generator, and oscilloscope. These tools were essential for analyzing and testing various circuits throughout the course.

*Key Labs*

Band-Pass Filter Design:
The objective of this lab was to create a band-pass filter and analyze its effect on an input signal. This involved configuring multiple op-amps and capacitors to form a combination of low-pass and high-pass filters, allowing the circuit to pass a range of frequencies while filtering out those outside this range. Measurements of the output voltage, gain, time delay, and phase were made across various frequencies, and we confirmed that the filter successfully passed the desired frequencies while attenuating others. A significant part of the process involved troubleshooting the multi-stage filter design to ensure proper performance for both the low-pass and high-pass components before combining them.

Lightmeter System:
I designed and implemented a lightmeter system using a Raspberry Pi Pico and associated components. The system integrated a Wheatstone bridge and an RC low-pass filter to measure light intensity, providing real-time data on a 7-segment display.

📂 **Files:** [Lab Reports.](https://drive.google.com/drive/folders/1BsQJF9UeKCQSL6_ScKvAyGibWqXC7W_S?usp=sharing)

## How to Use This Portfolio
- Each project lists my contributions and links to its report, poster, or code. Reports and posters open in the browser as PDFs.
- The quadrotor project has its own repository with code, handwritten derivations, and results.
- Contact me on [LinkedIn](https://www.linkedin.com/in/aurian-malhotra-77371a231/) for inquiries.
