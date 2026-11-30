---
title: Newsletter 2026-03
---

{{<rawhtml>}}
<div class="col-lg-8 mx-auto text-center mb-5">
    <div class="ma-logo modelica-association-logo" style="height: 150px; width: 300px; margin: auto"></div>
</div>
{{</rawhtml>}}

# Modelica Association Newsletter 2026-03

issued on November 30, 2026

{{<toc>}}

{{<rawhtml>}}
<div class="masthead-followup-icon d-inline-block mt-5">
    <i class="fa-regular fa-envelope" style="font-size:50px"></i>
</div>
{{</rawhtml>}}

## Letter from the Board

Dear Modelica, FMI, SSP, DCP, eFMI interested,

With the year coming to its closure, we can look back at a quite eventful 2026. Our two regional conferences had a combined record number of submissions and attendees. The proceedings are already available for both the [American](https://modelica.org/events/american2026/#proceedings) and the [Asian conference](https://ecp.ep.liu.se/index.php/modelica/issue/view/116). Beyond these two official events, I am very glad about the many other activities supporting our community - whether this be the [EOOLT Workshop](https://eoolt.org/2026/index.html), [ThermoSim](https://tlk-energy.de/events/thermosim-2026) for the German-speaking community, or all the activities of our organizational members. 

In retrospect, we can probably say that 2026 was the year when AI learned Modelica. Many successful endeavors were already underway in the years before, but the noticeable jump in general usability (both in frontier models and in open-source models) led now to much more widespread adoption.

What certainly helps this adoption is the openness of our standards. It has turned out to be a very wise decision to base Modelica entirely on text; the FMI standard (and all our other standards) also builds on well-established formats, which makes their integration into agentic workflows quite easy. After all, also AI agents share the same basic problems as humans do: they need to be able to communicate with each other and process each others work.

We have noticed an uptick in tools that support our standards. The growth of FMI ([298 tools](https://fmi-standard.org/tools/) and counting) is truly unstoppable, and [new Modelica tools](https://modelica.org/tools/) have also entered the field, both commercial and free. After a period of stability, this is a welcome revival.

Existing tools continue to improve at a high rate as well. A major contributor to this development is the [ITEA OpenScaling Project](https://openscaling.org/) led by Oliver Lenord (Robert Bosch GmbH). The simulation of large models could be improved in many cases by orders of magnitude. Furthermore, support for uncertainty quantification, physics enhanced neural ODEs, and credible simulation frameworks grew substantially. It would be wrong to attribute this progress to AI. It was the joint effort of many international researchers and developers. 

Whereas computer science and especially mathematics offer a closed feedback loop for AI agents, the situation is different for engineering. Here the feedback loop cannot yet be fully closed. The latency until we know whether something really works may be substantial, and failures are potentially hazardous. Practical experience is therefore much more central to our field, and especially near production there is so much intrinsic knowledge that has not been written down. As such, I expect we will still have a longer period of collaboration between human engineers and supporting AI agents.

How will these collaborations form? How much modeling will we still do ourselves, and how can we best integrate simulation into productive agentic workflows? Such questions will be addressed at our next major event: the [17th International Modelica Conference](https://modelica.org/events/modelica2027/) in Prague, Czech Republic. It will take place on **September 20-22**, and the first important deadline is the **submission of Scientific Papers on April 19**, 2027. Please take a look at the [official call for papers](https://modelica.org/events/modelica2027/CallForPapers-Modelica&FMIPrague.pdf).

Please note that we will provide **awards for the best papers** and that you can also **participate for our library award**. [Sponsors for this event](https://modelica.org/events/modelica2027/#sponsors--call-for-sponsors) are of course also highly welcome.

Naturally we expect that AI will be one of the major topics, but Modelica and FMI are multi-domain tools, and this conference has always been a great place for cross-fertilization between experts of different backgrounds. It is a place where application engineers can meet the tool developers, where a healthy mixture of industry and academia is present, and where people from automotive, aerospace, and energy can discuss their common problems.

In this spirit, my Christmas wish is that many of you are going to surprise me with your contribution!

Have a wonderful advent season!

Dirk Zimmer on November 26, 2026 \
*Chair of the Modelica Association*

{{<rawhtml>}}
<div class="masthead-followup-icon d-inline-block mt-5">
    <i class="fa-solid fa-building-columns" style="font-size:50px"></i>
</div>
{{</rawhtml>}}

## Modelica Association

<!-- TODO: news from the Modelica Association and its projects (FMI, SSP, DCP, eFMI, ...) -->

### FMI Project News

{{<rawhtml>}}
<p style="text-align:center"><img src="FMI-logo.png" alt="FMI Standard" width="35%"></p>
{{</rawhtml>}}

#### Celebrating 300 Tools supporting FMI listed on the FMI Tools Page

{{<rawhtml>}}
<p style="text-align:center"><img src="300toolsFMI.png" alt="300 tools listed on the FMI tools page!" width="50%"></p>
{{</rawhtml>}}

The FMI Project is happy to celebrate the 300th tool listed on the [FMI tools page](https://fmi-standard.org/tools/).
There you can search and filter for tools w.r.t. name, FMI version (1.0, 2.0, 3.) support, CS vs. ME Support, Open Source vs. Commercial tools, Layered Standards support.

Some statistics: 

- 274 tools supporting FMI 2.0, already 120 tools supporting FMI 3.0 (very fast growing!)
- 215/158 tools supporting Co-Simulation FMUs (Import/Export), 95/61 supporting Model Exchange FMUs, 7/2 supporting Scheduled Execution FMUs
- 280 tools supporting Windows, 200 Linux, 64 MacOS, 32 Source Code
- 218 commercial, 81 open source tools
- 116 tools with Graphical User interface, 100 with Command Line Interface, 57 Libraries / Plug-Ins
- 12 tools supporting FMI-LS-BUS, 7 FMI-LS-DAE, 2 FMI-LS-REF, 2 FMI-LS-STRUCT, 2 FMI-LS-WASM, 10 FMI-LS-XCP

Thanks to all tool vendors and open source projects that have contributed to that success!

#### Looking back at the American and Asian Modelica & FMI Conferences 2026

The Asian and American Modelica and FMI Conference in September and October 2026 showed high international interest and usage of FMI in China / Asia and the Americas!

At the Asian Conference, FMI Project Leader Christian Bertsch gave an FMI beginners' tutorial (Material available on [GitHub](https://github.com/modelica/fmi-beginners-tutorial-2026)), and a Keynote "[15 Years Functional Mock-up Interface - a Journey from FMI 1.0 to 3.0 and the Road Ahead](https://fmi-standard.org/assets/literature/Asian_Modelica_and_FMI_Conference_2026/FMI_Keynote.pdf)" All the FMI related papers and presentations are listed on the [literature page](https://fmi-standard.org/literature/) of the FMI Project website.

At the American Conference, the FMI-LS-DAE working group presented their paper "[Towards an FMI Layered Standard for DAE: Applications for Simulation and Optimization](https://arxiv.org/abs/2606.22544)", which won the best paper award. Congratulations to the whole author team! 
All papers from the American Conference are available in the preliminary proceedings [on the conference website](https://modelica.org/events/american2026/).

#### News on FMI Layered Standards

##### FMI Layered Standard for Structured Data (FMI-LS-STRUCT) v1.0.0 Release

The FMI Project is happy to announce the release of the FMI Layered Standard for Structured Data (FMI-LS-STRUCT) v1.0.0.

{{<rawhtml>}}
<p style="text-align:center"><img src="FMI-LS-STRUCT.png" alt="FMI-LS-STRCUT v1.0.0 Release" width="50%"></p>
{{</rawhtml>}}

This is the first release of the FMI Layered Standard for Structured Data (FMI-LS-STRUCT) on top of the FMI 3.0 Standard.

It is focused on the definition of sampled maps:
- Maps sampled on rectilinear grids
- Maps sampled on irregular grids
The specification of version 1.0.0 is published at https://fmi-standard.org/fmi-ls-struct/1.0.0/.

Many thanks to the whole development team, and especially to the Working Group Leader Klaus Schuch!

##### FMI Layered Standard for Network Communication (FMI-LS-BUS) Release Candidate v1.3.0-rc.1 

The FMI project is happy to announce the publication of a Release Candidate 1 of the FMI Layered Standard for Network Communication (FMI-LS-BUS) v1.3.0-rc.1!

{{<rawhtml>}}
<p style="text-align:center"><img src="roadmap.svg" alt="FMI-LS-BUS Release Roadmap" width="75%"></p>
{{</rawhtml>}}

This version includes the common Physical Signal Abstraction that fits for all bus types and the Network Abstraction that currently supports CAN, CAN FD, CAN XL, FlexRay, Ethernet, and LIN. Please note that v1.3.0-rc.1 release contains also the new v1.2.0-rc.1 and v1.1.0-rc.3.

Many thanks to the whole FMI-LS-BUS Working group (with members from Akkodis, Altair, AVL, Beckhoff Automation, Bosch, dSPACE, PMSF IT Consulting Pierre R. Mai, Siemens Digital Industries Software, tracetronic GmbH, Renault Group, and VECTOR Informatik) and especially to Benedikt Menne for the release work!

Learn more here: https://github.com/modelica/fmi-ls-bus/ and https://github.com/modelica/fmi-ls-bus/releases/tag/v1.3.0-rc.1

##### FMI-LS-BUS Presentation at HdT Software-in-the-Lopp 2026 Conference, Munich Dec 2/3 2026

Members of the FMI Project will present and demonstrate the latest development of FMI-LS-BUS at the Software-in-the-Lopp 2026 Conference by Haus-der-Technic in Munich December 2/3 2026. More information [here](https://www.hdt.de/software-in-the-loop-2026-vv00014/)

##### FMI-LS-BUS Web-Event 15.12.2026 15:00-17:00 CET

The FMI Project will present and demonstrate the latest development w.r.t. FMI-LS-BUS in an online event that is open to the public.

{{<rawhtml>}}
<p style="text-align:center"><img src="FMI-LS-BUS-event.png" alt="FMI-LS-BUS Online Event" width="75%"></p>
{{</rawhtml>}}

You can register for free here: https://www.linkedin.com/events/7525648417478361090/

##### Pre-Release of FMI Layered Standard for Differential-Algebraic Equations (FMI-LS-DAE) v1.0.0-alpha.1


{{<rawhtml>}}
<p style="text-align:center"><img src="FMI-LS-DAE.png" alt="FMI-LS-DAE v1.0.0-alpha pre-release" width="35%"></p>
{{</rawhtml>}}

The FMI Project is happy to announce the first alpha pre-release of the FMI Layered Standard for Differential-Algebraic Equations (FMI-LS-DAE), which allows FMI 3.0 Model Exchange FMUs to expose their model equations as a semi-explicit index-1 system of differential-algebraic equations (DAE) instead of an ordinary differential equation (ODE) system.

Many thanks to the whole working group and especially to the working group leaders Andreas Heuermann (Santa Anna Research Institute) and Joel Andersson (FMIOPT)!

Summary: In addition to the continuous states of FMI 3.0 Model Exchange, this layered standard introduces algebraic variables and the corresponding residual equations, which are solved by the importer instead of inside the FMU. The additional information is described in the layered standard manifest file, which is part of the FMU archive, so that no extension of the FMI 3.0 C API is needed. A structural parameter declared by the FMU lets the importer switch between the classical ODE mode and the new DAE mode, which keeps such FMUs usable by importers that do not support this layered standard.

Key features:
*   A layered standard manifest stored inside the FMU at /extra/org.fmi-standard.fmi-ls-dae/fmi-ls-manifest.xml, defined by the XML schema fmi3LayeredStandardDaeManifest.xsd.
    Declaration of the algebraic variables and of the residual equations of the DAE in the manifest, together with the model structure and the dependencies of outputs, continuous state derivatives, event indicators and residuals. The dependency information preserves the sparsity of the DAE system, which is lost in the corresponding reduced ODE system.
*   A structural parameter `enableDAEModeParameter` that switches the FMU between ODE mode and DAE mode. An FMU implementing this layered standard is at the same time a valid FMI 3.0 Model Exchange ODE FMU and defaults to ODE mode, so that importers that do not support this layered standard can use it unchanged.
    No extension of the FMI 3.0 C API is required. Algebraic variables and residuals are exchanged through the existing FMI 3.0 getter and setter functions.

Exporting a model in DAE form addresses a number of long-standing issues:

*   Models can be exported without internal index reduction, which can improve accuracy through better handling of drift.
*    Local nonlinear solvers inside the FMU become unnecessary, avoiding mismatches between local and global error tolerances.
*    The sparsity of the original equation system is preserved instead of being lost during the reduction to an ODE, which allows importers to exploit sparsity for better performance.
*    The cost of the symbolic DAE-to-ODE transformation is avoided, which is particularly relevant for very large models, such as simulation models representing power grids on a national or larger scale.

For the full picture please check out the preprint of our paper “Towards an FMI Layered Standard for DAE: Applications for Simulation and Optimization”, presented at the American Modelica and FMI Conference 2026, on arXiv: https://arxiv.org/abs/2606.22544. It also reports successful tests in the following tools: CasADi, Dymola, FMIOPT, fmusim, Simcenter Twin Activate, and MOO (the dynamic optimization tool of OpenModelica).

As an alpha pre-release, the specification is published for review and for prototype implementations, and it is still subject to change before the v1.0.0 release. Known limitations of this version are the restriction to semi-explicit index-1 DAEs, the consistent initialization in DAE mode, and the handling of discontinuities and events, which the working group is actively discussing. Feedback from tool vendors and users is very welcome and is best provided as an issue in the FMI-LS-DAE GitHub repository.

You can inspect the specification of this pre-release here: https://modelica.github.io/fmi-ls-dae/v1.0.0-alpha.1/ and the current development version here: https://modelica.github.io/fmi-ls-dae/main/

For the general concept of Layered Standards to the FMI Standards see this paper: https://doi.org/10.3384/ecp204381

Learn more on the Release page on Github.

##### FMI Layered Standard WASM (FMI-LS-WASM) draft

{{<rawhtml>}}
<p style="text-align:center"><img src="FMI-LS-WASM.png" alt="FMI-LS-WASM Draft" width="35%"></p>
{{</rawhtml>}}


In recent time Web Assembly (WASM) has attracted a lot of interest due to the full portability and memory safety through inherent sandboxing. These features are also particularly interesting for FMI.

A working group led by Pierre Mai (PMSF IT Conuslting) and Torsten Sommer (Dassault Systems) within the FMI Project has created a first prototype draft for Web Assembly support of in FMI in the form of a Layered Standard, based on the Functional Mock-up Interface 3.0 standard for the exchange of simulation models. It presents a mapping of the FMI 3.0 C API to the WebAssembly Component Model interface description language (WIT).

Note that this draft is being worked on actively, and thus is subject to change without notice.

The FMI 3.0 Layered Standard WebAssembly is currently maintained on GitHub and is published here: https://github.com/modelica/fmi-ls-wasm

Also included are examples show-casing the WIT definitions, using Rust, C and WAT implementations.

First prototypes are already in development and used to evaluate and benchmark the different concepts that are being discussed.

*This article is provided by Christian Bertsch for the [FMI Project](https://fmi-standard.org/)*

---

### eFMI® Project News

#### eFMI® Standard 1.0.0 Beta 2 released

![MAP eFMI® members](eFMI-logo-and-members.png 'MAP eFMI® members')

The next [candidate-draft](https://www.efmi-standard.org/standard/#release-cycle-and-versioning), the *eFMI® Standard 1.0.0 Beta 2*, for the first official release of the *eFMI® Standard* has been released! You can download it from the [eFMI home page](https://www.efmi-standard.org/).

This is the second Beta release, continuing the chapter-wise finalization of the *eFMI® Standard 1.0.0*. This time *"Chapter 3. Guarded Language for Embedded Control (GALEC)"* is finalized (Beta 1 finalized *"Chapter 5. Behavioral Model Representation"*).

The GALEC specification has been significantly extended and refined to achieve semantic completeness; the main features of the GALEC specification are:

 - Complete well-formedness and execution semantic rules, whose main concepts are formally defined and mandatory analyses backed by constructive definitions (e.g., graph-based pseudoalgorithms).
 - Clear requirements, avoiding optional feature levels, essentially distinguishing only "must" and "must not".
 - Clear separation between normative rules and non-normative examples and rationales. The latter provide a comprehensive overview of language design choices, their consequences, and potential optimizations and design-alternatives for compliant tooling.
 - Guarantees on program side-effects, maximum algorithmic operations (i.e., termination) and memory consumption, safe indexing, and strict error-handling. GALEC programs are deterministic and well-defined without undefined behavior.
 - Advanced control- and data-flow rules guaranteeing proper initialization and state usage.
 - Error signaling concept part of ordinary control-flow (no exceptions) enabling delayed error-handling without the risk of missing numerical issues, even if such only occur within a subexpression whose result is not assigned.
 - Simple name space and scoping concept without shadowing.
 - Explicit operators and functions; no implicit type conversions or operator or function overloading.
 - Dedicated multi-dimensional arithmetic operators for all kinds of multidimensional and scalar operands combinations.
 - Definition of commutable statements enabling target specific concurrent execution.
 - Rich set of built-in functions for typical mathematical operations (such as solving linear equation systems or interpolation) and to abstract from target environment specific characteristics (such as type ranges), properly integrated with the error handling concepts.
 - Online recalibration and input-dependent (re)initialization with well-defined levels of variabilities.
 - Well-defined block-interface and life-cycle, defining how to utilize (i.e., system-integrate) GALEC programs.

In addition to *"Chapter 3. Guarded Language for Embedded Control (GALEC)"*, Beta 2 introduces proper syntax highlighting for listings, in particular GALEC programs, and finalizes all appendices:

 - *"Appendix A: Implementation of GALEC built-in functions"*: Portable reference implementation of the GALEC built-in functions, except `solveLinearEquations` and `interpolation1/2/3D`, in GALEC with target platform specific semantic (like type ranges) highlighted as embedded pseudocode fragments.
 - *"Appendix B: Legal information"*: Copyright, licensing, registered trademarks, colophon (fonts and tooling used to write the standard), and disclaimer.
 - *"Appendix C: Normative references"*: Precise definition of referenced standards, including revisions, corrigenda, errata, amendments, etc.

There are only minor improvements in the other chapters; they will be focused on and finalized in individual future Beta candidate-drafts.

If you have any general questions, feedback or improvement proposals for the *eFMI® Standard*, please follow the [reporting specification issues and new feature requests guidelines on our website](https://www.efmi-standard.org/standard/#reporting-specification-issues-and-new-feature-requests) or contact us on our public mailing list, [`efmi-info@googlegroups.com`](https://groups.google.com/g/efmi-info) (no Google account required).

**Your feedback is very welcome!**

#### eFMUs on STM32®/ARM® Cortex-M® microcontrollers

![eFMI® for STM32®/ARM® Cortex-M® microcontrollers](eFMI-for-SMT32-microcontrollers.png 'eFMI® for STM32®/ARM® Cortex-M® microcontrollers')
_**Top left & bottom right:** Modelica model & derived eFMI STM32 firmware in Dymola & STM32CubeIDE; **Bottom left & top right:** MiL simulation of CHiL setup & actual measurements in Digilent WaveForms._

A new [open source repository on GitHub](https://github.com/ALSETLab/efmi-pss-use-case) provides a general template workflow for system integration of eFMUs on STM32®/ARM® Cortex-M® microcontrollers. The application for power system stabilizers has been presented at the [American Modelica & FMI Conference 2026](https://modelica.org/events/american2026/) in the paper *"Real-time Simulation and CHiL Testing of Power System Stabilizers on Microcontrollers with Modelica and eFMI"* (see the linked repository for details).

The demonstrated workflow considers all tasks of going from a Modelica model to safety-critical, hard real-time microcontroller execution: MiL, SiL & HiL testing; MISRA C:2023 and SEI CERT C Coding Standard compliance; Pin, clock, and timer setup; Integration of eFMU production code with STM32®/ARM® Cortex-M® hardware abstraction layer (HAL) code; systematic error detection (e.g., overruns, error signals, etc).

*This article is provided by Christoff Bürger ([Dassault Systèmes](https://www.3ds.com/), Christoff.Buerger@3ds.com)*

### OpenSCALING - Breakthrough Innovations for Modelica, FMI, SSP, eFMI

![OpenSCALING logo](OpenSCALING_logo.png)

[ITEA project OpenSCALING](https://openscaling.org/) impressed the reviewers with break-through innovations and broad tool support for enhanced MA standards.

On 12 November 2026, the OpenSCALING consortium presented its project outcomes at the final ITEA review. Ten industrial applications from the energy, aviation, automotive and buildings sectors illustrated the key achievements of the work packages: large-scale system modelling, PeNODEs (physics-enhanced neural ODEs), uncertainty quantification and credible workflows. Breakthrough innovations in the translation of Modelica models include keeping the translation effort independent of array size and allowing arrays to be resized after translation. This drastically reduces translation time, raises the feasible model size by orders of magnitude in the number of states and equations, and makes FMI models more flexible. Tool improvements can be assessed with the published [benchmark models](https://gitlab.liu.se/openscaling/work-products/d3.2-open-source-benchmark-models-for_lss). In addition, PeNODEs achieved simulation speed-ups of 12–820 times. New browser-based Modelica tools enable responsive web applications for flexible system configuration, sizing and evaluation, with Modelica models simulated in the background.

The project proposes LS-VVUQ, a draft layered standard for [Verification, Validation and Uncertainty Quantification](https://d2-1-uq-layered-standard-39ee06.gitlab-pages.liu.se) that applies to FMI, SSP and the Modelica language. One industrial demonstration is a driver-in-the-loop truck simulator which uses the credibility metadata carried with the models to assess how trustworthy its real-time simulations are. Commercial and open-source tools already support LS-VVUQ and its integration into the credible simulation process.

*This article is provided by Oliver Lenord (OpenSCALING project leader)*

<!-- END Modelica Association -->

{{<rawhtml>}}
<div class="masthead-followup-icon d-inline-block mt-5">
    <i class="fa-solid fa-users" style="font-size:50px"></i>
</div>
{{</rawhtml>}}

## Conferences and user meetings

<!-- TODO: Conferences and user meetings -->
### Modelon Innovate 2027

![Modelon Innovate 2027](modelon-innovate-2027.png)

**Physics-Driven. Agent-Powered.**\
**April 21-22, 2027 | Clarion Malmö Live | Malmö, Sweden**

Modelon Innovate brings together Modelon customers, partners, and industry experts for two in-person days of insight, education, and connection.

The event agenda is now taking shape, with [keynote speakers and featured sessions](https://www.modelon.com/https://www.modelon.com/innovate-2027/speakers/) starting to be announced. Attendees can look forward to customer success stories, industry-focused presentations, partner perspectives, product updates, and discussions exploring the future of simulation and AI-enabled engineering.

Participants will also gain practical knowledge through hands-on training led by Modelon experts, with sessions focused on Modelon Impact workflows, Modelica-based skills, troubleshooting, and applying new capabilities to real-world engineering challenges.

Explore the growing agenda and secure your spot on the [Modelon Innovate website.](https://www.modelon.com/innovate-2027/) 

*This article is provided by Lauren Caris ([Modelon](https://modelon.com/))*

### American Modelica & FMI Conference 2026: a report from Atlanta

![Participants of the OpenModelica Workshop](american2026-openmodelica-workshop.jpg)

*Participants of the OpenModelica Workshop.*

The **American Modelica & FMI Conference 2026** brought our community together at Georgia Tech in Atlanta on October 12–14. Organized by NAMUG with the Modelica Association, it featured six workshops, two keynotes, 27 paper presentations, and eight industrial presentations.

The conference featured two keynotes. In the first, Oliver Lenord (Bosch) explored how open standards enable larger, faster, and more credible simulations. The second keynote, by Daniel Mikkelson (Idaho National Laboratory), addressed nuclear-system modeling for integrated energy systems. Technical sessions ranged from FMI and emerging tools to buildings, power systems, automotive applications, and data centers. A new track broadened the discussion to equation-oriented languages beyond Modelica.

Congratulations to Elmir Nahodovic and coauthors for the Best Paper, “Towards an FMI Layered Standard for DAE,” and to Md Nazmul Hassan Chowdhury and Luigi Vanfretti for the Best Student Paper, “MMChvdcLibrary.”

Thank you to our hosts, presenters, workshop organizers, reviewers, and sponsors. [Presentation slides](/events/american2026/presentations/) and [conference highlights and photos](american2026-recap/) are available. Final proceedings will be published by Linköping University Electronic Press.

*This article is provided by Luigi Vanfretti ([Rensselaer Polytechnic Institute](https://www.rpi.edu/)).*

<!-- END Conferences and user meetings -->

{{<rawhtml>}}
<div class="masthead-followup-icon d-inline-block mt-5">
    <i class="fa-solid fa-industry" style="font-size:50px"></i>
</div>
{{</rawhtml>}}

## Vendor news

<!-- TODO: Vendor news -->

### New Agentic AI Capabilities in Modelon Impact Expand Access to Physics-Based Simulation

Modelon recently introduced new agentic AI capabilities in **Modelon Impact**. A built-in AI Agent works directly within the simulation environment, helping users create and modify models, troubleshoot issues, set up experiments, run simulations, analyze results, and generate visualizations using natural-language prompts. Rather than simply answering questions, the agent actively participates in engineering workflows. A video shows the AI Agent in action inside Modelon Impact:

{{<rawhtml>}}
<div style="max-width: 620px">
    <div style="position: relative; padding-bottom: 56.25%; height: 0">
        <iframe src="https://player.vimeo.com/video/1247842510?dnt=1" title="Modelon Impact AI Agent demonstration" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0" allow="fullscreen; picture-in-picture" allowfullscreen loading="lazy"></iframe>
    </div>
</div>
<p><a href="https://vimeo.com/1247842510">Watch the video on Vimeo</a></p>
{{</rawhtml>}}

Modelon also introduced the **Modelon AI Connector**, which enables external AI agents to interact with Modelon Impact through the Model Context Protocol (MCP), so that they can access validated Modelica-based models, execute simulations, and incorporate physics-based results into broader engineering workflows. [Learn more and watch the videos.](https://www.modelon.com/blog/physics-for-every-engineer-key-takeaways-from-modelons-capital-markets-day-2026/)

**Data center simulation in Australia and New Zealand:** Modelon has entered a value-added reseller agreement with [Simetrix Digital Technologies](https://www.simetrixdt.com/) (SimetrixDT) to expand access to advanced system simulation solutions for the rapidly growing data center market in Australia and New Zealand. Through the [partnership](https://www.modelon.com/blog/modelon-and-simetrixdt-expand-access-to-data-center-simulation-in-australia-and-new-zealand/), SimetrixDT will offer Modelon’s simulation portfolio, including Modelon Impact and the [Modelon Data Center Library](https://www.modelon.com/blog/introducing-the-data-center-library-for-modelon-impact/), which provides validated Modelica-based models for data center cooling, thermal management, and infrastructure systems.

*This article is provided by Lauren Caris ([Modelon](https://modelon.com/))*

### Dymola 2027x

![Dymola 2027x](D2027x-small.png)

We are pleased to announce that Dymola 2027x has been released on Friday, 27 November 2026.
Summary of key features:

**Model development and Simulation**
- Enhanced simulation summary report
- FMI enhancements – including support for FMI-LS-DAE

**Model experimentation**
- Uncertainty Quantification and credibility using SSP layered standard

**Other**
- Library enhancements - including new Redox Flow Battery Library
- eFMI support for STM32 / Arm Cortex-M micro-controller eco-system
- Support for Modelica Language Specification version 3.7

See [latest release](https://www.3ds.com/products/catia/dymola/latest-release) for more details.

*This article is provided by Dan Henriksson ([Dassault Systèmes](https://www.3ds.com/products/catia/dymola))*

### Dymola Redox Flow Battery Library

With the release of Dymola 2027x, we introduce the **Redox Flow Battery Library** for the dynamic simulation of redox flow battery (RFB) systems.

![Redox Flow Battery System Model](DS_RFB_system_model_620x390.png)

The library covers the complete system hierarchy, from electrochemical cells and stacks to system-level components such as tanks, pumps, pipes, and valves. Its modular architecture allows users to select and combine different model formulations according to their application, balancing model detail and computational efficiency.

Electrochemical models account for local ion concentrations and different formulations of activation and concentration overpotentials. Configurable electrolyte media provide concentration-dependent thermodynamic, transport, and electrochemical properties. Ready-to-use media for vanadium- and iron-based electrolytes are included, while the framework also supports the implementation and investigation of other electrolyte formulations and multiple redox couples. Both scaled and spatially discretized stack models are available, including the representation of shunt currents and their effects on battery operation.

The library supports a range of applications, from cell and stack design and optimization to system performance analysis and the development of control strategies.

*This article is provided by Claas Heckel ([Dassault Systèmes Deutschland GmbH](https://www.3ds.com/))*

### Xcelerate26: SimulationX User Event Explores AI-Enhanced Engineering Workflows

The SimulationX user community met on 11 November 2026 at Keysight Technologies in Böblingen, Germany, for [Xcelerate26](https://www.xpincorporated.com/xcelerate26), a user event organized with XPI. The event brought together SimulationX users, partners and engineering experts to exchange experiences, explore application developments and discuss the future direction of system simulation.

A key contribution from Keysight Technologies was the session SimulationX 2026 – New Features and Development Roadmap, which presented recent platform enhancements and provided an outlook on the planned developments for SimulationX 2027. Particular attention was given to the integration of Artificial Intelligence into engineering workflows.

The SimulationX 2027 outlook introduces an AI-assisted approach built around a Model Context Protocol (MCP) server, enabling external AI agents to interact with SimulationX through its COM interface. The planned capabilities include an integrated AI assistant, inline assistance within the modelling environment, and support for engineering tasks such as model interpretation, parameter insights, result comparison and study preparation. The approach also considers organization-approved AI providers, allowing users to work within their established AI environments.

These developments reflect an evolving direction for Modelica-based engineering tools: combining established physical modelling and simulation capabilities with AI-assisted interaction and analysis, while keeping engineers in control of their models and engineering decisions.

[Click here](https://lnkd.in/p/dpfyaVxM) to view some pictures from the event. 

_This article is provided by Majid Aziz ([Keysight](https://www.keysight.com/))_


### TECHNIA releases an MCP server for Dymola

TECHNIA has released the first version of its MCP server for Dymola. Any AI assistant that supports the Model Context Protocol (MCP) can now work directly in your local Dymola installation, alongside your existing libraries and licence.

#### Key features

- **Libraries and models:** load libraries, extend the MODELICAPATH, read class text and dependencies, modify and save models.
- **Build and simulate:** create, check, debug and translate models, set experiment settings and parameters, simulate, linearise, create and run `.mos` scripts, export FMUs.
- **Results:** open result files, read signals, extract initial and final values, apply signal operators, create and export plots.
- **Session handling:** start and stop Dymola, choose between installed versions, clean up orphaned sessions, return error logs.
- **Data under your control:** the server runs locally with the AI model you choose, including one on your own hardware, so your AI policy, not a vendor's, governs your IP.
- **Works with existing tools:** it adds to any MCP servers you already use rather than replacing them.

Contact [David Briant](mailto:david.briant@technia.com) or visit the [TECHNIA Dymola MCP page](https://www.technia.com/en/mbse/software/dymola-mcp-server/) for a demonstration or trial.

*This article is provided by David Briant ([TECHNIA](https://www.technia.com/))*

### OpenModelica 1.28.0 in Preparation

The next [OpenModelica](https://openmodelica.org/) release, 1.28.0, is in preparation. Its highlights:

* **OpenModelica in the web browser** with nothing to install: OMEdit (with an optional AI assistant), OMShell, OMNotebook, OMPlot and a simulator with 3D animation, all compiled to WebAssembly and run locally in the browser.
* **FMI 3.0 export and import**: OpenModelica exports FMI 3.0 FMUs for Model Exchange and Co-Simulation, and OpenModelica and OMSimulator import them.
* **Modelica 3.7** support in the frontend (`--std=3.7`), for example unitful literals and `nthRoot`.
* **OMEdit**: Figure and Plot annotations, an array parameter editor, dark mode, UML class diagrams and Modelica Language Server integration.
* **Simulation**: the solver is now chosen automatically by default (`-s=auto`), with CVODE replacing DASSL as its choice for most models, simulations free their memory through reference counting instead of a garbage collector, and the new backend supports resizable arrays.

OpenModelica developers take part in the FMI-LS-DAE and FMI-LS-WASM working groups, and 1.28.0 contains first prototypes of both layered standards. Models in DAE mode can be exported following the FMI-LS-DAE v1.0.0-alpha.1 draft, and OMSimulator can import them. FMUs can also be exported with a WebAssembly binary, optionally alongside native binaries for Linux, macOS and Windows, following the early FMI-LS-WASM draft, which is still being worked on and may change without notice.

You can try this now on the [OpenModelica web playground](https://playground.openmodelica.org/demo/). For example, open the [district heating example in DAE mode](https://playground.openmodelica.org/demo/simulator/index.html?id=districtheating), simulate it and export it as an FMU.

{{<rawhtml>}}
<p style="text-align:center"><img src="OpenModelica-web-FMU-export-dialog.png" alt="FMU export dialog of the OpenModelica web playground" width="35%"></p>
<p style="text-align:center"><em>FMU export dialog of the OpenModelica web playground with FMI-LS-DAE and FMI-LS-WASM export</em></p>
{{</rawhtml>}}

*This article is provided by Andreas Heuermann for the [OpenModelica](https://openmodelica.org/) project*

### ODE+: Buildings Library 14 in the browser, a new look for the MSL and interactive simulation in beta

In addition to the features described in the [previous issue](https://modelica.org/newsletter/2026-02/), [ODE+](https://www.ode.plus) Component has added the following since August. Details and short videos are in the [ODE+ changelog](https://www.ode.plus/en/changelog).

- **Buildings Library 14, compiled in the browser:** Models that call external C functions are now compiled to WebAssembly and simulated in the browser. 556 of the 614 examples of the Buildings Library 14.0.0 (91%, up from 69% with Buildings 13) and 211 of the 216 examples of ThermofluidStream 1.4.1 run on the user's own machine, without waiting for a server.
- **A new design system for the MSL icons:** An optional redesign gives the Modelica Standard Library icons one color system with consistent saturation across physical domains and a light and a dark variant of every color; 107 fluid and thermal icons were redrawn in the same style. Only the display changes; the Modelica code is not modified.

![Buildings.Examples.SimpleHouse open in ODE+](ode-plus-buildings-libraries.jpg)

- **Parameter studies:** A parameter sweep shows every run in one chart, and MultiBody results replay in 3D next to their charts on one shared timeline.
- **Interactive simulation (closed beta):** Modelica models are compiled to a WebAssembly FMU and run live in the browser, and parameters can be tuned while the model runs. Knobs, sliders, gauges, lamps and a four-channel scope on the diagram are linked to model variables and can be operated by touch, keyboard or a gamepad.
- **Custom instruments and 3D assets (closed beta):** The ODE+ Figma plugin turns a control or display drawn in Figma into a live instrument. A 3D Model instrument imports public Onshape assemblies, robots from MuJoCo Menagerie and ROS packages, or the user's own CAD exported as glTF, OpenUSD or URDF, and each part is linked to a model variable.

![Interactive simulation (closed beta): a rover model running live in the browser, driven from a gamepad instrument, accelerating with A, then braking with B, while the scope plots motor power and battery current](ode-plus-interactive-simulation.gif)

- **Working together:** In a shared task, team members can follow each other live and see the other person's cursor and edits. Comments are pinned to the diagram, with mentions and replies.
- **AI copilot and MCP server:** The assistant in the side panel reads the open model and answers questions about it, builds or changes a model from a description, and can be asked to fix a failed run. The renewed ODE+ MCP server lets external AI clients sign in with OAuth, then create, check and simulate models and read the results; setup instructions are in the [ODE Modelica MCP Server repository](https://github.com/odeplus/MCP).
- **iPad, touch and languages:** The whole workflow, from building a model to reading its results, works on an iPad with a finger or Apple Pencil and without a keyboard. The interface is available in English, Chinese, German and Japanese.
- **Free for teaching:** Teachers and students at universities worldwide can use ODE+ free of charge during their courses. In the winter semester 2026/27, the Technical University of Munich (TUM) is again using ODE+ in its Modelica teaching.
- **Coming next:** A Team plan for organizations, building on the team spaces described in the previous issue.

Questions and feedback are welcome at [contact@ode.plus](mailto:contact@ode.plus).

*This article is provided by Dr. Yang Ji ([orthogonal GmbH](https://www.ode.plus))*

### Wolfram System Modeler: Video Series on Agentic Skills

![Developer Discussions: Agentic Skills video series](system-modeler-agentic-skills-video-series.jpg)

[Wolfram System Modeler](https://www.wolfram.com/system-modeler/) provides a set of agent skills that let AI coding assistants such as Claude Code or Codex create, validate, simulate, diagnose and document Modelica models.

The skills use the System Modeler kernel for compilation and simulation, and results can be analyzed in the Wolfram Language through the Wolfram MCP server. The skills are released under the MIT license on [GitHub](https://github.com/WolframResearch/system-modeler-ai-toolkit).

In the video series [Developer Discussions: Agentic Skills](https://www.youtube.com/playlist?list=PLDoLu2s-YHDY), System Modeler developers Ankit Naik and Leonardo Laguna Ruiz use the skills on live problems:

1. [Building models](https://www.youtube.com/watch?v=wXld8l1mdIg&list=PLDoLu2s-YHDY): a Chua circuit, a five-link pendulum, a thermosiphon and a Hoberman mechanism
2. [Analyzing models](https://www.youtube.com/watch?v=7eHo4IM1q3o&list=PLDoLu2s-YHDY): linearization and LQR control of a gyroscopic monorail
3. [Connecting models to real-world applications](https://www.youtube.com/watch?v=eKq9EdMeBgs&list=PLDoLu2s-YHDY): Arduino sensors, OPC UA and CAN
4. [Debugging slow models](https://www.youtube.com/watch?v=UR0YabxpYJQ&list=PLDoLu2s-YHDY)
5. [Sharing models through FMI](https://www.youtube.com/watch?v=O78MzUSZeVA&list=PLDoLu2s-YHDY)

Try the skills with a [free 30-day trial of Wolfram System Modeler](https://www.wolfram.com/system-modeler/trial/), and follow [System Modeler on LinkedIn](https://www.linkedin.com/showcase/wolfram-systemmodeler/) for news.

*This article is provided by Ankit Naik ([Wolfram Research](https://www.wolfram.com/system-modeler/))*

### TLK-Thermo: Exploring AI-Assisted Modelica Modeling with TMODE

![TLK-Thermo Logo](TLK-Thermo_Logo.svg)

Building models, configuring variants, running simulations and evaluating results: AI agents can speed up many of these tasks or even automate them. TLK is exploring this with **TMODE** (TLK Modelica Development Environment). TMODE is based on Dymola and OpenModelica and brings modeling, simulation and generative AI together in Visual Studio Code.

In TMODE, agents create, modify, connect and simulate models through standardized tool interfaces. Model checks run after every modification, so errors in syntax, structure and parameterization are found and fixed early. Engineers can then focus on assessing and interpreting the results.

The agents should produce models that are physically sound as well as syntactically correct. For this they can access a curated knowledge base with thermodynamic expertise, model information (e.g., from the TIL library) and application guidelines. The knowledge base is still being developed. TLK is investigating Retrieval-Augmented Generation (RAG) and structured Markdown databases such as LLM-Wiki for it. TMODE thus combines generative AI with TIL components and documented domain knowledge.

The user stays in control at all times. Generated Modelica code can be reviewed and edited in the diagram view or directly in the source code, with syntax highlighting and linting. Agents can only access the directories the user has explicitly shared with them.

TMODE is currently a prototype that TLK uses internally in day-to-day development and keeps improving. If you are interested in AI-assisted model development or would like to contribute your own workflows and use cases, please contact [Christian Schulze](mailto:c.schulze@tlk-thermo.com).

![TMODE](TMODE.png 'Example of TMODE')

#### TIL Toolkit

TLK-Thermo has released the **TIL Toolkit**, a collection of practical tools designed to simplify working with the TIL Suite in Dymola. The toolkit includes functions for recurring modeling, analysis and visualization tasks in the field of thermal system simulation and supports common engineering workflows. [Learn more about the current functions of the TIL Toolkit.](https://www.tlk-thermo.com/fileadmin/user_upload/CompanyFiles/Publications/TILToolkit.pdf)

*This article is provided by Lisa Busche, [TLK-Thermo GmbH](https://www.tlk-thermo.com/en/)*

### MLQT 2026.6: Modelica Library Quality Toolkit, now on Linux, in CI and for AI agents

MLQT, the open-source Modelica Library Quality Toolkit project, released version 2026.6 in November 2026. It is the fourth release since July, and the result of a determined push to extend the projects capabilities.

MLQT started as a Modelica-aware Git and SVN client, it is still that plus a command line tool for your CI builds and an MCP server for your agents. It sits between your Modelica editor, or agent, and the repository, formatting files consistently so commits hold only real changes. Its parser also drives style checking, static analysis, impact analysis and tracking of external resources.

#### What is new since July

**A quality gate for CI.** The new `mlqt` command runs the desktop app's checks headless. A baseline records a library's existing findings as accepted debt, and later checks report only what is new, so a library can never get worse. Reports come in SARIF, JUnit, TeamCity, markdown and GitHub pull-request formats, and a pre-commit hook is included. Rules can be suppressed in the source with an `__MLQT` annotation.

**Static analysis without false alarms.** One set of analyses needs only the library's own source: unused classes and imports, shadowed declarations, `uses` annotations and `package.order` consistency. New in 2026.6, a second set follows references across libraries. It finds missing resources, dependency cycles, broken `modelica://` links, incompatible `connect` equations and uses of obsolete classes. These report only what MLQT can actually resolve, and they ship switched off so upgrading changes nobody's results.

**Linux.** MLQT now runs on Ubuntu and Debian as well as Windows, after moving its desktop host from .NET MAUI to Photino. One installer per platform carries the app, the CLI and the MCP server.

**Faster, clearer reviews.** A check of a large library fell from almost seven minutes to about one, with identical findings. Code Review shows your own file with findings on the lines you see. Changed models are marked as either simulation-affecting or graphical/documentation-only.

**An MCP server for AI agents.** MLQT includes a Model Context Protocol server through which an agent can read, write, refactor, check and format Modelica. Every write is parse-checked, and renames update every reference. In 2026.6 it went from 66 tools to 16 after testing showed agents bypassing most of them. Its compact views return a class's interface in a few hundred tokens, where reading the file could cost thousands.

#### What comes next

MLQT stays focused on style and static analysis, with no translation or simulation. Next come custom rules a team can write for its own guidelines, followed by a check of unit and dimensional consistency in equations.

Installers for Windows and Linux are on the [releases page](https://github.com/mdempse1/MLQT/releases), with documentation alongside. MLQT is MIT-licensed, and feedback and contributions are welcome on [GitHub](https://github.com/mdempse1/MLQT).

*This article is provided by Mike Dempsey ([M Dempsey Ltd](https://dempsey.me.uk/))*

<h2 id="xrg-simulation-fall-news">XRG Simulation - Fall news</h2>
<p><img src="XRG_Logo_2015_4c_212.png" alt="XRG Logo" title="XRG Logo"></p>

<h4 id="modelica-library-announcements">Modelica Library Announcements</h4>

<p><strong>HumanComfort Library 2.22.0</strong> provides a new shading model for external objects. The advanced 3D external shading calculation defines 
arbitrary 3D geometries like adjacent buildings. A dynamic sun tracking model calculates exact shadow projections based on continuous solar azimuth and elevation.

<p><img src="3DShading.png" alt="HumanComfort 2.22.0 features" title="New detailed HumanComfort shading model for external objects"></p>

<p><strong>HVAC Library 3.7.0</strong> introduces powerful new capabilities for the simulation of advanced HVAC and energy systems:

<ul>
<li>The new <strong>Pressure Mode</strong> is now implemented in <strong>Air Components</strong>. Following the introduction of pressure-based modeling in liquid systems, the same efficient approach is now available for air-side components. The implementation includes <strong>generic pressure drop models</strong> for all major air components, enabling the simulation of <strong>pressure-driven air systems</strong> such as air handling units, ventilation networks, and duct systems. Air mass flows can now be coupled directly to pressure losses, allowing realistic flow distribution and control behavior with minimal modeling effort. In addition, new air valve models support flow balancing and pressure-dependent branch flow splitting.</li> 

<li>New <strong>Demo Models for coupling HVACLib and Buildings Library</strong> demonstrate how HVACLib plant systems can be integrated with advanced building and thermal zone models from the Modelica Buildings Library. The examples include coupling with borehole field models as well as <strong>Buildings Spawn / EnergyPlus thermal zone models</strong>, enabling detailed co-simulation of HVAC systems and dynamic building behavior. These demo models provide a practical starting point for combined plant-and-building simulations and showcase seamless interoperability between the two libraries.</li>
</ul>

![HVAC Library 3.7.0 features](HVACLib_Building_EnergyPlus_1.png 'Coupling HVACLib Plant Model with Buildings Library Spawn of EnergyPlus Thermal Zone')</p>

<p><strong>ClaRa+ Library 1.10.0</strong> for energy system simulation introduces new capabilities for AI-based modeling and vapour cycle simulation:
<ul>
<li>This release introduces a new AI subpackage, demonstrating the integration of artificial intelligence models in Modelica simulation tools using SMArtInt at three levels: replacing individual heat transfer correlations with surrogate AI models, representing entire components (e.g., the condenser in a CO2 vapour cycle) with surrogate AI models, and a surrogate model of the entire steam cycle of a coal power plant based on a Balanced Neural ODE (BNODE).</li>

<li>A new example, ClaRaPlus.Examples.VapourCycle_02, demonstrates a CO2 vapour cycle with simple control of the compressor and expansion valve.</li>
</ul>
Together, these enhancements expand ClaRa+'s capabilities towards AI-assisted simulation, combining traditional physical modeling with data-driven surrogate models to support more efficient and flexible energy system simulations.
</p>

<p><strong>SMArtIntPlus 2.1.0</strong> introduces significant enhancements for AI model generation, continuous dataset sampling, and expanded simulation environment compatibility:

<ul>
 <li><strong>eFMI Model Generator</strong>: A new generator for creating eFMI-compliant Modelica models based on the `eFMI.NeuralNetworks` library. It allows importing neural networks directly from <strong>TensorFlow Lite (TFLite)</strong> and <strong>ONNX</strong> formats, generating pure, standalone Modelica code with network weights embedded as model parameters. The generated models are completely independent of external runtime libraries and offer full portability across simulation tools.</Li>

 ![SMArtInt+ Library 2.1.0 features](SMArtInt+2.1.0eFMI.PNG 'Generation and integration of AI with SMArtInt+ 2.1.0')

 <li><strong>Spline-Based Data Generator</strong>: The Data Generator is extended with optional spline interpolation for dynamic Latin Hypercube Sampling (LHS). Instead of discrete sampling points, it provides continuous function trajectories and their corresponding derivatives while strictly preserving the original LHS points, enabling smooth and realistic excitation for dynamic training scenarios.</li>

 <li><strong>Modelon Impact Compatibility & Headless Execution</strong>: Comprehensive compatibility improvements across all tools (<strong>Data Generator</strong>, <strong>Network Generator</strong>, and <strong>Model Generator</strong>) for <strong>Modelon Impact</strong>. This ensures robust, server-based and headless execution, improved FMU export and result handling, and fully updated documentation for seamless cloud workflows.</li>

 <li><strong>Advanced Inference & Batched RNNs</strong>: Enhanced neural network runtime support including batched and stateful RNN architectures (`sRNNs`), GPU-accelerated inference with ONNX Runtime I/O Binding, delay loading for external dependencies, and configurable simulation result verbosity via the new `showDetails` parameter.</li>
</ul>

<p><em>This article is provided by Stefan Wischhusen <a href="https://xrg-simulation.de/en">XRG Simulation GmbH</a></em></p>

### Modiator for responsive web apps and courses

![HVACairHandlingUnit](Modiator_AirHandlingUnit_small.png)

[Modiator](https://modiator.com) (Modelica Instant Simulator) is now listed under [Modelica Tools](https://modelica.org/tools/). It is a progressive web app, so it runs in the browser (preferably Chromium-based), can be *used offline* and requires *no installation or registration*. Its responsive, touch-friendly interface lets you model, adjust parameters with sliders, simulate, view plots and animate on any device, including *smartphones* and *tablets*. A new [YouTube channel](https://www.youtube.com/@ModelicaandModiator) shows in short video clips how small real-world experiments are modeled and simulated. These features make Modiator ideal for university teaching, as in the [Simulation of Mechatronic Systems](https://www.epe.ed.tum.de/ewt/lehre/bscei/simulation-mechatronischer-systeme/) course at the Technical University of Munich.

In the [ITEA OpenSCALING](https://openscaling.org/) research project, Modiator served as the simulation engine for a responsive Swegon web app. The app demonstrated how variants of air handling units can be configured and their key performance indicators obtained quickly from background simulations. The Swegon web app generates Modelica models on the fly and sends them to Modiator, which translates and simulates them and returns the results. This offers much greater flexibility than pre-defined FMI models, including with regard to causality. For a flavor of the possibilities, take a look at the Modiator demos [HVACairHandlingUnit](https://modiator.com/webapps/hvacairhandlingunit/) and [CraneCrab3D](https://modiator.com/examples/cranecrab3d/), which were generated with the help of AI directly from the underlying Modelica models.

*This article is provided by [Hilding Elmqvist](mailto:hilding.elmqvist@mogram.net) and [Martin Otter](mailto:martin.otter@dlr.de).*

### Model Based Innovation (MBI) Updates

![MBI Logo](MBI-LLC.svg)

#### Modelica Requirements library redesigned and released

The Modelica Requirements library has been redesigned and is now public on github: [Requirements](https://github.com/MBILLC/Requirements/).
The library allows to execute requirements as Modelica- or FMI models and verify whether requirements are fullfilled, manually or in a fullyautomated manner. 

In its predecessor, Modelica_Requirements, each requirement was a hand-written model simulated together with the plant. This had three drawbacks: 
the checks slowed the solver on complex models (up to 9x in our measurements), events in the requirement models could slightly change the plant 
results, and a requirement that was never exercised during a run gave no diagnostic saying so.

![Requirement report](ViolatedRequirement.png "Report section of a violated requirement")

##### The Main Changes and Improvements

- **Two runs, one file:** the plant is simulated by itself, its signals are stored as a Modelica-Association standardized [CSV file](https://github.com/modelica/ma-hs-csv), and 
  the generated check models read that file. Any Modelica, FMI or SSP tool can be the source tool for the plant simulation. The plant is no longer perturbed by the checks.
- **Four-valued logic inside, three-valued verdicts outside:** violated, untested (with a reason), satisfied, or undefined. This implements the design principles from the CRML language
  designed in the ITEA EMBrACE EU project. 
- **A margin on every check,** in units of the requirement's tolerance, so "barely satisfied" is no longer the same as "satisfied with room to spare". 
  The margin shows how far, and in which direction, the design must change.
- **New checks:** step-response metrics, eigenvalue checks over a linearization, steady-state requirements and violation statistics for long runs.
- **Every example builds and simulates** in Modelon Impact, Dymola, and OpenModelica.
- **Validation reports:** Detailed validation reports are built as html-websites or linked Jupyter notebooks.  
  Runs can be compared against a baseline, with changes highlighted, so requirements validation fits into CI/CD workflows.  

![Requirement report](Margin-output.png "Margin plot showing exact timing and degree of requirement violation")

##### Why Now?

Agentic AI makes it practical to connect requirements and simulation far more tightly. MBI is developing a toolchain that links systems engineering artifacts 
(requirements in natural language or SysMLv2) with Modelica models. The agent connects model variables to requirement terms and checks that the vocabulary and used terms are 
fully covered by the written rules. To test the complete toolchain, request a demo and evaluation at hubertus.tummescheit@modelbased.cloud.

##### What else is new?

[StrictDoc](https://github.com/strictdoc-project/strictdoc) is a Python-based open-source tool for technical documentation and requirements management. It is 
very useful for teams that need to work with requirements without being tied to a traditional requirements management tool. It can also be used in combination 
with requirements management tools via import and export of ReqIF. It now has full support for Modelica classes and components, developed by MBI. This opens new possibilities for the better 
integration of requirements and Model Based Design with Modelica, FMI and SSP. Requirements and their unique IDs can be linked to classes, components and arbitrary code sections. 

##### License and compatibility

It remains a derivative of Modelica_Requirements 0.7.1 under the BSD 3-Clause license. Almost all models from the 0.7.1 release still run unchanged, however, conformance to 
the Modelica specification is improved, as well as tool compatibility. 

The README explains the reasoning behind the redesign. Feedback and issues are welcome. 

#### New RotorDynamics Library available

RotorDynamics models rotating machinery as shaft lines: rotors with lateral (transverse)
flexibility, gyroscopic coupling and torsional compliance, carried on rolling, plain and
hydrodynamic bearings in elastic housings, and coupled through gear meshes of every common
family: spur and helical (external and internal), double-helical, rack and pinion, straight and
spiral bevel, hypoid, crossed-helical and worm. A complete planetary stage, with a rigid or flexible
ring, is one component. The excitations a condition-monitoring study needs are part of the library:
rotor unbalance, rolling-bearing faults, gear tooth damage, mesh-stiffness variation, transmission error and
coupling misalignment. Friction and losses are included, with lubricated tooth friction available
from the oil's viscosity. Any model can be viewed in 3-D, gears included. 

![Planetary Gearbox](PlanetaryGearbox-transparent.webp "3-D visualization for planetary gearboxes")

The library models rotating machinery for fault detection and diagnosis. It includes the typical fault conditions of every component 
it contains. The models are deliberately simpler than a full multibody model that resolves each bearing ball: this reduces the computational
effort by at least an order of magnitude without any disadvantage for diagnostics. 

It was developed following the Credible Simulation Process, which originated in the SET Level project and is now maintained and extended in the prostep ivip SmartSE project. 
Every physical phenomenon in the library has been validated, and the validation evidence ships with the library. The bearing and planetary gear 
fault models are validated against publicly available measurement data. Most other models are validated against the canonical German reference
for gear design (Niemann/Winter Maschinenelemente, volumes 2 and 3). 


![Validation Testrig](ims_rig.png "One of the vibration validation test rigs of the library")

Because the evidence is part of the library, AI agents can read the evidence and deduce permitted usages from it, which makes it easy to apply the library to realistic industrial problems. 
Matching agent skills and Credible Simulation Process tools are included and reduce the time and effort for verifying and validating your own models.
Development and thorough testing were done in Modelon Impact. All simulations also run in other Modelica tools; 
only the 3-D visualization requires Modelon Impact custom functions.

More details about the library can be found on [MBI's website](https://modelbased.cloud/libraries/rotordynamics/) 

### Rumoca 0.11 and user group meeting

[Rumoca](https://github.com/cognipilot/rumoca) is an open-source (Apache-2.0) Modelica compiler written in Rust. It compiles Modelica packages into explicit intermediate forms (flat model, DAE, solve-ready IR) for simulation or export to C, CasADi, JAX and FMI. Version 0.11.0 was released on 28 November 2026. Every change is checked in CI against the Modelica Standard Library examples, comparing trajectories with OpenModelica references.

On 18 November 2026, users and developers met at Purdue University for a Rumoca user group meeting with live demos, a roadmap discussion and hands-on hacking. The winning user submission, a swarm of metronomes simulated with Rumoca, is shown below.

![A swarm of metronomes on a moving board, simulated with Rumoca](rumoca-metronome-swarm.png)

Source: [https://github.com/cognipilot/rumoca](https://github.com/cognipilot/rumoca). Rumoca is available from [PyPI](https://pypi.org/project/rumoca/), [npm](https://www.npmjs.com/package/@cognipilot/rumoca) and [in the browser](https://cognipilot.github.io/rumoca/).

*This article is provided by James Goppert (Purdue University)*

<!-- END Vendor news -->

{{<rawhtml>}}
<div class="masthead-followup-icon d-inline-block mt-5">
    <i class="fa-solid fa-book" style="font-size:50px"></i>
</div>
{{</rawhtml>}}

## News from libraries

### MultiBodyLie and Collision libraries, demonstrated in Ocean Web

CogniPilot modelica_models ([https://github.com/CogniPilot/modelica_models/](https://github.com/CogniPilot/modelica_models/)) is an open-source collection of Modelica libraries. It includes MultiBodyLie, a rigid-body dynamics library, and the new Collision library for contact between plane, sphere, capsule and box shapes.

Both libraries are used in [Ocean Web](https://github.com/CogniPilot/ocean_web), an open-source, browser-based ocean robotics research prototype built on Modelica models compiled by Rumoca to FMI 3. It models sails as cloth and simulates sailboats, submarines, drones, a scuba diver and marine animals in one scene.

Control policies can be trained with reinforcement learning on many model instances in parallel, as shown below (right) for the scuba diver. Ship hydrodynamics are compared with benchmark measurements from the IIHR Wave Basin and Towing Tank at the University of Iowa ([https://iihr.uiowa.edu/facilities-and-resources/wave-basin-and-towing-tank](https://iihr.uiowa.edu/facilities-and-resources/wave-basin-and-towing-tank)), whose published study was very helpful for this work.

![Ocean Web: Hobie 16 catamaran with cloth sails and collision meshes (left); reinforcement-learning training of a scuba diver model (right)](ocean-web-sails-and-diver.png)

Live demo: [https://cognipilot.github.io/ocean_web/](https://cognipilot.github.io/ocean_web/) · Source: [https://github.com/CogniPilot/ocean_web](https://github.com/CogniPilot/ocean_web)

*This article is provided by James Goppert (Purdue University)*

<!-- END News from libraries -->

{{<rawhtml>}}
<div class="masthead-followup-icon d-inline-block mt-5">
    <i class="fa-solid fa-graduation-cap" style="font-size:50px"></i>
</div>
{{</rawhtml>}}

## Education news

### Educational Video Tutorial series on Multi-Domain System Modeling

A new series of video tutorials focused on multi-domain physical system modeling and simulation is now available on YouTube. Created for engineers and students, the channel features standalone ~30-minute tutorials emphasizing thermal-fluid systems and modeling fundamentals.

Each video combines conceptual, slide-based explanations with hands-on code walkthroughs and open-source software demonstrations using OpenModelica. Selected highlights include:

* [**Fluid Properties in Modelica**](https://youtu.be/5SwIYZRZnxo)  : Introduction to Fluid property models, Modelica Media Library and how to perform thermodynamic analysis of steam cycles
* [**Make a Magnetic Circuit in Modelica**](https://youtu.be/b4B15SDFkzk) : Short demonstration of Modelica Standard Library based simulations to solve standard engineering textbook problems with explanation.
* [**Modeling Electric Kettle in Modelica**](https://youtu.be/lda62EodEqQ) : Introduction to Multi-domain simulation with interaction between electrical and thermal components.

Explore the complete series on the [Simulation Workshop YouTube Channel](https://www.youtube.com/@simulationworkshop)

*This article is provided by [Vaisakh T V](https://www.linkedin.com/in/vaisakh-t-v-4a3505112/)*

### AI-Assistend Chiller Optimization for Data Center Cooling

How can AI help identify more efficient operating points without compromising system performance? In a recent demonstration, Modelon used agentic AI together with physics-based simulation to optimize the chiller setpoint of a 1 MW data center cooling plant equipped with a waterside economizer. Rather than relying solely on simulation outputs, the AI Agent evaluated results from multiple parametric studies, identified energy-saving opportunities, and detected operational tradeoffs that could have been overlooked when reviewing numerical results alone. 

The example highlights how [combining AI with validated, Modelica-based system models](https://www.modelon.com/blog/data-center-chiller-setpoint-optimization-using-ai-and-physics-based-simulation/) can help engineers interpret large simulation datasets, explore operating strategies more efficiently, and make better-informed decisions. For engineers working with complex thermal management systems, the article provides a practical look at how AI can augment, rather than replace, engineering judgment in simulation-driven design and optimization workflows.

*This article is provided by Lauren Caris ([Modelon](https://modelon.com/))*

<!-- END Education news -->
