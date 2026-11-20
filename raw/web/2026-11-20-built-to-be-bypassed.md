# Built to Be Bypassed

## Capture metadata

- Requested URL: <https://craighepburn.substack.com/p/built-to-be-bypassed>
- Final URL: <https://craighepburn.substack.com/p/built-to-be-bypassed>
- Canonical URL: <https://craighepburn.substack.com/p/built-to-be-bypassed>
- Captured on: 2026-11-20

## Captured article

Built to Be Bypassed

We spent decades putting work inside applications. Now we're teaching AI to get it out.

Craig Hepburn

Nov 10, 2026

1

Share

Increasingly, in conversations with clients, technologists, AI engineers and business leaders, I keep noticing the same challenge.

We’re trying to work out how the technology we’ve spent decades building fits into a very different future. What stays, what changes, what gets replaced, and where the value actually sits.

MCP servers come up a lot in these conversations, and rightly so. But I think some of the excitement overlooks why they emerged in the first place, and what their widespread adoption could ultimately mean.

We’ve been connecting systems for decades. APIs, integrations, middleware, data warehouses. None of that is new.

In November 2024, Anthropic introduced the Model Context Protocol (MCP), an open standard that gives AI applications a consistent way to connect to external data and tools. Other major AI providers, including OpenAI, subsequently adopted it.

And there’s a good reason they did.

A model can be extraordinarily capable, but without access to the information and systems that businesses actually use, much of that intelligence has limited practical value.

MCP helps solve that problem. Rather than building separate integrations for every model and application, software providers can expose their information and capabilities through a common protocol. AI agents can then discover and use those capabilities across different systems.

But there’s a much bigger implication here.

The more context, information and capabilities AI agents can access, the more work they can perform without people needing to navigate the underlying applications.

For the AI companies, that’s an enormous opportunity. Their products can increasingly become the place where people go to ask questions, make decisions and get work done.

For the software companies providing all that information and functionality, the implications are far more complicated.

They’re helping make AI more useful, potentially at the expense of their own interfaces, workflows and direct relationships with customers.

MCP doesn’t make the underlying software redundant. But it helps make the interface optional, and that could fundamentally change where the value in software sits.

In April this year, Salesforce announced that its hosted MCP servers were generally available. The announcement opened with a question from its co-founder, Parker Harris: “Why should you ever log into Salesforce again?”

Think about that for a moment. One of the world’s most successful business software companies is openly entertaining a future in which its customers don’t need to visit its application.

That’s a remarkable change in how software might be used. It also raises a rather awkward question.

If people no longer need to open your software to get the benefit of it, what exactly are they paying you for?

The deal we’ve been making with software

For most of the last thirty years, applications have decided how work gets done.

You go into your CRM to understand a customer. You open your finance system to check an invoice. You go into another application to find the contract, another to see what support promised, and perhaps a spreadsheet to bring it all together.

Each application holds part of the picture. Each has its own interface, rules, definitions and version of what matters. We learnt to navigate between them because that was how we got the job done.

A surprising amount of work inside companies is simply connecting those pieces. Finding the information, checking it, copying it elsewhere, asking someone what it means, then deciding what happens next.

We’ve built entire jobs, processes and reporting structures around the fact that systems don’t naturally understand one another.

Now imagine asking a single question: Which customers are becoming less profitable, why, and what should we do about it?

An agent could consult sales, billing, support and contract records, reconcile the relevant information, identify possible causes and suggest an action. With the right permissions and checks, it could carry out parts of that action too.

The systems might not disappear. Their records and specialist functions might remain exactly where they are. What changes is who does the work between them.

That distinction matters. We may be heading towards a world where applications still do plenty of useful work, but fewer people need to spend their day inside them.

Where does the company’s intelligence live?

This leads to something I’ve been thinking about a great deal while building agent systems: the idea of a company brain.

It’s easy to misunderstand that phrase. I don’t mean feeding every company document into a model and expecting it to know everything. Nor do I mean replacing the finance ledger or customer database with a chatbot.

An MCP connection can let an agent retrieve a contract. It doesn’t necessarily tell the agent which version is binding, whether the customer was granted an exception, who authorised it, or what happened in the conversation that led to the decision.

The contract is a record. The circumstances around it are context. The authority to act on it is something else again.

A useful company brain would connect those things: authoritative records, institutional memory, business definitions, decision history, permissions and a way of checking that an answer or action is justified.

It may not be one product or one central database. Much of it could remain distributed, with different models and agents able to use the same governed organisational context.

