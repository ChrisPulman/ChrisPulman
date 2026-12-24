<div align="center">

<img src="assets/hero.svg" width="100%" alt="Chris Pulman — Reactive C# for IoT and industrial automation. PLC and MQTT signals from a robotic production line flow through ReactiveUI.Primitives to a ReactiveUI dashboard."/>

**[Microsoft MVP](https://mvp.microsoft.com/en-US/mvp/profile/12585dbb-00c9-45f2-a038-c299db573de6)** in Developer Technologies and Internet of Things &nbsp;·&nbsp; **[ReactiveUI](https://github.com/reactiveui)** core team<br/>
**[.NET Foundation](https://dotnetfoundation.org/)** Projects Committee &nbsp;·&nbsp; **[OpenUK Honours List](https://openuk.uk/community/openuk-honours-lists/2025-honours-lists/)** 2025

[![Read the book](https://img.shields.io/badge/Read_the_book-F6A821?style=for-the-badge)](https://www.amazon.co.uk/dp/B0HV9SXWYH)
[![Sponsor my work](https://img.shields.io/badge/Sponsor_my_work-0D2B33?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/ChrisPulman)
[![Connect on LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0D2B33?style=for-the-badge)](https://www.linkedin.com/in/chrispulman/)

</div>

I'm a Senior Technologist at [AIC Solutions](https://www.aicsolutions.com/) in Reading, England. I connect industrial machines to modern .NET software, and I maintain many of the open source libraries that make it possible.

A PLC tag, an MQTT message and a button click are all values that arrive over time. Treat them the same way and industrial software becomes easier to write, test and trust. That idea runs through everything on this page.

<table align="center">
  <tr>
    <td align="center" valign="top" width="25%"><h3>13+ years</h3>building in the open on GitHub</td>
    <td align="center" valign="top" width="25%"><h3>590M+</h3>NuGet downloads across ReactiveUI packages</td>
    <td align="center" valign="top" width="25%"><h3>190+</h3>NuGet packages I own or co-own</td>
    <td align="center" valign="top" width="25%"><h3>4,800+</h3>pull requests reviewed, and 1,300+ opened</td>
  </tr>
</table>

## My book

<a href="https://www.amazon.co.uk/dp/B0HV9SXWYH"><img src="assets/book.svg" width="100%" alt="Mastering Reactive Development with C# and .NET, by Chris Pulman. Get it on Amazon."/></a>

**Move beyond theory and learn how reactive .NET systems are designed, tested, optimised and deployed.** This is a practical guide for .NET developers, software architects and industrial IoT engineers, whether you're new to reactive programming or already running ReactiveUI in production.

- **Foundations:** model change over time with Rx.NET, and manage lifetimes and schedulers
- **Applications:** ReactiveUI architecture, advanced MVVM, commands, validation and routing
- **Data:** live collections with DynamicData, HTTP with Refit, and offline-first caching with Akavache
- **Industry:** MQTT, serial and PLC integration, telemetry and live OT/IoT dashboards
- **Production:** testing, diagnostics, performance, source generators, trimming and AOT

It comes with hands-on labs and a [companion codebase](https://github.com/ChrisPulman/CSharpReactiveProgrammingBookExamples), including [FactoryScope](https://github.com/ChrisPulman/CSharpReactiveProgrammingBookExamples/blob/main/samples/FactoryScope/README.md), a complete factory monitoring application.

**[Get the book on Amazon](https://www.amazon.co.uk/dp/B0HV9SXWYH)** &nbsp;·&nbsp; **[Explore the code](https://github.com/ChrisPulman/CSharpReactiveProgrammingBookExamples)**

## What are you building?

| I want to… | Start with |
|:--|:--|
| Build a testable, cross-platform .NET app | [ReactiveUI](https://github.com/reactiveui/ReactiveUI) |
| Call a REST API through a C# interface | [Refit](https://github.com/reactiveui/refit) |
| Read and write PLC data from C# | [IoT-DriverCore](https://github.com/ChrisPulman/IoT-DriverCore) |
| Stream device data over MQTT | [MQTTnet.Rx](https://github.com/ChrisPulman/MQTTnet.Rx) |
| Add navigation and themed controls to a desktop app | [CrissCross](https://github.com/reactiveui/CrissCross) |
| Give a coding agent lasting memory | [ReactiveMemory](https://github.com/ChrisPulman/ReactiveMemory.MCP.Server) |

## ReactiveUI

I'm an owner and core team member of [ReactiveUI](https://github.com/reactiveui), a .NET Foundation project, and of its sister organisation [Reactive Marbles](https://github.com/reactivemarbles). These are some of the libraries I help maintain.

| Project | What it gives you | Stars | Downloads |
|:--|:--|:--|:--|
| **[Refit](https://github.com/reactiveui/refit)** | Type-safe REST clients generated from C# interfaces | ![Refit stars](https://img.shields.io/github/stars/reactiveui/refit?style=flat-square&label=&color=0D2B33) | ![Refit downloads](https://img.shields.io/nuget/dt/Refit?style=flat-square&label=&color=2F9C7D) |
| **[ReactiveUI](https://github.com/reactiveui/ReactiveUI)** | Functional reactive MVVM for every .NET UI platform | ![ReactiveUI stars](https://img.shields.io/github/stars/reactiveui/ReactiveUI?style=flat-square&label=&color=0D2B33) | ![ReactiveUI downloads](https://img.shields.io/nuget/dt/ReactiveUI?style=flat-square&label=&color=2F9C7D) |
| **[Akavache](https://github.com/reactiveui/Akavache)** | An asynchronous, persistent key-value store for apps | ![Akavache stars](https://img.shields.io/github/stars/reactiveui/Akavache?style=flat-square&label=&color=0D2B33) | ![Akavache downloads](https://img.shields.io/nuget/dt/Akavache?style=flat-square&label=&color=2F9C7D) |
| **[DynamicData](https://github.com/reactivemarbles/DynamicData)** | Reactive collections built on Rx.NET | ![DynamicData stars](https://img.shields.io/github/stars/reactivemarbles/DynamicData?style=flat-square&label=&color=0D2B33) | ![DynamicData downloads](https://img.shields.io/nuget/dt/DynamicData?style=flat-square&label=&color=2F9C7D) |
| **[Splat](https://github.com/reactiveui/splat)** | Service location, logging and cross-platform utilities | ![Splat stars](https://img.shields.io/github/stars/reactiveui/splat?style=flat-square&label=&color=0D2B33) | ![Splat downloads](https://img.shields.io/nuget/dt/Splat?style=flat-square&label=&color=2F9C7D) |
| **[Primitives](https://github.com/reactiveui/Primitives)** | A small, fast, AOT-friendly reactive core for .NET | ![Primitives stars](https://img.shields.io/github/stars/reactiveui/Primitives?style=flat-square&label=&color=0D2B33) | ![Primitives downloads](https://img.shields.io/nuget/dt/ReactiveUI.Primitives?style=flat-square&label=&color=2F9C7D) |

<details>
<summary><b>More from ReactiveUI</b></summary>
<br/>

| Project | What it gives you |
|:--|:--|
| [ReactiveUI.SourceGenerators](https://github.com/reactiveui/ReactiveUI.SourceGenerators) | Generated reactive properties and commands, without the boilerplate |
| [ReactiveUI.Validation](https://github.com/reactiveui/ReactiveUI.Validation) | Validation for ReactiveUI view models |
| [ReactiveUI.Avalonia](https://github.com/reactiveui/ReactiveUI.Avalonia) | ReactiveUI for Avalonia |
| [ReactiveUI.Uno](https://github.com/reactiveui/ReactiveUI.Uno) | ReactiveUI for the Uno Platform |
| [Maui.Plugins.Popup](https://github.com/reactiveui/Maui.Plugins.Popup) | Reactive popups for .NET MAUI |
| [Fusillade](https://github.com/reactiveui/Fusillade) | HTTP request prioritisation, de-duplication and caching |
| [Punchclock](https://github.com/reactiveui/punchclock) | Priority-based queues for asynchronous work |
| [ReactiveList](https://github.com/reactiveui/ReactiveList) | Thread-safe observable collections and live views |
| [Sextant](https://github.com/reactiveui/Sextant) | View model based navigation |
| [Splat.DI.SourceGenerator](https://github.com/reactiveui/Splat.DI.SourceGenerator) | Compile-time dependency injection for Splat |
| [AspNetCore.SignalR.Client.Rx](https://github.com/reactiveui/AspNetCore.SignalR.Client.Rx) | SignalR hubs as observables |

</details>

## Industrial IoT

**[IoT-DriverCore](https://github.com/ChrisPulman/IoT-DriverCore)** is one consistent, reactive way to talk to the controllers that run real factories. Subscribing to a Siemens PLC tag looks like this:

```csharp
using IRxS7 plc = S71500.Create("192.168.1.100", rack: 0, slot: 1, interval: 100);

TagOperations.AddUpdateTagItem(plc, typeof(float), "Temperature", "DB1.DBD0");

using var subscription = plc.Observe(new LogicalTagKey<float>("Temperature"))
    .Where(value => value.HasValue)
    .Subscribe(value => Console.WriteLine(value));
```

| Driver | Talks to |
|:--|:--|
| [S7PlcRx](https://www.nuget.org/packages/IoT-Driver.S7PlcRx) | Siemens S7-200, 300, 400, 1200 and 1500 |
| [ABPlcRx](https://www.nuget.org/packages/IoT-Driver.ABPlcRx) | Allen-Bradley ControlLogix, CompactLogix, MicroLogix and PLC-5 |
| [TwinCATRx](https://www.nuget.org/packages/IoT-Driver.TwinCATRx) | Beckhoff TwinCAT over ADS |
| [MitsubishiRx](https://www.nuget.org/packages/IoT-Driver.MitsubishiRx) | Mitsubishi MELSEC over MC Protocol and SLMP |
| [OmronPlcRx](https://www.nuget.org/packages/IoT-Driver.OmronPlcRx) | Omron over FINS, Host Link and Toolbus |
| [ModbusRx](https://www.nuget.org/packages/IoT-Driver.ModbusRx) | Modbus TCP, UDP, RTU and ASCII |
| [SerialPortRx](https://www.nuget.org/packages/IoT-Driver.SerialPortRx) | Serial devices, cross-platform |

**[MQTTnet.Rx](https://github.com/ChrisPulman/MQTTnet.Rx)** takes that data further. It adds reactive clients, brokers and resilient connections to MQTTnet, with ready-made bridges for every driver above.

## Desktop apps

- **[CrissCross](https://github.com/reactiveui/CrissCross)** brings shared navigation, themed controls and live charts to ReactiveUI apps on WPF, Avalonia, .NET MAUI, WinUI and WinForms.
- **[Extensions.Hosting](https://github.com/reactiveui/Extensions.Hosting)** runs desktop and mobile apps on the .NET Generic Host, with dependency injection, configuration, logging and plugins.
- **[Velopack.UI](https://github.com/ChrisPulman/Velopack.UI)** is a desktop app for packaging, signing and publishing .NET installers.
- **[Spectre.Console.Rx](https://github.com/ChrisPulman/Spectre.Console.Rx)** adds reactive extensions to Spectre.Console.

<details>
<summary><b>More controls, libraries and tools</b></summary>
<br/>

| Project | What it gives you |
|:--|:--|
| [CP.ReactiveUI.Primitives.Windows](https://github.com/ChrisPulman/CP.ReactiveUI.Primitives.Windows) | Composable building blocks for Windows desktop features |
| [AppLocalisation](https://github.com/ChrisPulman/AppLocalisation) | Runtime language switching for WPF and Avalonia |
| [AnimationRx](https://github.com/ChrisPulman/AnimationRx) | Reactive animations for WPF and Avalonia |
| [XamlConverters](https://github.com/ChrisPulman/XamlConverters) | Reusable value converters for WPF |
| [XamlLEDControl](https://github.com/ChrisPulman/XamlLEDControl) | An LED indicator control for WPF and Avalonia |
| [AppBarButton.WPF](https://github.com/ChrisPulman/AppBarButton.WPF) | App bar buttons for WPF |
| [BBCode.WPF](https://github.com/ChrisPulman/BBCode.WPF) | BBCode rendering for WPF |
| [RxProperty](https://github.com/ChrisPulman/RxProperty) | A reactive property based on ReactiveUI |
| [HashTableRx](https://github.com/ChrisPulman/HashTableRx) | A reactive hash table |
| [SocketRx](https://github.com/ChrisPulman/SocketRx) | Sockets as observables |
| [ServiceInstaller](https://github.com/ChrisPulman/ServiceInstaller) | A service installer for Windows applications |
| [CP.Nuke.BuildTools](https://github.com/ChrisPulman/CP.Nuke.BuildTools) | Helpers for NUKE builds |
| [VS.CleanAndRebuild](https://github.com/ChrisPulman/VS.CleanAndRebuild) | Clean bin and obj folders, then rebuild, from Visual Studio |
| [VS.Squirrel](https://github.com/ChrisPulman/VS.Squirrel) | Create Squirrel installers from Visual Studio |
| [Auto.Squirrel](https://github.com/ChrisPulman/Auto.Squirrel) | A package manager for Squirrel.Windows |

</details>

## AI tools for .NET developers

I build [Model Context Protocol](https://modelcontextprotocol.io/) servers in .NET, so coding agents can remember, coordinate and write better reactive code.

| Project | What it gives your agent |
|:--|:--|
| **[ReactiveMemory](https://github.com/ChrisPulman/ReactiveMemory.MCP.Server)** | Durable local memory across sessions |
| **[Reactive.Multi.Agent](https://github.com/ChrisPulman/Reactive.Multi.Agent.MCP.Server)** | Orchestration for teams of specialist agents |
| **[Reactive Agentic Loop Engineer](https://github.com/ChrisPulman/ReactiveAgenticLoopEngineer)** | Goal-bounded loops that can pause, resume and be audited |
| **[ReactiveUI MCP](https://github.com/ChrisPulman/ReactiveUIMcp.Server)** | Guidance on ReactiveUI packages, platforms and code |
| **[Reactive MCP](https://github.com/ChrisPulman/ReactiveMcp.Server)** | Rx.NET design, review and testing guidance |
| **[CrissCross MCP](https://github.com/ChrisPulman/CrissCross.MCP.Server)** | CrissCross guidance and project tooling |
| **[UIInspect](https://github.com/ChrisPulman/UIInspect.MCP)** | Consent-gated inspection of Windows app interfaces |
| **[CodexComputerRun](https://github.com/ChrisPulman/CodexComputerRunMCPServer)** | Desktop control: screenshots, mouse, keyboard and windows |

I also make **[VSCodex](https://github.com/ChrisPulman/VSCodexExtension)**, an extension that brings OpenAI Codex into Visual Studio.

## Coming next

Follow along while these take shape:

- **[ReactiveDB](https://github.com/ChrisPulman/ReactiveDB)** is a pure C# database with SQL, typed tables and queries you can subscribe to.
- **[Reactive Presentation Foundation](https://github.com/reactiveui/ReactivePresentationFoundation)** runs WPF-style XAML and C# on Windows, Linux and macOS. It is a development preview.

## Stay in touch

**[Follow me on GitHub](https://github.com/ChrisPulman)** for new releases, early previews and the work behind them. If one of these projects saves you time, a star helps other developers find it, and [sponsorship](https://github.com/sponsors/ChrisPulman) helps keep it maintained.

I'm always glad to talk about reactive programming, industrial automation or .NET: [email me](mailto:c.pulman@aicsolutions.com) or find me on [LinkedIn](https://www.linkedin.com/in/chrispulman/). New to Rx? [Introduction to Rx.NET](https://introtorx.com/) is a free online book and a great place to begin.
