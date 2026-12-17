<div align="center">

<!-- Replace with the official logo asset when available -->
<!-- <img src="./assets/anubots-logo.svg" alt="AnuBots" width="320" /> -->

<h1>AnuBots</h1>

<h3><em>Intelligent Robots. Real World Results.</em></h3>

<p><strong>Robots that survive contact with a real building.</strong></p>

[![Website](https://img.shields.io/badge/anubots.ai-0984e3?style=for-the-badge&logoColor=white)](https://www.anubots.ai/)
[![Contact](https://img.shields.io/badge/hello@anubots.ai-00b894?style=for-the-badge&logoColor=white)](mailto:hello@anubots.ai)
[![Location](https://img.shields.io/badge/Jacksonville,_FL-6c5ce7?style=for-the-badge&logoColor=white)](#contact)

<br/>

<p>
We deploy service robots into working buildings, and we build the engineering<br/>
that keeps them there: fleet systems, telemetry, research tooling,<br/>
and simulation pipelines that make a claim measurable before it ships.
</p>

</div>

---

## About

Most robot deployments do not fail because the robot is bad. They fail because nobody mapped the building correctly, nobody trained the night shift, and nobody noticed the fleet degrading until a customer complained.

AnuBots exists to close that gap. We select the right platform for a job, install and map it on site, train the staff who will actually live with it, and then keep it running. We also run our own software and research team, which means when a deployment needs something off the shelf software cannot do, we build it rather than work around it.

AnuBots is the robotics division of **AnuVision**, a technology and systems integration company based in Jacksonville, Florida.

## What we deploy

Robots we deploy, by the job they do:

| | |
|---|---|
| **Cleaning** | Automated floor scrubbing and vacuuming for large or high-traffic spaces |
| **Material Handling** | Moving goods, parts, and carts through warehouses and back-of-house areas |
| **Hospitality** | Food and beverage running, bussing, and guest service in restaurants and hotels |
| **Wayfinding** | Greeting, directing, and guiding visitors in lobbies and public spaces |
| **Grounds** | Autonomous mowing for commercial properties |
| **Advertising** | Mobile digital signage and in-venue promotion |
| **STEM and Humanoid** | Education, research, and demonstration platforms |

Representative units from our current lineup:

| Platform | Application |
|---|---|
| **KleenBot C30** | Commercial floor cleaning |
| **DinerBot T10** | Food running and delivery |
| **ButlerBot W3** | Service and material transport |
| **S100** | Multi-purpose service deployment |

The full catalog, including specifications and demo requests, is at [anubots.ai](https://www.anubots.ai/). We also source and support platforms outside this lineup on request.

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

## Engineering

We build the systems our deployments depend on, not just the deployments.

**Robot twin pipeline.** We build three dimensional reference models of every platform we carry, sourced from manufacturer documentation, drawings and our own field photography of the units we own. The pipeline runs from a robot's own kinematic description through to an articulated rig and rendered output, so a platform can be studied, documented and demonstrated without the physical unit in the room. Twelve platforms are modelled to date, from floor scrubbers to a 22 degree of freedom humanoid.

**Fleet knowledge system.** Searchable, sourced answers about every platform we carry, assembled from manufacturer manuals and our own field experience. When a technician asks why a unit behaves a certain way, the answer cites the manual page or the field note it came from, and an unsupported guess is labelled as one.

**Applied autonomy research.** Vision and language models running on robot hardware, for units that need to interpret their surroundings and respond to people rather than follow a fixed route.

**Simulation before hardware.** Controllers are exercised in simulation before anything moves on a real robot, with the perturbations and failure criteria written down in advance.

Primarily Python, with local and cloud AI models, REST integrations, embedded Linux, and Android tooling.

## Research

We run a structured research programme on the robots we own, and we keep a written record of everything we learn, including the parts that did not work.

Current standing:

| | |
|---|---|
| Research lanes | **35** |
| Logged evaluation runs | **329** |
| Graded claims | **395** |
| Claims that passed their bar | **172** |
| **Claims that failed their bar** | **165** |

That last row is the one that matters. Thirty percent of the results in our own record are failures we wrote down, each traced back to the file and line where the evidence lives. Most organisations publish what worked. We publish what did not, because a number that has survived an attempt to disprove it is worth more than one that has only ever been asserted.

Some of what the programme has produced so far:

- A method for measuring which joint on a legged robot actually moves a limb, after finding that the joint named for the job moved the wrist 0.061 m while a differently named joint moved it 0.807 m.
- A match scoring method for validating a 3D model against a photograph, calibrated against deliberately wrong pairings rather than tuned by eye.
- A tolerance and fault detection study on a commercially available humanoid, including thermal behaviour at idle and the joint load a leg actually carries.

Research repositories are made public here as they are cleared for release.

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
