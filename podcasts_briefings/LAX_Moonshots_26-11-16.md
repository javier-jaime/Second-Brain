---

title: Humanoid Robotics and Embodied AI  
date: 2026-11-16  
tags: Peter Diamandis, Dave Blundin, Brett Adcock  
---

## **Summary**

In this deep dive discussion, [Brett Adcock](https://www.linkedin.com/in/brettadcock) outlines the rapid operational and technological scaling at **Figure**, where campus robot counts now exceed human personnel with over 1,000 active humanoids on site and approximately 1,500 produced total. **Figure** is pursuing a four chapter roadmap spanning hardware functionalization, end to end neural network AI recipes, scaling data and compute, and scaling mass production. [Adcock](https://www.linkedin.com/in/brettadcock) reveals that current models such as Helix 2.5 and Helix 3 achieve zero-shot execution in unseen environments, backed by fully onboard inference for high frequency dynamic stability alongside cloud based fleet orchestration. To support intelligence scaling, **Figure** secured a \$3 billion+ infrastructure agreement with **Nscale** for 100,000 **Nvidia** GPUs coming online in 2027\. [Adcock](https://www.linkedin.com/in/brettadcock) contrasts this approach with Chinese competitors utilizing open loop motion capture scripting and **Tesla**, asserting that **Figure** is approaching a pivotal generational transition with **Figure 4**, featuring 7th generation hands that rival human dexterity and enable lights out Automated Manufacturing within 5 years. Concurrently, [Adcock](https://www.linkedin.com/in/brettadcock)'s parallel venture **Hark** is expanding rapidly through its real-time speech AI layer and proprietary hardware development aimed at establishing a new primary computing interface beyond traditional smartphones.

## **The Four Chapter Roadmap and Technological Trajectory**

The development of general-purpose Humanoid Robotics follows a structured four chapter progression designed to systematically eliminate hardware and intelligence bottlenecks.

1. Chapter 1: Hardware Foundation. Engineering high capability humanoid hardware capable of human equivalent speed, torque, range of motion, and structural affordances while lowering manufacturing unit costs.  
2. Chapter 2: The AI Recipe. Developing end to end neural networks that orchestrate full body locomanipulation across long horizons without deterministic or handwritten code.  
3. Chapter 3: Scaling Intelligence. Applying scaling laws to physical systems by increasing training data diversity and compute capacity to yield continuous performance improvements.  
4. Chapter 4: Scaling Robots. Reaching high volume Automated Manufacturing and deploying units across commercial and residential environments.

"There's roughly four stages for this humanoid race, my chapter one of this book is you have to build really good functional hardware, two is you have to be able to build an AI recipe chapter, three and four for me are scaling intelligence and scaling robots."

| Hardware & Model Generation | Control Architecture | Technical Capabilities & Milestones |
| :---- | :---- | :---- |
| **Figure 1** / Helix 1 | Hybrid neural network (upper body) and C++ controller (lower body balance) | Demonstrated single neural net control for upper body manipulation during Keurig cup coffee task; secured \$700 million in funding following proof of concept. |
| **Figure 2** / Helix 2 & 2.5 | End to end full body neural network | Shifted structure to load bearing exoskeleton architecture similar to **Archer Aviation** designs; achieved room wide zero-shot task execution in 30 unseen homes. |
| **Figure 3** / Helix 3 | End to end full body neural network with onboard inference | Deployed on live commercial logistics lines for 4 consecutive months; integrated real-time speech to speech via **Hark**, tested zero-shot prompts in Blackbox laboratory. |
| **Figure 4** / Next-Gen Models | Integrated end to end neural network optimized for self-assembly | Features 7th iteration tendon and non tendon hand designs; engineered to facilitate full lights out Robotic Manufacturing. |

[Adcock](https://www.linkedin.com/in/brettadcock) highlights that **Figure 4** represents a step function shift in capabilities.

"Figure 3 is probably the best humanoid on the market by far, but it'll make Figure 3 look like a caveman."

"I would make the argument that, a figure 4 with a glove and a human with a glove, is almost indistinguishable."

## **Embodied AI Architecture, Compute, and Infrastructure**

The shift from early Robotics Control Systems (historically 90% C++ code and 10% neural networks) to 100% end to end neural models required unifying lower body stabilization with dextrous hand manipulation. Joint trajectories across the knees, hips, feet, and fingers are trained concurrently to balance above a quarter sized foot contact patch.

Helix 2.5 demonstrated log-linear data scaling laws in Physical Robotics, showing that model loss decreases predictably as data volume increases. Helix 3 extends this capability to open-ended speech prompts and long horizon zero-shot execution without prior environment mapping.

To manage high physical dynamics, inference runs entirely onboard the robot at millisecond latencies, avoiding network bottlenecks such as 50 millisecond round trip times on 5G networks. Cloud infrastructure is reserved for fleet orchestration, agent level task assignment, maintenance routing, and speech model operations.

To meet compute requirements for training world models, **Figure** is executing significant expansion plans:

* Doubling internal compute capacity immediately.  
* Expending nine figure annual budgets on model pre-training.  
* Executing a \$3 billion+ agreement with **Nscale** for 100,000 **Nvidia** VR200 (Vera Rubin) GPUs scheduled for deployment in the second half of 2027, expanding compute capacity by over 100x.

"So for us, it's really not about these narrow peaks anymore, it's really about this broad level intelligence that we have in LLM, and then from there the robots can be fine-tuned to a spot where it's the best in surgery, or the best in logistics, or the best in you know some specialized task."

## **Market Strategy, Deployment Timelines, and Economics**

Commercial deployment and residential deployment require distinct technical and operational strategies:

* Commercial Sector: Features structured, specified tasks with stringent speed and performance standards. Mistakes carry high contractual risks.  
* Residential Sector: Demands zero-shot adaptability across diverse layouts, appliances, and open-ended prompts, though execution speed requirements are lower.

**Figure** is conducting residential evaluations across 20 to 100 active testing homes in California. The launch criteria for home release requires a self-contained, highly reliable unit capable of multihour autonomous operation without teleoperation or failure.

Commercial economics target a retail price point of \$30,000 or a consumer lease model structured between \$300 and \$500 per month (equivalent to under \$1 per hour). Maintenance and repairs will initially remain fully in-house to preserve Quality Control.

At full capacity, the primary Baku facility operates 4 production lines with an output of over 40,000 units per year, with long term facility designs aiming for 1 million units annually. [Adcock](https://www.linkedin.com/in/brettadcock) projects an ultimate global saturation potential of 20 billion humanoids, based on a commercial workforce of 3 billion to 8 billion humans and universal residential demand. Complete lights out Manufacturing, where humanoids control the machinery that fabricates subsequent robot generations, is projected within 5 years.

## **Competitive Landscape and Industry Analysis**

[Adcock](https://www.linkedin.com/in/brettadcock) evaluates competitors based on real-world generalization, neural network integrity, and hardware quality.

* Chinese Robotics Sector: Features over 150 companies, including entities like **Unitree**. Competitors frequently rely on human motion capture suits and deep mimic Reinforcement Learning to execute scripted, open loop routines (e.g., gymnastics, parades). Units often lack functional hands, carry minimal onboard compute, and depend on external backpacks or preprogrammed loops. Component supply risks led **Figure** to replace Chinese supply chain inputs following tariff rates that reached 270%, a transition reinforced by recent **FCC** import restrictions.  
* **Tesla**: Has exhibited limited visible progress in general autonomous manipulation over the past 2 to 3 years, relying primarily on teleoperated demonstrations.  
* **OpenAI**: Co-led **Figure**'s Series B funding alongside **Microsoft**, but the formal collaboration ended after **OpenAI** personnel failed to engage in on-site lab integration, creating a 10:1 to 100:1 operational progress asymmetry in favor of **Figure**.

"The work isn't really practical, the technology stack needed to get there isn't practical, and the AI stack to do it can be done by a Senior in college."

## **Hark and Native AI Interfaces**

Operating adjacent to **Figure**, [Adcock](https://www.linkedin.com/in/brettadcock)'s venture **Hark** focuses on personalized digital intelligence and voice interaction models:

* **Hark** Pro scaled to 1.2 million user signups and approximately 5 million browser sessions within 1 month of release.  
* **Hark** powers the real-time speech to speech architecture running natively on all **Figure** units without third-party model dependencies.  
* **Hark** is developing custom native AI hardware within its laboratories designed to supersede existing mobile interfaces from legacy manufacturers like **Apple**.

[Adcock](https://www.linkedin.com/in/brettadcock) notes that physical humanoids serve as a critical defense against digital agent dystopian scenarios, ensuring that future Artificial Superintelligence directs embodied robotic labor rather than human labor. **Figure** maintains a strict policy refusing Military and Defense contracts, opting exclusively for Commercial and Civilian applications.