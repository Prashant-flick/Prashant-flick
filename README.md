<div align="center">

<!-- Animated Banner SVG -->
<svg width="900" height="280" viewBox="0 0 900 280" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <!-- Room background gradient -->
    <linearGradient id="wallGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" style="stop-color:#1a1a2e;stop-opacity:1" />
      <stop offset="100%" style="stop-color:#16213e;stop-opacity:1" />
    </linearGradient>
    <linearGradient id="floorGrad" x1="0%" y1="0%" x2="0%" y2="100%">
      <stop offset="0%" style="stop-color:#0f3460;stop-opacity:1" />
      <stop offset="100%" style="stop-color:#0a1628;stop-opacity:1" />
    </linearGradient>
    <linearGradient id="deskGrad" x1="0%" y1="0%" x2="0%" y2="100%">
      <stop offset="0%" style="stop-color:#8B4513;stop-opacity:1" />
      <stop offset="100%" style="stop-color:#5C2D0A;stop-opacity:1" />
    </linearGradient>
    <linearGradient id="screenGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" style="stop-color:#0d0d1a;stop-opacity:1" />
      <stop offset="100%" style="stop-color:#1a1a3e;stop-opacity:1" />
    </linearGradient>
    <linearGradient id="glowGrad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" style="stop-color:#00d4ff;stop-opacity:0" />
      <stop offset="50%" style="stop-color:#00d4ff;stop-opacity:0.8" />
      <stop offset="100%" style="stop-color:#00d4ff;stop-opacity:0" />
    </linearGradient>
    <filter id="glow">
      <feGaussianBlur stdDeviation="3" result="coloredBlur"/>
      <feMerge>
        <feMergeNode in="coloredBlur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>
    <filter id="softglow">
      <feGaussianBlur stdDeviation="6" result="coloredBlur"/>
      <feMerge>
        <feMergeNode in="coloredBlur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>
  </defs>

  <!-- ROOM BACKGROUND -->
  <!-- Back wall -->
  <rect x="0" y="0" width="900" height="220" fill="url(#wallGrad)"/>
  <!-- Side wall shading (left) -->
  <polygon points="0,0 130,40 130,220 0,220" fill="#111122" opacity="0.5"/>
  <!-- Floor -->
  <rect x="0" y="210" width="900" height="70" fill="url(#floorGrad)"/>
  <!-- Floor reflection line -->
  <line x1="0" y1="210" x2="900" y2="210" stroke="#0d47a1" stroke-width="2" opacity="0.6"/>
  
  <!-- WINDOW (back wall) -->
  <rect x="640" y="20" width="200" height="140" rx="4" fill="#0a2040" stroke="#1e4080" stroke-width="2"/>
  <!-- Window panes -->
  <line x1="740" y1="20" x2="740" y2="160" stroke="#1e4080" stroke-width="2"/>
  <line x1="640" y1="90" x2="840" y2="90" stroke="#1e4080" stroke-width="2"/>
  <!-- Window night sky glow -->
  <rect x="641" y="21" width="98" height="68" fill="#020818" opacity="0.9"/>
  <rect x="741" y="21" width="98" height="68" fill="#020818" opacity="0.9"/>
  <rect x="641" y="91" width="98" height="68" fill="#020818" opacity="0.9"/>
  <rect x="741" y="91" width="98" height="68" fill="#020818" opacity="0.9"/>
  <!-- Stars in window -->
  <circle cx="665" cy="40" r="1.2" fill="white" opacity="0.9">
    <animate attributeName="opacity" values="0.9;0.2;0.9" dur="2.1s" repeatCount="indefinite"/>
  </circle>
  <circle cx="700" cy="55" r="1" fill="white" opacity="0.7">
    <animate attributeName="opacity" values="0.7;0.1;0.7" dur="3.2s" repeatCount="indefinite"/>
  </circle>
  <circle cx="720" cy="35" r="1.5" fill="white" opacity="0.8">
    <animate attributeName="opacity" values="0.8;0.3;0.8" dur="1.8s" repeatCount="indefinite"/>
  </circle>
  <circle cx="760" cy="45" r="1" fill="white" opacity="0.6">
    <animate attributeName="opacity" values="0.6;0.1;0.6" dur="2.7s" repeatCount="indefinite"/>
  </circle>
  <circle cx="790" cy="30" r="1.3" fill="white" opacity="0.9">
    <animate attributeName="opacity" values="0.9;0.2;0.9" dur="1.5s" repeatCount="indefinite"/>
  </circle>
  <circle cx="815" cy="65" r="0.8" fill="white" opacity="0.5">
    <animate attributeName="opacity" values="0.5;0.1;0.5" dur="4s" repeatCount="indefinite"/>
  </circle>
  <!-- Moon in window -->
  <circle cx="800" cy="110" r="18" fill="#f0e68c" opacity="0.85" filter="url(#glow)"/>
  <circle cx="807" cy="105" r="14" fill="#020818" opacity="0.95"/>

  <!-- BOOKSHELF (left wall) -->
  <rect x="30" y="40" width="120" height="170" fill="#2c1810" rx="3"/>
  <rect x="35" y="45" width="110" height="8" fill="#4a2c1a"/>
  <!-- Books row 1 -->
  <rect x="38" y="55" width="14" height="45" fill="#e74c3c" rx="1"/>
  <rect x="54" y="58" width="12" height="42" fill="#3498db" rx="1"/>
  <rect x="68" y="55" width="16" height="45" fill="#2ecc71" rx="1"/>
  <rect x="86" y="60" width="11" height="40" fill="#f39c12" rx="1"/>
  <rect x="99" y="55" width="13" height="45" fill="#9b59b6" rx="1"/>
  <rect x="114" y="58" width="10" height="42" fill="#1abc9c" rx="1"/>
  <!-- Shelf divider -->
  <rect x="35" y="103" width="110" height="5" fill="#4a2c1a"/>
  <!-- Books row 2 -->
  <rect x="38" y="110" width="15" height="50" fill="#e67e22" rx="1"/>
  <rect x="55" y="113" width="12" height="47" fill="#c0392b" rx="1"/>
  <rect x="69" y="110" width="18" height="50" fill="#27ae60" rx="1"/>
  <rect x="89" y="115" width="10" height="45" fill="#2980b9" rx="1"/>
  <rect x="101" y="110" width="14" height="50" fill="#8e44ad" rx="1"/>
  <!-- Shelf divider 2 -->
  <rect x="35" y="163" width="110" height="5" fill="#4a2c1a"/>
  <!-- Small plant on shelf -->
  <rect x="115" y="150" width="16" height="12" fill="#5d3a1a" rx="2"/>
  <ellipse cx="123" cy="150" rx="12" ry="8" fill="#27ae60"/>
  <ellipse cx="118" cy="145" rx="8" ry="6" fill="#2ecc71"/>

  <!-- DESK -->
  <!-- Desk top surface -->
  <rect x="150" y="175" width="560" height="18" rx="4" fill="url(#deskGrad)"/>
  <!-- Desk legs -->
  <rect x="160" y="193" width="15" height="35" fill="#5C2D0A"/>
  <rect x="680" y="193" width="15" height="35" fill="#5C2D0A"/>
  <!-- Under desk shadow -->
  <ellipse cx="450" cy="228" rx="280" ry="8" fill="#000" opacity="0.3"/>

  <!-- MONITOR -->
  <!-- Monitor stand -->
  <rect x="415" y="140" width="20" height="38" fill="#2c2c2c"/>
  <rect x="395" y="175" width="60" height="8" fill="#2c2c2c" rx="2"/>
  <!-- Monitor frame -->
  <rect x="250" y="65" width="350" height="215" rx="12" fill="#1a1a1a"/>
  <!-- Wait, let me fix monitor height to sit on desk -->
  <!-- Monitor body -->
  <rect x="260" y="75" width="330" height="200" rx="10" fill="#111"/>
  <!-- Screen -->
  <rect x="270" y="83" width="310" height="185" rx="6" fill="url(#screenGrad)"/>
  
  <!-- CODE ON SCREEN (animated) -->
  <text x="280" y="105" font-family="'Courier New', monospace" font-size="11" fill="#00ff41" opacity="0.9">
    <animate attributeName="opacity" values="0.9;0.5;0.9" dur="3s" repeatCount="indefinite"/>
    const Prashant = {
  </text>
  <text x="280" y="120" font-family="'Courier New', monospace" font-size="11" fill="#00d4ff">  role: "Full Stack Dev",</text>
  <text x="280" y="135" font-family="'Courier New', monospace" font-size="11" fill="#ff79c6">  skills: ["React", "Node", "TS"],</text>
  <text x="280" y="150" font-family="'Courier New', monospace" font-size="11" fill="#f1fa8c">  loves: "building cool things",</text>
  <text x="280" y="165" font-family="'Courier New', monospace" font-size="11" fill="#50fa7b">  status: "open to work 🚀"</text>
  <text x="280" y="180" font-family="'Courier New', monospace" font-size="11" fill="#00ff41">};</text>
  <!-- Cursor blink -->
  <rect x="280" y="190" width="8" height="14" fill="#00ff41">
    <animate attributeName="opacity" values="1;0;1" dur="1s" repeatCount="indefinite"/>
  </rect>
  <!-- Terminal prompt -->
  <text x="280" y="230" font-family="'Courier New', monospace" font-size="10" fill="#bd93f9">
    ~/projects $ <tspan fill="#f8f8f2">npm run build_awesome</tspan>
  </text>
  <!-- Progress bar animation -->
  <rect x="280" y="242" width="0" height="6" rx="3" fill="#50fa7b">
    <animate attributeName="width" values="0;290;0" dur="4s" repeatCount="indefinite"/>
  </rect>
  <rect x="280" y="242" width="290" height="6" rx="3" fill="#282a36" opacity="0.5"/>
  <!-- Screen glow line at bottom -->
  <rect x="270" y="264" width="310" height="3" fill="url(#glowGrad)" opacity="0.8">
    <animate attributeName="opacity" values="0.8;0.2;0.8" dur="2s" repeatCount="indefinite"/>
  </rect>

  <!-- KEYBOARD -->
  <rect x="310" y="183" width="200" height="18" rx="3" fill="#2a2a2a"/>
  <rect x="313" y="186" width="194" height="12" rx="2" fill="#333" opacity="0.8"/>
  <!-- Key rows hint -->
  <rect x="316" y="188" width="8" height="5" rx="1" fill="#444"/>
  <rect x="327" y="188" width="8" height="5" rx="1" fill="#444"/>
  <rect x="338" y="188" width="8" height="5" rx="1" fill="#444"/>
  <rect x="349" y="188" width="8" height="5" rx="1" fill="#444"/>
  <rect x="360" y="188" width="8" height="5" rx="1" fill="#444"/>
  <rect x="371" y="188" width="8" height="5" rx="1" fill="#444"/>
  <rect x="382" y="188" width="8" height="5" rx="1" fill="#444"/>
  <rect x="393" y="188" width="8" height="5" rx="1" fill="#444"/>
  <rect x="404" y="188" width="8" height="5" rx="1" fill="#444"/>
  <rect x="415" y="188" width="8" height="5" rx="1" fill="#00d4ff" opacity="0.7">
    <animate attributeName="fill" values="#00d4ff;#ffffff;#00d4ff" dur="0.3s" begin="1s" repeatCount="indefinite"/>
  </rect>
  <rect x="426" y="188" width="8" height="5" rx="1" fill="#444"/>
  <rect x="437" y="188" width="8" height="5" rx="1" fill="#444"/>
  <rect x="448" y="188" width="8" height="5" rx="1" fill="#444"/>
  <rect x="459" y="188" width="8" height="5" rx="1" fill="#444"/>
  <rect x="470" y="188" width="8" height="5" rx="1" fill="#444"/>
  <rect x="481" y="188" width="8" height="5" rx="1" fill="#444"/>
  <rect x="492" y="188" width="40" height="5" rx="1" fill="#555"/>

  <!-- COFFEE MUG -->
  <ellipse cx="680" cy="183" rx="22" ry="7" fill="#8B6914"/>
  <rect x="658" y="155" width="44" height="28" rx="5" fill="#a07820"/>
  <ellipse cx="680" cy="155" rx="22" ry="7" fill="#c49a2a"/>
  <!-- Coffee surface -->
  <ellipse cx="680" cy="156" rx="18" ry="5" fill="#3d1f00"/>
  <!-- Steam animation -->
  <path d="M 672 148 Q 669 138 672 128" stroke="#ffffff" stroke-width="2" fill="none" stroke-linecap="round" opacity="0">
    <animate attributeName="opacity" values="0;0.7;0" dur="2s" repeatCount="indefinite" begin="0s"/>
    <animate attributeName="d" values="M 672 148 Q 669 138 672 128;M 672 148 Q 675 138 672 128;M 672 148 Q 669 138 672 128" dur="2s" repeatCount="indefinite"/>
  </path>
  <path d="M 680 148 Q 677 135 680 122" stroke="#ffffff" stroke-width="2" fill="none" stroke-linecap="round" opacity="0">
    <animate attributeName="opacity" values="0;0.6;0" dur="2.5s" repeatCount="indefinite" begin="0.5s"/>
  </path>
  <path d="M 688 148 Q 691 137 688 126" stroke="#ffffff" stroke-width="2" fill="none" stroke-linecap="round" opacity="0">
    <animate attributeName="opacity" values="0;0.5;0" dur="2s" repeatCount="indefinite" begin="1s"/>
  </path>
  <!-- Mug handle -->
  <path d="M 700 160 Q 715 160 715 170 Q 715 180 700 180" stroke="#a07820" stroke-width="4" fill="none"/>

  <!-- DESK LAMP -->
  <rect x="160" y="168" width="10" height="10" fill="#ccc" rx="1"/>
  <rect x="163" y="120" width="5" height="50" fill="#bbb" rx="2" transform="rotate(-10, 165, 168)"/>
  <ellipse cx="155" cy="118" rx="20" ry="8" fill="#ddd" transform="rotate(-10, 155, 118)"/>
  <!-- Lamp light cone -->
  <polygon points="145,118 165,118 185,175 125,175" fill="#ffff99" opacity="0.08">
    <animate attributeName="opacity" values="0.08;0.15;0.08" dur="3s" repeatCount="indefinite"/>
  </polygon>
  <!-- Lamp glow on desk -->
  <ellipse cx="155" cy="180" rx="40" ry="8" fill="#ffff99" opacity="0.12">
    <animate attributeName="opacity" values="0.12;0.2;0.12" dur="3s" repeatCount="indefinite"/>
  </ellipse>

  <!-- AMBIENT ROOM GLOW (monitor light on wall) -->
  <ellipse cx="425" cy="100" rx="200" ry="100" fill="#0044cc" opacity="0.04">
    <animate attributeName="opacity" values="0.04;0.08;0.04" dur="4s" repeatCount="indefinite"/>
  </ellipse>

  <!-- FLOATING TECH ICONS (top area of SVG, outside room) -->
  <!-- Node.js icon -->
  <circle cx="60" cy="15" r="10" fill="#339933" opacity="0.85">
    <animate attributeName="cy" values="15;10;15" dur="3s" repeatCount="indefinite"/>
  </circle>
  <text x="56" y="19" font-family="Arial" font-size="8" fill="white" font-weight="bold">N</text>
  
  <!-- React icon -->
  <circle cx="110" cy="20" r="10" fill="#61dafb" opacity="0.85">
    <animate attributeName="cy" values="20;13;20" dur="3.5s" repeatCount="indefinite"/>
  </circle>
  <text x="105" y="24" font-family="Arial" font-size="8" fill="#1a1a2e" font-weight="bold">Re</text>

  <!-- TS icon -->
  <rect x="148" y="8" width="20" height="20" rx="3" fill="#3178c6" opacity="0.9">
    <animate attributeName="y" values="8;2;8" dur="2.8s" repeatCount="indefinite"/>
  </rect>
  <text x="151" y="22" font-family="Arial" font-size="9" fill="white" font-weight="bold">TS</text>

  <!-- Docker icon -->
  <rect x="186" y="5" width="20" height="20" rx="3" fill="#0db7ed" opacity="0.85">
    <animate attributeName="y" values="5;11;5" dur="4s" repeatCount="indefinite"/>
  </rect>
  <text x="188" y="19" font-family="Arial" font-size="8" fill="white" font-weight="bold">🐳</text>
  
