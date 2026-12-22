<div align="center">

<img src="./assets/profile-banner.svg" width="100%" alt="Amine Bensaid — Software Engineer" />

<br />

**I build web platforms that businesses run on every day,<br />
and the software that makes robots and connected devices work — from firmware to dashboard.**

<sub>Software engineer in Tunis · Embedded systems engineering student at INSAT · Available for freelance projects</sub>

<br /><br />

<a href="https://www.upwork.com/freelancers/~0135b1af0870598a4b"><img src="https://img.shields.io/badge/Hire_me_on_Upwork-14A800?style=for-the-badge&logo=upwork&logoColor=white" alt="Hire me on Upwork" /></a>
<a href="https://www.linkedin.com/in/amine-bensaid/"><img src="https://img.shields.io/badge/LinkedIn-6D5DFB?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:mohamedamine.bensaid@insat.ucar.tn"><img src="https://img.shields.io/badge/Email-FF6B6B?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="./Amine%20Bensaid.pdf"><img src="https://img.shields.io/badge/Curriculum_Vitae-14B8A6?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Curriculum Vitae" /></a>

<br /><br />

<a href="https://pypi.org/project/ros2inspector/"><img src="https://static.pepy.tech/badge/ros2inspector" alt="ros2inspector total downloads" /></a>
<a href="https://github.com/aminebensaid66/ros2_inspector"><img src="https://img.shields.io/github/stars/aminebensaid66/ros2_inspector?label=ROS%202%20Inspector%20stars&color=3B3548" alt="ROS 2 Inspector stars" /></a>

🥇 **NXP Cup Tunisia — 1st place** &nbsp;·&nbsp; 🌍 **NXP Cup international finalist** &nbsp;·&nbsp; 🤖 **Eurobot 2026 — 1st in Tunisia, 5th overall in the finals**

</div>

## Client work

<sup>These repositories are private. I'm happy to walk you through the code and the live product on a call.</sup>

<table>
<tr>
<td width="50%" valign="top">

### 🗓️ Discovery — Room Booking Platform

<sup>CLIENT PROJECT · SOLE DEVELOPER · LIVE</sup>

Room rental for private tutoring: the administration plans rooms and sessions, records cash payments and issues PDF receipts; each teacher sees their sessions, balance and receipts from a phone.

- Day / week / month planning with weekly series — **double bookings are refused by the database itself**
- Payments settle the oldest sessions first, with a PDF receipt for each
- **250+ automated tests** (Jest, Vitest, Playwright) mapped to the acceptance criteria
- Tag-based releases with rollback, HTTPS, and **encrypted nightly backups with a restore drill in CI**

`Next.js` `NestJS` `PostgreSQL` `Prisma` `Docker` `GitHub Actions`

</td>
<td width="50%" valign="top">

### 💊 Noumeo — Pharmacy Robot

<sup>CLIENT PROJECT · SOFTWARE ARCHITECT & FIRMWARE DEVELOPER</sup>

A robot that stores and dispenses medicine boxes, from the motor boards up to the pharmacist's PC.

- **Firmware:** one PlatformIO project builds the master and two axis boards, linked over **RS485 / Modbus RTU**; CI builds every target and runs unit tests on the PC
- **PC application:** stock by lane, first-to-expire-first-out, storing by barcode scan or camera OCR, a 3D view of the robot
- A **virtual robot** so every feature can be tested safely without the hardware

`C++` `Arduino Mega` `Modbus RTU` `Python` `Flask` `OpenCV` `GitHub Actions`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🕋 Pilgrimage Platform for a Travel Agency

<sup>CLIENT PROJECT · FULL-STACK DEVELOPER</sup>

A mobile app for pilgrims and their guides, a web space for the agency, and the API behind both.

`React Native` `Expo` `Next.js` `NestJS` `PostgreSQL` `Redis`

</td>
<td width="50%" valign="top">

### 📡 RTLS Validation Robot & App

<sup>FOR A SEMICONDUCTOR COMPANY · FIRMWARE + MOBILE</sup>

A line-following robot and a phone app used to validate a real-time location system on a test track.

- **ESP32 firmware:** FreeRTOS tasks, PID line following on 8 IR sensors, encoder speed control, sharp-turn handling, runtime calibration
- **Flutter app:** BLE control, live distance readings, automatic logging and Excel export

`ESP32` `FreeRTOS` `BLE` `PID` `Flutter` `Dart`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧶 TRI-UP — Training & Production Platform

<sup>PROJECT CO-LEAD · FULL-STACK DEVELOPER · SMALL TEAM</sup>

E-learning, production matching and logistics for artisan associations. I worked on matching, concurrent order flows, secure media delivery, authentication, performance and automated testing.

`Next.js` `NestJS` `PostgreSQL` `Prisma` `Redis`

