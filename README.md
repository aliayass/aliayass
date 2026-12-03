<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:512BD4,100:0EA5E9&height=230&section=header&text=Ali%20Ayas&fontSize=64&fontColor=ffffff&fontAlignY=38&desc=Junior%20.NET%20Backend%20Developer&descSize=20&descAlignY=58&animation=fadeIn" width="100%" alt="Ali Ayas, Junior .NET Backend Developer" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=800&color=36BCF7&center=true&vCenter=true&width=620&lines=ASP.NET+Core+%7C+Entity+Framework+Core;OAuth+2.0+%2F+OpenID+Connect+with+OpenIddict;PostgreSQL+%7C+SQL+Server;Clean+Architecture+%26+REST+APIs;xUnit+%2B+Testcontainers+%7C+Docker+%7C+CI;Computer+Engineering+Graduate" alt="ASP.NET Core, Entity Framework Core, OpenIddict, PostgreSQL, Clean Architecture, testing" />

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/aliayass)
[![Medium](https://img.shields.io/badge/Medium-Read-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@aliayass)
![Open to work](https://img.shields.io/badge/Open_to-Junior_Backend_Roles-2EA44F?style=for-the-badge)

</div>

## 👨‍💻 About Me

```csharp
var ali = new Developer
{
    Name       = "Ali Ayas",
    Location   = "Istanbul, Turkey",
    Education  = "Computer Engineering, Fırat University (2026)",
    Experience = "3 internships, including Colin's (Eroğlu Holding)",
    Stack      = ["C#", "ASP.NET Core", "EF Core", "PostgreSQL", "SQL Server"],
    AlsoUses   = ["Docker", "GitHub Actions", "React + TypeScript"],
    LookingFor = "Junior backend developer role"
};
```

## 🛠️ Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=cs,dotnet,postgres,docker,githubactions,react,ts,git,github,postman,visualstudio" alt="C#, .NET, PostgreSQL, Docker, GitHub Actions, React, TypeScript, Git, GitHub, Postman, Visual Studio" />

<br/><br/>

![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/Entity_Framework_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![OpenIddict](https://img.shields.io/badge/OpenIddict-OAuth_2.0_%2F_OIDC-F59E0B?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square)
![MediatR](https://img.shields.io/badge/MediatR-0EA5E9?style=flat-square)
![xUnit](https://img.shields.io/badge/xUnit-512BD4?style=flat-square)
![Testcontainers](https://img.shields.io/badge/Testcontainers-291A3F?style=flat-square)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black)

</div>

## 🚀 Featured Projects

### 🔧 [FixTrack](https://github.com/aliayass/FixTrack): Service tracking for repair workshops

Tracks every device from intake to delivery: status history, technician assignment and who did what, when.

<a href="https://github.com/aliayass/FixTrack"><img src="https://raw.githubusercontent.com/aliayass/FixTrack/main/docs/screenshots/dashboard.png" alt="FixTrack workshop board" width="100%" /></a>

- **Clean Architecture** (.NET 10). Business rules live in the domain: status transitions and the single-active-technician rule.
- **OAuth 2.0 / OpenID Connect** with OpenIddict: Authorization Code + PKCE and refresh tokens. Users are re-checked (active, roles) on every token refresh.
- **Role-based + resource-based authorization**: a technician can only update orders assigned to them.
- **Central error handling** with ProblemDetails (RFC 7807).
- **69 automated tests**: domain unit tests, plus end-to-end API tests against a real PostgreSQL via Testcontainers.
- **GitHub Actions CI** on every PR, **Docker** multi-stage image, `docker compose up` with realistic demo data.
- **React + TypeScript** front end with OIDC login, role-based screens and light/dark themes.
- Every design decision is documented with its reasoning: [38 decision records](https://github.com/aliayass/FixTrack/blob/main/docs/DECISIONS.md).

![.NET 10](https://img.shields.io/badge/.NET_10-512BD4?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
[![CI](https://github.com/aliayass/FixTrack/actions/workflows/ci.yml/badge.svg)](https://github.com/aliayass/FixTrack/actions/workflows/ci.yml)

<table>
<tr>
<td width="50%" valign="top">

### 🚗 [QueenCar](https://github.com/aliayass/QueenCar)
Car rental web application with a Web API and an MVC front end.

- Layered architecture
- CQRS-style handlers with MediatR
- Entity Framework Core + SQL Server

![.NET 8](https://img.shields.io/badge/.NET_8-512BD4?style=flat-square)
![Status](https://img.shields.io/badge/status-in_development-F59E0B?style=flat-square)

</td>
<td width="50%" valign="top">

### 🔔 [OBS Grade Notifier](https://github.com/aliayass/obs-not-bildirimi)
Sends a Telegram message when a new university grade is published.

- Scheduled with GitHub Actions
- Telegram bot commands
- Automatic periodic grade checks

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Automation](https://img.shields.io/badge/automation-2EA44F?style=flat-square)

</td>
</tr>
</table>

## 🏗️ Inside FixTrack

```mermaid
flowchart LR
    SPA([React SPA]) -- "Auth Code + PKCE" --> Auth[OpenIddict<br/>+ Identity]
    SPA -- "Bearer token" --> API[API<br/>Controllers]
    API --> App[Application<br/>Services & Interfaces]
    App --> Domain[Domain<br/>Entities & Rules]
    Infra[Infrastructure<br/>EF Core] -. implements .-> App
    Infra --> DB[(PostgreSQL)]
    Auth --> DB
```

| Milestone | Status |
|---|:---:|
| Layered backend, Customer & Service Order APIs | ✅ |
| OAuth 2.0 / OIDC, role and resource-based authorization | ✅ |
| Status workflow, technician assignment, audit history | ✅ |
| Unit + integration tests (Testcontainers), CI | ✅ |
| Docker & docker compose | ✅ |
| React front end connected to the API | ✅ |
| Diagnosis, quotes and customer approval | ⏳ Planned |

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:512BD4,100:0EA5E9&height=120&section=footer" width="100%" alt="" />
