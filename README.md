<a name="арман-тахмазян--разработка-приложений"></a>

# Arman Takhmazyan

I build macOS and Windows apps and web tools. My projects explore how to preserve edits, explain performance problems and keep orders consistent when requests overlap.

[Portfolio](https://arman-takhmazyan.vercel.app/) · [Atelier](https://github.com/armanfightman/Atelier-Showcase) · [SG Quiet Sentinel](https://github.com/armanfightman/SGQuietSentinel-Showcase) · [VORS](https://github.com/armanfightman/VORS-Showcase)

<a name="проекты"></a>

## Selected projects

<a name="atelier--локальный-редактор-визуальных-публикаций-для-macos"></a>

### [Atelier](https://github.com/armanfightman/Atelier-Showcase) · macOS

A visual editor for multi-card posts. You can apply a new layout across a series, keep individual edits and export selected cards. I built a shared rendering engine for the Mac app and the CLI, so both can produce the same images from a single `.atelier` document.

**SwiftUI · AppKit · WebKit · TypeScript · React · Konva · MCP**  
[Watch the 34-second demo](https://github.com/armanfightman/Atelier-Showcase/blob/main/assets/light/README.md#recording) · [How saving works](https://github.com/armanfightman/Atelier-Showcase/blob/main/docs/architecture.md#saving-an-atelier-package)

<a name="sgquietsentinel-sgqs"></a>

### [SG Quiet Sentinel](https://github.com/armanfightman/SGQuietSentinel-Showcase) · Windows

A local diagnostics app for investigating slowdowns. It connects system-wide CPU, GPU, memory and disk activity to process observations. The measurement model distinguishes a missing sample from a measured zero.

**C# · .NET · WinUI 3 · DXGI · PDH · MSTest**  
[Explore the interface](https://github.com/armanfightman/SGQuietSentinel-Showcase#interface) · [See the test results](https://github.com/armanfightman/SGQuietSentinel-Showcase/blob/main/verification-2026-10-15.md)

### [VORS](https://github.com/armanfightman/VORS-Showcase) · Telegram Mini App

A custom rug ordering app for a tufting studio. Customers choose a design, attach a reference and track their request. A Telegram bot keeps each conversation tied to the right order. If a confirmation gets lost, retrying the same form returns the original order number.

**Next.js · React · TypeScript · PostgreSQL · Supabase · Telegram Bot API**  
[Browse the catalog](https://vors-miniapp-live.vercel.app/) · [Follow an order](https://github.com/armanfightman/VORS-Showcase)

<a name="earth2150remake--технический-прототип-rts"></a>

### Earth2150Remake · Unity and C#

A private real-time strategy prototype. I’m working on how power supply, production queues and unit movement interact in a running simulation.

<a name="технологии-и-инструменты"></a>

## Tools

I use Swift and AppKit on macOS, C# and WinUI on Windows, and TypeScript with React on the web. The three showcases above include screenshots, architecture notes and test results. Their application code is private.

<a name="подход-к-работе"></a>

## How I test

I document the exact builds and scenarios I tested, including failed checks and the limits of each result. In Atelier, for example, I compared the exported files from three different entry points [byte for byte](https://github.com/armanfightman/Atelier-Showcase/blob/main/docs/verification.md).