</td>
<td width="50%" valign="top">

### 🛒 Business Websites & Online Stores

<sup>CLIENT PROJECTS · WORDPRESS & WOOCOMMERCE</sup>

- **MBA Menuiseries:** product catalogue, project portfolio and lead generation — a custom block theme with business content kept in its own plugin, so a redesign never loses data
- **Parapharmacy storefront:** WooCommerce shop for the Tunisian market, with business rules in a dedicated plugin and a documented Docker workflow

`WordPress` `WooCommerce` `PHP` `Docker`

</td>
</tr>
</table>

## Open source

<table>
<tr>
<td width="50%" valign="top">

### 🪐 ROS 2 Inspector

<sup>CREATOR & MAINTAINER · PYTHON · PYPI</sup>

Understand a ROS 2 workspace **without building or running it**. The CLI parses Python, C++, interface and launch files to discover packages, nodes, topics, services and actions, renders an evidence-backed architecture graph (Mermaid, DOT, interactive HTML) and enforces architecture policies in CI. Comes with a **[VS Code extension](https://github.com/aminebensaid66/ros2_inspector_vscode)** and a **[documentation site](https://ros2-inspector-theta.vercel.app/)**.

```bash
pipx install ros2inspector
ros2inspector graph comms --format mermaid
```

`Python` `Tree-sitter` `NetworkX` `Typer` `TypeScript` `VS Code API`

[**Repository ↗**](https://github.com/aminebensaid66/ros2_inspector) &nbsp; [Docs ↗](https://ros2-inspector-theta.vercel.app/) &nbsp; [PyPI ↗](https://pypi.org/project/ros2inspector/)

</td>
<td width="50%" valign="top">

### 🎬 MotionDeck

<sup>CREATOR · TYPESCRIPT · MCP</sup>

An MCP server for Claude, Codex and any MCP client that turns a prompt into a **designed, animated slide deck**. The AI sends data; the server draws charts, stats, timelines and diagrams with six design presets, reports layout problems after every edit, and exports to offline HTML, PDF, MP4, WebM or GIF.

`TypeScript` `MCP SDK` `reveal.js` `Puppeteer` `ffmpeg` `Zod`

[**Repository ↗**](https://github.com/aminebensaid66/MotionDeck)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏰 Eurobot 2027 Explained

<sup>CREATOR · VANILLA JS · FOR EVERY EUROBOT TEAM</sup>

The Eurobot 2027 *Camelot* rules explained with animations and interactive point simulators, so teams can plan their strategy before building anything.

<a href="https://eurobot-2027.vercel.app"><img src="https://raw.githubusercontent.com/aminebensaid66/EUROBOT-2027/main/docs/screenshots/home.png" width="100%" alt="Eurobot 2027 Explained home page" /></a>

`JavaScript` `ES modules` `CSS` `GitHub Actions`

[**Live site ↗**](https://eurobot-2027.vercel.app) &nbsp; [Repository ↗](https://github.com/aminebensaid66/EUROBOT-2027)

</td>
<td width="50%" valign="top">

### 🧠 OR Solver

<sup>AI + OPTIMIZATION · FULL-STACK</sup>

Describe a linear program in **English or French** and get an optimal plan with a plain-language explanation. Gemini only translates intent into a validated model — a deterministic PuLP solver does the math.

**Prompt** → **Gemini parser** → **NestJS API** → **FastAPI + PuLP** → **Explained result**

`React` `NestJS` `FastAPI` `PuLP` `Gemini` `Docker`

[**Repository ↗**](https://github.com/aminebensaid66/Linear_Program_Project)

</td>
</tr>
</table>

## Robotics & embedded

### 🦾 Eurobot 2026 — ROS 2 robot stack

<sup>AEROBOTIX INSAT · ROS 2 & EMBEDDED DEVELOPER</sup>

🥇 **1st in Tunisia** &nbsp;·&nbsp; 🥈 **2nd worldwide in the accumulation phase** &nbsp;·&nbsp; 🌍 **5th overall in the finals** &nbsp;·&nbsp; [Team organization ↗](https://github.com/Eurobot-2026-Aerobotix) &nbsp;·&nbsp; [Robot demo ↗](https://www.youtube.com/watch?v=EC6gGIbOj7o&list=PLNhKoU2ZKSAGotMFKrfqBCY1hgt4LfQE8)

An autonomous competition robot whose brain is a Raspberry Pi running **ROS 2 Jazzy**. It plans paths around live obstacles, runs match strategies, and drives an STM32, three ESP32 boards and the Wi-Fi PAMI robots through micro-ROS — all monitored and controlled from a browser over **rosbridge**.

<table>
<tr>
<td width="50%" valign="top">

**🧠 ROS 2 workspace** &nbsp;<sup>TOP CONTRIBUTOR</sup>

- **Hybrid A\* planner** (main author): orientation-aware paths, footprint collision checks, smoothing, and a live obstacle database
- **Strategy & task scheduling**: YAML match strategies, pick/put-down sequencing, retreats and return-home timing
- `MultiThreadedExecutor` with reentrant callback groups, explicit QoS, tf2 and RViz

`ROS 2 Jazzy` `rclpy` `tf2` `micro-ROS`

[**ROS2-WS-EURO ↗**](https://github.com/Eurobot-2026-Aerobotix/ROS2-WS-EURO)

</td>
<td width="50%" valign="top">

**🖥️ Match dashboard** &nbsp;<sup>CORE DEVELOPER</sup>

- Live robot view over rosbridge: pose, planned path, obstacles; publishes goals and calls services
- Strategy editor, start/stop, PAMI tests, micro-ROS agent restart and live logs
- Served from the robot's Raspberry Pi as **systemd** services, used from any laptop on the team network

`rosbridge` `roslib.js` `Flask` `systemd`

[**Eurobot_Dashboard ↗**](https://github.com/Eurobot-2026-Aerobotix/Eurobot_Dashboard)

</td>
</tr>
</table>

<details>
<summary><strong>System architecture</strong></summary>
<br />

```mermaid
flowchart LR
    subgraph Browser
        DASH["Match dashboard<br/>roslib.js"]
    end
    subgraph RPI["Raspberry Pi · ROS 2 Jazzy"]
        RB["rosbridge_server"]
        API["Flask API<br/>strategies · launch · logs"]
        WH["web_handler"]
        HA["hybrid_astar<br/>/compute_path"]
        STRAT["strategy manager<br/>+ executor"]
        TS["task scheduler"]
        LID["lidar obstacle<br/>warning"]
        AG["micro-ROS agents"]
    end
    DASH <-->|"WebSocket · topics & services"| RB
    DASH -->|REST| API
    RB <--> WH
    WH --> HA
    STRAT --> TS
    TS <--> HA
    LID --> TS
    TS <--> AG
    AG <-->|serial| STM["STM32<br/>navigation"]
    AG <-->|serial| ESP["ESP32<br/>actuator boards"]
    AG <-->|"Wi-Fi · UDP"| PAMI["PAMI<br/>robots"]
```

</details>

<details>
<summary><strong>Firmware & other Eurobot repos I contributed to</strong></summary>
<br />

| Repo | My contribution |
|---|---|
| [Navigation_MicroROS_2026](https://github.com/Eurobot-2026-Aerobotix/Navigation_MicroROS_2026) | STM32 micro-ROS: pose topic, services, automatic reconnect when the agent restarts |
| [System_code_ESP32_back](https://github.com/Eurobot-2026-Aerobotix/System_code_ESP32_back) / [front](https://github.com/Eurobot-2026-Aerobotix/System_code_ESP32_front) / [pneumatic](https://github.com/Eurobot-2026-Aerobotix/System_Code_ESP32_pneumatic) | Agent reconnection, reliable QoS, faster DDS discovery, status and debug topics, memory fix |
| [PAMI_ESP32_code](https://github.com/Eurobot-2026-Aerobotix/PAMI_ESP32_code) | Status service, motion commands, and beacon communication for the small PAMI robots |
| [LIDAR_EUROBOT](https://github.com/Eurobot-2026-Aerobotix/LIDAR_EUROBOT) | Obstacle-warning messages, remote visualization, Raspberry Pi integration |

</details>

<table>
<tr>
<td width="50%" valign="top">

### 🏎️ NXP Cup Autonomous Car

<sup>EMBEDDED & CONTROL DEVELOPER</sup>

Real-time lane following on a Teensy 4: Pixy2 vision → steering error → PID correction, with encoder-based speed control and serial telemetry for tuning. Backed by an [ESP32 WebSocket test rig](https://github.com/aminebensaid66/WebSockets-ESP32) for driving the car without the camera pipeline.

`Embedded C++` `PlatformIO` `PID` `Teensy 4` `Pixy2`

🥇 **1st in Tunisia** &nbsp;·&nbsp; International finalist, Netherlands 2025

[**Repository ↗**](https://github.com/aminebensaid66/NXP-CUP-FINALS)

</td>
<td width="50%" valign="top">

### 🌊 Orange IoT Platform

<sup>ORANGE DIGITAL CENTER · IoT SOFTWARE ENGINEER INTERN</sup>

Monitoring and regulation of microalgae pools: embedded acquisition, closed-loop actuation, AWS IoT telemetry, remote commands, and web plus touchscreen interfaces.

`Embedded C` `Python` `Flask` `AWS IoT Core` `MQTT`

<img src="https://img.shields.io/badge/4_month_internship-FF6B6B?style=flat-square&logo=orange&logoColor=white" alt="Four-month internship" />

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛰️ LivingMap — IEEE TSYP

<sup>TEAM PROJECT · ROS 2</sup>

Distributed spatial memory for rescue robots working without GPS or radio: an exploring robot leaves integrity-protected memories in beacons, so a second robot can inherit what was found — victims, gas hazards, blocked paths — even if the first one is lost.

`ROS 2` `SLAM` `LiDAR` `Python`

</td>
<td width="50%" valign="top">

### 🎛️ PID Lab

<sup>TEACHING TOOL · BROWSER GAME</sup>

An interactive game for learning PID control: tune P, I and D live and watch a maze robot, its curves and the glass of water on top react — with a coach that explains what is going wrong.

`JavaScript` `Canvas` `Control theory`

</td>
</tr>
</table>

## Event platforms

Built for AeRobotiX INSAT and partner events, and used live by participants, juries and audiences.

| Platform | What it does |
|---|---|
| **Live Quiz** | Shared-screen quiz: players join with a PIN, timers and speed bonus, live leaderboard, atomic joins and answers, load-tested with k6 |
| **Anniversary Challenge Platform** | 5-hour on-site competition for 12 teams: timed problem waves across software, mechanical, electronics and embedded tracks, judge rubrics, live scoreboard, runs entirely on the venue LAN |
| **Hackathon Jury Platform** | Jury scoring with one-time codes, audience voting, penalties and a live big-screen scoreboard |
| **AeRobotiX club website** | Competition stories, a filterable archive, and membership and partnership forms protected by row-level security |

<details>
<summary><strong>More things I built</strong></summary>
<br />

| Project | What it is |
|---|---|
| [Task Manager](https://github.com/aminebensaid66/Task-Manager) | Role-aware team task manager: HttpOnly JWT auth, activity history, Docker Compose, CI with unit and E2E tests |
| [Line-Follower Robot](https://github.com/aminebensaid66/Line_Follower_Robocup_Ensi_2024) | Five-sensor PID line follower for ENSI RoboCup 2024 (Arduino C++) |
| [ESP32 Firebase IoT Node](https://github.com/aminebensaid66/-ESP32-Firebase-IoT-Node) | ESP32/FreeRTOS node publishing timestamped DHT11 telemetry to Firebase over TLS |
| [ChatGPT Prompt Runner](https://github.com/aminebensaid66/chatGPT.com-Automation-GUI) | macOS desktop app (Electron + Next.js) for organizing reusable prompt workflows |
| [ViT for antenna inverse design](https://github.com/aminebensaid66/VIT-Generative) | PyTorch Vision Transformer predicting circular antenna-array configurations from radiation specs |
| [Robot path simulator](https://github.com/aminebensaid66/Path-Simulator-Robot-Java-Project) | Java OOP prototype: robots, obstacles, charging points, and pathfinding |
| [Codeforces solutions](https://github.com/aminebensaid66/codeforces-problems) | C++ competitive programming practice |

</details>

## Toolkit

<div align="center">

<img src="https://skillicons.dev/icons?i=ts,js,python,cpp,c,react,nextjs,nestjs,nodejs,postgres,prisma,redis,docker,githubactions,linux,flutter,wordpress,raspberrypi,arduino,aws&perline=10" alt="Technology toolkit" />

</div>

<br />

<table>
<tr>
<td width="33%" valign="top">

**Web platforms**

TypeScript · Next.js · React<br />
NestJS · FastAPI · Flask<br />
WordPress · WooCommerce

</td>
<td width="33%" valign="top">

**Robots & devices**

ROS 2 · micro-ROS · rosbridge<br />
ESP32 · STM32 · FreeRTOS<br />
Modbus · BLE · MQTT · CAN

</td>
<td width="33%" valign="top">

**Shipping & running**

PostgreSQL · Prisma · Redis<br />
Docker · Nginx · Linux · systemd<br />
GitHub Actions · Playwright · Jest

</td>
</tr>
</table>

---

<div align="center">

### Have a system to build?

A business platform, a robot, or a device that needs a dashboard — tell me what you need and what isn't working today.

<a href="https://www.upwork.com/freelancers/~0135b1af0870598a4b"><img src="https://img.shields.io/badge/Hire_me_on_Upwork-14A800?style=for-the-badge&logo=upwork&logoColor=white" alt="Hire me on Upwork" /></a>
<a href="https://www.linkedin.com/in/amine-bensaid/"><img src="https://img.shields.io/badge/Message_me_on_LinkedIn-6D5DFB?style=for-the-badge&logo=linkedin&logoColor=white" alt="Message me on LinkedIn" /></a>

</div>
