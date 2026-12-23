# Abdelmalek Ghertil

**Security Engineer · AI Systems Engineer · Co-founder of Atlas Technology · Oran, Algeria**

I build security tools, local AI systems, and software for industrial operations. My work spans software supply chain security, credential isolation for coding agents, and distributed systems.

[LinkedIn](https://www.linkedin.com/in/abdelmalek-ghertil-9a8207213) · [Email](mailto:ghertilabdelmalek@outlook.fr) · [Atlas Technology](https://atlas-technology-dz.com/)

## Security engineering

- **PatchFlow CLI** *(Go)* scans code, dependencies, and secrets locally. It compares findings against a baseline and exports SARIF for code review. [Repository](https://github.com/Patchflow-security/patchflow-cli) · [Demo](https://github.com/Patchflow-security/patchflow-cli/blob/main/docs/launch/DEMO.md) · [Benchmarks](https://github.com/Patchflow-security/patchflow-benchmarks)
- **Keyrun** *(Rust)* is a local credential vault and broker for AI coding agents. It uses stored credentials to perform approved operations on an agent’s behalf. [Repository](https://github.com/malik111110/key-RUN) · [Architecture](https://github.com/malik111110/key-RUN/blob/main/docs/architecture.md) · [Threat model](https://github.com/malik111110/key-RUN/blob/main/docs/threat-model.md)
- **PatchFlow Image Scanner** *(Go · OCI)* traces packages to container image layers, matches vulnerabilities, compares builds, and generates CycloneDX SBOMs. [Repository](https://github.com/malik111110/patchflow-is-cli)

## Security research

- **ObsidianMesh** *(Private · Go)* is a research platform for studying defensive telemetry and validating detection and mitigation in controlled lab environments.
- **Auto Scan LLM** *(Private · Python · Llama 3.1)* combines network scan observations with infrastructure context to produce structured vulnerability assessments and remediation recommendations for analyst review. [Hugging Face model card](https://huggingface.co/GhertilAbdelmalek10/Llama-3.1-Scan-Expert)

## AI infrastructure & systems

- **execve** *(Go · TypeScript)* is a local-first coding agent for VS Code with a Go runtime, local model integration, tool traces, and diff review. [Repository](https://github.com/malik111110/execve)
- **Gravity Stream** *(Rust · Tokio · Hyper)* is an asynchronous WebSocket infrastructure prototype for AI agent communication, with session tracking and room-based message routing. [Repository](https://github.com/malik111110/Gravity-Stream)
- **Interactive OpenSSL VM** *(Rust · WebAssembly)* is an educational stack machine and compiler with a custom instruction language and a WebAssembly interface for exploring how cryptographic operations execute. [Repository](https://github.com/malik111110/Interactive-OpenSSL-VM)
- **B2B Opportunity Radar** *(MVP · Python · FastAPI · React)* uses AI to extract technology signals from public job postings and company announcements, then ranks opportunities in a dashboard. [Repository](https://github.com/malik111110/IA-Scrapper)

## Enterprise products & client work

- **Carbo Brain** supports industrial and maritime carbon management with traceable emissions data. [Product](https://atlas-technology-dz.com/solutions/carbo-brain)
- **Quick KYC** brings together identity verification, document OCR, and auditable human review. [Architecture](https://github.com/malik111110/Quick-KYC-DOCS/blob/main/developer-docs/architecture.md)
- **Atlas Plants** is an industrial intelligence concept that connects production, downtime, and energy data. [Product](https://atlas-technology-dz.com/solutions/atlas-plants)
- **Atlas B2B Wholesale OS** connects customer-specific pricing, stock reservations, and fulfillment across a wholesale storefront, a field sales app, and a back office. [Product](https://atlas-technology-dz.com/solutions/plateforme-wholesale-b2b) · [Architecture case study](https://atlas-technology-dz.com/realisations/plateforme-operations-wholesale-b2b)
- **Atlas CRM** connects WhatsApp sales conversations to order confirmation, dispatch, delivery tracking, and cash-on-delivery reconciliation. [Product](https://atlas-technology-dz.com/solutions/atlas-crm)
- **Multi-restaurant delivery platform** *(Atlas Technology client work)* coordinates orders, courier dispatch, real-time updates, and payments across customer, courier, and restaurant apps. [Production case study](https://atlas-technology-dz.com/realisations/plateforme-livraison-multi-restaurants)

## Earlier projects

- **IoTchannels** uses Go goroutines to generate sensor events and streams telemetry to a React dashboard over WebSockets. [Repository](https://github.com/malik111110/IoTchannels)
- **Student Bot** brings course schedules, faculty information, and announcements to Telegram using FastAPI. [Repository](https://github.com/malik111110/student-bot)
- **Monk-AI (TraeDevMate)** explores multi-agent assistance for pull request review, test generation, and documentation. [Repository](https://github.com/malik111110/Monk-AI)
- **RSA and elliptic-curve demos** visualize public-key cryptography in the browser using C, WebAssembly, and React. [Repository](https://github.com/malik111110/ECC-ElGammal-vs-RSA-)
- **Adaptive Learning & Dropout Prediction** explores student retention with a Random Forest classifier and course recommendations. [Repository](https://github.com/malik111110/Adaptative-course)
