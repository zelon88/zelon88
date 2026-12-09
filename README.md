<p align="center">
  <img src="assets/HonestRepair_family.png" alt="The HonestRepair family of logos: HRConvert2, HRProprietary, HRProtect, ScanCore and HRCloud3" width="720">
</p>

## :cat: Hi there! You've found @Zelon88's Github Page!

I'm **Justin Grimes**, owner and lead developer of **HonestRepair Software**, based in Massachusetts, USA. This is the official home of HonestRepair's source code, and every product has its own repository linked below. Welcome, and thank you for stopping by!

Everything here is free to use, read & change. If something I built saved you a weekend, caught a nasty file, or made your self-hosted life a little nicer, I would love to hear about it. A star, a bug report, a translation, a sponsorship or a job offer all keep this going, and there's more on that [at the bottom](#support-the-work).

## About Me
By day I enjoy spending time with my kids, going on adventures, & riding off road vehicles. By night I develop open-source software for pleasure and for business. 

My projects emphasize security, privacy, & self-hosted alternatives to popular Cloud services. I am driven by a desire to not rely on proprietary software or third party services to accomplish my goals.

> **No cookies · No databases · No third party connections · No analytics · No exceptions.**
> That is the rule every HonestRepair application is built by.

<p align="center">
  <a href="#honestrepair-software"><b>Flagship Software</b></a> &nbsp;·&nbsp;
  <a href="#robotic-software"><b>Robotics</b></a> &nbsp;·&nbsp;
  <a href="#tools--scripts"><b>Tools &amp; Scripts</b></a> &nbsp;·&nbsp;
  <a href="#cad--3d-modelling--3d-printing--engineering"><b>CAD &amp; Engineering</b></a> &nbsp;·&nbsp;
  <a href="#third-party-forks"><b>Forks</b></a> &nbsp;·&nbsp;
  <a href="#licensing"><b>Licensing</b></a> &nbsp;·&nbsp;
  <a href="#support-the-work"><b>Support</b></a> &nbsp;·&nbsp;
  <a href="#hire-me"><b>Hire Me</b></a>
</p>

## HonestRepair Software

Our flagship products...

<table>
<tr>
<td valign="middle" align="center" width="300"><a href="https://github.com/zelon88/HRConvert2"><img src="assets/logos/HRConvert2_banner.png" alt="HRConvert2" height="72"></a></td>
<td valign="middle"><b>Convert almost anything, on your own server. Nothing ever leaves it.</b><br>
A self-hosted file converter built for the public internet, with every converter locked in a sandbox. Hundreds of formats, 26 languages, and it runs on a Raspberry Pi.<br>
<sub><b>Status:</b> Active &nbsp;·&nbsp; <a href="https://github.com/zelon88/HRConvert2">Source</a> &nbsp;·&nbsp; <a href="https://hub.docker.com/r/zelon88/hrconvert2">Docker image</a></sub></td>
</tr>
<tr>
<td valign="middle" align="center"><a href="https://github.com/zelon88/HRProprietary"><img src="assets/logos/HRProprietary_banner.png" alt="HRProprietary" height="72"></a></td>
<td valign="middle"><b>You write the part that makes your application yours. The Engine does the rest.</b><br>
The engine under the rest of the family: a security-first foundation for self-hosted PHP applications on Linux, on the web and the command line. Anything that reads your users' files runs in a sandbox.<br>
<sub><b>Status:</b> Active &nbsp;·&nbsp; <a href="https://github.com/zelon88/HRProprietary">Source</a></sub></td>
</tr>
<tr>
<td valign="middle" align="center"><a href="https://github.com/zelon88/HRProtect"><img src="assets/logos/HRProtect_banner.png" alt="HRProtect" height="72"></a></td>
<td valign="middle"><b>The scanner that tells you what it <i>did not</i> check.</b><br>
A self-hosted antivirus client, intrusion detection & blue team command and control. A file it could not read is never called clean, and a scanner that stops working is never trusted.<br>
<sub><b>Status:</b> Early build, command line only &nbsp;·&nbsp; <a href="https://github.com/zelon88/HRProtect">Source</a></sub></td>
</tr>
<tr>
<td valign="middle" align="center"><a href="https://github.com/zelon88/HRCloud3"><img src="assets/logos/HRCloud3_banner.png" alt="HRCloud3" height="72"></a></td>
<td valign="middle"><b>Home-hosted cloud storage, rebuilt from scratch on the Engine.</b><br>
The successor to HRCloud2, built on the HRProprietary Engine. It is early days, so come along for the ride.<br>
<sub><b>Status:</b> Early rebuild, no web interface yet &nbsp;·&nbsp; <a href="https://github.com/zelon88/HRCloud3">Source</a></sub></td>
</tr>
<tr>
<td valign="middle" align="center"><a href="https://github.com/zelon88/ScanCore"><img src="assets/logos/ScanCore_banner.png" alt="ScanCore" height="72"></a></td>
<td valign="middle"><b>A portable, single thread, cross platform command line virus scanner.</b><br>
Detects by file hash, file name, content signature, host name or URL, looks inside nested archives, and reports a confirmed match differently from a guess. Its definitions are plain text you can actually read. A standalone microservice that the rest of the family uses as a dependency.<br>
<sub><b>Status:</b> Active &nbsp;·&nbsp; <a href="https://github.com/zelon88/ScanCore">Source</a> &nbsp;·&nbsp; <a href="https://github.com/zelon88/ScanCore_Definitions">Definitions</a></sub></td>
</tr>
<tr>
<td valign="middle" align="center"><a href="https://github.com/zelon88/Purple_Team"><img src="assets/logos/Purple_Team_banner.png" alt="Purple_Team" height="72"></a></td>
<td valign="middle"><b>We attack our own software, in public, and write down how we stopped ourselves.</b><br>
The quality system behind every product in the family. The red pass finds how something fails, the blue pass names the control that catches it, and a finding only closes once that control runs without anyone having to remember it. No product code lives here, only the procedures, controls and records that keep it honest.<br>
<sub><b>Status:</b> Active &nbsp;·&nbsp; <a href="https://github.com/zelon88/Purple_Team">Source</a> &nbsp;·&nbsp; <a href="https://github.com/zelon88/Purple_Team/blob/main/QUALITY_MANUAL.md">Quality Manual</a></sub></td>
</tr>
</table>

