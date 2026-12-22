<div align="center">

<img src="./assets/banner.svg" width="100%" alt="Amine Bensaid — software engineer: web platforms, robotics, embedded, developer tools" />

<br />

**I build web platforms that businesses run on every day,<br />
and the software that makes robots and connected devices work — from firmware to dashboard.**

<sub>Based in Tunis · Embedded systems engineering student at INSAT · Available for freelance projects</sub>

<br /><br />

<a href="https://www.upwork.com/freelancers/~0135b1af0870598a4b"><img src="https://img.shields.io/badge/Hire_me_on_Upwork-14A800?style=for-the-badge&logo=upwork&logoColor=white" alt="Hire me on Upwork" /></a>
<a href="https://www.linkedin.com/in/amine-bensaid/"><img src="https://img.shields.io/badge/LinkedIn-6D5DFB?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:mohamedamine.bensaid@insat.ucar.tn"><img src="https://img.shields.io/badge/Email-FF6B6B?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

<br /><br />

<img src="./assets/stats.svg" width="100%" alt="9k+ PyPI downloads for ROS 2 Inspector · 1st NXP Cup Tunisia · 5th in the Eurobot 2026 finals · 250+ automated tests on a live client platform" />

</div>

<br />

<img src="./assets/h-client.svg" width="100%" alt="01 — Client work" />

<table>
<tr>
<td width="50%" valign="top">

<img src="./assets/cover-discovery.svg" width="100%" alt="Room booking calendar with a refused double booking and a PDF receipt" />

### Discovery — Room Booking Platform

<sup>SOLE DEVELOPER · LIVE IN PRODUCTION</sup>

Room rental for private tutoring: the administration plans rooms and sessions, records cash payments and issues PDF receipts; each teacher sees their sessions, balance and receipts from a phone.

- Day / week / month planning with weekly series — **double bookings are refused by the database itself**
- Payments settle the oldest sessions first, with a PDF receipt for each
- **250+ automated tests** mapped to the acceptance criteria
- Tag-based releases with rollback, HTTPS, and **encrypted nightly backups with a restore drill in CI**

`Next.js` `NestJS` `PostgreSQL` `Prisma` `Docker` `Playwright` `GitHub Actions`

</td>
<td width="50%" valign="top">

<img src="./assets/cover-noumeo.svg" width="100%" alt="Pharmacy robot storage lanes with a moving gantry, driven from a PC application" />

### Noumeo — Pharmacy Robot

<sup>SOFTWARE ARCHITECT & FIRMWARE DEVELOPER</sup>

A robot that stores and dispenses medicine boxes, from the motor boards up to the pharmacist's PC.

- **Firmware:** one PlatformIO project builds the master and two axis boards, linked over **RS485 / Modbus RTU**; CI builds every target and runs unit tests on the PC
- **PC application:** stock by lane, first-to-expire-first-out, storing by barcode scan or camera OCR, a 3D view of the robot
- A **virtual robot** so every feature can be tested safely without the hardware

`C++` `Arduino Mega` `Modbus RTU` `Python` `Flask` `OpenCV`

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="./assets/cover-robot.svg" width="100%" alt="Line-following robot on a curved track sending live data over BLE to a phone app" />

### Line-Following Robot & Control App

<sup>FIRMWARE + MOBILE APP</sup>

An autonomous robot and the phone app that drives it and records its measurements.

- **ESP32 firmware:** FreeRTOS tasks, PID line following on 8 IR sensors, encoder speed control, sharp-turn handling and runtime calibration
- **Flutter app:** BLE connection, speed and start/stop control, live distance readings, automatic logging and Excel export

`ESP32` `FreeRTOS` `BLE` `PID` `Flutter` `Dart`

</td>
<td width="50%" valign="top">

<img src="./assets/cover-triup.svg" width="100%" alt="Network of artisan hubs connected to a central training and production platform" />

### TRI-UP — Training & Production Platform

<sup>PROJECT CO-LEAD · FULL-STACK DEVELOPER</sup>

E-learning, production matching and logistics for artisan associations, built in a small team.

- Skill-aware **production matching** and concurrent order flows
- Secure media delivery with **adaptive video streaming**
- Four user roles, authentication, performance work and automated testing

`Next.js` `NestJS` `PostgreSQL` `Prisma` `Redis`

</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="middle">

<img src="./assets/cover-websites.svg" width="100%" alt="A business website and an online store in a browser window" />

</td>
<td width="50%" valign="middle">

### Business Websites & Online Stores

<sup>WORDPRESS & WOOCOMMERCE</sup>

