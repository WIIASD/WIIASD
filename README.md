<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/WIIASD/WIIASD/main/assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/WIIASD/WIIASD/main/assets/header-light.svg" />
  <img alt="Ziyang Li (@WIIASD) — Self-Hosted Apps and Full-Stack Engineering" src="https://raw.githubusercontent.com/WIIASD/WIIASD/main/assets/header-dark.svg" width="100%" />
</picture>

<br />

Building self-hosted full-stack web apps and homelab tooling — focused on **tactile UI craft**, **single-container Docker deployments**, and **privacy-first local data** with zero hardcoded secrets or cloud lock-in.

---

## Featured Projects

### [Vinyl Archive & Management](https://github.com/WIIASD/vinyl-management)

A self-hosted Discogs vinyl collection dashboard and zero-API static showcase designed around a **Warm Analog Listening Room** aesthetic.

- **Interactive Vinyl Craft** — proportional walnut record shelves, live gravity-reactive liquid-filled 3D disc flipping, multi-LP gatefold inspection, and a draggable Apple Music mini-player.
- **Collector DNA** — 360° interactive color spectrum wheel, 2D physics pressing crate, financial bookkeeping, and Telegram wantlist deal alerts.
- **Self-Hosted & Safe by Default** — single multi-stage Docker container (GHCR) with SQLite persistence, CSRF protection, and an isolated read-only Nginx static showcase mode for public sharing.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/WIIASD/vinyl-management">
        <img src="https://raw.githubusercontent.com/WIIASD/vinyl-management/main/docs/screenshots/shelf.webp" alt="Walnut Record Shelf with Proportional Sleeves and Artist Captions" />
      </a>
      <sub><strong>Walnut Record Shelf</strong> — proportional sleeves, spine metadata, and quick filtering</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/WIIASD/vinyl-management">
        <img src="https://raw.githubusercontent.com/WIIASD/vinyl-management/main/docs/screenshots/liquid-vinyl.webp" alt="Live gravity-reactive liquid-filled vinyl sloshing and flipping in 3D" />
      </a>
      <sub><strong>Live Liquid-Filled Disc &amp; 3D Flip</strong> — interactive physics and side-to-side inspection</sub>
    </td>
  </tr>
</table>

`FastAPI` · `React` · `TypeScript` · `Tailwind CSS` · `SQLite` · `Recharts` · `Docker`

<br />

### [Homelab Dashboard](https://github.com/WIIASD/homelab-dashboard)

A fast, single-container home server control plane built for LAN/VPN operation with **FastAPI**, **React + TypeScript**, and **SQLite**.

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Proxies &amp; Containers</strong><br />
      Full Nginx Proxy Manager CRUD with wildcard SSL auto-selection, expiry warnings, keyboard command search (<code>⌘K</code>), plus Portainer controls and an ANSI-clean live Docker log viewer.
    </td>
    <td width="50%" valign="top">
      <strong>Proxmox &amp; TrueNAS Telemetry</strong><br />
      Live host/VM/LXC monitoring with stacked real vs. cached memory (<code>/proc/meminfo</code> &amp; ZFS ARC), SMART disk health, storage pools, and active TrueNAS alerts.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>Dev Inbox &amp; Security Posture</strong><br />
      Unified multi-repo GitHub PR inbox, read-only Issues tracker, aggregated security posture checks across NPM/TrueNAS/Portainer, and OpenRouter LLM credit &amp; spend analytics.
    </td>
    <td width="50%" valign="top">
      <strong>Hardened Single Container</strong><br />
      Multi-stage Docker build running <code>pytest</code> and <code>Vitest</code> at build time, optional session/Bearer/trusted-header auth, read-only mode, and always-on CSRF protection.
    </td>
  </tr>
</table>

`FastAPI` · `React` · `TypeScript` · `Tailwind CSS` · `SQLite` · `Docker` · `Proxmox` · `TrueNAS`

---

## Core Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | ![TypeScript](https://img.shields.io/badge/TypeScript-1E2430?style=flat-square&logo=typescript&logoColor=3178C6) ![React](https://img.shields.io/badge/React-1E2430?style=flat-square&logo=react&logoColor=61DAFB) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-1E2430?style=flat-square&logo=tailwindcss&logoColor=38BDF8) ![Vite](https://img.shields.io/badge/Vite-1E2430?style=flat-square&logo=vite&logoColor=A855F7) ![Vitest](https://img.shields.io/badge/Vitest-1E2430?style=flat-square&logo=vitest&logoColor=6E9F18) |
| **Backend** | ![Python](https://img.shields.io/badge/Python-1E2430?style=flat-square&logo=python&logoColor=3776AB) ![FastAPI](https://img.shields.io/badge/FastAPI-1E2430?style=flat-square&logo=fastapi&logoColor=009688) ![SQLite](https://img.shields.io/badge/SQLite-1E2430?style=flat-square&logo=sqlite&logoColor=60A5FA) ![Pytest](https://img.shields.io/badge/Pytest-1E2430?style=flat-square&logo=pytest&logoColor=0A9EDC) ![Ruff](https://img.shields.io/badge/Ruff-1E2430?style=flat-square&logo=ruff&logoColor=D7FF64) |
| **Self-Hosting & Ops** | ![Docker](https://img.shields.io/badge/Docker-1E2430?style=flat-square&logo=docker&logoColor=2496ED) ![Nginx](https://img.shields.io/badge/Nginx-1E2430?style=flat-square&logo=nginx&logoColor=009639) ![Proxmox](https://img.shields.io/badge/Proxmox-1E2430?style=flat-square&logo=proxmox&logoColor=E57000) ![TrueNAS](https://img.shields.io/badge/TrueNAS-1E2430?style=flat-square&logo=truenas&logoColor=0095D5) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-1E2430?style=flat-square&logo=githubactions&logoColor=2088FF) |
