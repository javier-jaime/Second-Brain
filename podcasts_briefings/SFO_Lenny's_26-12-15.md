---

title: Gemini Post-Training Breakthroughs  
date: 2026-12-15  
tags: Lenny Rachitsky, Melvin Johnson  
---

## **Summary**

The rapid turnaround of the **Google** Gemini model lineup stems from an intentional operational shift back to fast post-training iteration cycles combined with a structural reprioritization of model taste, judgment, and user behavior over minor capability benchmarks. Following a period of slower release cadences across Gemini 2.5 and 3.0, the post-training team initiated a rapid succession of practice iterations including 3.6, 3.7, and 3.8 to regain momentum. This fast cadence prepared the infrastructure for the Gemini 4 generation, which encompasses Argon, Carbon, Hydrogen, and Neon. By willing to trade 2% capability performance gains to achieve significantly better behavior, snappiness, and user feel, **Google** mapped subjective User Experience (UX) into objective hill-climbing metrics. This methodology relied on feedback loops from 100,000 internal Engineers, real-time social media critique analysis, and rigorous Reinforcement Learning workflows. These efforts reduced hallucination rates from double digits down to lower single digits, resolved coding overscoping, established specialized design data loops, and demonstrated how agile post-training execution paired with world-class infrastructure can deliver Frontier Intelligence.

## **Cadence Acceleration and Model Lineup**

The inflection in **Google** Gemini development was driven by recognizing that slow post-training release cadences were ineffective for organizational momentum. After a period of minimal releases between Gemini 2.5, 3.0, and 3.1, the post-training team intentionally put the foot on the gas pedal. They executed a blitz of rapid iterations through versions 3.6, 3.7, and 3.8. This rapid shipping cycle served as a practice round to refine post-training recipes, benchmark evaluations, and data pipelines in advance of receiving the massive Gemini 4 pre-training checkpoint.

The resulting Gemini 4 model family was deployed in rapid succession, with individual model iterations completing within 2 to 3 weeks of each other:

* Argon: The initial frontier model offering a generational capability leap over 3.1 Pro.  
* Carbon: An advanced frontier model pushing capability boundaries further for hard tasks.  
* Hydrogen: A fast, low cost near-frontier model designed for efficiency.  
* Neon: A fast, low cost model engineered to deliver Carbon level Frontier Intelligence paired with high responsiveness, snappiness, and refined user behavior.

