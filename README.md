<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:0d1117,40:0f2027,100:2c5364&height=260&section=header&text=Muhammad%20Arfan&fontSize=64&fontColor=58a6ff&fontAlignY=42&desc=Java%20Backend%20Developer%20%7C%20Spring%20Boot%20%7C%20REST%20APIs&descSize=18&descColor=c9d1d9&descAlignY=64&animation=twinkling" width="100%" alt="Muhammad Arfan"/>

<img src="./profile.webp" width="130" alt="Muhammad Arfan" style="border-radius:50%"/>

<br/>

<a href="https://github.com/muhammadarfan-dev">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=21&pause=1100&color=58A6FF&center=true&vCenter=true&width=700&height=40&lines=%24+whoami+%E2%86%92+backend+engineer+in+the+making;Building+secure+and+maintainable+systems+with+Java;Spring+Boot+%C2%B7+Spring+Security+%C2%B7+JWT+%C2%B7+PostgreSQL;Information+Systems+%40+Universitas+Gunadarma" alt="Typing SVG"/>
</a>

<br/><br/>

<img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java"/>
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot"/>
<img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white" alt="Spring Security"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>

<br/>

<img src="https://komarev.com/ghpvc/?username=muhammadarfan-dev&label=Profile%20views&color=0e75b6&style=flat-square" alt="Views"/>
<img src="https://img.shields.io/github/followers/muhammadarfan-dev?label=Followers&style=flat-square&logo=github&color=1f6feb" alt="Followers"/>
<img src="https://img.shields.io/github/stars/muhammadarfan-dev?label=Stars&style=flat-square&logo=github&color=1f6feb" alt="Stars"/>
<img src="https://img.shields.io/github/last-commit/muhammadarfan-dev/patient-management-system?label=Last%20commit&style=flat-square&color=238636" alt="Last commit"/>

<br/><br/>

<b>
<a href="#-about">About</a> ·
<a href="#-tech-stack">Stack</a> ·
<a href="#-projects">Projects</a> ·
<a href="#-engineering-approach">Approach</a> ·
<a href="#-roadmap">Roadmap</a> ·
<a href="#-connect">Connect</a>
</b>

</div>

<br/>

## 🧑‍💻 About

Information Systems student at **Universitas Gunadarma** aiming at one thing: **enterprise Java backend engineering**.

By day I work as a programmer at the **Lab Manajemen Menengah (V-Lab MAMEN)**, shipping production web apps. The rest of my time goes into deliberate practice: building Java and Spring Boot projects end to end, from schema design to secured REST endpoints, instead of stopping at tutorials.

| | |
|---|---|
| 🎓 **Studying** | Information Systems, Universitas Gunadarma |
| 💼 **Working** | Programmer at Lab Manajemen Menengah |
| 🎯 **Focus** | Spring Boot, Spring Security, JWT, REST API design |
| 🌱 **Learning** | Docker, microservices, testing and clean architecture |
| 📍 **Based in** | Jakarta, Indonesia 🇮🇩 |

```java
public class MuhammadArfan implements BackendDeveloper {

    private final String university = "Universitas Gunadarma";
    private final String major      = "Information Systems";
    private final String dayJob     = "Programmer @ Lab Manajemen Menengah";

    private final List<String> stack = List.of(
        "Java", "Spring Boot", "Spring Security", "JWT",
        "REST", "PostgreSQL", "MySQL", "Docker"
    );

    @Override
    public Mission mission() {
        return Mission.of("Enterprise Java Developer")
                      .through("real projects, clean code, consistency");
    }
}
```

<br/>

## 🧰 Tech Stack

<div align="center">
<table>
<tr>
<td align="center" width="200"><b>☕ Backend</b></td>
<td align="center" width="200"><b>🗄️ Data</b></td>
<td align="center" width="200"><b>🐳 Infra</b></td>
<td align="center" width="200"><b>🔧 Workflow</b></td>
</tr>
<tr>
<td align="center"><img src="https://skillicons.dev/icons?i=java,spring,maven,php,laravel&perline=5" alt="Backend"/></td>
<td align="center"><img src="https://skillicons.dev/icons?i=postgres,mysql&perline=4" alt="Data"/></td>
<td align="center"><img src="https://skillicons.dev/icons?i=docker&perline=4" alt="Infra"/></td>
<td align="center"><img src="https://skillicons.dev/icons?i=git,github,idea,vscode&perline=4" alt="Tools"/></td>
</tr>
</table>
</div>

