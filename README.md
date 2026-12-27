<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light-v2.svg">
  <img src="assets/banner-dark-v2.svg" width="100%" alt="Mohamed Fathy: .NET Tech Lead and software architect for multi-tenant SaaS and microservices">
</picture>

<p align="center">
  <a href="https://github.com/mfathy234/mfathy234/raw/main/cv/Mohamed-Fathy-CV.pdf"><picture><source media="(prefers-color-scheme: light)" srcset="assets/buttons/cv-light.svg"><img src="assets/buttons/cv-dark.svg" alt="Download CV"></picture></a>&nbsp;
  <a href="mailto:mohamedfathy234@gmail.com"><picture><source media="(prefers-color-scheme: light)" srcset="assets/buttons/email-light.svg"><img src="assets/buttons/email-dark.svg" alt="Email me: mohamedfathy234@gmail.com"></picture></a>
</p>

<p align="center">
  <a href="https://assistant-console.pages.dev"><picture><source media="(prefers-color-scheme: light)" srcset="assets/buttons/mirsad-light.svg"><img src="assets/buttons/mirsad-dark.svg" alt="Mirsad: AI data assistant"></picture></a>&nbsp;
  <a href="https://dawsha.pages.dev"><picture><source media="(prefers-color-scheme: light)" srcset="assets/buttons/dawsha-light.svg"><img src="assets/buttons/dawsha-dark.svg" alt="Dawsha: AI agents, one window"></picture></a>&nbsp;
  <a href="https://lamma-desktop.pages.dev"><picture><source media="(prefers-color-scheme: light)" srcset="assets/buttons/lamma-light.svg"><img src="assets/buttons/lamma-dark.svg" alt="Lamma: chats and mail, one window"></picture></a>&nbsp;
  <a href="https://nadfny.pages.dev"><picture><source media="(prefers-color-scheme: light)" srcset="assets/buttons/nadfny-light.svg"><img src="assets/buttons/nadfny-dark.svg" alt="Nadfny: disk cleaner for developers"></picture></a>&nbsp;
  <a href="https://github.com/mfathy234/device-shell-releases"><picture><source media="(prefers-color-scheme: light)" srcset="assets/buttons/deviceshell-light.svg"><img src="assets/buttons/deviceshell-dark.svg" alt="DeviceShell: a lighter Windows shell"></picture></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=cs,dotnet,azure,docker,angular,ts,react,postgres,redis,rabbitmq,githubactions,cloudflare,electron,vite,nextjs&theme=light&perline=15">
    <img src="https://skillicons.dev/icons?i=cs,dotnet,azure,docker,angular,ts,react,postgres,redis,rabbitmq,githubactions,cloudflare,electron,vite,nextjs&theme=dark&perline=15" alt="C#, .NET, Azure, Docker, Angular, TypeScript, React, PostgreSQL, Redis, RabbitMQ, GitHub Actions, Cloudflare, Electron, Vite, Next.js">
  </picture>
</p>

I design and lead enterprise platforms on the Microsoft stack. For the last 3+ years I have led the architecture of a
multi-tenant cloud ERP built as .NET 10 microservices: tenant lifecycle and data isolation, identity on Keycloak,
licensing, event-driven integration and observability, with the frontend in Blazor WebAssembly and Angular. Outside
work I build tools I want to use myself, and ship them.

## Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://assistant-console.pages.dev"><img src="assets/mirsad.png" alt="Mirsad: ask your business, get a checked answer"></a>
      <h3><img src="assets/icons/mirsad.png" width="30" height="30" align="center" alt="">&nbsp; <a href="https://assistant-console.pages.dev">Mirsad</a></h3>
      An AI assistant that answers business questions in Arabic or English from any SQL database or REST API.
      Every generated query passes a guard, a permission check and tenant scoping before it runs, and an on-premises
      connector reaches private data over outbound HTTPS only.<br><br>
      <sub>.NET 10 · Microsoft.Extensions.AI · React · Angular &amp; Blazor widgets · SignalR · Docker</sub><br>
      <sub><a href="https://assistant-console.pages.dev">Website</a> · <a href="https://github.com/mfathy234/mirsad-connector">Connector releases</a></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://dawsha.pages.dev"><img src="assets/dawsha.png" alt="Dawsha: every AI coding agent in one readable window"></a>
      <h3><img src="assets/icons/dawsha.png" width="30" height="30" align="center" alt="">&nbsp; <a href="https://github.com/mfathy234/dawsha">Dawsha</a></h3>
      Runs Claude Code, Codex CLI and Gemini CLI side by side in large, readable terminals, one session per task, with
      agent timelines, file review, remote control from a phone and in-app updates. Windows, macOS and Linux.<br><br>
      <sub>Electron · TypeScript · xterm.js · node-pty · Vite · Playwright</sub><br>
      <sub><a href="https://dawsha.pages.dev">Website</a> · <a href="https://github.com/mfathy234/dawsha">Source</a> · <a href="https://github.com/mfathy234/dawsha/releases/latest">Download</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://nadfny.pages.dev"><img src="assets/nadfny.png" alt="Nadfny: get your disk back"></a>
      <h3><img src="assets/icons/nadfny.png" width="30" height="30" align="center" alt="">&nbsp; <a href="https://github.com/mfathy234/nadfny">Nadfny</a></h3>
      A fast Windows disk cleaner for developers. Finds the space lost to git worktrees, Docker, build output and
      package caches, with guards that never delete unsaved work or source code, live progress and a self-updating
      installer.<br><br>
      <sub>.NET 10 · WebView2 · WiX · xUnit</sub><br>
      <sub><a href="https://nadfny.pages.dev">Website</a> · <a href="https://github.com/mfathy234/nadfny">Source</a> · <a href="https://github.com/mfathy234/nadfny/releases/latest">Download</a></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://notes-tracker.pages.dev"><img src="assets/notes-tracker.png" alt="Notes Tracker"></a>
      <h3><img src="assets/icons/notes-tracker.png" width="30" height="30" align="center" alt="">&nbsp; <a href="https://notes-tracker.pages.dev">Notes Tracker</a></h3>
      A cross-platform notes app for Windows, Android and the web with offline sync, voice notes with speech-to-text,
      text extraction from images, shared notebooks and a full Arabic right-to-left interface.<br><br>
      <sub>.NET 10 · .NET MAUI · Blazor · ASP.NET Core · PostgreSQL · SQLite</sub><br>
      <sub><a href="https://notes-tracker.pages.dev">Website</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://mfathy234.github.io/learning-hub/"><img src="assets/learning-hub.png" alt="Learning Hub knowledge map"></a>
      <h3><img src="assets/icons/learning-hub.png" width="30" height="30" align="center" alt="">&nbsp; <a href="https://github.com/mfathy234/learning-hub">Learning Hub</a></h3>
      A personal knowledge base of self-contained engineering lessons, browsable as an animated, searchable mind map
      of how the topics connect.<br><br>
      <sub>HTML · CSS · JavaScript · GitHub Pages</sub><br>
      <sub><a href="https://mfathy234.github.io/learning-hub/">Live map</a> · <a href="https://github.com/mfathy234/learning-hub">Source</a></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/mfathy234/device-shell-releases"><img src="assets/deviceshell.png" alt="DeviceShell: taskbar, Start menu and hover notch"></a>
      <h3><img src="assets/icons/deviceshell.png" width="30" height="30" align="center" alt="">&nbsp; <a href="https://github.com/mfathy234/device-shell-releases">DeviceShell</a></h3>
      A lightweight replacement for the Windows 10/11 taskbar, Start menu and system tray, plus a hover notch with tools
      and battery rings for the mouse, keyboard, headset, controller and laptop. Idles under 10 MB of RAM.<br><br>
      <sub>Rust · Direct2D · DirectWrite · Win32</sub><br>
      <sub><a href="https://github.com/mfathy234/device-shell-releases">Releases</a> · <a href="https://github.com/mfathy234/device-shell-releases/releases/latest">Download</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/mfathy234/shahn-releases"><img src="assets/shahn.png" alt="Shahn: battery rings and network speed on the taskbar"></a>
      <h3><img src="assets/icons/shahn.png" width="30" height="30" align="center" alt="">&nbsp; <a href="https://github.com/mfathy234/shahn-releases">Shahn</a></h3>
      Battery rings for the laptop and every connected device (mouse, keyboard, headset, controller) with a live
      network up and down speed readout that can be turned off. Sits on the stock Windows taskbar.<br><br>
      <sub>Rust · Direct2D · Win32</sub><br>
      <sub><a href="https://github.com/mfathy234/shahn-releases">Releases</a> · <a href="https://github.com/mfathy234/shahn-releases/releases/latest">Download</a></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/mfathy234/qefl-releases"><img src="assets/qefl.png" alt="Qefl: lock any app behind Windows Hello"></a>
      <h3><img src="assets/icons/qefl.png" width="30" height="30" align="center" alt="">&nbsp; <a href="https://github.com/mfathy234/qefl-releases">Qefl · قفل</a></h3>
      Locks any Windows app behind Windows Hello or a password: a locked app's windows hide until you are
      confirmed, with relock timers, lock-on-sleep, protected settings and a watchdog that restarts it if it's ended.<br><br>
      <sub>Rust · Direct2D · Win32 · WinRT</sub><br>
      <sub><a href="https://github.com/mfathy234/qefl-releases">Releases</a> · <a href="https://github.com/mfathy234/qefl-releases/releases/latest">Download</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://lamma-desktop.pages.dev"><img src="assets/lamma.png" alt="Lamma: all your chats and mail, one calm window"></a>
      <h3><img src="assets/icons/lamma.png" width="30" height="30" align="center" alt="">&nbsp; <a href="https://github.com/mfathy234/lamma">Lamma · لمّة</a></h3>
      WhatsApp, Messenger, Instagram, Telegram, Teams, Gmail, Outlook and more in one Windows window, with a Home that
      shows who needs you, fourteen themes, an app lock and a full Arabic interface. No account and no server.<br><br>
      <sub>Rust · Tauri 2 · WebView2 · React · TypeScript</sub><br>
      <sub><a href="https://lamma-desktop.pages.dev">Website</a> · <a href="https://github.com/mfathy234/lamma">Source</a> · <a href="https://github.com/mfathy234/lamma/releases/latest">Download</a></sub>
    </td>
    <td width="50%" valign="top">
      <h3>More on GitHub</h3>
      <ul>
        <li><a href="https://github.com/mfathy234/mirsad-connector"><b>mirsad-connector</b></a>: releases of the Mirsad on-premises connector for Windows and Docker, with SHA-256 checksums.</li>
        <li><a href="https://github.com/mfathy234/mt-license-manager"><b>mt-license-manager</b></a>: license and subscription records manager. Next.js, Prisma, Postgres.</li>
        <li><a href="https://github.com/mfathy234/Projects"><b>Projects</b></a> and <a href="https://github.com/mfathy234/IP-FCIS"><b>IP-FCIS</b></a>: university work at Ain Shams, including RSA encryption, games and image processing.</li>
      </ul>
    </td>
  </tr>
