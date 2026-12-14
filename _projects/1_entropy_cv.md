---
layout: page
title: Information entropy as a collective variable
description: A model-free collective variable for enhanced sampling of rare events
importance: 1
category: graduate
related_publications: true
---

**UCLA · Schwalbe-Koda group · Mar 2025 – Apr 2026**

Enhanced sampling methods usually need a collective variable (CV) chosen in advance, which assumes you already know the
reaction coordinate. This project asks whether a general, information-theoretic quantity can play that role instead.

- Implemented local information entropy (information content) as a collective variable for metadynamics, coupling the
  entropy calculation to LAMMPS through [PySAGES](https://github.com/SSAGESLabs/PySAGES).
- Validated the approach on organic (alanine dipeptide) and inorganic (copper) model systems, showing escape from
  metastable states and blind exploration of configuration space.
- First-author paper in _The Journal of Chemical Physics_, selected as an **Editor's Pick**; oral presentation at the
  2026 MRS Spring Meeting.
- Code and simulation inputs: [digital-synthesis-lab/dH-MetaD](https://github.com/digital-synthesis-lab/dH-MetaD).

{% cite li2026information %}