This is also why I think describing the model as the new source of truth is misleading. The model can become the place where people ask questions and where information is interpreted. But the underlying truth still needs to be established, maintained and verified somewhere.

A financial answer should still reconcile to the ledger. A customer’s entitlement should still reflect the agreement. An important decision should still have a person, policy or delegated authority behind it.

The model can help make sense of the company. It should not be allowed to invent the company.

The architecture beneath the agent

If that’s where we’re heading, what would a company’s systems actually look like?

At the bottom, much of the existing software remains. CRMs, finance systems, databases and documents still hold the underlying records. APIs and protocols such as MCP let agents retrieve information and perform actions. Retrieval systems, including RAG, help them search less structured material. Memory preserves useful history. Models and orchestration bring those pieces together to interpret requests and coordinate work.

But I increasingly think we’re missing another layer: a governed record of the facts the business is prepared to stand behind.

We’re working with a company called NOAN, which is developing this idea as a shared fact layer. Rather than an agent finding three different versions of a price or policy and guessing which one to trust, it can refer to a current, approved fact with a named owner, supporting sources and a version history. Agents can propose updates, while permissions and review rules determine which changes become authoritative.

That seems an important distinction. What an agent has found is not necessarily what a company has verified. And what an agent proposes is not automatically what it is authorised to change.

A traceable decision record makes greater autonomy more plausible. When an agent acts, a company should be able to reconstruct which information it relied on, what was approved at that point in time and who or what authorised the action. Tamper-evident or cryptographically protected records can strengthen that accountability, although they cannot prove that the original information was correct.

This isn’t a claim that every organisation needs one central brain or one prescribed technology stack. It’s a hypothesis about the responsibilities a business may need to separate as agents move from answering questions to doing work.

The uncomfortable bargain

There is an economic tension here that I don’t think we’ve properly worked through.

Software companies are being encouraged to make their products accessible to agents. The more accessible their capabilities become, the more useful those agents are. And as agents become more useful, some of the reasons people visit individual applications begin to weaken.

In December 2024, Satya Nadella argued that much of the business logic embedded in SaaS could move into agents operating across multiple databases. It was a provocative prediction, and he has an obvious interest in the future of the AI layer. But it’s increasingly easy to see the logic of the argument.

If an agent can assemble a workflow from several services, the value of owning the complete workflow inside one application changes.

That doesn’t mean the application has no value. A trusted payments engine, an audited accounting system, a specialist medical record or a well-maintained customer database is not suddenly trivial to reproduce. Some software may become more valuable because agents can use it far more frequently and in more situations.

But other products may discover that the main thing customers were paying for was a convenient interface around information and tasks that can now be accessed another way.

And there’s a second twist. Software providers don’t have to give away that access.

In June, Deloitte described the emergence of ‘tollgating’: vendors charging or restricting access to data and capabilities that businesses increasingly want to use through their own AI systems.

MCP itself moved into the Linux Foundation’s Agentic AI Foundation in December 2025. That matters for technical independence. But an open standard does not make the commercial relationships around it open. A vendor can support the protocol and still control who connects, what they can access and what it costs.

Some of those charges may be justified by the cost of operating secure, reliable services. Others may protect an incumbent commercial model. It won’t always be obvious which is which.

A company could end up paying for its existing software subscriptions, the agents sitting above them, and additional fees to connect the two.

What looks like simplification for the user could become a much more complicated bill for the business.

Three possible futures

I don’t think anybody can say with confidence where this settles. Rather than declaring that SaaS is dead or that every company needs its own brain, I find it more useful to consider three competing possibilities.

1. The AI platforms become the front door

In this version, more people begin their working day in ChatGPT, Claude, Copilot or another AI environment. They ask for outcomes, and the platform decides which software, information and tools to use.

For the user, this could be wonderful. Fewer interfaces to learn. Less time moving information around. A small business might get capabilities that previously required an entire operations team.

For the providers underneath, the picture is more complicated. If another company controls the relationship with the user, it can influence which services get called, which results are surfaced and, eventually, where the money flows.

Software doesn’t disappear. But some of it becomes infrastructure behind somebody else’s customer relationship. We’ve seen versions of that story before in search, mobile operating systems and online marketplaces.

What I’d watch: whether people spend less time in individual business applications while more of their activity is initiated and directed through a handful of AI platforms.

2. Companies take ownership of their own intelligence

In this version, organisations decide that their context, decision history and operating rules are too important to leave inside any single application or AI provider.

They develop a shared intelligence layer that can work across their systems, establish a versioned record of approved business facts, select different models for different tasks, and govern what agents can see and do.

That could make businesses more independent. They could change a CRM without losing the intelligence built around customer relationships, or change models without rebuilding every workflow.

