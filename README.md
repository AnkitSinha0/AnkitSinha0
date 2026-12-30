<p align="center">
  <img src="./comic/cover.svg" width="100%" alt="HAUNTS issue 1, starring Ankit Sinha: backend engineer by day, horror storyteller by night. He fixes the bugs that haunt the cloud." />
</p>

<p align="center">
  <a href="https://portfolionyc.vercel.app"><img src="https://img.shields.io/badge/PORTFOLIO-8B5CF6?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/ankit0sinha/"><img src="https://img.shields.io/badge/LINKEDIN-0B0B1A?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="https://github.com/search?q=author%3AAnkitSinha0+org%3Akubescape+is%3Amerged&type=pullrequests"><img src="https://img.shields.io/github/issues-search?query=author%3AAnkitSinha0%20org%3Akubescape%20type%3Apr%20is%3Amerged&style=for-the-badge&label=KUBESCAPE%20PRs%20MERGED&labelColor=0B0B1A&color=22D3EE" alt="Kubescape pull requests merged" /></a>
</p>

I'm **Ankit Sinha**, a backend engineer in India. I build cloud systems in **Go** and fix bugs in open source Kubernetes tools. I'm doing my MCA after a BCA at LPU (9.86 CGPA). Off the clock I write horror stories, shoot photos and sketch a voxel horror game.

<p align="center">
  <img src="./comic/origin.svg" width="100%" alt="Three comic panels. 3 AM, somewhere in India: a sleepy ghost at a laptop says I wanna sleep. A bug wakes up in the cluster: crash! He writes Go, reads the source and fixes it for everyone: merged!" />
</p>

## Chapter 1: The bug hunt

<p align="center">
  <img src="./comic/teamup.svg" width="100%" alt="Open source team-up with Kubescape. Merged pull requests: kubescape 12, node-agent 2, helm-charts 1, regolibrary 1. Volcano is in review." />
</p>