<details>
<summary><b>Retired & legacy HonestRepair projects</b> (kept for the history)</summary>

<br>

| Project | What it was |
| :--- | :--- |
| [HRCloud2](https://github.com/zelon88/HRCloud2) | **Retired.** My original self-hosted cloud platform. Succeeded by [HRCloud3](https://github.com/zelon88/HRCloud3). |
| [HRCloud2 App Pack](https://github.com/zelon88/HRCloud2-App-Pack) | A pack of useful apps for HRCloud2, including Notes, Contacts & Calculator. |
| [HRCloud2 Game Pack](https://github.com/zelon88/HRCloud2-Game-Pack) | Cool browser games ported to the HRCloud2 App Launcher. |
| [HRCloud2 Client](https://github.com/zelon88/HRCloud2-Client) | A work in progress cross platform desktop client for HRCloud2. |
| [HRScan2](https://github.com/zelon88/HRScan2) | **Retired.** Its features were ported into [HRConvert2](https://github.com/zelon88/HRConvert2). |
| [HR-AV](https://github.com/zelon88/HR-AV) | An early work in progress Windows desktop antivirus built with [HTA-UI](https://github.com/zelon88/HTA-UI). |
| [HR Media Organizer](https://github.com/zelon88/HR_Media_Organizer) | A small Python script that cleans up the folder names of downloaded movies. |

</details>

---

## Robotic Software

Code for the robots in my fleet, mostly on Raspberry Pi.

| Project | What it does |
| :--- | :--- |
| [Robot_Motion](https://github.com/zelon88/Robot_Motion) | Turns any Raspberry Pi with a 40 pin GPIO header into a 2 channel electronic speed control for brushed DC motors in a skid steer layout. Perfect for skid steer robots and other electric vehicles. |
| [Robot_Arm_Motion](https://github.com/zelon88/Robot_Arm_Motion) | Controls servos with game controllers. Perfect for robotic limbs! |
| [Robots](https://github.com/zelon88/Robots) | Designs, code & projects for each robot in my fleet, organized by robot model. |

---

## Tools & Scripts

Utilities, scripts & small apps, mostly for Windows administration, security & automation. Open a group to see what is inside.

<details>
<summary><b>Blue team & Windows security</b> (10)</summary>

<br>

| Project | What it does |
| :--- | :--- |
| [Ransomware_Defender](https://github.com/zelon88/Ransomware_Defender) | Early warning of ransomware activity on domain workstations, using decoy files placed around the filesystem. |
| [Rubber_Ducky_Defender](https://github.com/zelon88/Rubber_Ducky_Defender) | Detects & disables "Bad USB" devices, like a Hak5 Rubber Ducky, before they can compromise your infrastructure. |
| [Meterpreter_Defender](https://github.com/zelon88/Meterpreter_Defender) | Detects & defends against in-memory hacking tools, specifically Meterpreter payloads. |
| [Accessibility-Tools-utilmon-Defender](https://github.com/zelon88/Accessibility-Tools-utilmon-Defender) | A Windows startup script that detects & prevents "Ease Of Access" attacks. |
| [Registry_Monitor](https://github.com/zelon88/Registry_Monitor) | Watches registry keys & alerts IT when a change looks like an indicator of compromise. |
| [Event_Saver](https://github.com/zelon88/Event_Saver) | A short & dirty script to preserve event logs in potentially compromised environments. |
| [Workstation_USB_Monitor](https://github.com/zelon88/Workstation_USB_Monitor) | Runs on workstations & monitors for changes in disk drive configuration. |
| [Blocked_Senders](https://github.com/zelon88/Blocked_Senders) | A list of email addresses & domains used in phishing and spam campaigns, for blocking and detection. Additions welcome. |
| [Emotet_Analysis-1](https://github.com/zelon88/Emotet_Analysis-1) | A quick & dirty malware analysis write up from July 2020, of samples sent from a trusted but infected mail account. |
| [Emotet_Analysis-2](https://github.com/zelon88/Emotet_Analysis-2) | A second quick & dirty malware analysis write up from August 2020, this time of samples sent from fake accounts. |

</details>

<details>
<summary><b>Sysadmin & automation</b> (11)</summary>

<br>

| Project | What it does |
| :--- | :--- |
| [Log_Cleanup](https://github.com/zelon88/Log_Cleanup) | Automates the cleanup of files older than a set number of days, with traceability & no human interaction. |
| [Logon.vbs](https://github.com/zelon88/Logon.vbs) &nbsp;·&nbsp; [Logoff.vbs](https://github.com/zelon88/Logoff.vbs) | Simple scripts that log when a user signs in to or out of a domain computer. |
| [IT_Reminder](https://github.com/zelon88/IT_Reminder) | Reminds the IT department about due maintenance items. |
| [Infrastructure_Checkup](https://github.com/zelon88/Infrastructure_Checkup) | Outputs the health, status & configuration of networked workstations. |
| [Resource_Monitor](https://github.com/zelon88/Resource_Monitor) | A Windows resource monitor in VBScript with email alerts. Runs on demand, from the command line or as a scheduled task. |
| [Storage_Monitor](https://github.com/zelon88/Storage_Monitor) | Watches storage devices for added or removed volumes & for adequate free space. |
| [Softkiller](https://github.com/zelon88/Softkiller) | Gently stops the tasks that need to be stopped for backups or automation. |
| [Remote_Executor](https://github.com/zelon88/Remote_Executor) | Runs command prompt commands on domain workstations remotely. |
| [Sendmail_Lite](https://github.com/zelon88/Sendmail_Lite) | A simple PowerShell script for sending automated email from scripts or programs with command line arguments. |
| [Display_Board_Updater_Client](https://github.com/zelon88/Display_Board_Updater_Client) | Prepares & displays PDF reports fullscreen on unattended workstations, like an automatically rotating dashboard. |

</details>

<details>
<summary><b>Apps & utilities</b> (8)</summary>

<br>

| Project | What it does |
| :--- | :--- |
| [Sharer](https://github.com/zelon88/Sharer) | A PHP web application for uploading & sharing files, from the early HonestRepair Diablo Engine days. |
| [License_Chooser](https://github.com/zelon88/License_Chooser) | A simple web app for showing which licenses are available for my projects to interested potential customers. |
| [HTA-UI](https://github.com/zelon88/HTA-UI) | A ready to customize Windows desktop application template built on good old HTA technology. |
| [xPress](https://github.com/zelon88/xPress) | A file archiver & extractor in Python, built around its own compression algorithm. |
| [Re-Limiter](https://github.com/zelon88/Re-Limiter) | A command line tool for converting character delimited datasets from one delimiter to another. |
| [DeviceDetect](https://github.com/zelon88/DeviceDetect) | Sample PHP scripts for finding mobile device specs from a user agent. |
| [CMS-DH_Admin_Login_Bypass](https://github.com/zelon88/CMS-DH_Admin_Login_Bypass) | Notes on regaining access to the legacy CMS-DH software used with Digimerge DVRs. |
| [DevTunes](https://github.com/zelon88/DevTunes) | A list of songs, with links, that I like to jam out to while doing dev-ops. |

</details>

---

## CAD / 3D Modelling / 3D Printing / Engineering

Things you can print, mill, bolt on or build. Most of the models are written in OpenSCAD, so you can change a dimension & re-render instead of starting from a mesh.

| Project | What it is |
| :--- | :--- |
| [RC_Mower_Trailer](https://github.com/zelon88/RC_Mower_Trailer) | OpenSCAD models to print & build your own tow behind lawn mower for R/C trucks. Work in progress. |
| [Yamaha_TW200_Parts](https://github.com/zelon88/Yamaha_TW200_Parts) | Aftermarket part designs for the Yamaha TW200 motorcycle, starting with a headlight guard & a taillight guard. |
| [Compressor_Piston_Jacket](https://github.com/zelon88/Compressor_Piston_Jacket) | A 3D printable retrofit kit that puts the piston & connecting rod from a budget 12V inflator into an EverStart MAXX jump starter's air compressor. |
| [Taig_Milling_Machine_Handles](https://github.com/zelon88/Taig_Milling_Machine_Handles) | Axis control handles for manually operating Taig milling machines, with source, renderings & printing notes. |
| [Robots](https://github.com/zelon88/Robots) | The body designs for my robot fleet live here too, alongside the code. |

---

## Third Party Forks

_Coming soon. The forks I keep, patch & learn from are being organized, so check back shortly._

---

## Licensing

All HonestRepair products are licensed under the **[GNU General Public License v3.0](https://www.gnu.org/licenses/gpl-3.0.html)** unless otherwise specified in the repository.

**License terms are negotiable, and special licensing agreements are available upon request.** If the GPL does not fit what you are building, [tell me about your project](mailto:zelon88@gmail.com?subject=Licensing%20inquiry) and let's talk.

---

## Support the Work

I build and maintain all of this myself, and I do it because I want software that respects the people using it. **Donations and sponsorships are graciously accepted**, and they buy me time to keep making things like this. To sponsor or donate, [send me a note](mailto:zelon88@gmail.com?subject=Sponsorship) and I'll get back to you.

<!-- When a sponsorship or donation page is set up, link it here in place of the email link above. -->

Not in a position to give money? Here are free ways to help that matter just as much:

- ⭐ **Star** the projects you like. It helps other people find them.
- 🐛 **Report bugs** in the issue tracker. For a security problem, please use the repository's **Security** tab and choose **Report a vulnerability** instead of posting it publicly.
- 🌍 **Translate.** HRConvert2 speaks 26 languages & a new language pack is a great first contribution. The [guide is here](https://github.com/zelon88/HRConvert2/blob/master/Documentation/CREATING_LANGUAGE_PACKS.txt).
- 📣 **Tell a friend** who is tired of uploading their files to strangers.

---

<a id="hire-me"></a>

<h2 align="center">Like what you see? <a href="mailto:zelon88@gmail.com?subject=I%20would%20like%20to%20hire%20you">Hire Me...</a></h2>

<p align="center">
  I build self-hosted, security-first software, and I'm available for the right project.<br>
  <b><a href="mailto:zelon88@gmail.com?subject=I%20would%20like%20to%20hire%20you">zelon88@gmail.com</a></b>
</p>

**What I can do for you:**

- 🧱 **Self-hosted applications** in PHP on Linux, designed to be security-first from the first line, like HRConvert2, HRProtect & HRCloud3
- 🔒 **Hardening & sandboxing** for software that has to handle files from people you do not trust
- 🦠 **Antivirus, intrusion detection & blue team tooling**, plus the Windows sysadmin automation that goes with it
- 🔄 **File conversion & document pipelines** that keep your data on your own hardware
- 🤖 **Raspberry Pi robotics** & control software
- 🛠️ **CAD, 3D modelling & print ready designs** for parts, fixtures & prototypes

<p align="center">
  <sub>© Justin Grimes · HonestRepair Software · Massachusetts, USA<br>Thanks for stopping by.</sub>
</p>
