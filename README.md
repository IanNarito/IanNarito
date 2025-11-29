
<p align="center">
  <svg viewBox="0 0 960 200" width="100%" height="200" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice">
    <defs>
      <linearGradient id="g1" x1="0" x2="1">
        <stop offset="0%" stop-color="#0f1724"/>
        <stop offset="50%" stop-color="#071022"/>
        <stop offset="100%" stop-color="#06060a"/>
      </linearGradient>

      <linearGradient id="neon" x1="0" x2="1">
        <stop offset="0%"  stop-color="#00ffd5"/>
        <stop offset="50%" stop-color="#64d9ff"/>
        <stop offset="100%" stop-color="#a37cff"/>
      </linearGradient>

      <filter id="glow" x="-50%" y="-50%" width="200%" height="200%">
        <feGaussianBlur stdDeviation="6" result="coloredBlur"/>
        <feMerge>
          <feMergeNode in="coloredBlur"/>
          <feMergeNode in="SourceGraphic"/>
        </feMerge>
      </filter>

      <pattern id="scan" patternUnits="userSpaceOnUse" width="8" height="8">
        <rect width="8" height="8" fill="rgba(0,0,0,0)"/>
        <rect width="2" height="8" fill="rgba(255,255,255,0.02)"/>
      </pattern>
    </defs>

    <!-- background -->
    <rect width="100%" height="100%" fill="url(#g1)"/>

    <!-- subtle grid -->
    <g opacity="0.06">
      <rect width="100%" height="100%" fill="url(#scan)"/>
    </g>

    <!-- main neon text -->
    <g transform="translate(40,60)">
      <text x="0" y="80" style="font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, 'Roboto Mono', monospace;
          font-weight:700; font-size:64px; letter-spacing:2px;"
            fill="url(#neon)" filter="url(#glow)">
        AD3NCA
      </text>

      <!-- tagline with typing-like fade-in -->
      <text x="0" y="120" style="font-family:ui-monospace, Menlo, monospace;
          font-size:16px; fill:#aab3c8; opacity:0.9;">
        <tspan id="tag1">Red-Team Developer • Offensive Tools • OSINT Automation</tspan>
      </text>
    </g>

    <!-- animated scanline -->
    <rect y="-10" width="100%" height="6" fill="#88fff0" opacity="0.08">
      <animate attributeName="y" from="-20" to="220" dur="6s" repeatCount="indefinite" />
      <animate attributeName="opacity" values="0.02;0.12;0.02" dur="3s" repeatCount="indefinite"/>
    </rect>

    <!-- floating particles -->
    <g fill="#64d9ff" opacity="0.06">
      <circle cx="880" cy="30" r="2">
        <animate attributeName="cy" values="10;40;10" dur="5s" repeatCount="indefinite"/>
      </circle>
      <circle cx="820" cy="80" r="1.5">
        <animate attributeName="cy" values="60;100;60" dur="4s" repeatCount="indefinite"/>
      </circle>
      <circle cx="920" cy="140" r="1">
        <animate attributeName="cy" values="120;160;120" dur="6s" repeatCount="indefinite"/>
      </circle>
    </g>
  </svg>
</p>

<!-- ===== Header / Quick Intro ===== -->
<h1 align="center" style="margin-top: -12px;">⚡ AD3NCA</h1>
<p align="center" style="color:#aab3c8;">
  <strong>Red-Team dev • Offensive tooling • OSINT automation</strong> — building tools that teach, test, and harden infra.
</p>

---

<!-- ===== Badges row (dark neon) ===== -->
<p align="center">
  <img alt="Dark mode" src="https://img.shields.io/badge/theme-dark%20%2F%20neon-0f1724?style=for-the-badge&logo=github&logoColor=white&color=0f1724&labelColor=0b1220"/>
  <img alt="Status" src="https://img.shields.io/badge/status-active-%2300ffd5?style=for-the-badge&logo=github&logoColor=0f1724"/>
  <img alt="Focus" src="https://img.shields.io/badge/focus-red%20team-%2364d9ff?style=for-the-badge&logo=metasploit&logoColor=0f1724"/>
</p>

---

## 🔭 Current Focus
- Building **DDoS testing frameworks** with defensive testing in mind  
- OSINT automation for lawful research & CTF recon  
- Local botnet emulation for lab simulations (safe, isolated)  
- Red-team tooling & payload automation for education and purple-team exercises

---

## 🧰 Tech Stack — Neon Rack
<p align="center">
  <!-- language badges -->
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white"/>
  <img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=java&logoColor=white"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"/>
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white"/>
</p>

<p align="center">
  <!-- tools -->
  <img src="https://img.shields.io/badge/Nmap-0078D7?style=for-the-badge&logo=nmap&logoColor=white"/>
  <img src="https://img.shields.io/badge/Metasploit-3F3F3F?style=for-the-badge&logo=metasploit&logoColor=white"/>
  <img src="https://img.shields.io/badge/Burp_Suite-FF6600?style=for-the-badge&logo=burp-suite&logoColor=white"/>
</p>

---

## 🗂️ Major Projects (Work-in-progress)
> *Click any project name to jump to the repo (if added). Use these as labels on your profile pinned repos.*

- **KITSUNE** — Layer 4/7 DDoS testbed w/ proxy rotation, UA spoofing, Cloudflare handling.  
- **LadyFox** — stealthy Firepower test edition (fork of KITSUNE ideas; safer lab usage).  
- **revgrabber** — domain suffix scanner for WP RevSlider detection + result export.  
- **AnonSMS** — CLI for limited anon messaging (ethical research & notifications).  
- **CTF-Labs** — small vulnerable stacks for teaching web/OSINT exploitation safely.

---

## 📊 GitHub Snapshot
<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs?username=IanNarito&layout=compact&langs_count=6&theme=radical&hide_border=false&card_width=360" alt="Top languages" />
  <img src="https://github-readme-stats.vercel.app/api?username=IanNarito&show_icons=true&theme=radical&count_private=true" alt="GitHub stats" />
</p>

---

## 🧪 Lab Safety & Ethics
I build tools for **local labs, education, and responsible red-team testing only**. Nothing here is intended for unauthorized misuse. If you’re collaborating or want to run any project, keep it contained to isolated lab networks and get explicit permission for target testing.

---

## 📬 Connect / Collab
<p align="center">
  <a href="https://github.com/IanNarito" title="GitHub"><img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white"/></a>
  <a href="mailto:you@yourdomain.tld" title="Email"><img src="https://img.shields.io/badge/Email-64d9ff?style=for-the-badge&logo=gmail&logoColor=0f1724"/></a>
</p>

---

