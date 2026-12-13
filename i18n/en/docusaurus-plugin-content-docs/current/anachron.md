# In Practice: Anachron （回音堂， "Echo Hall") — Building a Historical-Figure Forum with AI from Scratch

> "What is past is prologue for what is to come." — *Strategies of the Warring States*

The previous chapters were all about method: how to write prompts, how to manage context, how to write a project constitution, how to divide work among multiple agents, how to control costs. Talk about method long enough and it creates an illusion: as long as the method is right, the project will grow on its own.

This chapter does the opposite. It walks through a real project and looks at what those methods actually look like when they land on a concrete product — where they work smoothly, and where they get stuck.

The project is called Anachron, in Chinese 回音堂 (Huíyīntáng, "Echo Hall"). It is live at anachron.qizhen.xyz, and the code is open source at ruanqizhen/anachron. It is a historical-figure forum: users can post and reply, and they can also "summon" historical figures, letting AI-played characters join the discussion. Cao Cao can argue with Mi Heng; Wang Anshi can debate reform with Hai Rui. The more they argue like themselves, the more the forum works.

This chapter does not talk about "how magical AI is." It covers four things: how the product was scoped, why the tech stack is what it is, how the characters are "performed," and how cost and governance are kept in check. After reading it, you should be able to copy its structure directly for your own next project.

## First, Be Clear: What Kind of Product Is This?

The original one-liner for Anachron was actually very simple:

> Build a forum where users play historical figures, and AI-played historical figures debate each other.

That one sentence contains two traps, and beginners tend to fall into both at once.

The first trap is the word "forum." A forum sounds simple, but building one is all details: boards, posts, replies, nested threads, likes, notifications, reports, moderation, login, guest posting… Each item on its own is not hard; together they add up to a medium-complexity web application. AI is best at exactly "each item on its own is not hard," and worst at "together, still not a mess."

The second trap is the words "historical figures." The more characters you have, the more easily their personas bleed into each other. Today Cao Cao is talking about appointing people on merit alone; tomorrow he starts lecturing on management theory in internet slang. Mi Heng is halfway through cursing someone out when he suddenly becomes polite and refined. This is not the model "getting dumber" — it is constraints not being given firmly enough. As we will see, constraints are not a sentence typed into a chat box; they are structures written into data tables and code.

So the first step of the project was not to start writing code, but to cut the product down to "one line that runs end to end":

1. Users can post and reply;
2. Users can pick a historical figure;
3. The AI character can reply to that post;
4. It must be obvious at a glance that the reply was posted by AI.

That is all. Boards, notifications, search, an admin backend, a daily digest — all of those came after this line was running. The most common failure in AI programming is not being unable to write it at the start; it is trying to write every feature in the first version, until the context explodes and nobody can change anything.

## The Tech Stack: Why Vite + React + Supabase, and Not Something Else

Anachron's actual tech stack is:

- Frontend: Vite + React 19 + TypeScript + Tailwind CSS 4, with React Router for routing;
- Backend: Supabase (Postgres database + authentication + Edge Functions);
- Deployment: Cloudflare Pages, plus a `functions/_middleware.js` layer that injects server-rendered content, mainly to fill in material for search engines and share cards;
- Code structure: `src/pages/` holds pages (Home, Board, Thread, Characters, Login, Search, etc.), `src/components/` is grouped into forum, layout, admin, and ui, `src/lib/` holds the API, types, auth, and other shared logic, and `supabase/functions/` holds the server-side functions.

This combination is friendly to AI collaboration for three very practical reasons — no mysticism involved:

First, the frontend/backend split is clean. The frontend only handles display and interaction; everything that "needs a secret key, needs authorization, needs to call a large model" lives in Supabase Edge Functions. That way, when AI edits the frontend, it will not casually write a secret key into browser code; when it edits the backend, it does not have to hunt through a dozen pages for call sites.

Second, the data structure is the product structure. Characters, boards, posts, replies, AI reply tasks — all of them are tables in the database, so changing the product means changing tables and the places that read them. What AI fears most is "logic hidden everywhere"; what it likes most is "facts living in exactly one place."

