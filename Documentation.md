At the moment there is no official **UBF2D** documentation.
Nevertheless, the theory and methods implemented in **UBF2D** are fully described in this [PhD thesis](http://dx.doi.org/10.13140/RG.2.2.20705.83047).

Additionally, the code has been used to produce all 2D results published in the following journal articles:

[A unified thermodynamic/Lamb-vector-based analysis of the aerodynamic force](https://doi.org/10.1063/5.0164384)

[On the spurious effects in Lamb-vector-based force decomposition methods](https://doi.org/10.1016/j.ast.2023.108674)

[Aerodynamic force by Lamb vector integrals in unsteady compressible flows](https://doi.org/10.1108/HFF-06-2023-0350)

Moreover, in the following, essential information is provided to allow users post-process their results with **UBF2D**.

# About the far-field methods
Thermodynamic methods (from [Paparone/Tognaccini](https://doi.org/10.2514/2.7300), or [Destarac/Van-der-Vooren](https://doi.org/10.1016/j.ast.2004.03.004)) are only available for steady flows. For unsteady flows, Lamb-vector-based methods are available, which can be formulated in the standard vorticity-based way, or using the unified thermodynamic/vortical approach by [Minervino and Tognaccini](https://doi.org/10.1063/5.0164384).

The Lamb-vector-based far-field formulas for the aerodynamic moment (or their exact unified versions) published by [Minervino](http://dx.doi.org/10.13140/RG.2.2.20705.83047) are not yet implemented in **UBF2D**.


# Running the code
**UBF2D** can be executed from the command line by running (for example, in *Linux* environments):

`UBF2D CFD_solution.szplt config.cas [verbosity_flag]`

The first argument (after executable name) is the input Tecplot file (in .szplt format) which contains the CFD solution to be post-processed, including at least x,y,z coordinates and primitive flow variables, with the solution lying on the xz plane (i.e. y-coordinates identically zero on all grid points).

For unsteady CFD data, it is assumed that input solution files at different time steps are numbered sequantially in the form `sol-file-name_SEQNUM.szplt`, where *SEQNUM* is a fixed digits field (with leading zeroes) containing the sequantial number of the solution file. In this case, **UBF2D** must be provided, as its first command line argument, the file name of the initial solution file (for example: `sol-file-name_000001.szplt`), then the code automatically reads in the next solution data at successive time steps (located in the same path of the initial one) based on the information provided in the [configuration file](#configuration-file).

The second argument, is the case [configuration file](#configuration-file) name.

The third argument is a flag digit (0/1) for the verbosity level (0: minimum screen output; 1: full screen output information).

The standard output/error can be conveniently forwarded to a text file (e.g. *log_file.txt*), for example through the usual tcsh syntax:

`UBF2D CFD_solution.szplt config.cas [verbosity_flag] >& log_file.txt`

# Input files
## CFD solution(s)
CFD data must be provided in the form of Tecplot ordered binary files (load-on-demand format: *.szplt*). The dataset is assumed three-dimensional (i.e. x,y and z grid nodes coordinates are included), although the solution must be provided in the xz plane (i.e. y coordinates are identically zero). Double precision is also assumed for the input CFD data. Flow-field data must be provided at grid nodes of a C-shaped quadrilateral mesh, organised in one or multiple blocks clock-wise ordered along the C-direction, and coherently oriented (in the practise, a single block C-mesh is often used for aerofoils simulations).

Solution files must contain, as a minimum dataset, grid coordinates and primitive flow variables (u,v,w velocity components, static temperature, fluid density and, for turbulent flow simulations, TKE and the eddy viscosity). The [configuration file](#configuration-file) can be used to specify indices, in Tecplot input files, for the primitive flow variables to be read by **UBF2D**.

## Configuration file
This is an ASCII text file containing information about free-stream conditions, body motion, flow regime and **UBF2D** settings.<br/>
Each row of the file contains a pair of KEY/VALUE data. The KEY is a characters string specifying the type of information provided by the VALUE, in that row. KEY and VALUE can be separated by tab characters and/or whitespaces.<br/>
The following table provides a list of almost all available KEYs and their allowed VALUEs, although it is not necessary to provide all of them in the configuration file, since defaults are assumed by **UBF2D** otherwise. Unless differently specified, all dimensional values included in the configuration file are assumed to be provided in SI units. Moreover, in the following description, *I* (or *M*) is the grid index running around the aerofoil and wake (in clockwise direction, starting from the lower downstream boundary), while *K* is the index in the orthogonal direction, running from the aerofoil/wake line towards the far-field.<br/>
The repository also contains a sample case configuration file (*sample.cas*) as a reference.

| KEY | DESCRIPTION | VALUE |
|-----|-------------|:------|
| AoA | Angle of attack of the free-stream velocity, w.r.t. the chord line, in degrees. | real |
| NS | Boolean flag specifying inviscid (0) or viscous (1) flow. | 0 \| 1 |
| INC | Boolean flag specifying compressible (0) or incompressible (1) flow/regime. | 0 \| 1 |
| RHO_VAR | Boolean flag specifying whether density variations are allowed for INC=1 (incompressible *regime*: 1) of not (incompressible *fluid*: 0). | 0 \| 1 |
| MOVGRD | Boolean flag specifying moving grid (1) or not (0). | 0 \| 1 |
| UFORM | Integer value specifying inertial (0), non-inertial (1) or mixed (2) unsteady formulations. | 0 \| 1 \| 2 |
| FT_FORM | Boolean flag specifying standard (0) or alternative (1) time-derivative terms formulation in vortical methods. | 0 \| 1 |
| VX_ID | Index of the flow velocity x-component variable, in the input Tecplot datasets. | integer |
| VZ_ID | Index of the flow velocity z-component variable, in the input Tecplot datasets. | integer |
| RHO_ID | Index of the fluid density variable, in the input Tecplot datasets. | integer |
| T_ID | Index of the static temperature variable, in the input Tecplot datasets. | integer |
| P_ID | Index of the static pressure variable (used as primitive flow variable for incompressible simulations, instead of density), in the input Tecplot datasets. | integer |
| MUT_ID | Index of the eddy viscosity variable, in the input Tecplot datasets (turbulent simulations only). | integer |
| K_ID | Index of the Turbulent Kinetic Energy (TKE) variable, in the input Tecplot datasets (turbulent simulations only). | integer |
| FLAG_ID | Index of the domain decomposition flag variable (used when zonal decomp. is externally provided), in the input Tecplot datasets. | integer |
| VGX_ID | Index of the grid velocity x-component variable (in moving grid simulations), in the input Tecplot datasets. | integer |
| VGZ_ID | Index of the grid velocity z-component variable  (in moving grid simulations), in the input Tecplot datasets. | integer |
| V_INF | Free-stream velocity magnitude. | real |
| RHO_INF | Free-stream fluid density. | real |
| T_INF | Free-stream static temperature. | real |
| CHORD | Aerofoil chord length. | real |
| F_SHOCK_TSH | Threshold value used for the shock sensor. | real |
| F_SHOCK_TAIL | Threshold value used for the shock sensor at shock/BL interaction regions. | real |
| K_BL | Threshold value factor used for the eddy viscosity sensor. | real |
| OMEGA_TSH | Threshold value used for the turbulent dissipation frequency sensor. | real |
| ENTR_TSH | Threshold value used for the entropy variation sensor. | real |
| SHOCK_MARGIN | Number of cells around shock waves automatically added to region excluded by volume integration, in the computation of the modified compressibility correction $\boldsymbol{F}_{\boldsymbol{m}_{\rho c}}$. | integer |
| SHOCK_MARGIN_DRAG_TOP | Number of cells around shock waves automatically added to wave region (K-max direction), for drag breakdown purposes. | integer |
| SHOCK_MARGIN_DRAG_MIN | Number of cells around shock waves automatically added to wave region (M-min direction), for drag breakdown purposes. | integer |
| SHOCK_MARGIN_DRAG_MAX | Number of cells around shock waves automatically added to wave region (M-max direction), for drag breakdown purposes. | integer |
| SHOCK_XDS_MARGIN | Downstream extension (x-coord.) for the shock wave wake region. | real |
| WALL_MARGIN | Number of cells around the body wall automatically added to the viscous region, for drag breakdown purposes. | integer |
| BL_MARGIN_NF | Number of cells around the body viscous wake automatically added to the viscous region, near the t.e., for drag breakdown purposes. | integer |
| BL_MARGIN_FF_UP | Number of cells around the body viscous wake automatically added to the viscous region for drag breakdown purposes, far from the body and on the upper side. | integer |
| BL_MARGIN_FF_LOW | Number of cells around the body viscous wake automatically added to the viscous region for drag breakdown purposes, far from the body and on the lower side. | integer |
| I_SEL | <ins>Control volume selection</ins>:<br/>positive integer: VALUE specifies the grid line I-index passing through the lower right CV corner;<br/>Negative number: -VALUE is taken as the x-coordinate of the lower-right CV corner;<br/>Zero: Parametric variation of the CV extension along I, considering all possible grid lines. | real |
| K_SEL | <ins>Control volume selection</ins>:<br/>positive integer: VALUE specifies the grid line K-index passing through the lower right CV corner;<br/>Negative number: -VALUE is taken as the z-coordinate of the lower-right CV corner;<br/>Zero: Parametric variation of the CV extension along K, considering all possible grid lines. | real |
| GRAD_SCHEME | Gradient scheme used for first-order spatial derivatives: 0 (G-G), 1 (FD), 2 (WLS). | 0 \| 1 \| 2 |
| FLUX_SCHEME | Flag values specifying how values at cell faces centres are reconstructed: 0 (uses nodal values), 1 (uses adjacent cells values). | 0 \| 1 |
| ONERA_CORR | Flag specifying whether (1) or not (0) $\boldsymbol{F}_{\boldsymbol{\nabla}\rho}$ is used for lift-induced/parasite drag decomposition. | 0 \| 1 |
| LAMB_FORM | Integer value specifying the Lamb vector formulation: 0 (vorticity-based), 1 (thermodynamic-based), 2 (replaced by the $\boldsymbol{G}$ vector of the unified formulation). | 0 \| 1 \| 2 |
| LIMIT_INTEGR | Flag specifying whether far-field force integration is limited to viscous and wave regions (1) or not (0). | 0 \| 1 |
| DOM_DECOMP | Flag specifying whether to perform domain decomposition (1) or not (0). | 0 \| 1 |
| THD_METHODS | Flag specifying whether to compute thermodynamic far-field methods (i.e. Paparone/tognaccini and Destarac/Van-der-Vooren: 1) or not (0). | 0 \| 1 |
| MRHO_FORM | Integer value specifying which of the three alternative formulations is used for $\boldsymbol{F}_{\boldsymbol{m}_\rho}$. Default value is 2, which is the one based on first spatial derivatives only. | 0 \| 1 \| 2 |
| POLE_MODE | <ins>DMT pole location specification</ins><br/>0: the pole is automatically set on the wake plane of the integraion domain (input data on X_POLE_IN and Z_POLE_IN are ignored);<br/>1: Pole location is provided in original inertial grid coordinates (needs to be rotated);<br/>2: Pole location is provided in post-processor inertial coordinates;<br/>3: Pole location is provided as M and K grid lines indices (starting from 0) - this is a non-inertial pole definition mode;<br/>4: Pole location is provided in post-processor non-inertial coordinates (applies input grid motion to get inertial pole coordinates). | 0 \| 1 \| 2 \| 3 \| 4 |
| X_POLE | x-coordinate of the DMT pole. | real |
| Z_POLE | z-coordinate of the DMT pole. | real |
| TEC_OUT | Tecplot *.szplt* output written (2) or not (0). | 0 \| 2 |
| X_CoR | x-coordinate of the aerofoil Centre of Rotation. | real |
| Z_CoR | z-coordinate of the aerofoil Centre of Rotation. | real |
| AMPL_X | Amplitude of the aerofoil sinusoidal oscillation in the x-direction. | real |
| FREQ_X | Frequency of the aerofoil sinusoidal oscillation in the x-direction. | real |
| T0_X | Initial time of the aerofoil sinusoidal oscillation in the x-direction. | real |
| AMPL_Z | Amplitude of the aerofoil sinusoidal oscillation in the z-direction. | real |
| FREQ_Z | Frequency of the aerofoil sinusoidal oscillation in the z-direction. | real |
| T0_Z | Initial time of the aerofoil sinusoidal oscillation in the z-direction. | real |
| AMPL_A | Amplitude of the aerofoil sinusoidal oscillation around the y-axis. | real |
| FREQ_A | Frequency of the aerofoil sinusoidal oscillation around the y-axis. | real |
| T0_A | Initial time of the aerofoil sinusoidal oscillation around the y-axis.  | real |
| NT | Number of input time steps for unsteady post-processing. | integer |
| EVERY | Unsteady post-processing is performed every EVERY time steps.  | integer |

# Output files
## Tecplot output
It is a binary load-on-demand file written-out by **UBF2D** using the same name as the input configuration file and the *.szplt* extension. 

It contains, for the different time steps, all CFD solution data provided to **UBF2D** as an input (for verification purposes) as long as most of the new nodal or cell-centered variables internally computed by the code. These include voumetric far-field force contributions of the elementary grid cells, as well as overall force contributions obtained on the selected contro volume(s). Indeed, when a calculation on single or multiple control volumes (CVs) is specified in the [configuration file](#configuration-file), the output values for each of the far-field force contributions is stored, in the Tecplot output, at the grid node corresponding to the lower-right corner of the CV. That means that, for example, when a calculation with parametric control volume selection is performed, each grid node in the Tecplot output file will contain force values corresponding to the CV which is identified by the orthogonal grid lines passing through that node and its having lower-right corner in that position. As a consequence, no more that a half of the mesh (the lower part) can contain CV force data, since all the possible choices of CVs built around the aerofoil l.e. have lower-right corners in that region.

## Unsteady history file
It is an ASCII text file written-out by **UBF2D** using the same name as the input configuration file and the *.dat* extension.

It contains lift and drag near-field and far-field data (for a specific CV selection) computed at different time steps in an unsteady post-processing. Time information is provided in the first file column in non-dimensional form, using the free-stream advective time as a reference.