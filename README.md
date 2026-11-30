## About the Project

<p align="center">

<a href="https://github.com/ISBANDURAHUMAN-R/BIRTHDAY/actions/workflows/ci.yml"><img src="https://github.com/ISBANDURAHUMAN-R/BIRTHDAY/actions/workflows/ci.yml/badge.svg" alt="CI"></a>   <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>   <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5">   <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white" alt="CSS3">   <img src="https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript ES6">

✴︎ About

*Provide a concise project description.*

▣ Project Structure

```text
*No explicit structure section.*
```

❖ Key Features

*List features here.*

➵ Quick Start

*Fast start instructions.*

⬢ Technologies Used

*List tech.*

➴ System Architecture

```mermaid
graph TD
    subgraph UIProgression ["Multi-Stage Flow"]
        Start["Landing\nScreen\n&<br/>Ambient\nStars"] --> Step1["Stage\n1:<br/>Narrati\nve\nJourney"]
        Step1 --> Step2["Stage\n2:<br/>Memory\nTimelin\ne"]
        Step2 --> Reveal["Celebration<br/>Revea\n\nl Stage"]
    end

    subgraph AnimationFX ["Visual & Canvas FX"]
        Start --> Starfield["CSS3\nKeyframe<br/>Am\nbient\nStars"]
        Reveal --> TriggerConfetti["Confetti\nTrigger<br/\n>Event"]
        TriggerConfetti --> ConfettiEngine["HTML5\nCanvas<br/>Par\nticle\nEmitter<br/>Gra\nvity &\nDrag"]
        ConfettiEngine --> CanvasOverlay["Canvas\nOverlay<br/>R\nenderer\nPass"]
    end

    subgraph StateMachine ["Transition\nControlle\nr"]
        NavButton["Next\n/\nAdvance<br/>Actions\n"] --> TransitionState["Active\nStage<br/>Tra\nnsitioner\n"]
        TransitionState --> DOMMutation["CSS\nSwapping\n&<br/>Opacit\ny Fades"]
        DOMMutation --> UIProgression
    end
```

```mermaid
flowchart LR
    Open["Open\nindex.html<br/>\nin\nBrowser"] --> Landing["Render\nStarfield<br/\n>Landing\nScreen"]
    Landing --> Advance["Click\nNext\nto<br/>Advance\nStages"]
    Advance --> Confetti["Trigger\nCanvas<br/>C\nonfetti\nBurst"]
    Confetti --> Greet["Display\nFinal<br/>Ce\nlebration\nCard"]
```

```mermaid
graph TD
    subgraph UIProgression ["Multi-Stage Flow"]
        Start["Landing Screen\n&<br/>Ambient Stars"] --> Step1["Stage\n1:<br/>Narrative\nJourney"]
        Step1 --> Step2["Stage 2:<br/>Memory\nTimeline"]
        Step2 --> Reveal["Celebration<br/>Revea\nl Stage"]
    end

    subgraph AnimationFX ["Visual & Canvas FX"]
        Start --> Starfield["CSS3\nKeyframe<br/>Ambient\nStars"]
        Reveal --> TriggerConfetti["Confetti\nTrigger<br/>Event"]
        TriggerConfetti --> ConfettiEngine["HTML5\nCanvas<br/>Particle\nEmitter<br/>Gravity &\nDrag"]
        ConfettiEngine --> CanvasOverlay["Canvas\nOverlay<br/>Renderer\nPass"]
    end

    subgraph StateMachine ["Transition\nController"]
        NavButton["Next /\nAdvance<br/>Actions"] --> TransitionState["Active\nStage<br/>Transitioner\n"]
        TransitionState --> DOMMutation["CSS Swapping\n&<br/>Opacity Fades"]
        DOMMutation --> UIProgression
    end
```

```mermaid
flowchart LR
    Open["Open\nindex.html<br/>in\nBrowser"] --> Landing["Render\nStarfield<br/>Landing\nScreen"]
    Landing --> Advance["Click Next\nto<br/>Advance Stages"]
    Advance --> Confetti["Trigger\nCanvas<br/>Confetti\nBurst"]
    Confetti --> Greet["Display\nFinal<br/>Celebration\nCard"]
```

⟡ Requirements

*Specify requirements.*

▲ Installation

*Installation steps.*

※ Developer

**Isbandu Rahuman R.**

## About The Project

This repository hosts a self-contained interactive web greeting application built with modern front-end styling. Designed as a digital greeting card, it guides the user through an animated storytelling progression leading to a celebration reveal and personalized greeting.

## System Architecture

```mermaid
graph TD
    subgraph UIProgression ["Multi-Stage Flow"]
        Start["Landing Screen &<br/>Ambient Stars"] --> Step1["Stage 1:<br/>Narrative Journey"]
        Step1 --> Step2["Stage 2:<br/>Memory Timeline"]
        Step2 --> Reveal["Celebration<br/>Reveal Stage"]
    end

    subgraph AnimationFX ["Visual & Canvas FX"]
        Start --> Starfield["CSS3 Keyframe<br/>Ambient Stars"]
        Reveal --> TriggerConfetti["Confetti Trigger<br/>Event"]
        TriggerConfetti --> ConfettiEngine["HTML5 Canvas<br/>Particle Emitter<br/>Gravity & Drag"]
        ConfettiEngine --> CanvasOverlay["Canvas Overlay<br/>Renderer Pass"]
    end

    subgraph StateMachine ["Transition Controller"]
        NavButton["Next / Advance<br/>Actions"] --> TransitionState["Active Stage<br/>Transitioner"]
        TransitionState --> DOMMutation["CSS Swapping &<br/>Opacity Fades"]
        DOMMutation --> UIProgression
    end
```

## Workflow / Execution Flow

```mermaid
flowchart LR
    Open["Open index.html<br/>in Browser"] --> Landing["Render Starfield<br/>Landing Screen"]
    Landing --> Advance["Click Next to<br/>Advance Stages"]
    Advance --> Confetti["Trigger Canvas<br/>Confetti Burst"]
    Confetti --> Greet["Display Final<br/>Celebration Card"]
```

## Setup

```bash
git clone https://github.com/ISBANDURAHUMAN-R/BIRTHDAY.git
cd BIRTHDAY
```

## Usage

```bash

## Open Index.Html Directly Or Serve Locally

python -m http.server 8000
```

Open `http://localhost:8000` in your web browser.

## Testing

The CI workflow verifies that `index.html` and `style.css` are present. No automated unit test suite is configured; verify animations and stage transitions manually in a browser.

## Future Improvements

- Optional background music toggle using the Web Audio API.
- URL query parameter customization for recipient name and greeting message.
- Replayable confetti bursts and shareable snapshot export.

## Contribution

Contributions are welcome. Fork the repository, create a feature branch, commit your changes, and open a pull request.

## License

This project is licensed under the [MIT License](LICENSE).

## Developer / Credits

Developer: Isbandu Rahuman R.  
GitHub: https://github.com/ISBANDURAHUMAN-R

