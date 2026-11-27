---
tags:
  - ai
status: growing
---

#  Note

> AI Capabilities & Limitation for different situations, handle the AI failures, hallucinations etc. 

Together with 4D framework we have also AI Properties, each AI property has own capability and limitation.

1. **Next Token Prediction**:  refers to the fact that generative AI is writing answers word by word based on what tends to follow that. 
   - **4D connections**: Next Token Prediction is Foundation of Discernment. Knowing the output was generated tells you exactly what learning to apply.
   - **Capability zone:** tasks that resemble patterns the model has seen many times (summarizing, reformatting, explaining common concepts).
   - **Limitation zone:** novel or sparse territory, and anywhere the task requires distinguishing "true" from "sounds true."
   - **Fabrication concentrates in specificity:** names, dates, statistics, citations, URLs, quotes. The more precise a claim, the more it warrants verification.
   - **Product features** like citations, uncertainty signaling, constrained generation, and generator-verifier loops exist specifically to push this limitation further out.
   ![](../images/Pasted%20image%2020261126030457.png)
   
2. **Knowledge**: What generative AI knows comes entirely from training data and is frozen at the knowledge cutoff. Without tools, it has no access to any information after that date. 
   - **4D connection:** Knowledge unevenness is core to Delegation. Understanding where the model is well-stocked versus thin tells you when to hand off, when to supply context yourself, and when to go elsewhere.
   - **Capability zone:** topics that appeared frequently, recently (within training), and consistently in training data.
   - **Limitation zone:** rare, post-cutoff, niche, local, or contested topics.
   - **Characteristic failures:** staleness, uneven coverage, inherited bias in what counts as "default" or "normal," and inability to attribute where knowledge came from.
   - **Web search, retrieval (RAG/MCPs), and tool use** exist specifically to patch these gaps by giving the model access to information it was never trained on.
   - ![](../images/Pasted%20image%2020261126031559.png)

4. **Working Memory** is the fact that the AI model has a fixed context window that it can attend to. 
   - **4D connection:** Working Memory is what Description acts on. Knowing how the window works tells you how to structure context, when to front-load, and when to start fresh.
   - **Capability zone:** your material fits comfortably, the session is current, you're supplying relevant context.
   - **Limitation zone:** very long documents or conversations, expecting continuity across sessions, burying critical info in the middle of long input.
   - **This property has a cliff** rather than a gradient. Silent truncation is the failure mode, and you won't always be warned.
   - **The model doesn't learn from your corrections.** It only responds to what's currently in context.
   - **Memory features, compaction, projects, larger windows, and multi-agent workflows** all exist to push this cliff further out
   - ![](../images/Pasted%20image%2020261126031823.png)

4. **Steerability** means the model follows instructions via Next Token Prediction.
   - **Capability zone:** short, concrete, verifiable instructions. Format specs, length limits, explicit roles. 
   - **Limitation zone:** long chains of reasoning, abstract or ambiguous instructions, anything requiring native numerical or logical precision.
   - **Characteristic failures:** reasoning drift (small errors compound) and letter-over-spirit (the instruction was honored but the intent wasn't).
   - **System prompts, code execution, visible reasoning, and structured output modes** exist to keep your intent from diluting.
   - **When an instruction is followed literally but uselessly, restate the goal.** Repeating the instruction with more force won't close the gap.
   - **4D connection:** Steerability is what makes Description powerful and what bounds it. Understanding the gap between words and intent changes how you write prompts and where you insert checkpoints.
   - ![](../Pasted%20image%2020261126032040.png)

   

## When to reach for it
## How

## Gotchas

## Sources
