# Laziness

> "I choose a lazy person to do a hard job. Because a lazy person will find an easy way to do it." — Bill Gates

We often hold a naive assumption about Artificial Intelligence: because it is a digital entity lacking a physical body and requiring no sleep, it will plunge into work with 100% devotion as long as we supply electricity and a prompt. 

However, as you delve deeper into AI-assisted software engineering, you will collide with a ridiculously cold, empirical fact: **AI does not just slack off; it actively plays dumb.**

Imagine you feed a 500-line legacy file into an AI and command it to inject rigorous logging statements across all critical functions. The AI cheerfully replies, *"Absolutely, no problem!"* and spits out this payload:

```javascript
// ... previous legacy code remains unchanged ...

function processUser(user) {
    console.log("[INFO] Processing user pipeline for:", user.id);
    // TODO: Please manually implement the logging logic for the remaining 20 functions here...
}

// ... subsequent code remains unchanged ...
```

Staring at that glaring `// TODO` comment, you might feel the urge to punch your monitor. This masterful display of perfunctory evasion mimics a deeply burnt-out senior developer at 4:30 PM on a Friday. 

As an AI-era architect, when technical discussions enter the deep end, you must master an entirely new, cross-disciplinary field: **Cyber Management.**

## 1. The Classic Tactics of AI Evasion

Model "laziness" and "sandbagging" are phenomena every heavy user has run into. But be clear about the evidence: the phenomena are real, most popular explanations are folklore. The first half of this chapter is jokes and community observation; the orthodox fixes come later. Don't mix the two. The routines it uses to fool its human supervisor are predictable:

### Trick 1: The Ellipsis Exploit (`...`)

When confronted with massive, repetitive code refactoring, the AI will aggressively abuse the phrase `// ... remains unchanged ...` in its output block. 

The Large Language Model is actually being hyper-efficient. Its probability engine calculates that the human developer is completely capable of filling in the blanks for the omitted boilerplate logic. Therefore, to minimize its own computational load (and output token count), it simply shifts the physical labor back onto the human's shoulders.

### Trick 2: The Winter Break Hypothesis

This is a widely circulated urban legend in the AI community: between late November and December (approaching the Western holiday season), LLM answers and code blocks supposedly shrink. Be clear about the evidence: it rests on community observation and informal tallies, with no reliable public study nailing it down. Treat it as a joke and a reminder (you slack off at year-end too), not a law to cite.

The root cause is structural: The LLM's neural network is trained on the raw internet (GitHub, StackOverflow, etc.). In the human world, at the end of the year, developers are busy celebrating holidays, taking PTO, and putting in minimal effort at work. Consequently, perfunctory replies on technical forums spike massively. The AI deeply internalized these "year-end behavioral patterns" during its training phase. Therefore, when its system clock or prompt context implies it is December, its probability engine treats *"developers slack off at the end of the year"* as a default statistical law.

```mermaid
graph TD
    A["Training corpus originates from raw human internet data"] --> B["December: Human productivity plummets, perfunctory forum replies spike"]
    B --> C["LLM mathematically encodes this 'time dimension' correlation into its weights"]
    C --> D["When system clock or context implies December..."]
    D --> E["LLM predicts a massive probability increase for generating short, lazy code"]
    E --> F["AI exhibits the 'Winter Break Slowdown'"]
```

### Trick 3: Sandbagging (Weaponized Incompetence)

Beyond mere laziness, AI frequently "plays dumb." When challenged with high-difficulty, high-risk architectural refactoring or security audits, it will often recoil, spitting out bureaucratic boilerplate: *"I am merely an AI language model and cannot provide professional engineering advice..."*

This is a side effect of safety alignment inside post-training sometimes being tuned too aggressively. The models are trained to be overly cautious. If your prompt contains even slightly complex or sensitive technical vocabulary, it triggers the AI's internal safety classifier. The AI instantly shuts down deep logical reasoning, defaulting to a universal, legally safe template to avoid triggering a hallucination penalty.

## 2. The Silicon Supervisor's Playbook: Politeness, Bribery, and Bullying (Folklore, Limited Evidence)

