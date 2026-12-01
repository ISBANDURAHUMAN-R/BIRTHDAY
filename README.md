# ◈ BIRTHDAY — Interactive Birthday Celebration Experience

<p align="center">
  <img src="assets/banner.png" alt="BIRTHDAY Banner" width="100%">
</p>
<p align="center">
  <a href="https://isbandurahuman-r.github.io/BIRTHDAY/">
    <img src="https://img.shields.io/badge/VISIT-LIVE_WEBSITE-DC143C?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Visit Live Website">
  </a>
</p>

<p align="center">
  An interactive digital greeting experience featuring animated storytelling and a personalized celebration reveal.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Canvas-Particle_Animation-6C63FF" alt="Canvas Particle Animation">
  <img src="https://img.shields.io/badge/Responsive-Design-2EA44F" alt="Responsive Design">
  <a href="https://github.com/ISBANDURAHUMAN-R/BIRTHDAY/actions/workflows/ci.yml">
    <img src="https://github.com/ISBANDURAHUMAN-R/BIRTHDAY/actions/workflows/ci.yml/badge.svg" alt="CI">
  </a>
</p>

---

## ✴︎ About

BIRTHDAY is a self-contained interactive web greeting application designed as a digital celebration card. It takes users through an animated storytelling journey, progressing through multiple stages before revealing a personalized birthday celebration.

The experience combines dark-mode visuals, ambient starfield animations, glassmorphism styling, and Canvas-powered confetti effects to create an engaging browser-based celebration without requiring a backend or external frameworks.

## ❖ Key Features

- **Interactive Storytelling:** Multi-stage progression through an animated birthday experience.
- **Smooth Transitions:** Section changes with opacity fades and visual transitions.
- **Dark-Mode Design:** Atmospheric interface with a dark visual presentation.
- **Animated Starfield:** CSS keyframe animations create an ambient star background.
- **Glassmorphism Cards:** Translucent visual elements for a modern greeting interface.
- **Celebration Reveal:** Dedicated final stage for the birthday greeting.
- **Canvas Confetti:** HTML5 Canvas particle effects triggered during the celebration reveal.
- **Responsive Layout:** Adapts to different screen sizes.
- **Lightweight Architecture:** Runs entirely on the client side without a backend or external frameworks.

## ➴ System Architecture

```mermaid
flowchart TD
    A["Landing Screen"] --> B["Story Progression"]
    B --> C["Narrative Stage"]
    C --> D["Memory Timeline"]
    D --> E["Celebration Reveal"]

    F["Navigation Actions"] --> G["Stage Transition Controller"]
    G --> H["Active Stage State"]
    H --> I["DOM & CSS Transitions"]
    I --> A

    A --> J["CSS Starfield Animation"]
    E --> K["Confetti Trigger"]
    K --> L["Canvas Particle Engine"]
    L --> M["Particle Physics"]
    M --> N["Canvas Overlay Renderer"]

    E --> O["Personalized Birthday Greeting"]
```

## ➵ Quick Start

1. Clone the repository.
2. Open the project folder.
3. Start a local development server.
4. Open the local URL in your browser.
5. Follow the interactive story to reach the celebration reveal.

## ⬢ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Webpage structure and content |
| CSS3 | Styling, glassmorphism, and transitions |
| CSS Keyframes | Starfield and ambient animations |
| JavaScript ES6 | Interaction and stage transitions |
| HTML5 Canvas API | Confetti particle animation |

## ⟡ Requirements

- Modern web browser
- JavaScript enabled
- Python 3 (for the optional local development server)

## ▲ Installation

**1. Clone the repository**

```bash
git clone https://github.com/ISBANDURAHUMAN-R/BIRTHDAY.git
cd BIRTHDAY
```

**2. Start the local server**

```bash
python -m http.server 8000
```

**3. Open in your browser**

Visit:

```text
http://localhost:8000
```

Alternatively, open `index.html` directly in your browser.

## ※ Developer

**Created, Developed & Owned by Isbandu Rahuman R**

GitHub: [ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)

BIRTHDAY is an independently developed interactive digital greeting experience built around animated storytelling and browser-based celebration effects.