</table>

## Games

Arabic-themed games, free to play. Each has a public release repository; the source is private.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://mfathy234.github.io/fawazeer-el-arqam-releases/en/"><img src="assets/fawazeer.png" alt="Fawazeer El Arqam: a number crossword in an Egyptian puzzle-newspaper cafe"></a>
      <h3><img src="assets/icons/fawazeer.png" width="30" height="30" align="center" alt="">&nbsp; <a href="https://mfathy234.github.io/fawazeer-el-arqam-releases/en/">Fawazeer El Arqam · فوازير الأرقام</a></h3>
      A number crossword in an old Egyptian puzzle-newspaper cafe: drag number tiles into crossing equations, and every
      puzzle has exactly one solution. Four Arabic word games sit alongside it. Plays offline in the browser or as an Android app.<br><br>
      <sub>JavaScript · HTML5 Canvas · PWA · Android</sub><br>
      <sub><a href="https://mfathy234.github.io/fawazeer-el-arqam-releases/en/">Website</a> · <a href="https://mfathy234.github.io/fawazeer-el-arqam-releases/play/">Play</a> · <a href="https://github.com/mfathy234/fawazeer-el-arqam-releases/releases/latest/download/FawazeerElArqam.apk">Android APK</a></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://mfathy234.github.io/hesbet-barma-releases/en/"><img src="assets/hesbet-barma.png" alt="Hesbet Barma: cartoon math blocks on notebook paper"></a>
      <h3><img src="assets/icons/hesbet-barma.png" width="30" height="30" align="center" alt="">&nbsp; <a href="https://mfathy234.github.io/hesbet-barma-releases/en/">Hesbet Barma · حسبة برما</a></h3>
      A cartoon math-blocks game on notebook paper for KG to grade 6. Arrange the blocks and solve the sums with Professor
      Owl and Toto the hedgehog, with endless, sprint and calm modes, a daily challenge and 16 trophies.<br><br>
      <sub>JavaScript · HTML5 Canvas · PWA · Android</sub><br>
      <sub><a href="https://mfathy234.github.io/hesbet-barma-releases/en/">Website</a> · <a href="https://mfathy234.github.io/hesbet-barma-releases/play/">Play</a> · <a href="https://github.com/mfathy234/hesbet-barma-releases/releases/latest/download/HesbetBarma.apk">Android APK</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://mfathy234.github.io/natta-el-sotouh-releases/en/"><img src="assets/natta-el-sotouh.png" alt="Natta El Sotouh: a cartoon endless jumper over Cairo rooftops"></a>
      <h3><img src="assets/icons/natta-el-sotouh.png" width="30" height="30" align="center" alt="">&nbsp; <a href="https://mfathy234.github.io/natta-el-sotouh-releases/en/">Natta El Sotouh · نطّة السطوح</a></h3>
      A rubber-hose endless jumper: bounce up a Cairo apartment building as Mar3y the cat, past balconies, AC units,
      pigeons and flying slippers, up to the rooftops and the sky.<br><br>
      <sub>JavaScript · HTML5 Canvas · PWA · Android</sub><br>
      <sub><a href="https://mfathy234.github.io/natta-el-sotouh-releases/en/">Website</a> · <a href="https://mfathy234.github.io/natta-el-sotouh-releases/play/">Play</a> · <a href="https://github.com/mfathy234/natta-el-sotouh-releases/releases/latest">Download</a></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://tayara-el-hara.pages.dev/"><img src="assets/tayara-el-hara.png" alt="Tayara El Hara: a 1930s cartoon shoot em up over Egypt"></a>
      <h3><img src="assets/icons/tayara-el-hara.png" width="30" height="30" align="center" alt="">&nbsp; <a href="https://tayara-el-hara.pages.dev/">Tayara El Hara · طيارة الحارة</a></h3>
      A 1930s rubber-hose shoot 'em up over Egypt. Fly Bisbis the cat's tuk-tuk plane through the chapters and bosses,
      with an in-game update check. Android only.<br><br>
      <sub>Unity · C# · Android</sub><br>
      <sub><a href="https://tayara-el-hara.pages.dev/">Website</a> · <a href="https://github.com/mfathy234/tayara-el-hara-releases/releases/latest/download/TayaraElHara.apk">Android APK</a> · <a href="https://github.com/mfathy234/tayara-el-hara-releases">Releases</a></sub>
    </td>
  </tr>