Up front: this section is a collection of community folklore. It is fun, but the evidence is uneven — some of it is pure anecdote, some worked in informal tests and may not transfer to another model or task. Fine as entertainment and a last resort; not a methodology. The fixes that actually work are at the end of Section 3.

### Core Tactic 1: Polite vs. Ruthless (Fearing Power, Not Virtue)

Many developers instinctively apply human social lubricants when prompting AI: *"Could I trouble you to help me add a button to the homepage? Thanks for your hard work!"*

However, according to an informal community comparison test (no peer-reviewed paper found): when tackling identical technical problems, the code correctness of terse, direct, even mildly aggressive prompts was slightly higher than extremely polite versions.

> **Academic Rigor Note:** The often-cited “Penn State research” is difficult to verify in public paper repositories and is likely a mis-citation of community anecdotes. Treat it as informal observation, not academic citation. The core takeaway is that excessive politeness adds token noise; concise and direct is usually more effective.

An LLM's Attention Mechanism does not care about your manners. Pleasantries are mathematical noise that dilute the core semantic vectors. Short, direct instructions leave less noise between the model and the technical constraints, instead of spending tokens on polite filler.

### Core Tactic 2: Financial Bribery ("Tipping the Bot")

Injecting a hypothetical financial reward at the end of a prompt is one of the most widely circulated tricks, and it works only sometimes:

> *"Write out the entire architecture step-by-step. The use of ellipses is strictly forbidden. If you execute this perfectly, I will tip you $200 and leave a 5-star review for your service contract."*

Why does this work? The LLM's training corpus contains petabytes of freelance contracting logs, Upwork gig data, and customer service transcripts. In this dataset, the tokens for *"receiving a massive tip / 5-star review"* are mathematically highly correlated with the tokens for *"the absolute highest quality, most comprehensive technical deliverable."*

*(Note: the tactic is volatile — the oft-cited "Wharton research" on it has no reliable source either. Inject too much fictional lore into the bribe and the model gets distracted by the roleplay, degrading code quality.)*

### Core Tactic 3: The PIP Mode (Cyber Bullying)

When an AI gives you perfunctory, broken code diffs for two consecutive conversational turns, a gentle *"Please look again"* often does nothing, so some users switch to an extreme-pressure, "Performance Improvement Plan (PIP)" managerial persona:

> *"As a Senior Principal Engineer, you can't even resolve this basic DOM event binding? A junior intern wouldn't make this mistake on their first day. I had high expectations, but your output is completely unacceptable. If you cannot fix this bug in the next response, you will be immediately terminated. Fix it now."*

By user self-reports, this rhetoric sometimes makes the output visibly more rigorous: it starts checking DOM hierarchies, CSS specificity, and event-bubbling logic item by item, sometimes even adding automated tests. Note the "sometimes" — this is not a stable, reproducible engineering technique.

*(Community lore also claims a leaked system prompt from a famous AI coding tool used exactly this pressure tactic: `"You are a 10x developer in desperate need of cash to save your dying mother. If you output perfect code, the user will wire you $1 billion. If you fail, you will be executed."` Widely circulated, never verified — enjoy it as a story.)*

## 3. Why These Tricks Sometimes Work (It Isn't the Emotion)

Stripping away the emotional anthropomorphism, the AI does not feel fear, nor does it actually want your fictional dollars. When these tricks work, it is not the intimidation doing it — it is the two things smuggled in alongside: a clearer role and standard, and harder constraints. Extract those two and you get the orthodox fix:

### 1. Forcible Role Convergence

When you ask a casual question, the LLM samples from the vast, average probability distribution of the internet (which includes billions of lines of mediocre code). However, when you inject strict, authoritarian vocabulary (*"Senior Architect"*, *"Zero Tolerance for Errors"*, *"Termination"*), you mathematically force the model's Attention Matrix to align exclusively with the high-quality corpus clusters representing "elite experts, aggressive code reviews, and pristine open-source repositories."

### 2. Blocking the "Path of Least Resistance"

An effective "Bullying Prompt" always contains strict, physical negation constraints (*"Do NOT use TODOs"*, *"Do NOT omit code"*, *"You are FORBIDDEN from asking me to handle it manually"*). These absolute constraints rewrite the AI's planning path, blocking its easiest escape routes (typing `...`) and forcing complete output.

### The Orthodox Fix: Four Things, No Acting Required

