<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:512BD4,100:0EA5E9&height=230&section=header&text=Ali%20Ayas&fontSize=64&fontColor=ffffff&fontAlignY=38&desc=Junior%20.NET%20Backend%20Developer&descSize=20&descAlignY=58&animation=fadeIn" width="100%" alt="Ali Ayas, Junior .NET Backend Developer" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=800&color=36BCF7&center=true&vCenter=true&width=620&lines=ASP.NET+Core+%7C+Entity+Framework+Core;PostgreSQL+%7C+SQL+Server;Layered+Architecture+%26+REST+APIs;Computer+Engineering+Graduate" alt="ASP.NET Core, Entity Framework Core, PostgreSQL, SQL Server" />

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
    Stack      = ["C#", "ASP.NET Core", "EF Core", "SQL"],
    LookingFor = "Junior backend developer role"
};
```

## 🛠️ Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=cs,dotnet,postgres,docker,git,github,githubactions,postman,visualstudio" alt="C#, .NET, PostgreSQL, Docker, Git, GitHub, GitHub Actions, Postman, Visual Studio" />

<br/><br/>

![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/Entity_Framework_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MediatR](https://img.shields.io/badge/MediatR-0EA5E9?style=flat-square)
![OpenIddict](https://img.shields.io/badge/OpenIddict-OAuth_2.0-F59E0B?style=flat-square)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black)

</div>

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🔧 [FixTrack](https://github.com/aliayass/FixTrack)
Tracking system backend for technical service and repair processes.

- Layered architecture
- Identity + OpenIddict authentication
- Role-based authorization

![.NET 10](https://img.shields.io/badge/.NET_10-512BD4?style=flat-square)
![Status](https://img.shields.io/badge/status-in_development-F59E0B?style=flat-square)

</td>
<td width="50%" valign="top">

### 🚗 [QueenCar](https://github.com/aliayass/QueenCar)
Car rental web application with a Web API and an MVC front end.

- Layered architecture
- CQRS-style handlers with MediatR
- Entity Framework Core + SQL Server

![.NET 8](https://img.shields.io/badge/.NET_8-512BD4?style=flat-square)
![Status](https://img.shields.io/badge/status-in_development-F59E0B?style=flat-square)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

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
    Client([Client]) --> API[API<br/>Controllers]
    API --> App[Application<br/>Services & Interfaces]
    App --> Domain[Domain<br/>Entities & Enums]
    Infra[Infrastructure<br/>EF Core Repositories] -. implements .-> App
    Infra --> DB[(PostgreSQL)]
```

| Milestone | Status |
|---|:---:|
| Layered backend structure | ✅ |
| Customer CRUD API | ✅ |
| Authentication and role-based authorization | ✅ |
| Service order management | 🔄 Next |
| Automated tests | ⏳ Planned |

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:512BD4,100:0EA5E9&height=120&section=footer" width="100%" alt="" />
