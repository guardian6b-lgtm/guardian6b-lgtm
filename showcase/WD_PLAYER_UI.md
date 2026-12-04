<div align="center">

# 📺 SERRANO FAMILY MEDIA
### WD Player UI Project

**Reimagining a legacy media player without replacing its firmware.**

An independent interface-design and local-control engineering project from **Serrano Development**.

**[← BACK TO SERRANO DEVELOPMENT](../README.md)** · **[COIN HOPPER](COIN_HOPPER.md)** · **[PIP'S STARFALL](PIPS_STARFALL.md)**

</div>

> **Status:** The custom **Serrano Family Media v1.1 Cinema Blue theme** is an approved project baseline; the local remote's eight native controls have been hardware-qualified. The larger Control Center remains a development tool, and Navigation Intelligence is **experimental**—not a released autonomous controller. This page is a public portfolio showcase, **not** a firmware replacement or software download.

---

## 🎬 Inside Serrano Family Media

![Conceptual overview of the WD Player UI project](images/WD_Player_UI_Architecture.svg)

*Original architecture illustration; not an actual device capture. Genuine project screens and their exact development stages are shown below.*

### 1. The theme — Cinema Blue

![Serrano Family Media RC2 home-screen development preview](images/WD_UI_Cinema_Blue_RC2_Preview.jpg)

**RC2 development preview:** Six themed illustrations, bold family-media branding, a luminous blue accent and the original player navigation below. This is a **rendered preview from the RC2 design milestone**, not a claim that the image is a photo of the final SFM v1.1 release.

The subsequent **SFM v1.1** package was approved and preserved as the theme baseline. Its focus is consistent presentation while retaining the native player interaction.

### 2. Real hardware — the interface on the player

![Authentic camera capture of Serrano Family Media running on the WD TV Live display](images/WD_UI_Live_Player_Hardware.jpg)

**Actual device observation — November 8, 2026:** This is a cropped Windows Camera capture showing the theme running on the physical media player's display, with **Services** selected. Unlike the RC2 render above, this is evidence from live hardware. It is an example of the hardware-tested interface, not a synthetic mockup.

### 3. Local tools — SFM Control Center

![Authentic SFM Control Center RC8 development interface screenshot](images/WD_UI_Control_Center_RC8.jpg)

**Control Center RC8 development capture — November 8, 2026:** The approved **SFM Control Center** heading and **Serrano Family Media Streaming** banner, together with local navigation, remote and diagnostics categories. The capture shows a **Simulation** indicator; it does **not** imply continuous live player control. The published crop excludes local network addressing and device-specific records.

### 4. The screensaver — branded details

![SFM logo screensaver Test01 image preview](images/WD_UI_Screensaver_Test01.png)

**Test01 artwork preview:** The SFM badge on a black background from an earlier screensaver test package. The actual project later demonstrated a bouncing SFM badge through a theme asset customization. This still image is **not** a recording of the moving screensaver.

---

## 🧩 What makes this project different?

| Area | What was built or investigated | Validation |
| :-- | :-- | :-- |
| **Custom TV theme** | Cinema Blue home presentation, illustrated posters, family branding, preserved native navigation | SFM v1.1 approved theme baseline |
| **Screensaver branding** | Custom SFM badge artwork using a theme asset | Hardware-tested and accepted in the project |
| **SFM Remote Utility** | Bounded local control, safety gates, monitored button commands | Eight native controls hardware-qualified |
| **SFM Control Center** | Locally operated browser dashboard for remote, services, releases, diagnostics and recovery | Development captures and application testing |
| **Navigation Intelligence** | Camera-assisted screen observation, perspective correction and state confidence | Research only; not suitable for unattended control |

### A theme, not a firmware rewrite

The project builds on a **WD TV Live Streaming Media Player (Gen3)** and its original stock firmware. The visual work is a separately maintained theme, not a replacement operating system, unofficial firmware flash, or streaming-service emulator.

The Home layout retains its native menu categories and selection behavior; the extra illustrated panels are decorative, **not game-launcher buttons**.

### Local controls with real hardware checks

The remote-control work was tested on physical hardware, including navigation and contextual menu actions. A major lesson from the project: **sending a successful command is not the same as knowing which option is now selected on the television**.

The Control Center brings together the local media-player development workflow and keeps recovery and diagnostics visible. For security and reliability, its development setup is local-first, not presented as a public web-hosted service.

### Navigation Intelligence: knowing when *not* to act

The research explored how to identify the live TV interface when no dependable direct read-only screen-state endpoint could be established. Its camera-assisted approach includes perspective correction, comparisons with known screen states, and explicit confidence checks.

Some Home-screen recognition improved, but **individual selections remained below acceptance thresholds** in testing. On uncertainty, the controller must report **UNKNOWN** and stop rather than guessing or issuing further commands.

**Unattended navigation is not approved or publicly released.**

## 🛡️ Engineering principles

- **Preserve the approved theme:** Keep SFM v1.1 and its recovery materials separate from experimental prototypes.
- **Retain stock firmware:** Favor reversible theme changes and read-only investigations.
- **Separate command delivery from visible outcome:** Do not treat a network response as proof that the screen reached the intended state.
- **Stop safely:** Abstain on low-confidence recognition and avoid unsupported automatic actions.
- **Keep source private:** Publicize design and verifiable milestones, not internal IP addresses, device-control endpoints, credentials, firmware or unpublished repositories.

## 📌 Project status and next milestones

The released public artifact here is **the showcase itself**, not downloadable device software. Future work includes efficient local snapshot regression testing, improving camera-based recognition without weakening safety thresholds, and making recovery steps repeatable.

Visuals are authentic project assets, labeled by milestone: **RC2 theme preview**, **November 8 hardware photo**, **RC8 Control Center capture**, and **Test01 screensaver preview**. None should be confused with a finished autonomous media platform.

*WD TV Live and Western Digital are third-party product names. This is an independent project, not an official WD product or endorsement.*

---

<div align="center">

### Old hardware. A new experience. Careful engineering.

**[← SERRANO DEVELOPMENT](../README.md)** · **[COIN HOPPER](COIN_HOPPER.md)** · **[PIP'S STARFALL](PIPS_STARFALL.md)**

<sub>© 2026 Serrano Development · Public project overview · Source and hardware-specific tools remain private.</sub>

</div>
