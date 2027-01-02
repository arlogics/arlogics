<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/banner-still.svg"><img src="assets/banner.svg" width="100%" alt="Abdul Rahman Tahir, Software Engineer"></picture>

I'm a software engineer who builds mobile applications and websites. I also provide technical support for macOS and Windows, and I contribute to existing projects by fixing problems, adding features and helping to maintain them.

<p>
<a href="#projects"><img src="assets/nav-projects.svg" height="44" alt="Projects"></a>
<a href="#what-i-do"><img src="assets/nav-services.svg" height="44" alt="What I do"></a>
<a href="#technical-skills"><img src="assets/nav-skills.svg" height="44" alt="Technical skills"></a>
<a href="#lets-connect"><img src="assets/nav-connect.svg" height="44" alt="Let's connect"></a>
</p>

## Projects

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/t1-loader-still.svg"><img src="assets/t1-loader.svg" width="420" align="right" alt="A 3D laptop sending data to a chip marked T1, which lights up"></picture>

### [T1&nbsp;Loader](https://github.com/arlogics/t1-loader)

Starts a MacBook Pro's Apple T1 security chip when the Mac's own firmware no longer does.

- Sends the chip its own signed startup file over USB
- Works from macOS, RecoveryOS and Boot Camp Windows
- Refuses files that belong to a different chip
- Tested on a real MacBook Pro (MacBook Pro 14,3)

**Built with** C, Shell, PowerShell, Python, libirecovery

<details>
<summary><b>See how it works</b></summary>
<ol>
<li>Checks that the startup file belongs to this Mac's chip, and stops if it doesn't.</li>
<li>Sends the signed file to the T1 chip over USB.</li>
<li>The chip starts, without relying on the Mac's own firmware to do it.</li>
</ol>
</details>

<br clear="both">

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/ecopark-still.svg"><img src="assets/ecopark.svg" width="420" align="right" alt="A 3D car park where a car drives through a barrier into a free stall"></picture>

### EcoPark

Smart parking for Android, from booking to the barrier.

- Books a space from one typed sentence
- Forecasts how full each zone will be, up to 3 hours ahead
- Prices by live occupancy and takes payment from an in-app wallet
- Pairs with an ESP32 gate prototype that uses RFID and vehicle sensors

**Built with** Java, Firebase, WorkManager, Material 3, ESP32

<details>
<summary><b>Follow a booking</b></summary>
<ol>
<li>You type what you need, such as <i>car for 2 hours from 10am to 12pm</i>.</li>
<li>The app suggests a zone, using live spaces and its forecast.</li>
<li>You see the full price and pay from the in-app wallet.</li>
<li>A countdown tracks the session, and you can extend it.</li>
<li>If parking is full, you join a waitlist and get an alert when a space is free.</li>
</ol>
</details>

<br clear="both">

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/visionguard-still.svg"><img src="assets/visionguard.svg" width="420" align="right" alt="A 3D security camera sweeping its view across a site"></picture>

### VisionGuard AI

Security monitoring and incident management for Android.

- Shows cameras, incidents and alerts in one place
- Suggests the right department for each incident
- Gives each role its own level of access

**Built with** Java, CameraX, Firebase, MVVM

<details>
<summary><b>Follow an incident</b></summary>
<ol>
<li>Someone on duty reports an incident and can attach a photo.</li>
<li>The app suggests which department should handle it.</li>
<li>The team acknowledges it, assigns it and works on it.</li>
<li>It's closed as resolved or a false alarm, and can't be reopened by mistake.</li>
<li>Charts show the last 7 or 30 days.</li>
</ol>
</details>

<br clear="both">

## What I do

Choose a service to see more.

<details open>
<summary><b>Mobile applications</b></summary>
<p>I design and build Android apps, from the interface to the services behind it.<br>See <a href="#ecopark">EcoPark</a> and <a href="#visionguard-ai">VisionGuard AI</a>.</p>
</details>

<details>
<summary><b>Websites and design</b></summary>
<p>I design and build websites that are clear, responsive and easy to use.<br>I work with Flask (Python) and Laravel (PHP).</p>
</details>

<details>
<summary><b>macOS and Windows support</b></summary>
<p>I diagnose problems and provide practical solutions on both systems.<br>See T1 Loader in <a href="#projects">Projects</a>.</p>
</details>

<details>
<summary><b>Existing projects</b></summary>
<p>I join projects already under way to fix bugs, add features and provide ongoing support.<br><a href="#lets-connect">Tell me about your project</a>.</p>
</details>

## Technical skills

<table>
<tr><td><b>Languages</b></td><td>Java, C, C++, Python, PHP, Shell</td></tr>
<tr><td><b>Mobile</b></td><td>Android SDK, Jetpack, Material 3</td></tr>
<tr><td><b>Web</b></td><td>Flask (Python), Laravel (PHP)</td></tr>
<tr><td><b>Backend and cloud</b></td><td>Firebase Authentication, Realtime Database, Cloud Storage</td></tr>
<tr><td><b>Systems and embedded</b></td><td>USB device communication, ESP32, Arduino framework</td></tr>
<tr><td><b>Tools</b></td><td>Git, GitHub, Gradle, Android Studio</td></tr>
</table>

## Contributions

<a href="https://github.com/arlogics"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/contributions-still.svg"><img src="assets/contributions.svg" width="100%" alt="A 3D view of my 426 GitHub contributions in the last year, with a taller bar for each busier day"></picture></a>

## How I work

- **Design before code.** I settle the structure and the data model first, so features have a clear place to go.
- **Plan for failure.** Lost connections, invalid input and interrupted sessions are part of the design.
- **Keep it readable.** Small, focused changes and plain names make code easier to review and maintain.

## Let's connect

If you need a mobile app, a website, technical support or an extra pair of hands on an existing project, I'd be glad to help.

<a href="https://www.linkedin.com/in/abdul-rahman-tahir-a27149360/"><img src="assets/linkedin.svg" height="44" alt="Connect with me on LinkedIn"></a>