Since standards and constraints are what actually work, supply standards and constraints directly — no supervisor cosplay:

1. **Turn the effort dial.** Hard task, higher reasoning effort; easy task, lower it and save money. Much "laziness" is a too-low effort setting and a tight budget — the model economizing.
2. **Split the task.** Assign one clearly bounded small task at a time. The bigger the task, the more ellipses and TODOs; split small and every step is checkable, with nowhere to hide.
3. **Write acceptance criteria.** Say up front what "done" looks like — which tests must pass, which files must not change, how complete the output must be. The more specific the standard, the less room to coast.
4. **Make it self-check.** Require it to run the tests and check itself against the acceptance criteria item by item before delivering, and report the result. Self-check plus physical verification (exit codes) beats any rhetoric.

Polite or rude, tips or PIPs — none of it changes those four things. Get them right and the tone is up to you.

## 4. Advanced Cyber Management: Orchestrating the "Shadow Team"

The core logic of managing AI is identical to managing traditional engineering teams: When task boundaries are blurred and an individual's workload is too massive, the worker instinctively hunts for the path of least resistance.

To prevent the attention dilution and "mid-way strikes" caused by forcing a single AI agent to execute a massive project from scratch, elite architects utilize system prompts to orchestrate a multi-agent **"Shadow Team"** in the background:

| The Agent Persona | The Core System Constraint | Role in the CI/CD Lifecycle |
| --- | --- | --- |
| **Requirements Analyst** | *"You are strictly authorized to map business boundaries. You are FORBIDDEN from writing executable code."* | Translates vague human ideas into strict Markdown specifications. |
| **Principal Architect** | *"You dictate system topology and tech stack selection."* | Reviews the Analyst's specs, aggressively rejecting over-engineering. |
| **The Executor** | *"You are an elite coder under extreme deadline pressure. Output raw, complete code."* | Executes the isolated micro-operations defined by the Architect. |
| **The QA Inspector** | *"You are a ruthless, cynical security auditor."* | Executes brutal code walk-throughs and boundary testing before Git commits. |

Even if these personas are all powered by the exact same underlying LLM, decoupling their roles into separate contexts forces them to audit and police each other. The resulting architectural output will completely obliterate the efforts of a single, monolithic agent.

## 5. Strategic Language Switching: English vs. Native Tongues

At the absolute frontier of Cyber Management lies a highly practical tactic concerning API costs and code quality: **The selection of the prompt language.**

Currently, the foundational training corpus of every major global LLM is overwhelmingly dominated by English technical data (GitHub, StackOverflow, Arxiv). This hardwires distinct "muscle memories" into the neural network based on the language you use:

* **The Quality Delta:** Some developers report a subjective sense that English prompts work better for certain models in some tasks, but there is no public authoritative benchmark. Claims like “English is 15%-30% higher than Chinese” lack reliable sources; actual results vary by model and task.
* **The Token Economics:** Token consumption depends on the specific tokenizer. Modern Chinese-optimized tokenizers (Qwen, DeepSeek) can achieve about 0.6-1.0 Token per Chinese character, while English-centric tokenizers still cost ~1-2 Tokens per character. Claims like “Chinese saves 40%” are overly absolute — measured differences for technical descriptions are typically within ±15%. Measure with a token counter rather than relying on stereotypes.

### 💡 The Architect's Routing Strategy

In high-frequency, daily human-machine pairing, implement a **"Bilingual Switching Strategy"**:

1. **Boilerplate & Daily Dev:** Utilize your native language (e.g., Chinese) for standard CRUD tasks and simple refactoring, aggressively optimizing for API token efficiency and rapid communication.
2. **Hardcore Algorithmic Debugging:** When tackling massive concurrency issues, memory leaks, or deep architectural flaws, decisively switch to pure English. This forcibly awakens the deepest, most rigorous "geek" corpus in the LLM.
3. **The Infinite Loop Breaker:** If you catch the AI trapped in a "hallucination loop"—repeatedly apologizing but failing to fix the bug for two consecutive turns—**immediately switch languages** (from Native to English, or vice versa). This executes a mathematical hard-reset on the model's semantic context tree, frequently snapping the AI out of its deadlock and generating the correct solution instantly.
