# Antho-Onto
An anthology of ontologies

![Antho-Onto Logo]\(assets/Antho-Onto Knowledge Analytics Logo.png)

**An open catalogue and analytical framework for ontologies.**

*Explore. Measure. Understand.*

Antho-Onto aims to build a continuously maintained collection of publicly available ontologies and provide reusable tools to discover, analyse, classify, measure and compare them.

Beyond serving as a catalogue, the project seeks to develop a quantitative understanding of the ontology landscape: how ontologies differ in scope, abstraction, specificity, structure and semantic characteristics.

> **Project status:** Greenfield / pre-alpha. This README describes the intended architecture, engineering practices and roadmap, not currently available functionality.

## Vision

Antho-Onto brings together three complementary capabilities:

- **Ontology analytics:** a reusable framework for structural and semantic metrics, resource classification, ontology profiling, comparison and mapping.
- **Ontology corpus:** a continuously maintained collection of public ontologies and their versions, discovered, retrieved, analysed and indexed with provenance.
- **Ontology catalogue:** an accessible interface for exploring the ontology landscape, comparing ontologies and inspecting analytical findings.

A particular research objective is to develop quantitative methods for characterising ontology resources along two independent dimensions: **generic–specific** and **abstract–concrete**. Resource distributions along these dimensions may help characterise ontology scope, domain specificity and modelling choices. These are exploratory metrics, not definitive measures of ontology quality. Their definitions, assumptions, calibration and limitations will be documented and empirically evaluated.

## Guiding principles

- **Open:** open-source software, open standards and responsible reuse of public ontology resources.
- **Reproducible:** analytical results traceable to input artefacts, algorithm versions and configuration.
- **Extensible:** new metrics, classifiers, mapping strategies and discovery sources can be introduced independently.
- **Quantitative:** measurable characteristics complement qualitative ontology assessment.
- **Interoperable:** established semantic web standards and reusable data formats.
- **Transparent:** documented metric definitions, provenance, uncertainty and known limitations.

## Architecture

Antho-Onto is organised as a modular monorepo, initially favouring a modular monolith over distributed services. Deployable components may evolve independently as operational needs justify it.

| Module | Responsibility |
| --- | --- |
| `core` | Domain models, ontology processing abstractions, metrics, classification, comparison, mapping and analytical use cases. |
| `corpus` | Automated discovery, retrieval, version tracking, batch analysis, persistence and publication. |
| `sdk` | Public Python interface and CLI for analysing local ontologies. |
| `catalog` | Web application and backend for exploring and comparing published corpus results. |

```mermaid
flowchart LR
    SDK[SDK / CLI] --> Core[Core analytical engine]
    Corpus[Corpus application] --> Core
    Sources[Public ontology sources] --> Corpus
    Corpus --> Data[(Published analytical data)]
    Catalog[Catalogue / API] --> Data
```

Arrows indicate invocation or data flow, not uniformly source-code dependencies. The SDK and corpus depend on the core; the core does not depend on them. The catalogue consumes published data contracts and need not import the analytical engine.

### Hexagonal architecture

Application modules follow the principles of Ports and Adapters. Domain logic is isolated from infrastructure and external frameworks. Application use cases expose input ports and define output ports for capabilities they require; adapters implement or invoke these interfaces.

- The core remains independent of databases, network clients, orchestration engines and web frameworks.
- Technology-specific RDF parsing and graph representations are isolated at appropriate boundaries; avoid unnecessary wrappers that provide no meaningful isolation.
- Corpus-specific ports for discovery, retrieval, persistence and publication belong to the corpus application rather than the analytical core.
- Dagster, CLI and web entry points act as driving adapters; registry clients, storage implementations and parsers act as driven adapters where appropriate.
- Dependencies point towards domain and application logic. Composition roots assemble concrete implementations.
- Architecture decisions and their rationale are recorded in Architecture Decision Records (ADRs).

### Proposed repository structure

```text
antho-onto/
├── core/
│   ├── src/antho_onto_core/
│   └── tests/
├── corpus/
│   ├── src/antho_onto_corpus/
│   └── tests/
├── sdk/
│   ├── src/antho_onto/
│   └── tests/
├── catalog/
│   ├── frontend/
│   └── backend/
├── tests/                 # Cross-module end-to-end tests
├── docs/
│   └── architecture/decisions/
├── examples/
├── .github/workflows/
├── pyproject.toml
├── Makefile
├── LICENSE
└── README.md
```

The structure is a target, not a requirement to scaffold unused components. The core is independently testable; whether it is separately published is an open packaging decision. The SDK is the intended public Python interface.

## Ontology corpus

The corpus is intended to operate continuously, through scheduled discovery and event-driven processing where supported.

```mermaid
flowchart LR
    D[Discovery] --> R[Retrieval]
    R --> N[Identification and normalisation]
    N --> A[Analysis via core]
    A --> P[Persistence and publication]
    P --> C[Catalogue]
```

Initial discovery sources are expected to include Linked Open Vocabularies (LOV), OBO Foundry, the Ontology Lookup Service (OLS) and BioPortal. Additional sources may include GitHub, standards bodies and research repositories. Coverage will depend on available sources, access restrictions and supported formats; exhaustive coverage is not assumed.

