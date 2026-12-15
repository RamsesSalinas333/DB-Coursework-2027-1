# Database projects · D'tailing Auto

Semester 2027-1 · 3IBV1 · Artificial Intelligence Engineering · IPN · ESCOM

<p align="center">
  <a href="#partial-1"><img alt="See Partial 1" src="https://img.shields.io/badge/Partial%201-6F1D46?style=for-the-badge"></a>
  <a href="#partial-2"><img alt="See Partial 2" src="https://img.shields.io/badge/Partial%202-6F1D46?style=for-the-badge"></a>
  <a href="#partial-3"><img alt="See Partial 3" src="https://img.shields.io/badge/Partial%203-6F1D46?style=for-the-badge"></a>
</p>

**D'tailing Auto diagrams** · [EER](propio/docs/eer.png) · [Relational model](propio/docs/schema.png) · [Notation and editable files](propio/README.md#database-diagrams)

Two projects, three assessment periods. D'tailing Auto manages customer appointments for an auto-detailing shop and the service orders that follow them: vehicle intake, technician assignment and supply usage. The assigned project, Seismic Data Visualization System, turns earthquake data from Mexico's National Seismological Service (SSN) into visual representations and can relate it with demographic information.

| Team member | GitHub | Contribution |
| --- | --- | --- |
| Molina Zavaleta Angie Lalaine · 2024340322 | [@angiezains](https://github.com/angiezains) | Appointment scheme, ER and EER diagrams, DDL |
| Salinas Garcia Hugo Ramses · 2026630341 | [@RamsesSalinas333](https://github.com/RamsesSalinas333) | Relational algebra, normal forms, domain checks and application |

Team pull request: PENDIENTE link. Each member must submit its URL individually in Classroom.

## Partial 1

| Project | Evidence |
| --- | --- |
| [Original project · D'tailing Auto](propio/README.md#partial-1) | Problem, ER, EER, relational mapping and public landing page |
| [Assigned project · Seismic Data Visualization System](principal/README.md#partial-1) | Original reading, revision, local checkout and data |

### Gallery · Partial 1

| Original project · D'tailing Auto | Assigned project · Sismos |
| --- | --- |
| [![ER](propio/docs/img/parcial-1/01-er.png)](propio/docs/img/parcial-1/01-er.png)<br>ER · appointments, service orders and inventory | [![Paper](principal/docs/img/parcial-1/01-articulo-original.png)](principal/docs/img/parcial-1/01-articulo-original.png)<br>Paper · title, authors and DOI |
| [![EER](propio/docs/eer.png)](propio/docs/eer.png)<br>EER · two specializations | [![Upstream](principal/docs/img/parcial-1/02-repositorio-revision.png)](principal/docs/img/parcial-1/02-repositorio-revision.png)<br>Upstream · reviewed commit |
| [![Relational](propio/docs/schema.png)](propio/docs/schema.png)<br>Relational model · keys and cardinalities | [![Checkout](principal/docs/img/parcial-1/03-carpeta-descargada.png)](principal/docs/img/parcial-1/03-carpeta-descargada.png)<br>Local checkout |
| [![Landing](propio/docs/img/parcial-1/04-landing-publica.png)](propio/docs/img/parcial-1/04-landing-publica.png)<br>Public landing page | [![Data](principal/docs/img/parcial-1/04-fuente-datos-esquema.png)](principal/docs/img/parcial-1/04-fuente-datos-esquema.png)<br>Data or schema view |
|  | [![Map](principal/docs/img/parcial-1/05-mapa.png)](principal/docs/img/parcial-1/05-mapa.png)<br>Original map running locally |

## Partial 2

| Project | Evidence |
| --- | --- |
| [Original project · D'tailing Auto](propio/README.md#partial-2) | Public registration, matching SQL, normalization and [deployment architecture](propio/README.md#deployment-architecture) |
| [Assigned project · Seismic Data Visualization System](principal/README.md#partial-2) | Updated paper, clone evidence, three SQL and RelaX comparisons, normal forms and proposals |

### Gallery · Partial 2

| Original project · D'tailing Auto | Assigned project · Sismos |
| --- | --- |
| [![Public page](propio/docs/img/parcial-2/01-app-entrada.png)](propio/docs/img/parcial-2/01-app-entrada.png)<br>Public page opened | [![Updated paper](principal/docs/img/parcial-2/01-articulo-actualizado.png)](principal/docs/img/parcial-2/01-articulo-actualizado.png)<br>Updated manuscript |
| [![Registration](propio/docs/img/parcial-2/02-app-registro.png)](propio/docs/img/parcial-2/02-app-registro.png)<br>Registration completed | [![Clone](principal/docs/img/parcial-2/clon-RamsesSalinas333.png)](principal/docs/img/parcial-2/clon-RamsesSalinas333.png)<br>RamsesSalinas333 · local checkout |
| [![Backend](propio/docs/img/parcial-2/03-backend-sgbd.png)](propio/docs/img/parcial-2/03-backend-sgbd.png)<br>Backend–database connection | [![Normalization](principal/docs/img/parcial-2/modelo-o-normalizacion.png)](principal/docs/img/parcial-2/modelo-o-normalizacion.png)<br>Dimension analysis |
| [![Select](propio/docs/img/parcial-2/04-select-registro.png)](propio/docs/img/parcial-2/04-select-registro.png)<br>Stored test record | [![Q1](principal/docs/img/parcial-2/consulta-01.png)](principal/docs/img/parcial-2/consulta-01.png)<br>Q1 · relational algebra query 1 |
| [![RelaX](propio/docs/img/parcial-2/relax.png)](propio/docs/img/parcial-2/relax.png)<br>RelaX · query compared with SQL | [![Q2](principal/docs/img/parcial-2/consulta-02.png)](principal/docs/img/parcial-2/consulta-02.png)<br>Q2 · relational algebra query 2 |
|  | [![Q3](principal/docs/img/parcial-2/consulta-03.png)](principal/docs/img/parcial-2/consulta-03.png)<br>Q3 · relational algebra query 3 |
|  | [![Clone](principal/docs/img/parcial-2/clon-angiezains.png)](principal/docs/img/parcial-2/clon-angiezains.png)<br>angiezains · local checkout |
|  | [![Proposals](principal/docs/img/parcial-2/propuestas-integrante-1.png)](principal/docs/img/parcial-2/propuestas-integrante-1.png)<br>Model changes proposed · P1.1, P1.2, P1.3 |

## Partial 3

### Original project · D'tailing Auto

The final system lets the shop manage customer appointments and the service orders that follow them, with technicians and supplies per order. The API (FastAPI) runs on Render with PostgreSQL, and the landing page on GitHub Pages.

<p>
<a href="propio/README.md#partial-3"><img alt="Project details" src="https://img.shields.io/badge/Project%20details-6F1D46?style=for-the-badge"></a>
<a href="https://PENDIENTE-commit-del-codigo"><img alt="Source code" src="https://img.shields.io/badge/Source%20code-116466?style=for-the-badge"></a>
<a href="https://PENDIENTE-url-render"><img alt="Public application" src="https://img.shields.io/badge/Public%20application-116466?style=for-the-badge"></a>
</p>

[Team contributions](propio/README.md#contributions-and-credits)

#### Demo video

[Watch on YouTube](https://youtu.be/ZZ0Mv_75kKw) · D'tailing Auto starts at PENDIENTE (mm:ss).

### Assigned project · Seismic Data Visualization System

PENDIENTE: two sentences on the implemented improvements and how they were verified.

<p>
<a href="principal/README.md#partial-3"><img alt="Project details" src="https://img.shields.io/badge/Project%20details-6F1D46?style=for-the-badge"></a>
<a href="https://PENDIENTE-fork-commit"><img alt="Fork" src="https://img.shields.io/badge/Fork-116466?style=for-the-badge"></a>
<a href="https://PENDIENTE-verificacion"><img alt="Verification" src="https://img.shields.io/badge/Verification-116466?style=for-the-badge"></a>
</p>

[Team contributions](principal/README.md#contributions-and-credits) · [Before and after](principal/README.md#evidence-for-partial-3)

#### Demo video

[Watch on YouTube](https://youtu.be/ZZ0Mv_75kKw) · Seismic Data Visualization System starts at PENDIENTE (mm:ss).

### Gallery · Partial 3

| Original project · D'tailing Auto | Assigned project · Sismos |
| --- | --- |
| [![Access](propio/docs/img/parcial-3/01-acceso.png)](propio/docs/img/parcial-3/01-acceso.png)<br>Public access | [![Before](principal/docs/img/parcial-3/mejora-01-antes.png)](principal/docs/img/parcial-3/mejora-01-antes.png)<br>Improvement 1 · before |
| [![Main](propio/docs/img/parcial-3/02-operacion.png)](propio/docs/img/parcial-3/02-operacion.png)<br>Main operation | [![After](principal/docs/img/parcial-3/mejora-01.png)](principal/docs/img/parcial-3/mejora-01.png)<br>Improvement 1 · after |
| [![Data](propio/docs/img/parcial-3/03-datos.png)](propio/docs/img/parcial-3/03-datos.png)<br>Stored data | [![Imp2](principal/docs/img/parcial-3/mejora-02.png)](principal/docs/img/parcial-3/mejora-02.png)<br>Improvement 2 · before and after |
| [![Feature](propio/docs/img/parcial-3/04-funcion.png)](propio/docs/img/parcial-3/04-funcion.png)<br>Another feature | [![Tests](principal/docs/img/parcial-3/pruebas.png)](principal/docs/img/parcial-3/pruebas.png)<br>Automated verification |
| [![Validation](propio/docs/img/parcial-3/05-validacion.png)](propio/docs/img/parcial-3/05-validacion.png)<br>Validation or representative result |  |

## Credits

The project pages identify individual evidence, third-party sources and generative AI assistance. PENDIENTE: declare the generative AI tools used and for what, or state that none were used.