<br/>

## 🚀 Projects

### ⭐ Featured: Patient Management System

<div align="center">
<a href="https://github.com/muhammadarfan-dev/patient-management-system">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=muhammadarfan-dev&repo=patient-management-system&theme=github_dark&hide_border=true&border_radius=12" alt="Patient Management System"/>
</a>
</div>

<br/>

A Spring Boot backend that models a healthcare domain with clear service boundaries, secured endpoints and a containerized setup. It is where I practice production habits: consistent REST contracts, stateless authentication and reproducible environments.

**Highlights**

- 🔐 Stateless authentication with **Spring Security + JWT**
- 🧱 Layered architecture: controller → service → repository
- 🗄️ **PostgreSQL** with **Spring Data JPA**
- 🐳 Runs the same everywhere through **Docker**

<details>
<summary><b>🔐 How authentication works</b></summary>

<br/>

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant A as Auth endpoint
    participant S as Spring Security filter
    participant R as Protected resource

    C->>A: POST credentials
    A-->>C: Signed JWT
    C->>S: Request + Authorization: Bearer token
    S->>S: Validate signature and expiry
    alt token valid
        S->>R: Forward with authenticated principal
        R-->>C: 200 OK
    else token invalid or expired
        S-->>C: 401 Unauthorized
    end
```

</details>

<details>
<summary><b>🧱 Layered architecture</b></summary>

<br/>

```mermaid
flowchart LR
    Client([Client]) --> Ctrl[Controller<br/>REST + validation]
    Ctrl --> Svc[Service<br/>business rules]
    Svc --> Repo[Repository<br/>Spring Data JPA]
    Repo --> DB[(PostgreSQL)]
    Sec{{Spring Security<br/>JWT filter}} -.protects.-> Ctrl
```

</details>

### 📦 More Projects

| Project | What it is | Stack |
|---|---|---|
| 🛡️ **SMS Fraud Detection** | Classifies Indonesian fraud SMS messages with a Naive Bayes model | Java, Spring Boot |
| 🧪 **PracticumGo** | Practicum management system with home, profile and shared layout pages | Spring Boot, Thymeleaf |
| 🏥 **Hospital Inpatient System** | Inpatient management desktop application | Java (J2SE) |
| 🧬 **V-Lab MAMEN Landing Page** | Official landing page for the Lab Manajemen Menengah | Laravel Blade |

> 💡 Add a link to each repository once it is public so visitors can jump straight into the code.

<br/>

## 🧠 Engineering Approach

| Principle | In practice |
|---|---|
| 📐 **Model first** | Design the data and its relations before writing the first controller |
| 🔒 **Secure from commit one** | Authentication and validation are part of the first endpoint, not a last-minute patch |
| 🧩 **Clear boundaries** | Controllers talk HTTP, services own the rules, repositories own persistence |
| 🐳 **One-command setup** | Every project should start with a single command on a fresh machine |
| 🔁 **Ship small, ship often** | Consistent, reviewable commits beat rare big ones |

<br/>

## 🧭 Roadmap

<div align="center">

<img src="https://img.shields.io/badge/Phase_1_Foundation-100%25-238636?style=for-the-badge" alt="Phase 1"/>
<img src="https://img.shields.io/badge/Phase_2_Secure_%26_Ship-in_progress-1f6feb?style=for-the-badge" alt="Phase 2"/>
<img src="https://img.shields.io/badge/Phase_3_Production_Ready-up_next-6e7681?style=for-the-badge" alt="Phase 3"/>
<img src="https://img.shields.io/badge/Goal-Enterprise_Java_Dev-d29922?style=for-the-badge" alt="Goal"/>

</div>

```mermaid
flowchart LR
    subgraph P1["✅ Phase 1 · Foundation"]
        direction TB
        A1[Java Core & OOP] --> A2[Spring Boot & REST]
        A2 --> A3[Database Design<br/>PostgreSQL · JPA]
    end

    subgraph P2["🚧 Phase 2 · Secure & Ship"]
        direction TB
        B1[Spring Security<br/>& JWT] --> B2[Docker<br/>& Compose]
        B2 --> B3[Microservices<br/>Basics]
    end

    subgraph P3["🔭 Phase 3 · Production Ready"]
        direction TB
        C1[Testing<br/>JUnit · Mockito] --> C2[CI/CD<br/>GitHub Actions]
        C2 --> C3[Clean Code<br/>& Design Patterns]
    end

    P1 ==> P2 ==> P3 ==> G([🎯 Enterprise<br/>Java Developer])

    classDef done fill:#238636,stroke:#2ea043,color:#fff;
    classDef now fill:#1f6feb,stroke:#388bfd,color:#fff;
    classDef next fill:#30363d,stroke:#6e7681,color:#c9d1d9;
    classDef goal fill:#9e6a03,stroke:#d29922,color:#fff,font-weight:bold;
    class A1,A2,A3 done;
    class B1,B2,B3 now;
    class C1,C2,C3 next;
    class G goal;