[Kubescape](https://github.com/kubescape/kubescape) is an open source security scanner for Kubernetes. A few cases I closed:

| Case | What was haunting it |
|---|---|
| [kubescape #7597](https://github.com/kubescape/kubescape/pull/7597) | Sensitive Terraform values could show up in scan reports. Now they're masked. |
| [kubescape #6938](https://github.com/kubescape/kubescape/pull/6938) | Passwords that looked like `true`, `false` or a flag weren't masked. |
| [node-agent #1439](https://github.com/kubescape/node-agent/pull/1439) | A file could be changed, have its old timestamp put back, and slip past the periodic scan. |
| [node-agent #1433](https://github.com/kubescape/node-agent/pull/1433) | Rule and malware alerts now go out in the standard syslog format (RFC 5424). |
| [regolibrary #1142](https://github.com/kubescape/regolibrary/pull/1142) | Two security checks missed one way of mounting a service account token. |

<details>
<summary><b>Open the full case file (all 16 merged, 1 in review)</b></summary>
<br />

| Pull request | Title |
|---|---|
| [helm-charts #1143](https://github.com/kubescape/helm-charts/pull/1143) | Let the scanner read IngressClasses for C-0263 |
| [kubescape #7696](https://github.com/kubescape/kubescape/pull/7696) | List namespaces if the scan does not know them |
| [kubescape #7670](https://github.com/kubescape/kubescape/pull/7670) | Keep field marks in a successful `try()` |
| [kubescape #7597](https://github.com/kubescape/kubescape/pull/7597) | Mask the values of sensitive variables in scan reports |
| [kubescape #7592](https://github.com/kubescape/kubescape/pull/7592) | Report subjects of deleted namespaces by binding |
| [node-agent #1439](https://github.com/kubescape/node-agent/pull/1439) | Detect writes with a restored modification time in periodic scans |
| [kubescape #7518](https://github.com/kubescape/kubescape/pull/7518) | Split rendered Helm templates at every line starting with `---` |
| [node-agent #1433](https://github.com/kubescape/node-agent/pull/1433) | Send rule and malware syslog alerts as plain RFC 5424 |
| [kubescape #7408](https://github.com/kubescape/kubescape/pull/7408) | Show RBAC finding paths as they are in the manifests |
| [regolibrary #1142](https://github.com/kubescape/regolibrary/pull/1142) | Count a projected ServiceAccount token as mounted |
| [kubescape #7230](https://github.com/kubescape/kubescape/pull/7230) | Bind policies by control ID in the `create-policy-binding` examples |
| [kubescape #7226](https://github.com/kubescape/kubescape/pull/7226) | Show RBAC subject findings in the binding's file |
| [kubescape #7104](https://github.com/kubescape/kubescape/pull/7104) | Return `/v1/metrics` errors as JSON |
| [kubescape #7043](https://github.com/kubescape/kubescape/pull/7043) | Accept output paths that contain "too many links" |
| [kubescape #6938](https://github.com/kubescape/kubescape/pull/6938) | Mask true/false and flag-like password values |
| [kubescape #6784](https://github.com/kubescape/kubescape/pull/6784) | Skip cluster resources with redacted values |
| [volcano #6510](https://github.com/volcano-sh/volcano/pull/6510) (in review) | Start each event probe only once |

</details>

## Chapter 2: The collection

Click a cover to open the repo. The yellow stamp says how far along it is.

<p align="center">
  <a href="https://github.com/AnkitSinha0/HashVault"><img src="./comic/hashvault.svg" width="32%" alt="HashVault (Go): the same file uploaded twice is stored only once. Core works." /></a>
  <a href="https://github.com/AnkitSinha0/ForgeOps"><img src="./comic/forgeops.svg" width="32%" alt="ForgeOps (Go): push code, get a live URL on your own server. In progress, 4 of 14 phases done." /></a>
  <a href="https://github.com/AnkitSinha0/Coffin"><img src="./comic/coffin.svg" width="32%" alt="Coffin (Go): Docker rebuilt from the kernel up. Design done, code next." /></a>
</p>
<p align="center">
  <a href="https://github.com/AnkitSinha0/Anarchy"><img src="./comic/anarchy.svg" width="32%" alt="Anarchy (Rust): my own CPU and OS, with the goal of running DOOM. Phase 1, the simulator." /></a>
  <a href="https://github.com/AnkitSinha0/Halo"><img src="./comic/halo.svg" width="32%" alt="Halo (C++): a ring of file tools for Windows. In progress." /></a>
  <a href="https://github.com/AnkitSinha0/razorpay-finance-controller"><img src="./comic/finance.svg" width="32%" alt="AI Finance Controller (Go): matches three records of one payment. Built for the Razorpay Buildathon." /></a>
</p>

**Also on the shelf**

| Repo | What it does |
|---|---|
| [Konnekt](https://github.com/AnkitSinha0/Konnekt) | Real-time chat built from microservices, with AI moderation. [Published as a paper](https://doi.org/10.55041/IJSREM61235) in IJSREM, April 2026. |
| [StockUp](https://github.com/AnkitSinha0/StockUp) | Go engine that filters and ranks Indian stocks, tested with fake money first. Early stage. |
| [WordZap](https://github.com/AnkitSinha0/WordZap) | Browser extension: double-click any word to get its meaning. |
| [Scalable Chat Demo](https://github.com/AnkitSinha0/Scalable_Chat_App_Demo) | Several chat servers kept in sync through Redis. |
| [CrackMe Keygen](https://github.com/AnkitSinha0/CrackMe-Reverse-Engineering-Keygen) | Reverse engineering a practice program with x64dbg. |

<details>
<summary><b>Dig through the back issues (more of my public repos)</b></summary>
<br />

**Web:** [NYC_Portfolio](https://github.com/AnkitSinha0/NYC_Portfolio) · [retroportfolio](https://github.com/AnkitSinha0/retroportfolio) · [Konnect_Frontend](https://github.com/AnkitSinha0/Konnect_Frontend) · [todo-graphql](https://github.com/AnkitSinha0/todo-graphql) · [QuizApp](https://github.com/AnkitSinha0/QuizApp-using-Ionic-Angular) · [Apple-Website-Clone](https://github.com/AnkitSinha0/Apple-Website-Clone) · [md_editor](https://github.com/AnkitSinha0/md_editor) · [GeoFit](https://github.com/AnkitSinha0/GeoFit) · [Bankify](https://github.com/AnkitSinha0/Bankify) · [Animint-Website](https://github.com/AnkitSinha0/Animint-Website) · [projectworkshop](https://github.com/AnkitSinha0/projectworkshop) · [Anti_virus_website](https://github.com/AnkitSinha0/Anti_virus_website) · [solid-waste-mangement](https://github.com/AnkitSinha0/solid-waste-mangement) · [Railway-Booking-Format](https://github.com/AnkitSinha0/Railway-Booking-Format-)

**AI and data:** [RAG-chatbot](https://github.com/AnkitSinha0/RAG-chatbot) · [fastapi-embedding-service](https://github.com/AnkitSinha0/fastapi-embedding-service-all-MiniLM-L6-v2-) · [Anime_Reccomendation_System](https://github.com/AnkitSinha0/Anime_Reccomendation_System)

**Problem solving:** [LeetCode](https://github.com/AnkitSinha0/Algorithmische-Probleme-) · [Codeforces](https://github.com/AnkitSinha0/Wettbewerbsorientierte-Programmierung) · [neetcode](https://github.com/AnkitSinha0/neetcode) · [DSA](https://github.com/AnkitSinha0/DSA)

**First steps:** [ghost_start_demo](https://github.com/AnkitSinha0/ghost_start_demo) · [Rock-Paper-Scissors](https://github.com/AnkitSinha0/-Rock-Paper-Scissors-Python-)

</details>

## Chapter 3: Powers

<p align="center">
  <img src="./comic/powers.svg" width="100%" alt="I write Go, Java, Python, TypeScript, Rust and C++. I ship with Docker, Kubernetes, AWS, Linux, Git and Traefik. I store in Postgres, Redis, RabbitMQ, Kafka, MongoDB and S3. I hunt with Prometheus, Grafana, k6, x64dbg, Neovim and patience." />
</p>

<p align="center">
  <img src="./comic/footer.svg" width="100%" alt="To be continued. Next issue: the horror game he keeps sketching at night." />
</p>