The corpus will distinguish ontology identity, version, distribution and source. Original artefacts and provenance should be preserved where permitted. Imports are tracked as dependencies, with explicit analysis scope (asserted content versus import closure and, where applicable, inferred content).

### Versioning and reproducibility

SHA-256 is the proposed default for hashing exact artefact bytes. Store the algorithm alongside the digest. A changed byte hash does not necessarily indicate a semantic change, and an unchanged hash does not establish ontology identity across sources.

Future graph-level change detection may use RDF Dataset Canonicalization (RDFC-1.0); canonical graph equality is not equivalent to logical equivalence under OWL entailment.

Analysis fingerprints will incorporate input artefact hashes (including resolved imports where used), engine and metric versions, and canonicalised configuration. Reanalysis may be triggered by new ontology versions or changes to analytical methods.

### Analytical outputs

The corpus will publish structured, tabular results suitable for catalogue queries and independent analysis. Candidate datasets include ontology metadata, versions, resource inventories, resource-level metrics, ontology-level profiles, mappings, sources and analysis runs.

PostgreSQL, Parquet and S3-compatible object storage are proposed for metadata, analytical exports and original artefacts respectively. Dagster is the preferred initial orchestration framework. These technologies will be introduced when required by working use cases.

## Engineering and quality assurance

Antho-Onto follows **test-driven development (TDD)**. Tests are integral to implementation, and contributions are expected to include appropriate tests. Behavioural changes should begin with a failing test, followed by implementation and refactoring.

| Test level | Scope |
| --- | --- |
| Unit | Domain models, algorithms, metric calculations, classification and validation. |
| Integration | Parsers, registry adapters, persistence, module interfaces and orchestration. |
| End-to-end | Complete workflows, including local SDK analysis and corpus discovery through publication and catalogue access. |

Representative ontology fixtures and minimal synthetic graphs will cover normal cases and edge cases. Regression tests will protect metric definitions; property-based tests will check invariants. Contract tests will protect module boundaries and published schemas. Automated architecture checks will be introduced as the codebase grows.

Analytical results should be deterministic for fixed inputs and configuration wherever possible. Any stochastic methods or external dependencies affecting reproducibility must be documented.

### Development tooling

The proposed initial toolchain is Python, uv, pytest, Hypothesis, Ruff and mypy. A root Makefile will provide a consistent interface for local development and CI.

Planned commands (not yet implemented):

```sh
make install
make lint
make format
make typecheck
make test-unit
make test-integration
make test-e2e
make check
make build
```

Python version constraints, package boundaries and dependency groups will be established during repository initialisation. Installation and usage instructions will be added when a working SDK exists.

## CI/CD and deployment

GitHub Actions will automate linting, formatting checks, static type checking, tests and package builds. Pull requests should pass applicable checks before merging. Changes to the core must trigger validation of dependent modules.

The intended environments are local development, staging and production. Staging validates integrated releases, migrations and end-to-end workflows before production deployment. Alpha, beta and stable denote release maturity, not deployment environments.

Docker will provide reproducible runtime environments for deployable services, with Docker Compose for local integration where needed. Python libraries will be distributed as packages rather than requiring containers. Kubernetes and distributed infrastructure are deferred until scaling or availability requirements justify them.

Releases and deployments should be traceable to source revisions, dependency versions, configuration and analytical definitions. Semantic versioning will guide public interfaces; modules may have independent release cycles where appropriate.

## Roadmap

- [ ] Establish repository structure, architecture decisions, licensing and contributor guidance.
- [ ] Configure the Python workspace, Makefile, testing conventions and CI.
- [ ] Deliver the first TDD-driven vertical slice: load a local ontology, calculate basic resource counts and expose structured results through the SDK.
- [ ] Extend structural metrics and develop reproducible resource-classification methods.
- [ ] Implement initial corpus discovery, ingestion, version tracking and publication.
- [ ] Introduce persistent analytical storage and scheduled orchestration.
- [ ] Build the catalogue and comparison interfaces.
- [ ] Expand ontology coverage, analytical methods and mapping capabilities.

## Contributing

Contributions to ontology analytics, discovery adapters, semantic modelling, documentation and application development are welcome as the project develops. Contributions should respect module boundaries, include appropriate tests and document changes to analytical definitions or public contracts.

A dedicated `CONTRIBUTING.md`, code of conduct and Developer Certificate of Origin (DCO) sign-off policy are planned. Until these are established, the contribution workflow is not yet formalised.

## Licensing

The proposed licensing framework distinguishes project-owned material from third-party content:

| Material | Intended licence |
| --- | --- |
| Software | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| Original documentation | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Original analytical data | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/), where rights permit |
| Third-party ontologies and metadata | Applicable original licences and terms |

Public availability does not imply permission to redistribute. The corpus will track source, attribution, licence and redistribution permissions. Third-party material will not be relicensed by Antho-Onto. Where redistribution is not permitted, the catalogue may reference the original source and publish independently generated findings only where lawful.

The applicable licence texts and detailed licensing policy will be added before public distribution. This README does not itself grant rights over third-party material.