```

| Phase | Milestone | Status | Proof of work |
|---|---|---|---|
| **1 · Foundation** | Java core, OOP, collections, exceptions | ✅ Done | Hospital Inpatient System, SMS Fraud Detection |
| | Spring Boot and REST API design | ✅ Done | PracticumGo, Patient Management System |
| | Relational modeling with PostgreSQL and JPA | ✅ Done | Patient Management System |
| **2 · Secure & Ship** | Spring Security with JWT authentication | 🚧 In progress | Patient Management System |
| | Containerized environments with Docker | 🚧 In progress | One-command local setup |
| | Service boundaries and microservices basics | 🚧 In progress | Splitting the healthcare domain into services |
| **3 · Production Ready** | Unit and integration testing (JUnit, Mockito) | 🔭 Up next | Coverage on core services |
| | CI/CD pipeline with GitHub Actions | 🔭 Up next | Automated build and test on every push |
| | Clean code, SOLID and design patterns | 🔭 Up next | Refactoring existing projects |
| **🎯 Goal** | Enterprise Java Developer | 🏁 Destination | Internship, then full-time backend role |

<sub>✅ completed · 🚧 learning right now · 🔭 up next · 🏁 destination · progress is updated as I ship</sub>

<br/>

## 📈 GitHub Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=muhammadarfan-dev&show_icons=true&theme=github_dark&hide_border=true&border_radius=12&count_private=true"/>
  <img height="180" src="https://github-readme-stats.vercel.app/api?username=muhammadarfan-dev&show_icons=true&hide_border=true&border_radius=12&count_private=true" alt="GitHub stats"/>
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=muhammadarfan-dev&layout=compact&theme=github_dark&hide_border=true&border_radius=12"/>
  <img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=muhammadarfan-dev&layout=compact&hide_border=true&border_radius=12" alt="Top languages"/>
</picture>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=muhammadarfan-dev&theme=github-dark&hide_border=true&border_radius=12"/>
  <img src="https://streak-stats.demolab.com?user=muhammadarfan-dev&hide_border=true&border_radius=12" alt="GitHub streak"/>
</picture>

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=muhammadarfan-dev&theme=github-compact&hide_border=true&bg_color=0d1117&color=58a6ff&line=1f6feb&point=ffffff&area=true&area_color=1f6feb" alt="Contribution graph" width="100%"/>

<br/>

<img src="https://github-trophy.vercel.app/?username=muhammadarfan-dev&theme=darkhub&no-frame=true&no-bg=true&row=1&column=6&margin-w=10" alt="Trophies"/>

</div>

<br/>

<details>
<summary><b>🐍 Contribution snake</b></summary>

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/muhammadarfan-dev/muhammadarfan-dev/output/github-snake-dark.svg"/>
  <img src="https://raw.githubusercontent.com/muhammadarfan-dev/muhammadarfan-dev/output/github-snake.svg" alt="Contribution snake"/>
</picture>
</div>

</details>

<br/>

## 🤝 Connect

<div align="center">

<a href="https://github.com/muhammadarfan-dev">
  <img src="https://img.shields.io/badge/GitHub-muhammadarfan--dev-181717?style=for-the-badge&logo=github" alt="GitHub"/>
</a>

<br/><br/>

<i>Open to internships, collaboration and good conversations about Java, Spring and backend design.</i>

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:0f2027,100:0d1117&height=130&section=footer&text=Building%20today%2C%20improving%20tomorrow.&fontSize=20&fontColor=c9d1d9&fontAlignY=68" width="100%" alt="footer"/>
