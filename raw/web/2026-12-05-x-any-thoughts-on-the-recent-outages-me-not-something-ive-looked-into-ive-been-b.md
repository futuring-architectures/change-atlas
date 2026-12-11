# X : Any thoughts on the recent outages?

Me : Not something I've looked into, I've been busy elsewhere with quantum computing, sensors and communication.

X : Do you think it's all random?

Me : It… | Simon Wardley | 20 comments

## Capture metadata

- Requested URL: <https://www.linkedin.com/posts/simonwardley_x-any-thoughts-on-the-recent-outages-share-7532459107220570112-FWYn>
- Final URL: <https://www.linkedin.com/posts/simonwardley_x-any-thoughts-on-the-recent-outages-share-7532459107220570112-FWYn>
- Canonical URL: <https://www.linkedin.com/posts/simonwardley_x-any-thoughts-on-the-recent-outages-activity-7532459109988728832-P-lY>
- Captured on: 2026-12-05

## Captured article

Simon Wardley

6d Edited

Report this post

X : Any thoughts on the recent outages? Me : Not something I've looked into, I've been busy elsewhere with quantum computing, sensors and communication. X : Do you think it's all random? Me : It could be. However, there's another scenario where companies have been making changes at scale due to competitive pressures, without an adequate understanding of their own systems. The use of AI/LLMs are certainly encouraging this behaviour. X : Examples? Me : There's a growing mass of multi-million line of code applications that have been written by LLMs, with the specification mostly developed by the LLM, the testing suite built by the LLM, functional proof of the application created and verified by the LLM, architectural choices made by the LLM and no human has any understanding of any of the pieces, nor is there any pathway to human understanding. I know of many in the wild that people are currently using or selling or planning to sell. X : And this is a problem? Me : Not until it is. There's no pathway for human understanding, the only recourse is to ask the LLM to fix any problems. That's fine until it doesn't work, in which case ... boom. X : That's a problem? Me : For that provider, that part of the market it is. Many years ago, I warned that that the existential threat in AI comes from a loss of human understanding which was eloquently explained in E.M. Forster's 1909 novel "The Machine Stops". X : You would argue we should stop developing AI? Me : No. The problem is not AI, it's the loss of human understanding. We were on this path long before LLMs appeared, just take a look at the amount of legacy environments in most corporations that people don't understand. This is wrapped up in the practices that we have developed to build a faster craft (and our recent use of LLMs has accelerated this) rather than create an engineering discipline. But this is all normal, practices take time to co-evolve and a few shocks / collapses helps spur the behaviour needed to change them. X : Just keep going? Me : Of course. X : But what about the outages? Me : I'm expecting more and that's a good thing. We need those shocks. It's how the market works, it's how behaviour changes. X : And the cause is the AI? Me : No, it's the practices. AI is not the bogeyman here. It's perfectly possible to accelerate engineering with LLMs and maintain human understanding of the systems. It just requires a different set of practices. That's what you should be focused on. X : Example? Me : Well, you could use LLMs to build the machinery to maintain human understanding of the system through small deterministic tools. You can even get the LLMs to use those same tools. That comes with added benefits like removing the impact of hallucinations and reducing token cost etc. There are ways of creating feedback loops in which you maintain and even improve human understanding whilst creating faster engineering. It does require you to abandon some old practices though. X : Such as? Me : The idea that we understand systems by reading their code. That one was bankrupt long ago and has thoroughly overstayed its welcome. X : Get the AI to explain the code? Me : Nope. You're missing the point, you're falling back to losing human understanding (replacing it with AI understanding) and building a faster craft. The issue is the "reading code" part, that's the general practice we want to replace. Aim to maximise human understanding of the system (through deterministic tools designed for that system) whilst minimising the need to read code. X : Hints? Me : Get into the habit of thinking that every time I need to read code to solve a problem means I was missing a tool. Hit that problem twice, ask yourself why didn't I use an LLM to build a small tool? Start building those tools alongside your code. Then start to worry about how to create an effective IDE for all these tools. You'll end up soon enough building a contextual IDE made up of small tools for your system - a tool suite. X : Real world example? Me : Several, but just take the last paragraph and s/tool/test/g ... it'll be clear enough that you've already been doing this in TDD. We just need to shift those engineering practices from testing into development.

