<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
[![CI][ci-shield]][ci-url]
[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![MIT License][license-shield]][license-url]

<!-- PROJECT HEADER -->
<br />
<div align="center">
  <h1 align="center">Alet</h1>

  <p align="center">
    A scientific LaTeX copilot that shows the passage and page behind every citation.
    <br />
    <a href="docs/product/README.md"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://alet-ai.netlify.app">View Demo</a>
    &middot;
    <a href="https://github.com/ayslans/alet-ai/issues/new?labels=bug">Report Bug</a>
    &middot;
    <a href="https://github.com/ayslans/alet-ai/issues/new?labels=enhancement">Request Feature</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#how-it-works">How It Works</a></li>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#documentation">Documentation</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## About The Project

[![Alet home page][product-screenshot]](https://alet-ai.netlify.app)

Alet reads the folder where you keep your references, helps you write in LaTeX and keeps every claim tied to its source. Suggestions arrive as proposals, and the text changes only when you approve them.

The project has two parts at different stages:

| Part | Status |
| :--- | :--- |
| **RAG platform** | Working. Multi-tenant ingestion, AI curation with human review, hybrid search, a stateful agent and daily metrics. |
| **Alet product** | In design. Requirements, stories, design system and a [navigable prototype](https://alet-ai.netlify.app) are ready; development starts with Delivery 1. |

The prototype uses fictional data and a simulated login. The test user is shown on the sign-in screen.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### How It Works

```mermaid
flowchart LR
    FILES["PDF, TXT, Markdown"] --> MINIO[("MinIO")]
    MINIO --> AIRFLOW["Apache Airflow<br/>ingestion, curation, metrics"]
    AIRFLOW --> PG[("PostgreSQL + pgvector<br/>isolated per tenant")]
    PG --> API["FastAPI + LangGraph<br/>search and agent"]
    API --> CLIENT["Client"]
```

* **Offline:** Airflow indexes each document once, asks a person to review anything sensitive or uncertain and builds daily metrics.
* **Online:** FastAPI answers searches and conversations, always within the tenant of the request.
* **Isolation:** PostgreSQL Row-Level Security separates the data of each tenant.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

**API and agent**

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Async%20%2B%20SSE-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Agent-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-Embeddings%20%2B%20LLM-412991?style=for-the-badge&logo=openai&logoColor=white)

**Pipeline and metrics**

![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-3.4.1-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)
![Astronomer Cosmos](https://img.shields.io/badge/Astronomer%20Cosmos-1.16.0-6B4FBB?style=for-the-badge)
![dbt](https://img.shields.io/badge/dbt--core-1.12.8-FF694B?style=for-the-badge&logo=dbt&logoColor=white)
![PyMuPDF](https://img.shields.io/badge/PyMuPDF-2.2-00A3E0?style=for-the-badge)

**Data**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL%2016-pgvector%20%2B%20RLS-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MinIO](https://img.shields.io/badge/MinIO-S3%20compatible-C72E49?style=for-the-badge&logo=minio&logoColor=white)
![pgAdmin](https://img.shields.io/badge/pgAdmin%204-9.20.0-336791?style=for-the-badge&logo=postgresql&logoColor=white)

**Infrastructure and quality**

![Docker Compose](https://img.shields.io/badge/Docker%20Compose-local%20stack-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-2.580.3-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Ruff](https://img.shields.io/badge/Ruff-0.8.6-D7FF64?style=for-the-badge&logo=ruff&logoColor=black)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- GETTING STARTED -->
## Getting Started

These steps run the RAG platform on your computer. To see the Alet interface, open the [demo](https://alet-ai.netlify.app); there is nothing to install.

### Prerequisites

* Docker with Compose v2
* `make`, Python 3.11+ and a POSIX shell (Linux, macOS or WSL)
* An OpenAI API key. Embeddings, curation and agent responses use it, and usage is billed by OpenAI

### Installation

1. Clone the repo
   ```sh
   git clone https://github.com/ayslans/alet-ai.git
   cd alet-ai
   ```
2. Create `.env` with generated local secrets, then set `OPENAI_API_KEY` in it
   ```sh
   make env
   ```
3. Build and start the stack
   ```sh
   make build up
   make dags-sync
   ```
4. Load the sample files and run the pipeline
   ```sh
   make seed
   make dag-ingest
   ```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- USAGE EXAMPLES -->
## Usage

Search the documents of a tenant:

```sh
curl -s -X POST http://127.0.0.1:8200/v1/search \
  -H "Content-Type: application/json" -H "X-Tenant-ID: tenant_alpha" \
  -d '{"query": "Airflow SHA-256 HNSW", "top_k": 3}'
```

Talk to the agent, with the answer streamed as it is written:

```sh
curl -N -X POST http://127.0.0.1:8200/v1/agent/chat \
  -H "Content-Type: application/json" -H "X-Tenant-ID: tenant_alpha" \
  -d '{"message": "How does multi-tenant isolation work?", "thread_id": "demo-01"}'
```

The API reference is at `http://127.0.0.1:8200/docs`, and Airflow is at `http://127.0.0.1:8080`.

_For services, logins, upgrades and tests, see [Architecture and operations](docs/operations.md)._

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- DOCUMENTATION -->
## Documentation

| Document | What you will find |
| :--- | :--- |
| [Product](docs/product/README.md) | Vision, users, journey, requirements, stories and architecture of Alet (in Portuguese) |
| [Design system](docs/design-system/README.md) | Tokens, styles and 18 components in three appearances (in Portuguese) |
| [Prototype](docs/prototype/README.md) | Source of the [published demo](https://alet-ai.netlify.app) (in Portuguese) |
| [Architecture and operations](docs/operations.md) | Design decisions, services, metrics, upgrades and tests |
| [Pipeline](docs/architecture/pipeline.md) | DAGs, data contracts and extension points (in Portuguese) |
| [Engineering rules](CLAUDE.md) | Conventions for contributors and coding agents (in Portuguese) |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ROADMAP -->
## Roadmap

- [x] Multi-tenant RAG platform
- [x] Product documentation, design system and navigable prototype
- [ ] **Delivery 1, Knowledge:** sync a folder and download a verified `references.bib`
- [ ] **Delivery 2, Manuscript:** write by section with the PDF alongside
- [ ] **Delivery 3, Coauthor:** receive proposals with changes and evidence
- [ ] **Delivery 4, Consensus:** find more literature without leaving the app
- [ ] **Delivery 5, Guided path:** move through stages approved by the author
- [ ] **Delivery 6, Simulated peer review:** anticipate criticism and organize responses
- [ ] **Delivery 7, Final version:** refine the text, declare AI use and export

See the [milestones](https://github.com/ayslans/alet-ai/milestones) and [open issues](https://github.com/ayslans/alet-ai/issues) for details.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTRIBUTING -->
## Contributing

Suggestions are welcome as issues or pull requests.

1. Fork the project
2. Create your branch (`git checkout -b feat/my-change`)
3. Run the checks (`make ci`)
4. Commit with [Conventional Commits](https://www.conventionalcommits.org) (`git commit -m 'feat(api): add my change'`)
5. Push the branch (`git push origin feat/my-change`)
6. Open a pull request

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- LICENSE -->
## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for more information. The Lightning icons in the design system and the prototype keep their own [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/) license.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->
## Contact

Ayslan - [@ayslans](https://github.com/ayslans)

Project: [github.com/ayslans/alet-ai](https://github.com/ayslans/alet-ai) &middot; Demo: [alet-ai.netlify.app](https://alet-ai.netlify.app)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* [Best-README-Template](https://github.com/othneildrew/Best-README-Template)
* [Salesforce Lightning Design System icons](https://www.lightningdesignsystem.com), used unmodified under [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/)
* [Inter](https://rsms.me/inter/) and [Source Serif 4](https://github.com/adobe-fonts/source-serif)
* [Shields.io](https://shields.io)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
[ci-shield]: https://img.shields.io/github/actions/workflow/status/ayslans/alet-ai/ci.yml?branch=main&event=push&label=CI&style=for-the-badge
[ci-url]: https://github.com/ayslans/alet-ai/actions/workflows/ci.yml?query=branch%3Amain
[contributors-shield]: https://img.shields.io/github/contributors/ayslans/alet-ai.svg?style=for-the-badge
[contributors-url]: https://github.com/ayslans/alet-ai/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/ayslans/alet-ai.svg?style=for-the-badge
[forks-url]: https://github.com/ayslans/alet-ai/network/members
[stars-shield]: https://img.shields.io/github/stars/ayslans/alet-ai.svg?style=for-the-badge
[stars-url]: https://github.com/ayslans/alet-ai/stargazers
[issues-shield]: https://img.shields.io/github/issues/ayslans/alet-ai.svg?style=for-the-badge
[issues-url]: https://github.com/ayslans/alet-ai/issues
[license-shield]: https://img.shields.io/github/license/ayslans/alet-ai.svg?style=for-the-badge
[license-url]: LICENSE
[product-screenshot]: docs/images/alet-home.png