External evaluation of Neon reflected this shift. Industry figures noted the generational leap, with Elon Musk stating, "Neon seems to be a banger." Similarly, Developer commentary shifted, with prominent creator [Theo](https://www.linkedin.com/in/t3gg) writing, "I am so sorry Google, I did not recognize your game."

## **Quantifying Taste, Judgment, and User Behavior**

A foundational element of recent model improvements was converting subjective terms like taste, judgment, and feel into objective, hill-climbing metrics. The post-training team deliberately prioritized behavioral metrics over traditional qualitative capability benchmarks on internal leaderboards, choosing to lose 2% in raw benchmark gains if it meant producing a significantly nicer user experience.

To systematically map subjective user feel into training metrics, the team established two primary feedback mechanisms:

1. Dogfooding at Scale: Leveraging 100,000 internal **Google** employees who utilize the models daily for Software Engineering and knowledge work to capture sophisticated usage patterns and live experiment data.  
2. Direct Social Listening: Actively engaging with external power users and critics on social platforms like **X** and **Twitter**. [Melvin Johnson](https://www.linkedin.com/in/melvinjosej) personally analyzed full video critiques from harsh reviewers to identify failure modes, utilizing AI agents to scrape, extract, categorize, and map external user pain points into tier 1 internal evaluation harnesses.  
   "I want to know what's wrong, and I want to understand what users are feeling."

This focus yielded targeted behavioral corrections across key dimensions:

* Hallucination Reduction: Hallucination rates were driven down from double digit percentages to lower single digits, with an ongoing effort to approach 0%.  
* Overscoping Calibration: In Software Development and agentic workflows, post-training targeted the middle ground between being overly surgical and overscoping tasks, ensuring models complete tasks autonomously without introducing unrequested context drift or unnecessary clarification prompts.

## **Post-Training Architecture and Reinforcement Learning**

Post-training converts a raw pre-trained language model, which functions as a massive compression of web knowledge optimizing for next-token prediction, into an aligned, well rounded, and useful assistant.

| Training Stage | Core Input / Mechanism | Primary Objective |
| :---- | :---- | :---- |
| Pre-Training | Web text, video tokens, massive data compression | Compress world knowledge into model parameters via next token prediction |
| Supervised Fine-Tuning (SFT) | Prompts paired with golden completions | Transition raw LLM to sample high quality, diverse post-training completions |
| Reinforcement Learning (RL) | Multiple prompt rollouts evaluated by reward functions | Optimize model parameters based on multitiered reward signals |

During the RL stage, the system generates multiple rollouts for a given prompt from the SFT checkpoint. Reward models grade these outputs on a numerical scale approaching 1.0. The reward functions are structured in gated hierarchies, evaluating correctness first, followed by sequential checks for readability, overscoping control, and hallucination mitigation. A standard post-training run for an iteration can be completed in a matter of a couple of weeks depending on overall model parameters and target ambitions.

## **Design Workflows, Integration, and Agent Swarms**

To expand model capability into domain-specific taste such as visual and product design, **Google** mobilized internal UX Researchers and UX Designers. This group was granted high token limits to push models to their extremes across design challenges like slide generation and website creation.

The post-training team captures both the golden artifacts produced by Designers and the step by step edit trajectories used to correct initial model mistakes. These trajectories are converted into training data and reward signals, penalizing common generative design flaws like monochrome palettes while rewarding proper layout choices. Checkpoints are iteratively re-trained and provided back to Designers within 2 days to a week. To overcome the standard tendency of next token predictors to generate average design slop, models are trained to support both standard modes and high ceiling creative modes without overtraining on any single aesthetic style.

Product integration has focused on minimizing friction between models and Developer interfaces, notably through Antigravity, which has emerged as the primary surface choice for coding and agentic tasks. Internally, **Google** operationalizes agent swarms for tasks ranging from automated repository bug hunting to structured multiagent setups containing dedicated chief of staff, planner, and critique agents.

## **Frontier Tasks, Safety Infrastructure, and Career Insights**

As digital tasks mature, the frontier of post-training is expanding into physical world tasks, including chip design, robotics, material design, and physical lab experiment rollouts. While the quality gap between open weights and closed weights models is currently at its widest point, open models are expected to advance, with **Google** maintaining its commitment to the Gemma model family alongside community safety mitigations.

Regarding safety and alignment, **Google** relies on its 28 year infrastructure history since 1998, utilizing world-class sandboxing to ensure powerful models cannot break out of execution environments. On AGI definitions, [Melvin](https://www.linkedin.com/in/melvinjosej) noted that previous milestones, such as autonomous end to end Software Engineering, have essentially been achieved today, continuously shifting the goalposts of General Intelligence.

Reflecting on his 11 year career at **Google**, which began at level 3 as a Software Engineer working alongside [Jeff Dean](https://www.linkedin.com/in/jeff-dean-8b212555) on **Google** Translate, [Melvin](https://www.linkedin.com/in/melvinjosej) highlighted the importance of focusing on impactful work over career ladder mechanics. Early in his tenure, promotion committees questioned his alignment between Software Engineering and Research Scientist tracks due to paper publications. Maintaining focus on core impact proved successful. Working with [Jeff Dean](https://www.linkedin.com/in/jeff-dean-8b212555), who famously rewrote translation index code to make it 10x faster, reinforced a culture of 10x thinking. [Melvin](https://www.linkedin.com/in/melvinjosej) also shared a foundational quote from his grandfather:

"Education is that which remains after everything you've learned has been forgotten."