196 20 Comments

Like Comment

Share

Copy

LinkedIn

Facebook

X

Rik Dryfoos 6d

Report this comment

YES, and the money line is that understanding a system by reading its code is bankrupt. Your "get the AI to explain the code" answer is the part I have numbers on. We ran 163 agent runs on one Java codebase and graded every result twice: once with hidden executable tests, once with a blind AI reviewer reading only the diff. The reviewer called broken work excellent in 29 of 40 cases, and its scores had no relationship at all to the tests grading the same work. The blind spot has a shape. Wording and branching it read perfectly. Absences it never saw: a scheduled notice that never fires, missed 17 out of 17. It sees what is written and cannot see what is missing. We did not test humans, so I will not claim it for them. But the obvious substitute for reading is not a substitute, and that is the argument for deterministic tools built for the system in front of you. Your s/tool/test/g move names it exactly. The tool I needed twice says, on every pull request, what the change was asked to do and what it changed that no requirement asked for. The agents run it themselves. Write-up with the caveats: https://www.dryfoos.com/field-notes/fluent-and-wrong

Like

Reply

1 Reaction

Denver F. 6d

Report this comment

I’m a great admirer of Emerson’s essay titled “Compensation”. Although he may well have cadged the central idea from God: “whatsoever you sow, you will also reap.” That’s what I think about the outages.

Like

Reply

1 Reaction

Ann Todd MSc Psychology, MBA, PGc Psychotherapeutic Supv., GMBPsS 6d

Report this comment

Yep!

Like

Reply

1 Reaction

Ben Metcalfe 6d

Report this comment

"...a contextual IDE made up of small tools for your system - a tool suite..." There's a "UNIXy" connection right there. What it *signifies*, I'm not yet sure. An IDEOS?

Like

Reply

1 Reaction

Markus Aberle 6d

Report this comment

„Aim to maximise human understanding of the system (through deterministic tools designed for that system) whilst minimising the need to read code.” Is the core message for me. Because somehow we have to understand the system to evaluate what it is doing and if this is intended to do so. It’s important to all kinds of systems. technicall, financial, biological, mathematical..

Like

Reply

1 Reaction

Johnpeter Elverding 6d

Report this comment

crippling intelligence: Humans use smart phones and AI in ways they don't understand, most of the time use it without a clear purpose why to use it until the day our systems falter, fail and go down with nobody having the skill set needed to repair quickly. Crippled society then. But what counter activities can be taken? A database filled with information once deleted or decided to be obsolete to get that information? A youtube channel with a technological history of "how things were made". Like making fire with a stick or a flint? Using plants when medicines are unavailable? How to milk a cow and..... Any positive thoughts to get me out of this dystopic thinking?

Like

Reply

1 Reaction 2 Reactions

Lawrence Griffiths - IoT 6d

Report this comment

Simon as someone who works with sensors & communications could share more or that customer related?

Like

Reply

1 Reaction

Alex Badarin 6d

Report this comment

X be ragebaiting so hard I wanna throw my phone away

Like

Reply

1 Reaction

Matthew Moore 6d

Report this comment

Oxana Goul ☝️This is the Wardley Maps guy (no idea who they are named after) from the list. He regularly drops bangers like this and his body of work around Strategy / Market Dynamics is 🔥.

Like

Reply

4 Reactions 5 Reactions

Nick G. 6d

Report this comment

I have a good answer to “but what about the outages.” Grab a bag of 🍿.

Like

Reply

1 Reaction

See more comments

To view or add a comment, sign in

## Curator pin

The problem is not AI, it's the loss of human understanding. We were on this path long before LLMs appeared, just take a look at the amount of legacy environments in most corporations that people don't understand. This is wrapped up in the practices that we have developed to build a faster craft (and our recent use of LLMs has accelerated this) rather than create an engineering discipline. But this is all normal, practices take time to co-evolve and a few shocks / collapses helps spur the behaviour needed to change them.
