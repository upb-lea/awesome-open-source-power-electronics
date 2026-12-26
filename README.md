# Open-Source-Power-Electronic-Tools
Lists open source tools for power electronic engineers.

Missing Tool? -> Open an Issue or open a pull request.

## Table of Contents

- [Circuit Simulation and Calculation](#Circuit-Simulation-and-Calculation)
- [Drawing and Documentation](#drawing-and-documentation)
- [Magnetics](#magnetics)
- [Schematics and Layout](#schematics-and-layout)
- [Calculation and Automatisation](#Calculation-and-automatisation)
- [Control Platform](#control-platform)


## Circuit Simulation and Calculation

| Name | Description | Link | Screenshot |
|------|-------------|------|--------|
| [eSim](https://github.com/FOSSEE/eSim) | eSim is an open source EDA tool for circuit design, simulation, analysis and PCB design. |  <ul><li><a href="https://esim.fossee.in/home">Homepage</a></li> <li> <a href="https://github.com/FOSSEE/eSim">GitHub</a></li> </ul> | |
| [GeckoCIRCUITS](https://github.com/geckocircuits/GeckoCIRCUITS) | GeckoCIRCUITS is a fast and easy-to-use circuit simulator optimized for power electronics. |  <ul><li><a href="https://de.wikipedia.org/wiki/GeckoCircuits">Wikipedia</a></li> <li> <a href="https://github.com/geckocircuits/GeckoCIRCUITS">GitHub</a></li> </ul> | ![](Images/Gecko_Screenshot.png)|
| [GSEIM](https://github.com/gseim/gseim) | GSEIM (General-purpose Simulator with Explicit and Implicit Methods) is meant for simulation of electrical circuits, especially power electronic circuits, and also for numerical solution of ordinary differential equations (ODEs). |  <ul><li><a href="https://gseim.github.io/build/html/index.html">Homepage</a></li> <li> <a href="https://github.com/gseim/gseim">GitHub</a></li> </ul> | |
| [motulator](https://github.com/Aalto-Electric-Drives/motulator) | motulator is an open-source motor drive simulator in Python. It contains models for induction machines, synchronous reluctance machines, and permanent-magnet synchronous machines as well as various control methods as examples. |  <ul> <li> <a href="https://aalto-electric-drives.github.io/motulator/">Documentation</a></li> <li><a href="https://aalto-electric-drives.github.io/motulator/auto_examples/index.html">Examples</a></li></ul> | ![](Images/motulator.png) |
| [NodeSim](https://www.nodesimapp.com) | NodeSim is an MIT-licensed browser-based SPICE circuit simulator powered by compiled ngspice WebAssembly, supporting buck/power topologies, SCR/TRIAC/PWM ICs (`SG3525`, `UC3842`), AC Bode sweeps, `.noise`, `.step`, and PTM CMOS with zero installation. | <ul><li><a href="https://www.nodesimapp.com/simulator">Web Simulator</a></li><li><a href="https://github.com/SiD4422/multisimLive">GitHub</a></li><li><a href="https://www.nodesimapp.com/benchmarks">Benchmarks</a></li></ul> | |
| [PESLite](https://github.com/lonaparte/PESLite) | PESLite is an open-source, lightweight, multirate, and extensible power electronics simulator in Python for time-domain simulation of power-electronic converters and converter-based systems. | <ul><li><a href="https://github.com/lonaparte/PESLite">GitHub</a></li><li><a href="https://pypi.org/project/peslite/">PyPI</a></li><li><a href="https://peslite.readthedocs.io/">Documentation</a></li></ul> | |
| [PyGeckoCircuits2](https://github.com/upb-lea/pygeckocircuits2) | A Python wrapper for GeckoCIRCUITS. |  <ul><li><a href="https://upb-lea.github.io/pygeckocircuits2/intro.html">Documentation</a></li> <li> <a href="https://github.com/upb-lea/pygeckocircuits2">GitHub</a></li> </ul> | ![](Images/pygeckocircuits2.png) |
| [transistordatabase](https://github.com/upb-lea/transistordatabase) | A unified software engineering tool for managing and evaluating power transistors |  <ul> <li> <a href="https://upb-lea.github.io/transistordatabase/main/index.html">Documentation</a></li> <li><a href="https://pypi.org/project/transistordatabase/">PyPI</a></li></ul> | ![](Images/Transistordatabase.png) |
| [Circuit Calcs](https://github.com/AJEngineering/circuit-calcs) | A single-file offline calculator collection for electronics, including power-converter, gate-drive, snubber and thermal design calculations. | <ul><li><a href="https://ajengineering.github.io/circuit-calcs/">Demo</a></li> <li><a href="https://github.com/AJEngineering/circuit-calcs">GitHub</a></li></ul> | <img src="Images/sallen-key.png" alt="Circuit Calcs Sallen-Key calculator" width="300"> |


## Drawing and Documentation

| Name | Description | Link | Screenshot |
|------|-------------|------|-------|
| [CircuiTikZ](https://github.com/circuitikz/circuitikz) | Set of macros on top of TikZ for typesetting electrical and electronic networks native to LaTeX | <ul> <li> <a href="https://github.com/circuitikz/circuitikz">GitHub</a></li> <li> <a href="https://ctan.org/pkg/circuitikz">CTAN</a></li> </ul> | ![](Images/circuitikz.png) |
| [CircuiTikZ-Designer](https://github.com/Circuit2TikZ/CircuiTikZ-Designer) | A GUI for drawing CircuiTikZ circuits  | <ul> <li> <a href="https://github.com/Circuit2TikZ/CircuiTikZ-Designer">GitHub</a></li> <li> <a href="https://circuit2tikz.tf.fau.de/designer/">Website</a></li> </ul> | ![](Images/CircuiTikZ-Designer.png) |
| [CircuiTikZ for Inkscape](https://github.com/medwatt/circuitikz_symbols) | CircuiTikZ for Inkscape | <ul> <li> <a href="https://github.com/medwatt/circuitikz_symbols">GitHub</a></li> </ul> | ![](Images/circuitikz_symbols.svg) |
| [draw.io Desktop](https://github.com/jgraph/drawio-desktop) | Multiplatform diagramming and whiteboarding tool with electronics symbols | <ul> <li> <a href="https://github.com/jgraph/drawio-desktop">GitHub</a></li> <li> <a href="https://www.draw.io">Online-Version</a></li> </ul> | ![](Images/drawio_desktop.png) |
| [draw.io Electrical Engineering](https://github.com/NicklasVraa/Draw-io-ECE/tree/master) | Drawing electrical engineering and computer-science related diagrams, such as circuits and control-architectures in draw.io. | <ul> <li> <a href="https://github.com/NicklasVraa/Draw-io-ECE/tree/master">GitHub</a></li> </ul> | |
| [Graticule](https://github.com/SunSinD/Graticule) | Browser and CLI tool that turns oscilloscope screenshots into clean vector plots, CSV data, measurement tables, XY, FFT, and Bode plots. | <ul> <li> <a href="https://sunsind.github.io/Graticule/">Website</a></li> <li> <a href="https://github.com/SunSinD/Graticule">GitHub</a></li> </ul> | ![](Images/graticule.png) |
| [Inkscape Circuit Symbols (Inkscape Extension)](https://github.com/fsmMLK/inkscapeCircuitSymbols) | Circuit Symbols as Inkscape extension | <ul><li> <a href="https://github.com/fsmMLK/inkscapeCircuitSymbols">GitHub</a></li> </ul> |![](Images/Inkscape_Circuit_Symbols.png)|
| [Inkscape Electric Symbols](https://github.com/upb-lea/Inkscape_electric_Symbols) | Electrical symbol library for the vector graphics program Inkscape. | <ul><li> <a href="https://github.com/upb-lea/Inkscape_electric_Symbols">GitHub</a></li> </ul> |![](Images/Inkscape_symbols.png)|

## Magnetics
| Name | Description | Link | Screenshot |
|------|-------------|------|-------|
| [AI-mag](https://ai-mag.github.io/) | Inductor Modeling and Design using Artificial Neural Network and Finite Element Method |  <ul><li> <a href="https://github.com/ethz-pes/AI-mag">GitHub</a></li> </ul> | ![](Images/AI-mag.png)|
| [coilEM](https://github.com/coilemdev/coilem) | Open-source 2D finite-element tool for electric motor design and simulation on macOS and Windows, with a local browser interface. | <ul><li><a href="https://coilem.com/">Homepage</a></li><li><a href="https://github.com/coilemdev/coilem">GitHub</a></li></ul> | <img src="Images/coilem-field-solution.png" alt="coilEM solved motor: 2D magnetic flux density heatmap with field lines and a Tesla scale" width="480"> |
| [Elmer](http://www.elmerfem.org/) | Finite element software for multiphysical problems including electro-thermal domains |  <ul><li> <a href="https://github.com/ElmerCSC/elmerfem">GitHub</a></li> </ul> | ![](Images/Elmer.png)|
| [FEMM](https://www.femm.info/) | A Windows finite element solver for 2D and axisymmetric magnetic, electrostatic, heat flow, and current flow problems with graphical pre- and post-processors. |  <ul><li> <a href="https://www.femm.info/wiki/HomePage">Homepage</a></li> </ul> | ![](Images/FEMM.png)|
| [FEMMT](https://github.com/upb-lea/FEM_Magnetics_Toolbox) | Python toolbox to generate preconfigured structures for FEM simulation tools in power electronics |  <ul><li> <a href="https://github.com/upb-lea/FEM_Magnetics_Toolbox">GitHub</a></li> </ul> | ![](Images/FEMMT.png)|
| [GetDP](https://getdp.info/) | GetDP is a free finite element solver using mixed elements to discretize de Rham-type complexes in one, two and three dimensions. |  <ul><li> <a href="https://gitlab.onelab.info/getdp/getdp">GitLab</a></li> </ul> | |
| [Gmsh](https://gmsh.info/) | Gmsh is an open source 3D finite element mesh generator with a built-in CAD engine and post-processor |  <ul><li><a href="https://en.wikipedia.org/wiki/Gmsh">Wikipedia</a></li><li> <a href="https://gitlab.onelab.info/gmsh/gmsh">GitLab</a></li> </ul> | ![](Images/Gmsh.png)|
| [Litz Wire Losses with FEM and MATLAB](https://github.com/ethz-pes/litz_wire_losses_fem_matlab) | Litz Wire Losses with FEM and MATLAB | <ul><li> <a href="https://github.com/ethz-pes/litz_wire_losses_fem_matlab">GitHub</a></li> </ul> | |
| [Magnet](https://mag-net.princeton.edu/) | Data Driven Methods for Magnetic Core Loss Modeling |  <ul><li> <a href="https://github.com/PrincetonUniversity/Magnet">GitHub</a></li> </ul> | ![](Images/magnet.png)|
| [Magnetic Components Toolbox MATLAB](https://github.com/otvam/magnetic_components_toolbox_matlab) | MATLAB Toolbox for Power Magnetics: Model and Optimization  |  <ul><li> <a href="https://github.com/otvam/magnetic_components_toolbox_matlab">GitHub</a></li> </ul> | |
| [Magnetic Mirroring Method with MATLAB](https://github.com/ethz-pes/mirroring_method_matlab) | Magnetic Mirroring Method with MATLAB  |  <ul><li> <a href="https://github.com/ethz-pes/mirroring_method_matlab">GitHub</a></li> </ul> | |
| [OM](https://openmagnetics.com/) | OpenMagnetics (OM) is a project providing a common language for defining any kind of magnetic for power electronics. |  <ul><li><a href="https://openmagnetics.com/">Homepage</a></li><li> <a href="https://github.com/OpenMagnetics/MAS">GitHub</a></li> </ul> | ![](Images/MAS.png)|
| [ONELAB](https://www.onelab.info/) | ONELAB is an open-source, lightweight interface to finite element software |  <ul><li> <a href="https://gitlab.onelab.info/explore/projects">GitLab</a></li> </ul> | ![](Images/ONELAB.png)|
| [Sparselizard](https://www.sparselizard.org/) | FEM simulation software |  <ul><li> <a href="https://github.com/halbux/sparselizard/">GitHub</a></li> </ul> | ![](Images/Sparselizard.png)|


## Schematics and Layout
| Name | Description | Link | Screenshot |
|------|-------------|------|-------|
| [Horizon](https://horizon-eda.org/) | Schematic and layout editor with focus on simple part management. | <ul><li> <a href="https://github.com/horizon-eda/horizon">GitHub</a></li> <li><a href="https://horizon-eda.readthedocs.io/en/latest/">Docs</a></li> </ul> | ![](Images/Horizon.png)
| [KiCad](https://www.kicad.org/) | Schematic and layout editor. |  <ul><li><a href="https://en.wikipedia.org/wiki/KiCad">Wikipedia</a></li><li> <a href="https://gitlab.com/kicad">GitLab</a></li> </ul> | ![](Images/KiCad.png)|
| [KiClearance](https://github.com/upb-lea/KiClearance) | Generate clearance rules for KiCAD by a human-readable easy-to-use table. |  <ul><li> <a href="https://github.com/upb-lea/KiClearance">GitHub</a></li> <li> <a href="https://upb-lea.github.io/KiClearance/intro.html">Documentation</a></li> </ul> | ![](Images/KiClearance.png)|
|[LibrePCB](https://librepcb.org/) | A powerful, innovative and intuitive EDA tool for everyone! | <ul><li> <a href="https://github.com/LibrePCB/LibrePCB">GitHub</a></li> <li><a href="https://librepcb.org/docs/">Docs</a></li> </ul> | ![](Images/LibrePCB.png)|


## Calculation and Automatisation
| Name | Description | Link | Screenshot |
|------|-------------|------|-------|
| [Julia](https://www.julialang.org/) | Programming language |  <ul><li><a href="https://en.wikipedia.org/wiki/Julia_(programming_language)">Wikipedia</a></li><li> <a href="https://github.com/JuliaLang/julia">GitHub</a></li> </ul> | |
| [Octave](https://www.gnu.org/software/octave/) | Numerical programming language |  <ul><li><a href="https://en.wikipedia.org/wiki/GNU_Octave">Wikipedia</a></li><li> <a href="https://gitlab.com/gnu-octave/octave">GitLab</a></li> </ul> | ![](Images/Octave.png)|
| [Python](https://www.python.org/) | Programming language |  <ul><li><a href="https://en.wikipedia.org/wiki/Python_(programming_language)">Wikipedia</a></li><li> <a href="https://github.com/python/">GitHub</a></li> </ul> | |
| [Scilab/Xcos](https://www.scilab.org/) | Numerical programming language and dynamic system simulator |  <ul><li><a href="https://en.wikipedia.org/wiki/Scilab">Wikipedia</a></li><li> <a href="https://gitlab.com/scilab/scilab/">GitLab</a></li> </ul> | ![](Images/ScilabXcos.png)|



## Control Platform

| Name | Description | Link | Screenshot |
|------|-------------|------|-------|
| [AMDC](https://docs.amdc.dev/) | Advanced Motor Drive Controller  |  <ul><li><a href="https://docs.amdc.dev/">Documentation</a></li><li> <a href="https://github.com/Severson-Group/AMDC-Hardware">Hardware GitHub</a></li><li> <a href="https://github.com/Severson-Group/AMDC-Firmware">Firmware GitHub</a></li> </ul> | ![](Images/amdc.jpg)|
| [LCB - LEA Control Board](https://github.com/upb-lea/LCB-CCB-01_LEA_Control_Board) | Control board for power electronics usage. |  <ul><li> <a href="https://github.com/upb-lea/LCB-CCB-01_LEA_Control_Board">GitHub</a></li> </ul> | ![](Images/lcb_all_pcbs_labeled.png)|
| [UltraZohm](https://docs.ultrazohm.com/) | Open Source Rapid Control Prototyping Platform  |  <ul><li><a href="https://docs.ultrazohm.com/">Documentation</a></li><li> <a href="https://bitbucket.org/ultrazohm/ultrazohm_sw/">Bitbucket</a></li> </ul> | ![](Images/ultrazohm.png)|

