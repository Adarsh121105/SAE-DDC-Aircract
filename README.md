# SAE-DDC-Aircract
Aerodynaic and Simulation Lead in National Aeromodelling Competition DDC 12th Edition   AIR 7 
SAEISS Drone Development Challenge (DDC) — Fixed-Wing UAV

Role: Aerodynamic Analysis & Simulation Lead | Team: Team Alaris, IEM Kolkata
Achievement: All India Rank (AIR) 7 — 12th SAEISS Drone Development Challenge [1] (https://mail.google.com/mail/?extsrc=sync&client=h&plid=ACUX6DMYgXtFveEkKir1T-jZwhSjFGhNosdcFng)
End-to-end aerodynamic modeling, Computational Fluid Dynamics (CFD), structural Finite Element Analysis (FEA), and flight-dynamics optimization for a payload-carrying fixed-wing unmanned aircraft. [1] (https://mail.google.com/mail/?extsrc=sync&client=h&plid=ACUX6DMYgXtFveEkKir1T-jZwhSjFGhNosdcFng)

1. Aircraft & Flight Envelope Specifications

• Airfoil & Planform Geometry: NACA 5412 cambered airfoil; 47.5" (1.206 m) wingspan with a 0.7 taper ratio initiated at 40% semi-span; 33.5" fuselage length.
• Mass & Static Stability: 1.20 kg empty weight, 0.40 kg payload capacity (~1.75 kg All-Up Weight), balanced at 25% Mean Aerodynamic Chord (MAC) for positive static margin.
• Design Cruise Operating Point: 15 m/s cruise velocity generating ~17.2 N of lift (\(C_L = 1.19\), \(C_D = 0.12\)).

2. Computational Fluid Dynamics (CFD) & Aerodynamic Analysis

• 3D Flowfield Simulation (Ansys Fluent): Executed steady-state, incompressible RANS simulations on a half-wing symmetry domain with inflation layers around the NACA 5412 boundary layer to resolve viscous separation and induced tip vortices.
• Pressure & Velocity Diagnostics: Evaluated static pressure contours across upper/lower wing surfaces and validated mesh independence to confirm lift-to-drag (L/D) efficiency at the 15 m/s cruise regime.
• Low-Reynolds Polar Evaluation (XFLR5): Performed multi-Reynolds number viscous polar sweeps across varying angles of attack (α) to finalize wing twist/taper transition and stall margin.

3. Structural FEA, Modal Analysis & MATLAB Optimization

• Fuselage Modal & Vibration Analysis (Ansys Mechanical): Conducted free-vibration modal extraction across 184.36 Hz – 1071.4 Hz to characterize cantilever bending/torsion mode shapes and verify natural frequencies sit well clear of motor/propeller excitation harmonics.
• Wing Structural Optimization (MATLAB fmincon): Developed a 15-iteration constrained optimization routine using Euler-Bernoulli beam flexure formulations to minimize internal balsa spar/wing mass (~50% weight reduction) while enforcing a strict 15 mm tip-deflection ceiling and a 20 MPa material yield limit.

4. Propulsion & Powertrain Integration

• Drive & Thrust Sizing: Matched a high-torque BLDC motor with a 12x8 propeller and an 80A Electronic Speed Controller (ESC), delivering ~1.9 kg static thrust (>1.08 thrust-to-weight ratio). [1] (https://mail.google.com/mail/?extsrc=sync&client=h&plid=ACUX6DMYgXtFveEkKir1T-jZwhSjFGhNosdcFng), [2] (https://mail.google.com/mail/?extsrc=sync&client=h&plid=ACUX6DPhHr7_YOe9K90k9OS_Vz_YYucVtCSKYfE)
• Energy Storage & Protection: Integrated a custom 7S (25.9V) Li-Ion battery pack managed by a dedicated Battery Management System (BMS) for over-current protection and cell balancing. [1] (https://mail.google.com/mail/?extsrc=sync&client=h&plid=ACUX6DMYgXtFveEkKir1T-jZwhSjFGhNosdcFng), [2] (https://mail.google.com/mail/?extsrc=sync&client=h&plid=ACUX6DPhHr7_YOe9K90k9OS_Vz_YYucVtCSKYfE)

Software & Engineering Stack

• Simulation & CAE: Ansys Fluent (CFD), Ansys Mechanical (FEA / Modal), XFLR5, MATLAB (fmincon / Flight Dynamics)
• Hardware & Testing: BLDC Propulsion Bench Testing, 7S Li-Ion Power Systems, Telemetry & CG Balancing [1] (https://mail.google.com/mail/?extsrc=sync&client=h&plid=ACUX6DMYgXtFveEkKir1T-jZwhSjFGhNosdcFng), [2] (https://mail.google.com/mail/?extsrc=sync&client=h&plid=ACUX6DPhHr7_YOe9K90k9OS_Vz_YYucVtCSKYfE)
