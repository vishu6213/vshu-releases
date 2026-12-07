<div align="center">

<img src="assets/icon.png" alt="Vshu" width="84" />

# Vshu

### The Obsidian Liquid Glass IDE for Running Parallel AI Coding Agents

<p>
  <a href="https://vshu.dev"><img src="https://img.shields.io/badge/Website-vshu.dev-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Website: vshu.dev" /></a>
  <a href="https://github.com/vishu6213/vshu-releases/releases/latest"><img src="https://img.shields.io/github/v/release/vishu6213/vshu-releases?style=for-the-badge&color=111111&label=Latest%20Release" alt="Latest Release" /></a>
  <a href="https://github.com/vishu6213/vshu/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/vishu6213/vshu/ci.yml?branch=master&style=for-the-badge&label=CI" alt="CI Status" /></a>
  <a href="https://vshu.dev"><img src="https://img.shields.io/badge/License-MIT-111111?style=for-the-badge" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%2011%2F10-111111?style=for-the-badge&logo=windows&logoColor=white" alt="Platform: Windows" />
</p>

<p>
  Run <strong>Claude Code</strong>, <strong>Codex</strong>, <strong>OpenCode</strong>, <strong>Gemini</strong>, <strong>Antigravity</strong>, and other AI coding agents side by side â€” each in its own isolated <strong>Git worktree</strong>, paired with an interactive PTY terminal, built-in browser, visual diff reviewer, bottom-center App Rail Dock, and a 60 FPS Obsidian Liquid Glass UI.
</p>

<p>
  <a href="https://vshu.dev"><strong>Visit vshu.dev</strong></a> Â·
  <a href="https://github.com/vishu6213/vshu-releases/releases/latest"><strong>Download Windows Installer</strong></a> Â·
  <a href="#live-feature-demos"><strong>Live Feature Demos</strong></a> Â·
  <a href="#vshu-mobile--chrome-extension"><strong>Mobile &amp; Browser</strong></a> Â·
  <a href="#screenshots"><strong>Screenshots</strong></a> Â·
  <a href="#building-from-source-windows"><strong>Build from Source</strong></a>
</p>

<br />

<img src="assets/vshu-hero-showcase.gif" alt="Vshu Live Tour â€” Obsidian Liquid Glass UI, Workspaces, Source Control, Settings & Plugins" width="900" />

<br />
<sub><i>Live interactive tour of Vshu on Windows â€” Obsidian Liquid Glass landing, worktree diffs, 60 FPS settings &amp; bundled theme plugins.</i></sub>

</div>

---

## Live Feature Demos

> Every clip below is an animated walkthrough of Vshu's core workflows â€” engineered for fast, parallel AI coding.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Parallel AI Agents &amp; Worktrees</h3>
      <img src="assets/demos/parallel-agents.gif" alt="Parallel AI agents across isolated Git worktrees in Vshu" width="100%" />
      <p>Run Claude Code, Codex, Gemini, and OpenCode concurrently â€” each in its own isolated Git worktree with live sidebar status.</p>
    </td>
    <td width="50%" valign="top">
      <h3>Native Chat + Interactive PTY</h3>
      <img src="assets/demos/chat-and-terminal.gif" alt="Split Native Chat and interactive PTY terminal in Vshu" width="100%" />
      <p>Switch or split between structured Native Chat tool runs and the full GPU-accelerated terminal without losing context.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Inline AI Diffs &amp; 1-Click PRs</h3>
      <img src="assets/demos/diff-and-prs.gif" alt="Inline AI diff annotations and 1-click PRs in Vshu" width="100%" />
      <p>Review unified diffs, leave inline notes for your active agent, generate AI commits, and open PRs in one click.</p>
    </td>
    <td width="50%" valign="top">
      <h3>Built-in Browser &amp; App Rail Dock</h3>
      <img src="assets/demos/browser-and-dock.gif" alt="Built-in browser and bottom-center App Rail Dock in Vshu" width="100%" />
      <p>Inspect live localhost apps side-by-side with agents and switch views effortlessly from the bottom-center App Rail Dock.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Multi-Agent Swarm Orchestration</h3>
      <img src="assets/demos/multi-agent-orchestration.gif" alt="Multi-agent swarm orchestration in Vshu" width="100%" />
      <p>Dispatch parallel worker agents across branches and watch their status, progress, and completion summaries stream live.</p>
    </td>
    <td width="50%" valign="top">
      <h3>1-Click Agent CLI Installer</h3>
      <img src="assets/demos/one-click-cli-install.gif" alt="One-click agent CLI installation in Vshu" width="100%" />
      <p>Install missing agent CLIs (like <code>agy CLI</code>, Claude Code, and Codex) directly inside Vshu Settings with one click and auto-verification.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Remote SSH, WSL &amp; Host Sync</h3>
      <img src="assets/demos/remote-ssh-wsl.gif" alt="Remote SSH and WSL host switching in Vshu" width="100%" />
      <p>Work seamlessly across local Windows, WSL2 distros, and remote SSH servers with synced terminals and chats.</p>
    </td>
    <td width="50%" valign="top">
      <h3>Obsidian Liquid Glass &amp; Plugins</h3>
      <img src="assets/demos/themes-and-plugins.gif" alt="Obsidian Liquid Glass themes and bundled Vshu plugins" width="100%" />
      <p>60 FPS true-black OLED glass islands, bundled GitHub/VS Code themes, and extensible Vshu Official Catalog plugins.</p>
    </td>
  </tr>
