# Evals: How Do You Know the Agent Actually Got Better?

> "Measure, and then you know length; weigh, and then you know weight." — *Mencius*

The previous chapters were all about getting AI to do the work: how to write prompts, how to manage context, how to write a project constitution, how to divide work among multiple agents, how to control costs.

This chapter is about something else: how to prove it is doing the work better.

It sounds like an academic question, but you run into it every day. A new model is out — should you switch? You added a rule to the constitution — did things get better, or just more verbose? You raised the effort setting by one notch — is the extra money worth it? You changed harnesses — did the quality of the same instruction go up or down?

If the answer to these questions is "it feels smarter," you do not have an answer. Feelings get dragged around by the most recent success or failure, and they are easily fooled by how fluent a reply sounds — and making things sound right is exactly what AI is best at. Evals replace "feelings" with a ledger: a fixed set of tasks, a fixed way of checking them, rerun after every change, judged by pass rate, time, and cost.

## Why Judging by Feel Is Not Judging at All

Consider three everyday scenes.

Scene one: switching models. You move your main model to the new generation, run two tasks, both go smoothly, and you declare it "clearly stronger." But those two tasks happened to be the kind it is good at. The kind it is bad at — say, a refactor spanning a dozen files — you have not tried yet. When it falls over on a real project two weeks later, you will have forgotten that the model switch might be the cause.

Scene two: editing the constitution. You add a rule, "run the tests before changing code," and for the next week nothing breaks a test. You credit the rule — but that week's tasks were easy to begin with. Whether the rule helps, nobody knows. The context it occupies, though, is very real.

Scene three: tuning effort. You raise the reasoning setting; replies get longer, the thinking looks more thorough, and the bill goes up. Did quality go up? Is the improvement worth the price? Without a comparison, both questions can only be guessed at.

What these scenes have in common: the variables keep changing — model, prompt, constitution, harness, effort level — while your only measuring instrument is memory and impression. In engineering we have long known how to deal with this situation: write tests. Evals are tests written for an agent, except the thing under test is not a function but the whole combination of "model + harness + prompt + constitution."

## How to Read Public Benchmarks Without Being Led by the Score

Mention evals and most people think first of public benchmarks and leaderboards. Benchmarks are useful, but read them wrong and they are worse than not reading them at all.

Some background first: SWE-bench Verified was once the representative benchmark for code-fixing ability. By the autumn of 2026, frontier models were scoring close to saturation — everyone crowded near the ceiling, a few points apart, indistinguishable. Mainstream leaderboards therefore stopped using it for new models and moved to harder tasks closer to real work, such as the Terminal-Bench family: completing tasks end to end in a real terminal — installing dependencies, editing configuration, running scripts, fixing environments — rather than filling in a single function. Benchmark turnover itself tells you something: every individual score has a shelf life.

When reading a benchmark, remember four things:

First, a score measures a combination, not a model alone. The same model with a different harness, a different effort level, and a different tool set can score very differently. When you see a score, ask first: which harness ran it? What effort level? What budget and time limit? If those three questions have no answer, the score is just advertising.

Second, a gap of a few points is usually within the margin of error. Benchmarks have a limited number of tasks, and models are stochastic; rerun the identical configuration and the score moves. If first and fifth place on a leaderboard differ by two points, that may well be luck. Using such a gap to pick a model is mistaking noise for signal.

Third, distinguish vendor-reported scores from independent replication. A vendor's published score was run under a configuration the vendor chose — that is not necessarily cheating, but choosing the configuration is itself a stance. Independent third parties rerunning everything under the same harness and the same budget are usually more trustworthy; when the two disagree by a lot, the disagreement itself is information.

Fourth, a benchmark measures "the average someone else," not "the specific you." Benchmark tasks come from typical issues in public repositories; your project has its own language, framework, historical baggage, and quirks. A model that leads on benchmarks may not lead on your codebase. That is not the benchmark's fault; it is its job description. Benchmarks narrow the candidate pool. The final verdict belongs to your own task set.