- **MBA Menuiseries:** product catalogue, project portfolio and lead generation — a custom block theme with business content kept in its own plugin, so a redesign never loses data
- **Parapharmacy storefront:** a WooCommerce shop for the Tunisian market, with business rules in a dedicated plugin and a documented Docker workflow

`WordPress` `WooCommerce` `PHP` `Docker`

</td>
</tr>
</table>

<br />

<img src="./assets/h-oss.svg" width="100%" alt="02 — Open source" />

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/aminebensaid66/ros2_inspector"><img src="./assets/cover-inspector.svg" width="100%" alt="ROS 2 architecture graph of nodes and topics produced by static analysis" /></a>

### [ROS 2 Inspector](https://github.com/aminebensaid66/ros2_inspector)

<sup>CREATOR & MAINTAINER</sup> &nbsp; <a href="https://pypi.org/project/ros2inspector/"><img src="https://static.pepy.tech/badge/ros2inspector" alt="Total downloads" /></a>

Understand a ROS 2 workspace **without building or running it**: it parses Python, C++, interface and launch files, draws an evidence-backed architecture graph and enforces architecture policies in CI. Also a **[VS Code extension](https://github.com/aminebensaid66/ros2_inspector_vscode)** and a **[docs site](https://ros2-inspector-theta.vercel.app/)**.

```bash
pipx install ros2inspector
ros2inspector graph comms --format mermaid
```

`Python` `Tree-sitter` `NetworkX` `TypeScript` `VS Code API`

</td>
<td width="50%" valign="top">

<a href="https://github.com/aminebensaid66/MotionDeck"><img src="./assets/cover-motiondeck.svg" width="100%" alt="An animated slide with a growing bar chart, exported to video" /></a>

### [MotionDeck](https://github.com/aminebensaid66/MotionDeck)

<sup>CREATOR · MCP SERVER</sup>

Lets Claude, Codex and any MCP client turn a prompt into a **designed, animated slide deck**. The AI sends data; the server draws charts, stats, timelines and diagrams with six design presets, reports layout problems after every edit, and exports to HTML, PDF, MP4, WebM or GIF.

`TypeScript` `MCP SDK` `reveal.js` `Puppeteer` `ffmpeg` `Zod`

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://eurobot-2027.vercel.app"><img src="https://raw.githubusercontent.com/aminebensaid66/EUROBOT-2027/main/docs/screenshots/home.png" width="100%" alt="Eurobot 2027 Explained home page" /></a>

### [Eurobot 2027 Explained](https://eurobot-2027.vercel.app)

<sup>CREATOR · FOR EVERY EUROBOT TEAM</sup>

The Eurobot 2027 *Camelot* rules explained with animations and interactive point simulators, so teams can plan their strategy before building anything. [Repository ↗](https://github.com/aminebensaid66/EUROBOT-2027)

`JavaScript` `ES modules` `CSS`

</td>
<td width="50%" valign="top">

<a href="https://github.com/aminebensaid66/Linear_Program_Project"><img src="./assets/cover-orsolver.svg" width="100%" alt="Feasible region of a linear program with the optimal point highlighted" /></a>

### [OR Solver](https://github.com/aminebensaid66/Linear_Program_Project)

<sup>AI + OPTIMIZATION</sup>

Describe a linear program in **English or French** and get an optimal plan with a plain-language explanation. Gemini only translates intent into a validated model — a deterministic PuLP solver does the math.

`React` `NestJS` `FastAPI` `PuLP` `Gemini` `Docker`

</td>
</tr>
</table>

<br />

<img src="./assets/h-robotics.svg" width="100%" alt="03 — Robotics and embedded" />

<a href="https://github.com/Eurobot-2026-Aerobotix"><img src="./assets/eurobot-2026.svg" width="100%" alt="Eurobot 2026 robot following a planned path around obstacles: 1st in Tunisia, 2nd worldwide in the accumulation phase, 5th overall in the finals" /></a>

### Eurobot 2026 — ROS 2 robot stack

<sup>AEROBOTIX INSAT · ROS 2 & EMBEDDED DEVELOPER</sup> &nbsp; [Team organization ↗](https://github.com/Eurobot-2026-Aerobotix) &nbsp;·&nbsp; [Robot demo ↗](https://www.youtube.com/watch?v=EC6gGIbOj7o&list=PLNhKoU2ZKSAGotMFKrfqBCY1hgt4LfQE8)

An autonomous competition robot whose brain is a Raspberry Pi running **ROS 2 Jazzy**. It plans paths around live obstacles, runs match strategies, and drives an STM32, three ESP32 boards and the Wi-Fi PAMI robots through micro-ROS — all monitored and controlled from a browser over **rosbridge**.

<table>
<tr>
<td width="50%" valign="top">

**🧠 ROS 2 workspace** &nbsp;<sup>TOP CONTRIBUTOR</sup>

- **Hybrid A\* planner** (main author): orientation-aware paths, footprint collision checks, smoothing and a live obstacle database
- **Strategy & task scheduling**: YAML match strategies, pick/put-down sequencing, retreats and return-home timing
- `MultiThreadedExecutor` with reentrant callback groups, explicit QoS, tf2 and RViz

[**ROS2-WS-EURO ↗**](https://github.com/Eurobot-2026-Aerobotix/ROS2-WS-EURO)

</td>
<td width="50%" valign="top">

**🖥️ Match dashboard** &nbsp;<sup>CORE DEVELOPER</sup>

- Live robot view over rosbridge: pose, planned path and obstacles; publishes goals and calls services
- Strategy editor, start/stop, PAMI tests, micro-ROS agent restart and live logs
- Served from the robot's Raspberry Pi as **systemd** services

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

### 🏎️ [NXP Cup Autonomous Car](https://github.com/aminebensaid66/NXP-CUP-FINALS)

<sup>🥇 1ST IN TUNISIA · INTERNATIONAL FINALIST, NETHERLANDS 2025</sup>

Real-time lane following on a Teensy 4: Pixy2 vision → steering error → PID correction, with encoder-based speed control and serial telemetry for tuning. Backed by an [ESP32 WebSocket test rig](https://github.com/aminebensaid66/WebSockets-ESP32).

`Embedded C++` `PlatformIO` `PID` `Teensy 4` `Pixy2`

</td>
<td width="50%" valign="top">

### 🌊 Orange IoT Platform

<sup>ORANGE DIGITAL CENTER · 4-MONTH INTERNSHIP</sup>

Monitoring and regulation of microalgae pools: embedded acquisition, closed-loop actuation, AWS IoT telemetry, remote commands, and web plus touchscreen interfaces.

`Embedded C` `Python` `Flask` `AWS IoT Core` `MQTT`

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

<br />

<img src="./assets/h-events.svg" width="100%" alt="04 — Event platforms" />

| Platform | What it does |
|---|---|
| 🎯 **Live Quiz** | Shared-screen quiz: players join with a PIN, timers and speed bonus, live leaderboard, atomic joins and answers, load-tested with k6 |
| 🏁 **Anniversary Challenge Platform** | 5-hour on-site competition for 12 teams: timed problem waves across software, mechanical, electronics and embedded tracks, judge rubrics and a live scoreboard — runs entirely on the venue LAN |
| ⚖️ **Hackathon Jury Platform** | Jury scoring with one-time codes, audience voting, penalties and a live big-screen scoreboard |
| 🌐 **AeRobotiX club website** | Competition stories, a filterable archive, and membership and partnership forms protected by row-level security |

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

<br />

<img src="./assets/h-toolkit.svg" width="100%" alt="05 — Toolkit" />

<div align="center">

<img src="https://skillicons.dev/icons?i=ts,js,python,cpp,c,react,nextjs,nestjs,nodejs,postgres,prisma,redis,docker,githubactions,linux,flutter,wordpress,raspberrypi,arduino,aws&perline=10" alt="Technology toolkit" />

</div>

<br />

<table>
<tr>
<td width="33%" valign="top">

**🌐 Web platforms**

TypeScript · Next.js · React<br />
NestJS · FastAPI · Flask<br />
WordPress · WooCommerce

</td>
<td width="33%" valign="top">

**🤖 Robots & devices**

ROS 2 · micro-ROS · rosbridge<br />
ESP32 · STM32 · FreeRTOS<br />
Modbus · BLE · MQTT · CAN

</td>
<td width="33%" valign="top">

**🚀 Shipping & running**

PostgreSQL · Prisma · Redis<br />
Docker · Nginx · Linux · systemd<br />
GitHub Actions · Playwright · Jest

</td>
</tr>
</table>

<br />

<div align="center">

<img src="./assets/footer.svg" width="100%" alt="Have a system to build? Tell me what you need and what isn't working today." />

<br /><br />

<a href="https://www.upwork.com/freelancers/~0135b1af0870598a4b"><img src="https://img.shields.io/badge/Hire_me_on_Upwork-14A800?style=for-the-badge&logo=upwork&logoColor=white" alt="Hire me on Upwork" /></a>
<a href="https://www.linkedin.com/in/amine-bensaid/"><img src="https://img.shields.io/badge/Message_me_on_LinkedIn-6D5DFB?style=for-the-badge&logo=linkedin&logoColor=white" alt="Message me on LinkedIn" /></a>

</div>