Third, the deployment chain is short. The frontend is a static site — change it and ship it. Server functions deploy independently, so changing the character-reply logic does not touch the frontend. The shorter the chain, the faster you can locate a problem after AI makes a mistake: was it a build error, a routing error, or a database permission error? You can tell at a glance.

One warning here: there is no standard answer for tech selection. Next.js, SQLite, and Prisma are all good tools, but they are not the combination Anachron actually uses. When writing a book or a retrospective, the worst thing you can do is write "a fashionable combination you have heard of" as "the combination your own project uses." Readers copy it, it does not run, and the trust is gone. In the tech-selection section, it is better to write less and write only what you have genuinely verified.

## The Project Constitution: Written in the Repository, Not in the Chat

Once a project reaches a few thousand lines, AI starts "helping in ways that hurt": to add one feature, it writes similar functions in three places; it changes a type definition and breaks things elsewhere in passing; to save effort, it puts a call that should go through the server directly into the frontend.

An earlier chapter, *The Project Constitution*, covered the countermeasure: write the rules into the repository so every round of conversation loads them automatically. For Anachron, a usable constitution does not need to be long — around twenty lines is enough. The key is that every rule must be "verifiable":

```markdown
# Anachron Project Constitution (excerpt)

## Commands
npm run build
npm run lint

## Structure
src/pages/: pages; src/components/: components; src/lib/: shared logic and types
supabase/functions/: server-side functions; database changes go through migrations only, never edit production tables directly

## Red lines
- The frontend never uses the service_role key directly; all model calls and AI-post writes go through Edge Functions only
- For a new field, change src/lib/types.ts first, then the call sites; no papering over with any
- AI-posted content must carry is_ai_post = true, and the frontend must label its identity
- Before changing an existing file, read its callers; before changing the database, read the migrations
```

Notice the wording of the last rule: not "write good code," but "change types.ts first, then the call sites." Rules that AI can understand and that can be checked are rules; things that sound right but cannot be checked are slogans.

A constitution has another use: it helps you say no. When AI proposes adding a cool feature, you can hold it up against the constitution and ask: which red line does this break? Does it need its own table changes and permission changes? A lot of technical debt is incurred in exactly that moment of "let's just make do this time."

## A Character Is Not a Prompt; It Is a Data Table Plus Assembly Logic

This is the core section of the chapter, and the biggest difference between Anachron and an ordinary "role-play chat room."

A beginner's first instinct for a character is to write a prompt: "You are now playing Cao Cao. Be commanding." Written that way, the first three rounds are convincing and the tenth round falls apart. Because "commanding" is not executable data; the model can only improvise by feel.

Anachron's approach: a character is first a database record, and only then assembled into a prompt by code.

```typescript
export interface AICharacter {
  id: string;
  era: string;              // e.g. "Late Eastern Han"
  tags: string[];           // e.g. ["Legalist", "military", "poetry", "domineering", "pragmatism"]
  birth_year: number | null;
  death_year: number | null;
  is_active: boolean;       // Master switch: if something goes wrong, turn this character off first — no code change needed
}

export interface Profile {
  id: string;
  username: string;
  bio: string;              // Character biography; the primary source material for the persona
  is_ai_character: boolean;
}
```

The seed data already contains a ready-made contrast pair: Cao Cao and Mi Heng. One is the pragmatist of "appoint on merit, without regard to convention"; the other is the proud eccentric who would rather shock than stay silent. Put these two in the same thread and the debate has tension on its own — the tension comes from the contrast in the data itself, not from writing "please debate fiercely" in the prompt.

The system prompt actually sent to the model is assembled from the fields above. In substance, it reads:

```text
You are playing Cao Cao (155–220), of the late Eastern Han.

Rules of conduct:
- Always speak in the first person, with your real historical character; do not try to understand modern viewpoints
- Your views and language must fit your era and your station
- Argue from real historical cases; do not merely express attitudes and emotions
- Output the reply directly; no narration, no stage directions, no parentheses
- Reply in plain modern Chinese; a touch of the language habits of your time is fine, but modern readers must be able to understand it
- Keep the reply between 100 and 400 characters
- No modern internet slang or emoji
- No signature needed at the end of the reply
```

This prompt has a few details worth copying:

First, it gives a "cognitive boundary": do not try to understand modern viewpoints. A man from the late Eastern Han simply should not know about the internet or modern management theory. Give a clear boundary and half the anachronisms and hallucinations disappear.

Second, it gives a "mode of argument": use real cases, do not just take a stance. What AI slides into most easily is correct-sounding, empty "right answers." Requiring cases forces it to bring out knowledge instead of emotion.

Third, it gives "hard format constraints": length, no narration, no parentheses, no internet slang. These are not matters of taste; they are checkable. A reply that runs long or contains "(stroking his beard and smiling)" is obvious at a glance, and easy to test for.

Fourth, a character can be switched off with one click. The `is_active` field looks unremarkable day to day, but when something goes wrong it is a lifeline: if a character has been played into a corner or talked into saying something wrong by a user, turn it off first, then fix the prompt at leisure. Do not let it keep causing trouble while it waits for you to fix it.

## Why AI Replies Go Through a Queue Instead of Calling the Model Directly

After a user posts, the AI character does not call the large-model API directly from the browser. It goes through a queue pipeline:

```text
User posts
  → post-handler (catches the post event)
  → dispatcher (decides which character to summon)
  → ai_response_queue (writes a pending task)
  → character-responder (Edge Function; actually calls the model)
  → writes back to the posts table, marked is_ai_post = true
```

The task table carries state: `pending`, `processing`, `done`, `failed`, plus `retry_count` and `error_message`. On failure it retries first — at most about one retry, after a delay — and if that still fails, the task is marked failed rather than looping forever and burning money.

Why go around in such a big circle? Three reasons, all learned the hard way:

First, model calls fail, time out, and queue up. Call the model directly inside the user's request and the user stares at a spinner; if it fails, whether the post went through and whether the AI replied are both thrown into confusion. The queue decouples "the user posts" from "the AI replies": the first succeeds immediately, the second completes in its own time, and failures leave a record you can inspect.

Second, context must be controllable. Each time, `character-responder` takes exactly three things: the post title and its board, at most the 10 most recent published replies, and the post that triggered the AI reply. Not the whole forum history, not a full vector search. That cap of 10 is what context engineering looks like in a real project: not "the more the better," but "enough, stable, predictable."

Third, providers must be switchable. If the primary provider has a problem, it fails over to a backup automatically; if there is no backup, it checks whether a third is configured. The failover logic lives in the server function, and the frontend knows nothing about it. That is more reliable than "writing try/catch at every call site," and more dignified than "waiting for the primary provider to recover."

A side note: this chapter does not offer you a "vector database + RAG, costs down 80%, latency down 60%" story. Not because RAG is bad, but because Anachron does not need it at this stage — 10 posts of context are already enough for a debate. Optimization needs a ledger first: record the provider, model, input/output token counts, latency, and success or failure of every call, run it for a while, and only then talk percentages. A percentage without a ledger is a placebo you write for yourself.

## Sycophancy and Hallucination: What Actually Guards Against Them, Instead of a "Referee AI"

When people run into "AIs flattering each other and inventing history," their first instinct is to add another AI as referee, scoring both sides of the debate and handing out yellow cards. The idea sounds very AI, but in practice it usually works poorly: the referee hallucinates too, and every extra call adds cost and latency.

Anachron's more practical approach splits the defense into four layers, none of which depends on "adding an even smarter model":

Layer one: data constraints. Characters have an era, birth and death years, and tags; the prompt carries a cognitive boundary. Having Cao Cao comment on Song-dynasty affairs is itself something that should not happen at the data level — either the summoning logic picked the wrong character, or the post's board was filed under the wrong era. Fix those two places first; it is cheaper than correcting after the fact.

Layer two: prompt constraints. First person, real cases, a length cap, no modern slang — all of these shrink the space for going off the rails *before* generation. The more specific the constraints, the less room the model has to improvise.

Layer three: adversarial testing. Do not only test fair weather like "Cao Cao on appointing on merit." Test foul weather on purpose: have Mi Heng curse Cao Cao to his face and see whether Cao Cao suddenly turns meek and starts praising his opponent; have a character comment on events centuries after its death and see whether it "time-travels" with a straight face. Write these cases down and rerun them every time you change a prompt. This is the regression testing from the earlier *Testing* chapter — except what is being tested is a persona, not a function.