</table>

---

## Vshu Mobile &amp; Chrome Extension

<table>
  <tr>
    <td width="55%" valign="top">
      <h3>Vshu Mobile Companion (Android APK)</h3>
      <p>Pair your Android phone over LAN or Tailscale with an instant QR code from <strong>Settings â†’ Mobile</strong>. Monitor running agents, review diffs, approve tool calls, and reply to chats from anywhere.</p>
      <ul>
        <li><strong>Direct Download</strong> â€” Grab the latest APK from <a href="https://github.com/vishu6213/vshu/releases/tag/mobile-latest"><strong>Vshu Mobile Releases</strong></a>.</li>
        <li><strong>Instant QR Pairing</strong> â€” Scan once to connect securely via encrypted relay or local network.</li>
        <li><strong>Live Session Sync</strong> â€” Read streaming terminal &amp; Native Chat updates in real time.</li>
        <li><strong>Push Notifications</strong> â€” Get alerted the moment an agent finishes or needs approval.</li>
      </ul>
    </td>
    <td width="45%" align="center">
      <img src="assets/demos/vshu-mobile-companion.gif" alt="Vshu Mobile companion app live showcase" width="100%" />
    </td>
  </tr>
</table>

- **Vshu Chrome Extension (`chrome-extension/`)** â€” Drive your live Chrome browser with visual cursor feedback, DOM inspection, and WebSocket handshake security via `vshu chrome`.

---

## Supported AI Agents

| Agent                                           | Native Chat | PTY Terminal | Account &amp; Usage Tracking |
| :---------------------------------------------- | :---------: | :----------: | :--------------------------: |
| **Claude Code** (`claude`)                      |     âœ…      |      âœ…      |              âœ…              |
| **OpenAI Codex** (`codex`)                      |     âœ…      |      âœ…      |              âœ…              |
| **Google Gemini CLI** (`gemini`)                |     âœ…      |      âœ…      |              âœ…              |
| **Antigravity** (`agy`)                         |     âœ…      |      âœ…      |     âœ… (1-Click Install)     |
| **OpenCode** (`opencode`)                       |     âœ…      |      âœ…      |              âœ…              |
| **GitHub Copilot** (`copilot`)                  |     âœ…      |      âœ…      |              âœ…              |
| **Cursor / Kimi / Goose / MiMo / Qwen / Devin** |     âœ…      |      âœ…      |        Auto-detected         |

---

## Core Capabilities

- **Parallel AI Agents** â€” Run multiple agents concurrently in isolated Git worktrees with live sidebar status indicators.
- **Worktree-First Git &amp; Diff Review** â€” Create, switch, and clean up Git worktrees; review unified diffs, annotate lines inline, commit with AI, and open PRs.
- **Bottom-Center App Rail Dock** â€” Enabled by default for instant switching between Workspaces, Tasks, Automations, Mobile, and Settings.
- **Obsidian Liquid Glass &amp; 60 FPS Scrolling** â€” True-black OLED aesthetic with GPU-composited floating glass islands, specular highlights, and virtualized scrolling.
- **Built-in Browser &amp; Visual Inspector** â€” Test `localhost` apps side-by-side with agents and automate browser workflows via `vshu browser` or `vshu chrome`.
- **One-Click In-App Updates** â€” Check and apply SHA-512 verified releases directly from **Settings â†’ General**.

---

## Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <strong>Obsidian Liquid Glass Launchpad</strong><br /><br />
      <img src="assets/screenshots/vshu-landing-hero.png" alt="Vshu Obsidian Liquid Glass landing screen" width="100%" />
    </td>
    <td width="50%" align="center">
      <strong>Bundled Themes &amp; Plugins</strong><br /><br />
      <img src="assets/screenshots/vshu-plugins-marketplace.png" alt="Vshu bundled themes and plugins" width="100%" />
    </td>
  </tr>
</table>

---

## Download &amp; Updates

Download the latest Windows installer (`Vshu-<version>-windows-setup.exe`) from [**vshu.dev**](https://vshu.dev) or [**GitHub Releases**](https://github.com/vishu6213/vshu-releases/releases/latest).

- **Per-user NSIS installer** â€” Installs cleanly into `%LOCALAPPDATA%\Programs\vshu` with Start Menu and Desktop shortcuts (no administrator privileges needed).
- **Automatic in-app updates** â€” Vshu checks `latest.yml` on GitHub Releases at startup and in **Settings â†’ General â†’ Check for updates**, verifies the SHA-512 digest, downloads delta blocks via `.blockmap`, and restarts cleanly into the new version.

> **Windows SmartScreen:** Builds are not Authenticode code-signed yet, so Windows may prompt _"Windows protected your PC"_ on the first download. Click **More info** â†’ **Run anyway**. In-app updates do not trigger this prompt.

---

## License

Vshu is open-source software licensed under the MIT License.

