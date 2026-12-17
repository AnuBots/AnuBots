<div align="center">

<h1>AnuBots</h1>

<h3>We do not just deploy robots.<br/>We build the engineering that makes them work.</h3>

<img src="./assets/t2-wave.gif" alt="A humanoid robot raising one arm, articulated and animated by our own pipeline" width="340" />

<p><strong>Articulated, rigged and rendered in house, from the manufacturer's kinematic model.</strong><br/>
Not a stock render. Not a purchased asset. Written, measured and debugged by us.</p>

[![Website](https://img.shields.io/badge/anubots.ai-0984e3?style=for-the-badge&logoColor=white)](https://www.anubots.ai/)
[![Twin pipeline](https://img.shields.io/badge/12_platforms_modelled-0984e3?style=for-the-badge&logoColor=white)](#engineering)
[![Research lanes](https://img.shields.io/badge/35_research_lanes-6c5ce7?style=for-the-badge&logoColor=white)](#research)
[![Logged runs](https://img.shields.io/badge/329_logged_runs-00b894?style=for-the-badge&logoColor=white)](#research)
[![Failures](https://img.shields.io/badge/165_recorded_failures-e17055?style=for-the-badge&logoColor=white)](#research)
[![Jacksonville](https://img.shields.io/badge/Jacksonville,_FL-2d3436?style=for-the-badge&logoColor=white)](#contact)

</div>

---

<div align="center">

### Modelled in house. From commercial floor scrubbers to a 22 degree of freedom humanoid.

<img src="./assets/twins-montage.png" alt="Robot platforms modelled by AnuBots: humanoids, commercial floor scrubbers and a NAO" width="880" />

</div>

## What we actually are

AnuBots is a robotics engineering group that also deploys. That distinction is the whole point, because it is the difference between renting you a machine and being able to fix, extend and integrate it.

We own the entire stack above the robot: the twin models, the rigging, the simulation, the fleet software, and the research that decides whether a claim is true before a customer hears it. When a deployment needs something no vendor sells, we build it. When a published number does not survive arithmetic, we find that out on our own time rather than on yours.

AnuBots is the robotics division of **AnuVision**, a technology and systems integration company in Jacksonville, Florida.

## Engineering

### Robot twin pipeline

We model every platform we carry in three dimensions, sourced from manufacturer kinematic descriptions, technical drawings, and our own field photography of the units we own.

The pipeline runs from a robot's own kinematic description through to an articulated rig and a finished render. It computes world transforms per link on every frame rather than leaning on a scene graph, because a parented part rotates about its parent's origin and real mesh origins do not sit on link origins. We learned that from a torso that detached from its pelvis, and we found the fix by measuring which joint actually moved the limb rather than trusting its name.

<div align="center">
<img src="./assets/exploded-panel.png" alt="Exploded engineering views of two commercial floor scrubbers with every part labelled" width="900" />
<br/>
<sub>Exploded assemblies. Every part named, every subsystem separable, generated from our own models.</sub>
</div>

### Simulation before hardware

Controllers are exercised in simulation before anything moves on a real robot, with the perturbation ladder and the failure criteria written down in advance. A controller that has not survived simulation does not get a hardware run. We would rather find the problem in a scene file than next to a customer's customers.

### Fleet knowledge system

Searchable, sourced answers about every platform we carry, assembled from manufacturer manuals and our own field notes. Every answer cites the page or the note it came from. When two sources disagree, we say so instead of quietly picking one.

### Applied autonomy research

Vision and language models running on robot hardware, for units that need to read their surroundings and respond to people rather than repeat a fixed route.

Primarily Python, with local and cloud AI models, REST integrations, embedded Linux and Android tooling.

## Research

<div align="center">

| | | |
|---|---|---|
| **35** | **329** | **395** |
| research lanes | logged evaluation runs | graded claims |
| **172** | **165** | **30%** |
| passed their bar | failed their bar | **of our record is failure** |

</div>

**Read that table again.** Nearly a third of the results in our own research record are failures we wrote down, each traced back to the file and line where the evidence lives.

Most organisations publish what worked. That produces a record in which everything succeeds, which means the record tells you nothing. A number that has survived a genuine attempt to disprove it is worth more than one that has only ever been asserted, and the only way to know which one you are holding is to keep the failures.

### What the programme has produced

**Measuring which joint actually does the job.** We needed to know which joint lifted a humanoid's arm, so we stopped guessing and measured it. The joint named for the job moved the wrist **0.061 m**. A differently named joint moved it **0.807 m**, thirteen times further, because the arm extends along one axis and rotating about that axis merely twists it. Every animation we produce now starts from a measured axis map.

**Validating a model against a photograph.** We built a method that scores how faithfully a 3D model matches a photograph of the real machine. Our first version was worse than useless: a deliberately wrong robot scored **three times higher** than the correct one, and its pass threshold sat above every value it could ever produce. Nothing could pass it and it ranked wrong above right. We found that by testing it against a known-bad pairing, not by looking at it. The replacement separates correct matches from wrong ones cleanly, and we know that because we measured the separation rather than trusting the picture.

**Fault and tolerance behaviour on a production humanoid.** Thermal behaviour at idle, the joint load a leg genuinely carries, and the sensor drift that appears long before a failure does. Recorded as numbers.

**Power draw on a legged platform.** Measured mean joint rate and torque across the leg chain, so a runtime claim can be checked against physics instead of a datasheet.

**Verified local toolchain.** Confirmed model generation and simulation across the platforms we carry, on our own hardware, so a technique proven on paper is proven to run here before it goes anywhere near a customer site.

Research repositories are released here as they are cleared.

## Projects

<div align="center">

| Project | What it is |
|---|---|
| **Robot twin pipeline** | Twelve platforms modelled, rigged and rendered from their own kinematic descriptions. The animation above came out of this. |
| **BoosterStudio** | A no-code behaviour editor for the Booster K1 humanoid: compose behaviour, preview it in simulation, then run it on hardware behind safety gates. |
| **Research lane system** | Thirty five lanes of structured investigation with an evidence database behind them, a queryable record of what passed, what failed, and why. |
| **Fleet knowledge system** | Sourced, searchable answers about every platform we carry, built from vendor documentation and our own field experience. |
| **Field capture tooling** | Phone first capture and documentation for service work in buildings with no usable network, built to survive a lost connection without losing a record. |
| **Quoting and design engine** | Turns a requirement into a scoped, priced design, with the arithmetic kept in deterministic code and the model kept away from the number. |
| **Division management platform** | The internal system running research tracking, inventory, scheduling and debugging across the robotics division. |

</div>

## In the field

<div align="center">
<img src="./assets/scenes-row.png" alt="Robots placed in a school hallway, a school cafeteria, a car dealership showroom and an office lobby" width="880" />
<br/>
<sub>Deployment visualisation. The robots are the manufacturer's own product imagery, placed unchanged; the environments are ours.</sub>
</div>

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