</svg>

---

# Hey, I'm Prashant Kumar 👋

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=00D4FF&center=true&vCenter=true&width=500&lines=Full+Stack+Developer+%F0%9F%9A%80;TypeScript+%7C+React+%7C+Node.js;Building+cool+stuff+since+day+1;Open+to+collaborate+%F0%9F%A4%9D" alt="Typing SVG" />

<br/>

[![GitHub followers](https://img.shields.io/github/followers/Prashant-flick?style=for-the-badge&color=00d4ff&labelColor=1a1a2e&logo=github)](https://github.com/Prashant-flick)
[![Profile Views](https://komarev.com/ghpvc/?username=Prashant-flick&style=for-the-badge&color=00d4ff&labelColor=1a1a2e)](https://github.com/Prashant-flick)

</div>

---

## 🧑‍💻 About Me

```typescript
const Prashant = {
  name     : "Prashant Kumar",
  location : "India 🇮🇳",
  role     : "Full Stack Developer",
  learning : ["Web3", "System Design", "DevOps"],
  hobbies  : ["coding at midnight ☕", "building side projects", "open source"],
  goal     : "Ship something people love every day 🚀",
};
```

---

## 🛠️ Tech Stack

<div align="center">

### Frontend
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

### Backend
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge&logo=express)
![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=for-the-badge&logo=webrtc&logoColor=white)
![WebSockets](https://img.shields.io/badge/WebSockets-010101?style=for-the-badge&logo=socket.io&logoColor=white)

### Database & Tools
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2CA5E0?style=for-the-badge&logo=docker&logoColor=white)

### Also Into
![Solidity](https://img.shields.io/badge/Solidity-363636?style=for-the-badge&logo=solidity&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-3982CE?style=for-the-badge&logo=Prisma&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

---

## 🚀 Featured Projects

| Project | Description | Tech |
|--------|-------------|------|
| [🏏 Supreme11](https://github.com/Prashant-flick/Supreme11) | Fantasy sports platform | TypeScript, React |
| [🌐 2D-Metaverse](https://github.com/Prashant-flick/2D-Metaverse) | Team collab app with virtual rooms | TypeScript, WebSockets |
| [🎬 Gokutube](https://github.com/Prashant-flick/Gokutube-Fullstack) | Full-stack YouTube-like platform | JavaScript, Node.js |
| [📡 Decentralized Uptime](https://github.com/Prashant-flick/decentralized-uptime) | Decentralized website monitoring | TypeScript, Web3 |
| [📹 SFU](https://github.com/Prashant-flick/SFU) | Real-time 1-to-many video app | TypeScript, WebRTC |
| [🔧 WebsiteMaker](https://github.com/Prashant-flick/WebsiteMaker) | Website that builds websites | TypeScript |

---

## 📊 GitHub Stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=Prashant-flick&show_icons=true&theme=tokyonight&hide_border=true&bg_color=1a1a2e&title_color=00d4ff&icon_color=00d4ff" height="165"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Prashant-flick&layout=compact&theme=tokyonight&hide_border=true&bg_color=1a1a2e&title_color=00d4ff" height="165"/>

</div>

<div align="center">

![GitHub Streak](https://streak-stats.demolab.com/?user=Prashant-flick&theme=tokyonight&hide_border=true&background=1a1a2e&stroke=00d4ff&ring=00d4ff&fire=ff6b6b&currStreakLabel=00d4ff)

</div>

---

## 🌊 Contribution Graph

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Prashant-flick&theme=tokyo-night&hide_border=true&bg_color=1a1a2e&color=00d4ff&line=00d4ff&point=ff6b6b" width="100%"/>

---

<div align="center">

### 💬 Let's Connect & Build Something Awesome

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/Prashant-flick)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Prashant-flick)

<br/>

*"First, solve the problem. Then, write the code."* — John Johnson

<br/>

![Wave](https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer)

</div>