But independence brings responsibility. Someone has to reconcile contradictory records, handle permissions, track cost, evaluate decisions and maintain the system. For a large organisation, that may be worth the effort. For a small company, it could be an expensive way of recreating what a software provider already does well.

And a company brain is only as independent as the access rights and contracts beneath it allow.

What I’d watch: whether organisations begin treating context, orchestration and agent governance as assets they deliberately own, rather than features they rent from individual vendors.

3. The software companies become the capabilities

There is another possibility that deserves more attention: established software businesses adapt successfully.

A CRM may no longer need to be a destination. It could become a highly trusted commercial service that any authorised agent can use. An accounting platform might earn its money from reliable financial operations rather than the number of people logging into its interface. A specialist application might become more valuable because it supplies expertise, controls and execution that general-purpose agents can’t safely improvise.

In this future, the software remains important, but the interface becomes only one way of using it. Sometimes the interface may even appear inside the AI environment. The MCP Apps extension already supports interactive experiences delivered through MCP.

The opportunity for software businesses is significant. So is the risk. Subscription pricing may give way, in part, to usage, transactions or verified outcomes. Customers will need to work out whether they’re paying for genuinely differentiated capabilities or simply paying again for access to their own information.

What I’d watch: the emergence of successful software products whose value is measured less by daily active users and more by how often their capabilities are used to complete meaningful work.

These futures aren’t mutually exclusive. My suspicion is that we’ll see all three, in different proportions, across different industries and sizes of business.

Who benefits, and who pays?

If you’re building software, the question is no longer just whether your interface is better than the competition’s. It’s what remains valuable if the customer never sees that interface at all.

If you own an established software business, making your capabilities accessible may open up entirely new demand. But you’re also taking a calculated risk with the customer relationship and the pricing model you’ve spent years building.

If you’re developing something new, this could be liberating. You might not need to build a whole application, with all its menus, dashboards and administration, to deliver a useful outcome. You might build one exceptional capability that other agents can discover and use. Equally, if you don’t own distribution or something genuinely difficult to replicate, that capability could be easy to replace.

And if you run a business, you may not care very much which applications sit underneath the work. You care whether the answer is correct, whether the job gets done, whether it’s secure, and what it costs.

That’s a perfectly reasonable way to look at it. The difficulty is that somebody still needs to be accountable when something goes wrong.

Connecting an agent to more systems does not automatically make it safer or more accurate. More access creates more possibilities for useful work, but also more ways to misuse permissions, misunderstand context or act on untrusted information. In May 2026, the US National Security Agency warned that MCP-based automation introduces security challenges around dynamic tool use, trust boundaries and context sharing.

This is not an argument against connecting things. It’s an argument for understanding the difference between access, understanding and authority.

We should want agents to find relevant information. We should be much more deliberate about which information they can trust, which actions they can take, and who can inspect or reverse those actions.

An open protocol can make integration easier. It cannot decide whose version of events is correct, what a contract permits, or who is liable for a bad decision.

What survives when the interface becomes optional?

I don’t think we’re watching the death of software. That’s too easy a headline, and it misses the point.

We’re beginning to separate things that have been bundled together for decades: the place information lives, the rules that govern it, the interface people use, the intelligence that interprets it and the mechanism that takes action.

Some of those functions will remain together. Others will move. New businesses will form around the gaps. Existing businesses will protect or reinvent the value they already hold.

MCP matters because it makes some of those connections easier. But a standard for connecting systems doesn’t tell us who ultimately benefits from connecting them.

That’s the question I’d keep coming back to.

For years, software companies competed to be the place where people went to do their work. They may increasingly have to compete to be the capabilities that do the work on people’s behalf.

The next argument in software may not be about which application we open.

It may be about who controls the intelligence connecting them, who gets paid when it acts, and who is responsible when it’s wrong.

If you’re thinking through how AI agents change the economics of software, the ownership of organisational intelligence and the way companies operate, that’s what I explore in Ground Truth. Subscribe to follow the argument as the technology and business models develop.

Craig Hepburn is an AI strategist and Perplexity Fellow. Twenty plus years building at the frontier of digital, from Microsoft and Nokia to Art Basel and UEFA. Now building at the frontier of agentic intelligence.

1

Share

## Curator pin

If you’re building software, the question is no longer just whether your interface is better than the competition’s. It’s what remains valuable if the customer never sees that interface at all. If you own an established software business, making your capabilities accessible may open up entirely new demand. But you’re also taking a calculated risk with the customer relationship and the pricing model you’ve spent years building.
