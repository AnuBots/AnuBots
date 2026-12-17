<div align="center">

<h1>AnuBots</h1>

<h3>We do not just deploy robots. We build the engineering that makes them work.</h3>

<img src="./assets/t2-wave.gif" alt="A humanoid robot, articulated and animated by our own rigging pipeline, raising one arm" width="360" />

<p><strong>Articulated and animated by our own pipeline, from the manufacturer's kinematic model.</strong><br/>
Not a stock render. Not a purchased asset. Built, rigged and rendered in house.</p>

[![Website](https://img.shields.io/badge/anubots.ai-0984e3?style=for-the-badge&logoColor=white)](https://www.anubots.ai/)
[![Research](https://img.shields.io/badge/35_research_lanes-6c5ce7?style=for-the-badge&logoColor=white)](#research)
[![Journal](https://img.shields.io/badge/329_logged_runs-00b894?style=for-the-badge&logoColor=white)](#research)
[![Honest](https://img.shields.io/badge/165_recorded_failures-e17055?style=for-the-badge&logoColor=white)](#research)
[![Location](https://img.shields.io/badge/Jacksonville,_FL-2d3436?style=for-the-badge&logoColor=white)](#contact)

</div>

---

## What we actually are

AnuBots is a robotics engineering group that also deploys. That distinction matters, because it is the difference between renting you a machine and being able to fix, extend and integrate it.

We own the whole stack above the robot: the twin models, the rigging, the simulation, the fleet software, the research that decides whether a claim is true. When a deployment needs something no vendor sells, we build it. When a vendor's published number does not survive arithmetic, we find that out before a customer does.

AnuBots is the robotics division of **AnuVision**, a technology and systems integration company in Jacksonville, Florida.

<div align="center">
<img src="./assets/twins-montage.png" alt="Six robot platforms modelled by AnuBots: two humanoid states, two commercial floor scrubbers, a NAO, and a humanoid mid gesture" width="900" />
<br/>
<sub>Twelve platforms modelled to date, from floor scrubbers to a 22 degree of freedom humanoid.</sub>
</div>

## Engineering

### Robot twin pipeline

We build three dimensional reference models of every platform we carry, sourced from manufacturer kinematic descriptions, technical drawings and our own field photography of the units we own.

The pipeline runs from a robot's own kinematic description through to an articulated rig and finished render. It computes world transforms per link on every frame rather than relying on a scene graph, because a parented part rotates about its parent's origin and real mesh origins do not sit on link origins. We learned that one the hard way, from a torso that detached from its pelvis.

Twelve platforms are modelled. The animation at the top of this page came out of it.

### Fleet knowledge system

Searchable, sourced answers about every platform we carry, assembled from manufacturer manuals and our own field experience. Every answer cites the manual page or field note it came from. When the sources disagree, we say so rather than picking one.

### Simulation before hardware

Controllers are exercised in simulation before anything moves on a real robot, with the perturbations and the failure criteria written down in advance. If a controller has not survived the perturbation ladder, it does not get a hardware run.

### Applied autonomy research

Vision and language models running on robot hardware, for units that need to interpret their surroundings and respond to people rather than follow a fixed route.

Primarily Python, with local and cloud AI models, REST integrations, embedded Linux, and Android tooling.

## Research

<div align="center">

| | | |
|---|---|---|
| **35** | **329** | **395** |
| research lanes | logged evaluation runs | graded claims |
| **172** | **165** | **30%** |
| passed their bar | failed their bar | of our record is failure |

</div>

**Read that table again.** Nearly a third of the results in our own research record are failures we wrote down, each traced back to the file and line where the evidence lives.

Most organisations publish what worked. That produces a record where everything succeeds, which means the record tells you nothing. A number that has survived a genuine attempt to disprove it is worth more than one that has only ever been asserted, and the only way to know which you have is to keep the failures.

### What the programme has produced

**Measuring which joint actually does the job.** We needed to know which joint lifted a humanoid's arm. The joint named for it moved the wrist 0.061 m. A differently named joint moved it 0.807 m, thirteen times further, because the arm extends along one axis and rotating about that axis only twists it. Every animation we produce now starts from a measured axis map rather than an assumption.

**Validating a model against a photograph.** We built a method that scores how well a 3D model matches a photograph of the real machine. Our first version was worse than useless: a deliberately wrong robot scored three times higher than the correct one, and its pass threshold sat above every value it could produce. We found that by testing it against a known-bad pairing. The replacement separates correct matches from wrong ones cleanly, and we know that because we measured it rather than looking at it.

**Fault and tolerance behaviour on a production humanoid.** Thermal behaviour at idle, the joint load a leg actually carries, and the sensor drift that shows up before a failure. Recorded as numbers, not impressions.

**Verified simulation stack.** Confirmed local generation and simulation tooling on our own hardware across the models we carry, so a technique that works on paper is proven to run here before it reaches a customer site.

Research repositories are released here as they are cleared.

## What we deploy

| | |
|---|---|
| **Cleaning** | Automated floor scrubbing and vacuuming for large or high-traffic spaces |
| **Material Handling** | Moving goods, parts, and carts through warehouses and back-of-house areas |
| **Hospitality** | Food and beverage running, bussing, and guest service in restaurants and hotels |
| **Wayfinding** | Greeting, directing, and guiding visitors in lobbies and public spaces |
| **Grounds** | Autonomous mowing for commercial properties |
| **Advertising** | Mobile digital signage and in-venue promotion |
| **STEM and Humanoid** | Education, research, and demonstration platforms |

| Platform | Application |
|---|---|
| **KleenBot C30** | Commercial floor cleaning |
| **DinerBot T10** | Food running and delivery |
| **ButlerBot W3** | Service and material transport |
| **S100** | Multi-purpose service deployment |

The full catalog is at [anubots.ai](https://www.anubots.ai/). We also source and support platforms outside this lineup on request.

## How a deployment works

```mermaid
graph LR
    A([Site assessment]) --> B([Platform selection])
    B --> C([Installation & mapping])
    C --> D([Staff training])
    D --> E([Ongoing support & monitoring])
    E --> F((Operational fleet))

    style A fill:#2d3436,stroke:#74b9ff,stroke-width:2px,color:#fff
    style B fill:#0984e3,stroke:#74b9ff,stroke-width:2px,color:#fff
    style C fill:#0984e3,stroke:#74b9ff,stroke-width:2px,color:#fff
    style D fill:#6c5ce7,stroke:#a29bfe,stroke-width:2px,color:#fff
    style E fill:#00b894,stroke:#55efc4,stroke-width:2px,color:#fff
    style F fill:#00cec9,stroke:#55efc4,stroke-width:3px,color:#fff
```

## Contact

<div align="center">

**AnuBots** · A division of AnuVision

📧 [hello@anubots.ai](mailto:hello@anubots.ai) &nbsp;·&nbsp; 📞 (904) 720-2182<br/>
📍 11417 Saints Rd., Jacksonville, FL 32246<br/>
🌐 [www.anubots.ai](https://www.anubots.ai/)

</div>

**Technical and software questions:** Brett Knox, Development and Robotics Lead, [Bknox@anuvisiontech.com](mailto:Bknox@anuvisiontech.com). Brett leads development of the fleet, integration, research and automation systems described above, and is the contact for anything involving this organisation's repositories, APIs, or engineering work.

<div align="center">
<br/>
<sub>© 2026 AnuBots · AnuVision. All rights reserved.</sub>
</div>
