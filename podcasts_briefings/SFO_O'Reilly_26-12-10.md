---

title: AI Agent Architecture  
date: 2026-12-10  
tags: Vicki Reyzelman, Jay Alammar, Maarten Grootendorst

---

## **Summary**

[Jay Alammar](https://ca.linkedin.com/in/jalammar) from **Cohere** and [Maarten Grootendorst](https://nl.linkedin.com/in/mgrootendorst) from **Google DeepMind** detailed the architectural shift from language models that talk to autonomous agents that execute actions on the source podcast interview. They emphasized establishing visual intuition prior to presenting complex math or code, noting that 50% of the human brain processes visual information. Context Engineering serves as the primary control lever for Developers because model parameters remain static after training cutoffs. Models manage short term multiturn history and long term memory across sessions using explicit tool calls. Tool execution relies on language models outputting text tokens that an external agent harness intercepts and runs outside the model. To handle non-deterministic outputs, Developers must implement targeted evaluation sets and distinguish between Pass@k for general capability and Pass^k for strict operational reliability across multiple runs.

## **Collaboration History and Educational Philosophy**

The authors established their technical collaboration 4 years ago after [Jay Alammar](https://ca.linkedin.com/in/jalammar) interviewed [Maarten Grootendorst](https://nl.linkedin.com/in/mgrootendorst) on a **YouTube** podcast about BERTopic, an open source library for topic modeling using language models to analyze large data sets. Before publishing 2 books with **O'Reilly**, the pair stress-tested concepts through public courses and blog posts. Across their years of co-authoring, they met in person only 2 times in Europe for breakfast and coffee, conducting the rest of their work asynchronously across different time zones.

Their educational methodology prioritizes conceptual intuition over intimidating mathematical formulas. The authors design technical material to make the first 30% accessible to a broad audience before introducing advanced technical details, formulas, or code. Visual diagrams establish identities for models, tools, and matrices, leveraging the roughly 50% of the human brain dedicated to visual processing to build learner confidence.

## **From Language Models to Autonomous Agents**

The evolution from standard Large Language Models (LLMs) to AI agents represents a fundamental shift from words to actions. While a standalone language model operates as a text generating component within a system, an agent embeds that model inside a broader, complex software architecture.

In an agentic configuration, the central language model stops merely generating conversational text and begins evaluating environments, operating within code sandboxes, utilizing tools, and executing task workflows. Despite this operational shift, the language model remains the central reasoning engine of the entire agent system.

## **Context Engineering and Memory Systems**

Context Engineering provides the primary mechanism for Developers to control model outputs without undertaking expensive retraining processes. Because internal model parameters are fixed at training cutoff dates, real-world applications rely on the context window to supply real-time information, system prompts, and operational boundaries. Retrieval Augmented Generation (RAG) grounds model responses on internal enterprise databases or web search tools to eliminate hallucinations.

Memory Management within agent architectures operates across two distinct scope levels:

1. Multiturn conversation memory maintains dialogue continuity by feeding the complete interaction history back into the context window, allowing the model to reference statements made 5 turns prior.  
2. Cross-conversation long term memory utilizes specialized tools that empower the model to write and retrieve persistent records across separate user sessions.

## **Tool Execution Mechanics**

Language models do not execute code or tools directly. Instead, tool usage relies on text token generation interpreted by an external software system.

1. Tool Definition: Developers define the tool function, such as a multiply operation, and write clear documentation outlining its parameters and operational limits.  
2. Selection Token Generation: The language model analyzes the request and outputs text tokens specifying the intended tool name and arguments.  
3. Harness Interception: An external software harness detects the generated tool call tokens and executes the actual function outside the model environment.  
4. Context Feedback: The harness captures the execution output or error signals and passes the results back into the model context window so the model can generate a final response.

## **Evaluation Metrics and Reliability Engineering**

Because language models rely on probability distributions, running the exact same prompt 3 or 4 times can yield different outputs. Developers must construct custom evaluation sets (Evals), such as 10 domain-specific test prompts with known correct answers, to evaluate performance beyond non-deterministic luck.

| Metric | Evaluation Focus | Benchmark Requirement |
| :---- | :---- | :---- |
| Pass@k | General Capability | Measures whether an agent succeeds at least 1 time across K test runs |
| Pass^k | System Reliability | Measures whether an agent succeeds across all K test runs consistently |

To validate free form textual outputs where deterministic unit tests are unavailable, systems must implement internal self-verification steps or employ a separate, larger language model to act as an evaluation judge. The authors advise Engineers to master core fundamentals and publish their ongoing findings on platforms like **LinkedIn** to adapt effectively to rapidly changing technical tools.