</table>

## Experience

**Technical Lead / Principal .NET Engineer**, MicroTec, Cloud ERP SaaS for the Saudi market · *Jan 2024 – present*
- Lead the architecture of a multi-tenant ERP built as .NET microservices on Clean Architecture, CQRS and DDD; designed the multi-tenancy layer and led the upgrade to .NET 10 / EF Core 10.
- Architected tenant lifecycle management (version pinning, controlled rollouts, migrations, dedicated-database isolation) and licensing across services.
- Own identity on Keycloak (custom themes and providers, multi-account sign-in, v23 to v26 migration) and event-driven integration with RabbitMQ/MassTransit and the Outbox pattern.
- Established platform observability (OpenObserve, Sentry, Elastic) and lead frontend architecture across Blazor WebAssembly and an Angular monorepo; cut stylesheet code by 43–85% per app with a design-token system.

**.NET Developer**, MicroTec · *Jun 2023 – Dec 2023*. Core ERP modules on .NET microservices and Angular; promoted to Technical Lead within seven months.

**.NET Web Developer**, ACS Software House · *Jan 2017 – May 2023*. ASP.NET applications for GIZ, the Ministries of Health and Education, NCCM and the Federation of Egyptian Industries, and payment integrations with Fawry, QNB, PayPal, E-Finance, Moyasar and Apple Pay.

The [CV](cv/Mohamed-Fathy-CV.pdf) has the full project list.

## Stack

| | |
| --- | --- |
| **Backend** | C# · .NET 10 / ASP.NET Core · EF Core · Clean Architecture · CQRS · DDD · Microservices · Multi-tenancy · RabbitMQ / MassTransit · Hangfire · Redis |
| **Identity** | Keycloak · OAuth 2.0 / OpenID Connect · JWT · Permission-based authorization |
| **Frontend** | Blazor WebAssembly · MudBlazor · .NET MAUI · Angular · PrimeNG · TypeScript · Design systems |
| **Data** | SQL Server · PostgreSQL · Oracle · MySQL · SQLite |
| **Cloud & DevOps** | Azure DevOps · Azure Container Apps · Docker · Cloudflare Pages · OpenObserve · Sentry · Elastic |
| **Practices** | xUnit · bUnit · Playwright · Code review · Technical leadership · AI-assisted engineering |

**Education:** B.Sc. Computer and Information Science, Ain Shams University (2016).<br>
**Languages:** Arabic (native), English (fluent).

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/mfathy234/mfathy234/output/snake-light.svg">
  <img src="https://raw.githubusercontent.com/mfathy234/mfathy234/output/snake-dark.svg" width="100%" alt="A snake eating my GitHub contribution graph">
</picture>
