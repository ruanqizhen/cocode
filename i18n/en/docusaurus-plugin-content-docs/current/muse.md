# Muse: From "Write Code for Me" to "Get It Done for Me"

> "A craftsman who wishes to do good work must first sharpen his tools." — *The Analects*

At the end of the previous chapter, we said that once a project gets even slightly complex, prompts alone are no longer enough — you need a dedicated programming tool to help.

In this chapter, we meet one such "tool": Muse (introduced in the Chinese edition simply as Muse, Meta's personal AI assistant).

But a warning first: Muse is not much like a traditional tool. It does not sit quietly inside your editor waiting to be invoked. It is more like a capable assistant — or, if you prefer, a tireless junior programmer on your team.

## What Muse Is

Muse is a personal AI assistant from Meta.

Its biggest difference from web-based AI is this: Muse has its own computer. It has a terminal, a browser, and a file system, and it can access the internet. Things your computer cannot do, it can do on its own machine.

What does that mean? It means what you hand over to it is no longer a fragmentary task like "write a piece of code," but a complete job.

For example, you say: "Translate this English technical article into Chinese, format it nicely, add images, and publish it on my blog."

A web AI would give you the translated text, and the rest — copying, finding images, formatting, logging into your blog backend, publishing — would all be your work.

Muse, by contrast, goes and finds the original article itself, translates it, finds images, formats it, opens the publishing page, and gets the whole thing done in one go. Then it comes back and tells you: "Done. Here is the link."

## How It Differs from Other AI

AI programming products on the market today fall roughly into three categories. Understanding the differences helps you pick the right weapon.

### Category 1: Web AI

Think ChatGPT or the web version of Claude. You ask; it answers.

Their strengths are broad knowledge and fast answers. They are good for asking questions, learning concepts, and writing a sample snippet. But their ability to *do* things is zero: whether the code they give you actually runs, they do not know; what other files exist in your project, they cannot see. All the legwork — copying, running, debugging, deploying — is still yours.

### Category 2: AI Programming Tools

Think Copilot, Claude Code, Codex, or Grok Build (formerly Cursor). They live inside your editor, terminal, or desktop app, can see your code, and help you complete, refactor, and fix bugs.

Their strength is writing code itself, and the productivity gain in day-to-day development is obvious. But the working mode is "you lead, it assists": how to structure the project, which framework to use, what to do first — those decisions are still yours. It is more like a pair-programming partner with a very good keyboard than an engineer who can deliver independently.

### Category 3: Personal Agents Like Muse

Muse does not just *see* code; it can *touch* a computer.

It can search for material on its own, write files, run commands, open a browser and click buttons, install dependencies, and run tests. The working mode is reversed: you describe the goal, it handles execution; you review the result, it handles the rework.

An analogy: web AI is a consultant — it offers advice but does no work. An AI programming tool is a pair-programming partner — it writes alongside you. Muse is the apprentice you are mentoring: you assign the job, and it runs off and gets it done.

Of course, this boundary is blurring: coding agents like Claude Code and Codex can also run in the background and be invoked by other agents, and Muse can write code too. The real dividing line is not the name but where each one lives and where its task boundary sits — a coding agent lives in your repository and revolves around the code; Muse lives in your life and revolves around the whole job, of which writing code is only one part. The two can even hand work to each other: Muse takes on the whole job, delegates the coding part to a coding agent, and handles review and wrap-up itself.

## In Practice: Asking Muse to Build a Bookkeeping Website

Concepts alone are not enough. Let us look at a complete example.

Suppose you want a household bookkeeping website: record daily income and expenses, break them down by category, store the data locally, work on a phone, and look decent.

In the past, this might have been a "weekend project" for you — setting up a framework, writing pages, tuning styles, testing compatibility. You could not have finished it in under two or three days. Now you can say this to Muse:

```text
Build me a household bookkeeping website with these requirements:
1. Record income and expenses, with categories (food, transport, shopping, salary, etc.)
2. The home page shows this month's income/expense totals and a category pie chart
3. Data is stored in the browser locally; no backend needed
4. Works on both phone and computer, with a clean, attractive interface
5. A single HTML file, so I can easily send it to family members
```

Then you can go make a cup of tea.

Muse breaks the task down itself: it picks a technical approach (a single HTML file + LocalStorage + a lightweight charting library), writes the code, opens it in its own browser to test, takes screenshots to check the result, notices the buttons are too small on a phone, and makes them bigger on its own.

After a while, it hands you the finished product: "Done. Here is the file — you can open it directly in your browser and try it."

You open it and it basically works, but the color scheme feels too plain. You say: "Switch to a dark theme, and make the pie chart colors brighter."

It makes the changes and hands it back. You look again, you are satisfied, and you say: "Deploy it to GitHub Pages for me."

It goes and creates a repository, pushes the code, enables Pages, waits a bit, and tells you: "It is live. Here is the URL."

Notice: through the whole process, you wrote zero lines of code. You did only three things: describe the requirements, review the result, and give feedback. That is the typical pattern of working with Muse.

## A Few Lessons from Working with Muse

After using it for a while, I have summed up a few lessons to share.

### First: Treat It Like a Person, but Not Like a Guru

In the previous chapter we said to treat AI as a "smart, diligent intern who cannot read your mind." The same applies to Muse.

It is very capable, but it does not know your preferences. The first time you work together, say a bit more about the background: "In our family, bookkeeping usually goes like this…" or "I like dark interfaces…". After a few rounds of working together, it understands you better and better, and you can say less and less.

### Second: State Your Acceptance Criteria Up Front

With a requirement like "make it look nicer," Muse can only guess. It is better to say: "Dark theme, buttons no smaller than 44 pixels on a phone, loads within one second."

The more specific the criteria, the less rework. It is the same principle as requirements management — except your "subordinate" is now an AI.

### Third: Learn to Check Its Work

Muse makes mistakes too: it might use an outdated library, miss an edge case, or misunderstand your data format.

So the important step is always you: open what it built, click around, try it. When you find a bug, tell it: "Clicking delete here does nothing — fix it." It fixes things quickly, but the "finding the problem" part is still on you, for now.

### Fourth: Start Small, and Scale Up Trust Gradually

Do not start by asking it to refactor your core production system. Begin with small things: "Write me a script to organize my photos," or "Build me a small tool page."

You will gradually learn where its capability boundary lies: what it can get right in one shot, and what needs you watching over its shoulder. Trust is built through working together; it is not granted all at once.

## Closing Thoughts

Look back at the journey of this book: from the anxiety of "will AI take programmers' jobs," to learning to write prompts, to managing context, to now — handing over an entire job.

At every step, the programmer's role has changed: from "the person who writes code," to "the person who describes requirements," to "the person who reviews and decides."

Tools like Muse will not make programming disappear, but they are rewriting what the word "programming" means. Programming used to mean dealing with a compiler. Now it increasingly resembles "leading a team" — except your team members are AIs.

In the next chapter, we will talk about what happens when AIs start working in groups — that is, when AI agents collaborate with each other.

---

*The Muse introduced in this chapter is Meta's personal AI assistant. Products in this space change quickly, so check the official website for current features. What matters is understanding the "personal agent" working model — it represents the larger trend of AI turning from a "tool" into a "colleague."*