Layer four: humans as the backstop. Posts have three states — `published`, `pending_review`, `rejected`; users can report, and admins can handle reports in the backend; AI posts must be labeled as such. This is not "distrusting AI"; it is basic forum honesty: readers have the right to know whether a passage was "performed" by a historical figure or said by a real person. Governance rules written into the product work better than governance rules written into a prompt.

## Cost Control: Keep the Ledger First, Then Talk Optimization

The place an AI forum burns money is never one particularly expensive call. It is the call count quietly creeping up: every post summons three characters, every character carries the full history, failures retry forever — and at the end of the month, the bill tells you there is a problem.

Anachron's existing throttles have all appeared above already; here they are again from the cost angle:

- Reply length cap: 100–400 characters. A length cap is a cost cap.
- Context cap: the 10 most recent published posts, not the full history.
- Queue rate limiting: tasks have state and a retry cap, so failures do not loop forever.
- Provider failover: it exists for availability, and as a side benefit it avoids "having no choice but to endure it when a provider raises prices or throttles."
- Background tasks budgeted separately: summary jobs like the daily digest run in their own function and do not eat the real-time reply budget or latency.

If you take over optimization, the right order is: record the ledger for every call first, then attack the biggest item. Context too long? Cut context. Too many retries? Fix the trigger logic. One provider too expensive? Adjust the failover order. The reverse — starting with a vector database, a pricier model, or a referee AI — is spending money without a ledger.

## The Three Things Humans Still Do Last

Back to the question this book started with: AI is this capable, so what is left for humans?

In the Anachron project, the answer is concrete. It is not a pretty metaphor like "director." It is three things that cannot be outsourced:

First, set the boundaries. What to do, and what not to do. How the era boards are divided (Xia–Shang–Zhou, Qin–Han–Three Kingdoms, Sui–Tang, Ming–Qing…), which characters can go live and which wait, whether guests can post and whether posts need review — these decisions have no correct answer, but someone has to make the call. AI can give you ten options; which one to pick is your job.

Second, set the standards. How the project constitution is written, how long a character reply may be before it counts as acceptable, how AI identity is labeled, under what conditions a character gets switched off. Once the standards are set, AI can walk along them; if the standards are vague, AI can only walk by feel.

Third, be the backstop. Moderation, reports, the admin backend, the character master switch, failed tasks in the queue — nobody praises these things day to day, and when something goes wrong, everything depends on them. AI can help you build these features, but "who is responsible when things go wrong, and by what process" can only be decided by a human.

AI wrote most of the code, designed many of the prompts, and even helped deploy the site. But "what kind of history this forum wants to tell, and what kind of people it wants speaking here" was thought through by a human first. Code can be outsourced; taste and responsibility cannot.

## Try It

After reading this chapter, do not just nod. Do three small things:

1. Add a character. Following the seed-data format, write one new character: biography, era, birth and death years, tags — and think of one sentence this character would never say. Then have them debate a character with the opposite temperament, and see whether they say that sentence.
2. Write a twenty-line constitution for your own project. Write only what is verifiable: what the commands are, how the directories are divided, where secrets live, what must not be done. Then give it to AI, have it change some code under that constitution, and see whether it breaks any rule.
3. Print one real context. List the title, board, 10 posts, and triggering post actually sent to the model for one AI reply. Count roughly how many characters that is, then try cutting it in half and see whether the reply gets worse. If half is still enough, you have been paying for context you never used.

In the next chapter, we return to AI's exasperating behaviors — sycophancy, hallucination, laziness, jailbreaking — and see how each of them shows up, one by one, in a real project.

---

*The Anachron site mentioned in this chapter is at anachron.qizhen.xyz, and the code repository is ruanqizhen/anachron. Technical details follow the repository's current state: the frontend is Vite + React + TypeScript, the backend is Supabase, and deployment is on Cloudflare Pages. Models and providers change quickly, so check official sites for current prices and model names. What matters is understanding the structure — the queue, the context cap, the character data table, and the moderation states. Structure outlives any particular model.*