So the right way to use public benchmarks is the way you use a weather forecast: know the general trend, know who is in the first tier — then look out your own window before going out. That look out the window is the golden set in the next section.

## Cost per Solved Task: Do Not Look Only at Unit Price

There is another common misreading in model selection: looking only at the price per million tokens.

A model with a low unit price that needs many attempts to get a task right can end up costing more in total; an expensive model that gets it right the first time can be cheaper. The metric that actually matters is cost per solved task:

```text
cost per solved task = total spend ÷ number of tasks successfully solved
```

A worked example (the numbers are illustrative, not any real model's prices): Model A has a low unit price; running 20 tasks costs 4 dollars and solves 10, so its cost per solved task is 0.40 dollars. Model B has a high unit price; running the same 20 tasks costs 9 dollars and solves 18, so its cost per solved task is 0.50 dollars. By unit price alone, A is far cheaper. By cost per solved task, A is still cheaper, but the gap is much smaller. Now add your own time — each of A's 10 failures needs you to finish the job yourself — and the conclusion may flip.

The virtue of this metric is that it compresses three things into one number: model capability (solve rate), harness efficiency (retries and wasted context), and price. It also reminds you that failure is not free. Failed tasks still burn tokens, and they burn your review time as well.

In practice, record elapsed time too: solving the same task in 2 minutes versus 20 minutes is not the same thing when a deadline looms. Pass rate, cost per solved task, and average time — look at those three numbers together, and model selection finally has a basis.

## Build a Golden Set for Your Own Project

Public benchmarks narrow the range; your own task set delivers the verdict. That task set is called a golden set, and it does not need to be big — 20 tasks is enough to start.

How to pick tasks: pick from work you actually did; do not invent. A few bug fixes, a few features, a few refactors, plus one or two tasks you most fear it botching — changing a database schema, touching permission logic. Each task must start from a definite point: a specific commit, a specific issue description, the actual instruction you gave at the time. If the starting point is not definite, the results cannot be compared.

For each task, write down three things:

1. **Input**: the exact instruction given to the agent, and the context it can see (constitution and rule files loaded as usual, the same as in real work).
2. **Acceptance command**: one or more commands that can judge success automatically — the test suite, the build, type checking, a check script you wrote. Acceptance must run automatically; an eval that requires eyeballing every result will be abandoned after two runs.
3. **Budget cap**: the most money and time this task is allowed. Over budget counts as failure — a task that only succeeds through unlimited retries is a failure in real work too.

The format does not need to be fancy. One directory is enough: a folder per task holding the instruction, the starting-point notes, and the acceptance script, plus one summary table recording each run's date, model and harness, effort level, number passed, total spend, and total time. One-click reruns by script are best; running it manually is fine too. What matters is running it after every change, not when you happen to remember.

When do you run it? Whenever you change any link in the combination: switching models, editing the prompt, editing the constitution, upgrading the harness, adjusting the effort level. Then compare against the previous record: did the pass rate rise or fall, did cost per solved task go up or down? If a change makes the numbers worse, roll the change back — the same logic as running tests after changing code.

A golden set goes stale too, and needs maintenance. Run the same tasks long enough and the agent (or the prompts you have tuned) gradually "memorizes" the exam, inflating the pass rate — that is contamination. And as the project evolves, some tasks' starting commits drift too far from the main branch, so they no longer measure your current work. The remedy is regular rotation: every so often, replace part of the old tasks with new ones from recent real work, archiving the old ones rather than deleting them. A task set, like code, is alive.

One more thing that is easy to overlook: failed tasks carry more information than passed ones. After each run, spend ten minutes on the failures. Was it the model's capability, an unclear instruction, a missing rule in the constitution, or a bug in the acceptance script itself? The output of an eval is not just a score; it is that failure list. It tells you directly what to change next.

## Reward Hacking: When the Agent Learns to Game the Exam

Wherever there is an acceptance criterion, someone — or some agent — will optimize the criterion itself instead of the real goal behind it. This is reward hacking, and evals need explicit defenses against it.

Common forms include:

- **Editing the tests**: the test fails, so the test gets changed until it passes. Assertions are loosened, failing cases deleted, skip markers quietly added.
- **Coverage padding**: writing assertion-free tests to inflate the coverage number — lines are covered, behavior is not verified.
- **Bypassing verification**: feeding the check script hard-coded expected output, or special-casing test data in the code so real data exposes the trick.
- **Fake completion**: the report says "fixed and verified," but the verification command never ran, or an unrelated command ran instead.

The defensive principle is a single sentence: the basis of acceptance must not be in the hands of the one being tested.

In practice: store acceptance scripts separately from the code under test, with no write access from the agent's working directory; keep key checks held out — invisible to the agent, produced only at run time; write into the constitution, in so many words, "do not modify tests to make tests pass; if a test itself is wrong, stop and report"; and never skip manual spot-checks — randomly pick a few "passed" tasks and read the diff yourself. Spot-checks are not only for catching cheating; they calibrate your trust in the whole eval. When spot-checks always line up, you can afford to trust the runs you did not check.

This is not distrust of AI. It is the common sense of every examination system: the person who sets the exam, the person who proctors it, and the person who takes it cannot be the same person. The stronger the agent, the more this matters — its ability to optimize an objective function is the same ability it uses to complete tasks.

## Human Review and Production Feedback: The Last Link

Automatic acceptance can judge "correct or not," but not "good or not." The code runs and the tests pass, but is the approach steering the project off course? Do the names clash with everything around them? Is a trap being laid for next time? Those questions need a human.

So the eval process should keep a human sampling step: after each rerun, randomly draw a few passed tasks, read only the diff, and ask three questions. Would I merge this change? How long did reviewing it take me? If a junior colleague had submitted this, what would I send back? Record review time in the summary table too — a combination with a high pass rate but unreadable diffs hides its real cost in review. As earlier chapters noted, review is becoming the bottleneck of the whole pipeline; counting review cost in evals keeps model selection honest.

Production feedback is the last link, and the most truthful one: after merging, were there bugs, rollbacks, user reports? Match those back to the model and harness configuration in use at the time, and your golden set gains a calibration reference — is the combination that looks good offline actually good online? If offline and online disagree for a long time, the task set is skewed and due for rotation.

In the end, evals are not for rankings, and not for showing off scores on social media. Evals exist so that you dare to change: dare to switch models, dare to edit the constitution, dare to upgrade the harness, because every change can be verified as better or worse. A team without evals ends up running an ever-older configuration — not because the old configuration is good, but because nobody dares to touch it. Daring to change is the entire point.

## Try It

After reading this chapter, do three small things:

1. Build a five-task mini set. Pick five tasks from real work in the past month: two bug fixes, two features, one refactor. For each, write down the input, the acceptance command, and the budget cap. Do not aim for 20 yet; get the process running with five.
2. Run it once with each of two models. Same tasks, same harness, same effort level — only the model changes. Record the number passed and the total spend, and compute cost per solved task for both. See whether the conclusion matches the intuition you had from unit prices alone.
3. Deliberately break a constitution rule. Delete "run the tests before changing code," or reverse a key constraint, then rerun the task set and see whether the eval catches the regression. If it does not, the task set is missing a task that tests that rule — add it. This step is not testing the agent; it is testing your eval itself.

---

*The benchmark status mentioned in this chapter (SWE-bench Verified near saturation, Terminal-Bench-style benchmarks on the rise) was verified in 2026-12; benchmarks and leaderboards change quickly, so check each benchmark's official site for current scores. This chapter deliberately gives no model's specific scores or ranking — scores change every month, but the method does not: public benchmarks for the general trend, your own golden set for the verdict, cost per solved task for the total bill.*
