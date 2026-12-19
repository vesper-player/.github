<div align="center">

<br />

<img src="./vesper-logo.svg" alt="Vesper" width="96" height="96" />

<h1>VESPER</h1>

<p><strong>A modern, extensible media player for Android.</strong></p>
<p>Clean architecture. Zero clutter. Built for speed and control.</p>

<br />

<p>
  <a href="https://github.com/vesper-player/vesper/releases">
    <img src="https://img.shields.io/badge/RELEASES-ANDROID-0B0C10?style=flat-square&logo=android&logoColor=white" alt="Android Releases" />
  </a>
  <a href="https://github.com/vesper-player/vesper-sdk">
    <img src="https://img.shields.io/badge/SDK-EXTENSIONS-0B0C10?style=flat-square&logo=typescript&logoColor=white" alt="Extension SDK" />
  </a>
  <a href="https://github.com/vesper-player/vesper/blob/main/LICENSE">
    <img src="https://img.shields.io/badge/LICENSE-GPL--3.0-0B0C10?style=flat-square" alt="License" />
  </a>
</p>

<br />

</div>

---

### Core Architecture

Vesper separates the **player** from the **sources** — keeping the application fast, lightweight, and fully extensible.

<table>
  <tr>
    <td width="50%" valign="top">
      <strong><code>vesper</code></strong><br />
      <sub>Native Android Client · Kotlin &amp; Jetpack Compose</sub>
      <br /><br />
      The core application housing the interface, media playback engine, local library, downloads, and isolated extension host.
    </td>
    <td width="50%" valign="top">
      <strong><code>vesper-sdk</code></strong><br />
      <sub>Extension Development Kit · TypeScript</sub>
      <br /><br />
      Typed contracts, runtime utilities, and tooling required to build, test, and package custom extensions for Vesper.
    </td>
  </tr>
</table>

---

### Philosophy

- **Host, not hoster.** Vesper ships as a standalone media player and extension runtime with no bundled media sources.
- **Native performance.** Designed for smooth scrolling, crisp motion, and reliable background playback across modern Android devices.
- **Open &amp; modular.** Anyone can inspect the client, audit the runtime, or build compatible extensions using the public SDK.

---

### Notice

<sub>
Vesper does not host, stream, or distribute any media content. The project provides only a media player and extension runtime. Users are solely responsible for any third-party extensions or sources they choose to install and use.
</sub>

<div align="center">
  <br />
  <sub><strong>VESPER</strong> · <code>github.com/vesper-player</code></sub>
</div>
