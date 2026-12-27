---
name: Scott Stauffer
title: Product Software Development Lead
location: Oklahoma City, OK
summary: Dev lead with a proven record of cultivating innovation, organization-wide technical leadership, and building rockstar dev teams.
tags: [csharp, java, sql, rabbitmq, azure, aws, oracle, boomi, distributed-systems, solutioning, govcon, deltek, ai-agents, agent-orchestration, interpreter-design, dotnet, typescript, mcp, blazor]
open_to: [consulting, speaking, advisory]
---

# Scott Stauffer

**Product Software Development Lead** · Oklahoma City, OK  
[scott@fuseraft.com](mailto:scott@fuseraft.com)  

[fuseraft.ai](https://fuseraft.ai/) · [GitHub](https://github.com/fuseraft) · [LinkedIn](https://linkedin.com/in/scottcstauffer/)

---

## About

12+ years of software development. 20+ years of programming for fun and profit.

---

## Experience

### Product Software Development Lead - CACI International, Inc (Oklahoma City, OK)
*Aug 2023 – Present*

- Mentor and grow technical talent from junior developers and interns to senior developers and dev leads.
- Design, build, and maintain distributed systems using .NET 10, Blazor, Web API, Boomi, Oracle, SQL Server, RabbitMQ, Azure, and Kubernetes.
- Run the monthly EBS Developer Meeting to encourage cross-team collaboration between all the dev teams in Enterprise Business Systems.
- Run twice-weekly code review meetings to review all code modified or produced by developers across EBS.
- Run weekly solutioning meetings to solution and refine items in the backlog and upcoming sprints ensuring all items are fit-for-purpose.
- Run weekly release meetings to ensure all software shipped is properly deployed, following strict post-deployment verification processes.
- Take part in the weekly technical architecture roundtable meeting to discuss new ideas, strategies, and solutions with the architecture team.
- Lovingly referred to as "the firefighter".

### Software Architect - Revenue Management Solutions (Oklahoma City, OK)
*Dec 2022 – Aug 2023*

- Led design sessions with key stakeholders.
- Collaborated with the project management, development, QA, and DevOps teams.
- Individual contributor for the company's document analysis platform, working closely with the data science and ML team.
- Built several common packages and libraries used by various teams using Java and C#.
- Helped developers work through complex issues in Java and SQL.
- Took ownership of many high impact initiatives (Orbograph, Epic on FHIR, Atlassian Crowd, BitsKraft).
- Performed technical interviews for software engineer, QA, and DevOps positions.
- Performed code reviews and introduced a formalized code review process to the development team.
- Organized coding tournaments, book club, and lunch-and-learns.

### Software Architect - amshot (Oklahoma City, OK)
*Aug 2022 – Dec 2022*

- Software architect for energy and banking clients specializing in .NET, Azure, and AWS.
- Met with clients to discuss their technology needs to help the sales team win contracts.
- Created estimates for projects working with business analysts and project managers.
- Developed prototypes and example code using various languages including C#, SQL, Python, and TypeScript.
- Created the developer committee to help standardize our Software Development-as-a-Service model.
- Mentored junior, mid-level, and senior software developers.
- Helped developers overcome roadblocks through pair programming and debugging sessions.
- Data architecture and BI solutioning for oil and gas companies using SSIS, SSAS, DAX, and PowerBI.

### Systems Architect - CACI International, Inc (Oklahoma City, OK)
*Feb 2022 – Aug 2022*

- Mentored developers of all levels across teams.
- Helped maintain the architecture roadmap for EBS.
- Built REST APIs and common libraries (deployed as NuGet packages through Azure Artifacts).
- Defined the inbound/outbound integration architecture for Infor.
- Refactored legacy applications to migrate from .NET Framework to .NET 6+.
- Performed impact analysis and architecture reviews.

### Sr. .NET Developer/Architect - CACI International, Inc. (Oklahoma City, OK)
*Jun 2019 – Feb 2022*

- Lead developer on our implementation of a new contract management system (SCORE) using Dynamics 365.
- Lead developer for our Procure-to-Pay (P2P), Subcontractor Timekeeping (SubK), and Costpoint integrations.
- Co-led the effort to transition from Waterfall to Agile before the Agile Solution Factory (CACI ASF).
- Helped migrate from TFS 2013 to TFS 2018.
- Replaced TFVC and manual deployments with Git, automated builds, and multi-stage release pipelines.
- Worked on ETL batch jobs to move data between various subsystems.
- Mentored mid-level and senior developers through code review and debugging sessions.
- Organized and ran the monthly EBS Developer Meeting (the all-hands for all the dev teams under EBS).
- Formed the EBS Developer Committee to help identify topics to discuss in the monthly meeting.
- Attended weekly meetings on the architecture team to discuss upcoming changes and cross-cutting concerns.

### Lead Software Developer - ImageNet Consulting (Oklahoma City, OK)
*Aug 2017 – Jun 2019*

- Principal developer for several integrations with eOriginal, Synnex, HP (SDS), Laserfiche, PayPal, etc.
- Developed in-house REST APIs, SOAP services, mobile and web applications, using C#, Java, and SQL.
- Mentored junior and mid-level developers on business-logic, SQL, and software development techniques and patterns using C# and JavaScript.
- Performed all code reviews and oversaw deployments.
- Maintained product backlog using Jira with a small Agile development team.

### Software Developer - ImageNet Consulting (Oklahoma City, OK)
*Aug 2015 – Aug 2017*

- Rewrote a Django Python managed print services website using ASP.NET MVC 5 and C#.
- Built the company’s e-Commerce site using ASP.NET MVC 5 and C#.
- Introduced new architecture to support Kendo UI in legacy WebForms applications by exploiting the page lifecycle.
- Rewrote our mobile dispatch Android application using Cordova to support our Apple iOS customers.

### .NET Developer - Bogardus Medical Systems, Inc. (Oklahoma City, OK)
*Jan 2014 – Aug 2015*

- Helped implement a HIPAA compliant patient portal using VB.NET and ASP.NET WebForms.
- Maintained an electronic medical record system using VB.NET and SQL.
- Built an interactive webinar system using WebAPI, MVC 4, jQuery, SignalR, WinForms, SQL Server, and COM (interop to PowerPoint).

---

## Projects

### fuseraft
[https://github.com/fuseraft/fuseraft-cli](https://github.com/fuseraft/fuseraft-cli) · [docs](https://fuseraft.ai/fuseraft-cli/)

A coding agent for the terminal that works with any model and asks before it changes anything, built in .NET on Microsoft Agent Framework. It reads and edits files, runs commands, searches code, and uses git, with a diff to approve for every edit, keys kept in the OS keychain, and resumable sessions. When one agent isn't enough, it runs teams defined in YAML: before any handoff, deterministic gates check the evidence (files on disk, test exit codes, tool-call records), so no model grades another model's homework. It also runs persistent bots, multi-machine crews, and a software factory that moves work items through stations. Works with Anthropic, OpenAI, xAI, Google, Mistral, DeepSeek, Azure, Ollama, and any OpenAI-compatible endpoint, as one self-contained binary for Linux, macOS, and Windows.

### fuseraft for VS Code
[https://github.com/fuseraft/fuseraft-vscode](https://github.com/fuseraft/fuseraft-vscode) · [Marketplace](https://marketplace.visualstudio.com/items?itemName=fuseraft.fuseraft)

The same agent in a VS Code chat panel that matches the CLI's full-screen REPL: streamed thinking and timed tool calls, approvals that open a real diff before a file is written, image paste, and a Chats sidebar for switching between conversations. Published to the VS Code Marketplace and Open VSX.

### fuseraft Command
[https://github.com/fuseraft/fuseraft-web](https://github.com/fuseraft/fuseraft-web) · [docs](https://fuseraft.ai/fuseraft-web/)

Assign the work. Approve what matters. A self-hosted web app, written in .NET with Blazor, where a team runs its agents, from a single chat to a whole software factory. Each person has an account (local passwords with two-step sign-in, or single sign-on) with their own fuseraft home and workspaces; approvals for commands, file writes, and handoffs collect in one place; and a tamper-evident audit log records who did what. It drives fuseraft daemons on other machines over TLS, keeps tasks and approvals across restarts on either side, updates the CLI to signed releases, and makes encrypted backups that restore a whole server.

### anchor
[https://github.com/fuseraft/anchor](https://github.com/fuseraft/anchor) · [docs](https://fuseraft.ai/anchor/)

A small, safe-by-default coding agent for the terminal, written in .NET. One model works in one directory through a handful of tools, and a deterministic harness decides what it may touch: writes and most shell commands ask first, while secret files and dangerous commands are always denied. Full-screen terminal UI, sub-agents, Agent Skills, and MCP servers, with scriptable `-p` and JSON modes. Works with Claude and any OpenAI-compatible API on Linux, macOS, and Windows.

### Compendium
[https://github.com/fuseraft/compendium](https://github.com/fuseraft/compendium) · [docs](https://fuseraft.ai/compendium/)

Turns the documents an organization already has (SharePoint, Confluence, markdown wikis) into a knowledge catalog an agent can answer from and help keep current. Every concept is a plain markdown file in the Open Knowledge Format, kept in git, with provenance and staleness fields so an agent-maintained catalog stays honest.

### sql-mcp
[https://github.com/fuseraft/sql-mcp](https://github.com/fuseraft/sql-mcp) · [docs](https://fuseraft.ai/sql-mcp/)

A Model Context Protocol server, written in .NET, that lets AI agents read SQL Server, PostgreSQL, MySQL, and Oracle databases and nothing more. Every query is validated with each database's own tokenizing rules, run in a transaction that is always rolled back, and refused outright if the login could write. Gives agents schema context (foreign keys, comments, row estimates), query plans, and size-capped results, with per-agent bearer tokens and an audit log of every call over stdio or Streamable HTTP.

### Skills
[https://github.com/fuseraft/skills](https://github.com/fuseraft/skills)

Reusable agent skills for productivity in a .NET shop, including a database connectivity, schema inspection, and SQL execution skill built around a dbconnect CLI tool.

### The Kiwi Programming Language
[https://github.com/fuseraft/kiwi](https://github.com/fuseraft/kiwi)

Kiwi is a modern, lightweight scripting language built for expressiveness and utility. Supports Linux, macOS, and Windows.

---

## Interests

Ruby, interpreter design, AI, math, Pokemon