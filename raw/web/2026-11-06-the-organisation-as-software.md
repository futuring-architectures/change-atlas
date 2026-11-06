# The Organisation as Software

## Capture metadata

- Requested URL: <https://shanedowley.substack.com/p/the-organisation-as-software?r=1dla9>
- Final URL: <https://shanedowley.substack.com/p/the-organisation-as-software?r=1dla9>
- Canonical URL: <https://shanedowley.substack.com/p/the-organisation-as-software>
- Captured on: 2026-11-06

## Captured article

The Organisation as Software

Conway’s Law as a Design Principle for the Agentic Age

Shane Dowley

Oct 07, 2026

Share

Something interesting happened while I was developing some software recently.

It was not something I had set out to discover.

The work itself was relatively conventional. There was a product to develop, a backlog of work, architectural decisions to make, features to design, stories to implement, software to test and results to review. The work was being developed incrementally, in an Agile way, with short feedback loops and regular decisions about what to do next.

The human role was also familiar. I was acting variously as product owner, customer, architect and reviewer: setting intent, determining what had value, making judgement calls, inspecting what had been produced and deciding what happened next.

What I began to notice was changing was the organisation doing the work.

Increasingly, software agents were not simply helping to write code. They were taking on recognisable roles within the development process: exploring a problem, implementing a bounded change, researching an unfamiliar area, reviewing an implementation, testing an assumption.

Those roles were being designed as and when needed – their authority constrained and their interfaces defined. Work was being delegated between them. Different models were used to occupy different roles according to capability, cost or fit. Review loops were designed around them.

The organisation itself was beginning to look like something that could be architected. That led to a simple thought: the organisation was becoming malleable and dynamic.

The organisation as software.

I do not mean this simply as a metaphor. I mean it increasingly as an operational possibility. For organisations whose products and services are digital, a growing proportion of the work required to turn intent into value can potentially be performed by software agents operating within an organisational structure that humans deliberately design.

As humans we are an integral part of that organisation. In many respects we remain its most important part. But the organisation is no longer necessarily composed entirely of humans.

And that changes something fundamental about how we might think about Conway’s Law.

Conway’s Law and the organisation that builds the system

Melvin Conway’s 1968 paper, How Do Committees Invent?, made an observation that has become one of the most enduring ideas in software development:

Organisations which design systems tend to produce designs that reflect their own communication structures.

The familiar shorthand is that the architecture of the software comes to resemble the structure of the organisation that built it.

A system divided between several groups tends to acquire boundaries that reflect those groups. Interfaces between components often correspond to communication paths between teams. The organisation and the architecture become structurally related.

Conway’s original argument was more subtle than the slogan that later emerged from it. Organising the work itself constrains the solution space. The way work is divided determines who knows what, who communicates with whom, where authority sits and which alternatives can practically be pursued.

Organisation design therefore becomes part of system design whether we intend it to or not. This relationship has often been experienced as a constraint. We may want a coherent architecture, but the existing organisation has grown over many years. It contains departmental boundaries, reporting structures, incentives, histories, skills, politics, habits and culture.

Software may be relatively easy to refactor. Organisations are not. The result is familiar: the architecture we would ideally like to build and the organisation we actually have can pull against one another.

From Conway’s Law to the Inverse Conway Manoeuvre

Software organisations have learned to work with this insight deliberately. The Inverse Conway Manoeuvre, associated with Jonny LeRoy and Matt Simons, turns Conway’s observation into an organisational design strategy: if we want a particular architecture, we can structure teams and communication paths in ways that encourage that architecture to emerge. Rather than accepting organisational structure as fixed, we deliberately shape the organisation around the system we are trying to create.

Matthew Skelton and Manuel Pais develop this thinking further in Team Topologies. Instead of treating the organisation chart as a static arrangement of boxes, they treat teams, cognitive load, organisational boundaries and interaction modes as design considerations in their own right. Organisational structures and relationships should evolve to support the fast flow of value.

This is an important lineage for what follows. The idea that organisation and architecture should be consciously aligned is not new. Nor is the idea that organisations should adapt as their products and environments change. What may be changing now is something narrower but potentially significant:

the cost and speed at which parts of that organisational adaptation can happen.

Because parts of the organisation can now themselves be software.

When both sides of Conway’s Law become malleable

Historically there has been an asymmetry in Conway’s Law. The product is software. The organisation is mostly people. Software can often be changed relatively quickly. Organisational structures generally cannot. Moving a software component from one boundary to another might involve changing code, interfaces, dependencies and tests. Moving a person or team across organisational boundaries may involve training, career, relationships, trust, incentives, employment arrangements, expertise, management structures, politics and culture.

Organisational redesign is expensive precisely because organisations are social systems. This is one reason Conway’s Law is so persistent. The organisation leaves its imprint on the architecture because the architecture is usually the easier side of the relationship to move.

Agentic software begins to alter this asymmetry. A software agent does not experience organisational redesign as a loss of status, identity, career progression or social belonging. Its role, authority, infrastructure and scope can easily be changed. Its relationship with other roles can change. A different model may replace the model currently performing the role. A new role may be instantiated and an obsolete one retired. The organisational topology itself becomes more malleable and something interesting therefore becomes possible.

Instead of merely structuring the organisation once in order to encourage a desired architecture, the organisation and architecture are increasingly able to co-evolve.

The relationship becomes less like:

organisation ↓ architecture

less like:

desired architecture ↓ reorganise teams

and increasingly like:

product architecture ↕ organisational architecture

Both can change, both can respond to evidence and both can participate in the same feedback loops. This is the central proposition of this essay. When both sides of Conway’s Law become substantially more malleable, Conway’s Law itself begins to move from being primarily a description of organisational constraint toward something we may be able to use consciously as a design principle.

The organisation as a coupled adaptive system

Consider a simplified product architecture:

intent ↓ capability ↓ policy ↓ routing ↓ model

The system begins with an intended outcome. That intent implies some required capability. Existing policy constrains how that capability should be exercised. A routing decision determines where the work should go. A model supplies the underlying execution capability.

Now consider the development organisation:

product-owner intent ↓ role ↓ authority ↓ assignment ↓ model

The similarity is not accidental. The organisation begins with human intent. The work requires a role (capability). That role has defined authority and pulls the work. A model may provide the capability required to perform it. A software development organisation typically contains roles of:

Coordinator / Planner Researcher / Analyst Developer / Engineer Reviewer / Tester

Those roles describe organisational purpose. They do not need to describe model identity. A coordinator might be performed by one model, a developer by another and a reviewer by a third. Tomorrow those assignments might change. The durable abstraction is the role and capability required by it, not the model currently occupying it. This reflects a broader premise that is increasingly important:

Models are becoming replaceable infrastructure.

And therefore:

Capability should become more durable than model identity.

A role is not a model, a capability is not a model. Models are increasingly execution components that can be selected according to capability, quality, reliability, latency, context requirements and economics. The organisation can therefore become economically configurable as well as functionally configurable. The organisation as software is not merely because agents can perform work, but because roles, authority, assignment and execution may themselves become programmable.

Agile provides the feedback mechanism

None of this requires us to abandon what we’ve already learned about developing products under conditions of uncertainty. In many respects, Agile provides a useful foundation for the agentic organisation. The Agile Manifesto and its principles begin from an acceptance that we cannot perfectly predict what customers need or how a product should evolve. We work incrementally, we deliver something. We then observe its impact and gather feedback. We inspect and adapt, we change priorities. We learn. The customer, product owner and market remain important sources of value determination. The basic feedback loop is familiar:

intent ↓ work ↓ working outcome ↓ customer / market feedback ↓ inspect ↓ adapt ↓ new intent

The interesting possibility with agentic organisations is that the organisation itself can increasingly participate in that inspect-and-adapt loop.

If the evidence tells us that the product architecture is wrong, we change it. If changing the architecture alters the capabilities required to build or operate it, the organisation can change too – roles may change, authority may move, responsibilities may be recomposed. Specifically, different agents may be selected. The feedback loop becomes:

build ↓ observe ↓ customer / market feedback ↓ evaluate value and impact ↓ adapt product ↕ adapt organisation ↓ repeat

This is where Conway’s Law begins to look less like an unavoidable organisational constraint and more like something that can be used consciously. The organisation can be optimised in shape and function to complement the architecture of the product. And the product can evolve with awareness of the organisational capability available to build and operate it.

The two become a coupled adaptive system.

Agile remains useful because it defines and supplies the behaviour required to keep that system healthy: short feedback loops, working outcomes, inspection, adaptation and repeated determination of value.

Malleability changes the economics of organisational change

There is no guarantee that any of this produces good systems. A badly designed architecture can still produce a dysfunctional organisation and a poorly conceived organisation can still reinforce a bad architecture. Agentic software development does not abolish bad judgement. The corrective mechanism remains familiar: feedback, evidence, inspection and the willingness to adapt. What changes is potentially the cost of correction. Traditional organisational change can take months or years. It can require restructuring, recruitment, redundancy, retraining, negotiation, changes in management and long periods of cultural adaptation.

An agentic role can potentially be reconfigured almost immediately. Its scope, tools, model, instructions, authority and its relationships with other roles can all be changed quickly and easily. The composition of the organisation itself can be changed. This does not mean all organisational change suddenly becomes cheap. The human parts of organisations remain -ie, the social, cultural and institutional. Governance, regulation, contracts, customer expectations and legal accountability introduce constraints of their own.

But where organisational capability is software-defined, the economics of organisational change alter substantially. The novelty is not simply that AI may perform some work faster. It is that part of the organisation performing the work becomes elastic. That distinction may prove important.

Human oversight is a continuum

An agentic organisation does not imply an autonomous organisation. Human involvement exists on a continuum. The appropriate degree of human oversight depends on factors such as:

novelty;

risk;

the cost of error;

data sensitivity;

economic impact;

social impact;

the number of people potentially affected.

Highly novel work warrants closer human engagement. A consequential architectural decision warrants judgement. A routine, well-understood software change with strong automated validation may require considerably less intervention. This is not fundamentally different from how good organisations already delegate work. Authority is calibrated according to competence, risk and consequence. Agentic organisation simply introduces another kind of organisational actor to which bounded authority can be delegated. The principle can be expressed as:

Human oversight should be proportional to novelty, risk and consequence.

Delegation does not eliminate accountability. Nor should automation be confused with authority.

The human centre

If increasing amounts of organisational work can be performed by software agents, it becomes important to ask what remains distinctly human. My sense is that there is a durable human centre. Humans set intent and determine value. We make judgement calls, accept risk, decide what “good” means and looks like. We articulate taste.

There remain qualities that are intrinsically human:

trust, empathy, persuasion, judgement, connection, creativity, taste, building and growing relationships.

This is psychological, social and pragmatic. We are social by nature. The value of a relationship is not reducible to the efficiency with which information is exchanged. The value of art is not reducible to successful task completion. The value of leadership does not come solely from producing technically correct decisions. Human beings care who is speaking, where authority lies, where they themselves belong and whether they are being understood. Above all, trust matters and how we feel about our connection to others.

So the opportunity is not to eliminate human participation from organisations. It is to allow human and agentic work to become complementary. Agentic systems may increasingly excel at structured transformation, analysis, execution, coordination, repeatability and scale. Humans may increasingly concentrate their contribution where human expression matters most:

relationship expression taste mood sense of belonging connection relatedness judgement

The most effective organisation may therefore not be the one with the fewest humans. It is the one that most deliberately places human attention where human qualities create the most value.

Where agentic organisation may emerge first

This transition is unlikely to happen everywhere at once. It begins most naturally where the organisation is already producing software. Software development is itself a digital activity. Its artefacts are digital. Its tools and environments are digital. Much of its evidence of correctness can be generated digitally. Software agents can already inspect repositories, implement changes, run tests, analyse failures, conduct research and review code. Software development is therefore a natural early environment for agentic organisation. In digital product and service businesses, this may gradually extend outward into other structured functions such as:

operations;

procurement;

finance;

administration.

But there are other areas where human relationships are themselves a substantial part of the value being created:

sales;

customer success;

acquisition;

leadership;

people development;

HR.

Those functions may become deeply agent-supported without becoming predominantly agentic. The distinction matters. The emerging organisation does not have to be homogeneous. Different parts may sit at different points on the human-agent continuum.

Accountability cannot be delegated away

There is one boundary I believe must be maintained.

The buck stops with the human.

Where organisational outcomes affect other people, human accountability cannot disappear behind agentic activity. “We did not decide this; the agent did” is not a satisfactory organisational defence. Nor should increasingly sophisticated technical explanations become increasingly sophisticated excuses.

Human beings create the organisation. We determine its purpose, establish the authority under which agents act and decide where autonomy is appropriate. We therefore remain accountable for the consequences. The span of that accountability may continue to look familiar: it remains hierarchical.

Boards govern organisations, leaders carry responsibility, individuals are given authority within defined boundaries. Those principles do not become obsolete simply because some organisational roles are performed by software. We should be careful not to invent a special ethical universe for agentic organisations.

Dynamic organisation requires dynamic governance

If the organisation is highly malleable, its accountability structures cannot remain static. As roles change, so must responsibility. As authority changes, ownership must change. As organisational boundaries move, escalation paths need to move with them. That can remain explicit:

conversation ↓ agreement ↓ update ownership / escalation / policy ↓ communicate

The mechanisms are familiar but the speed may not be. A healthy agentic organisation requires transparency. At any meaningful point in time we should be able to answer: Who owns this? Who may decide this? What may this agent do? Who approved that authority? Where does escalation go? Who ultimately carries responsibility? Malleability without traceability would not create an adaptive organisation.

Traceability turns adaptation into learning

Traceability has another purpose beyond accountability. It allows the organisation to learn. For an important decision, it should be possible to understand:

who made it;

why it was made;

what evidence was available;

what assumptions were held;

what reasoning was used;

what context was known at the time.

A decision that looks obviously wrong six months later may have been entirely rational given the evidence available when it was made. Equally, repeated failure may reveal that the organisation’s underlying assumptions are wrong. This is where the literature on organisational learning becomes useful. Chris Argyris distinguished between forms of learning that correct error within an existing set of rules and deeper forms of learning that question the rules, objectives or assumptions themselves.

An agentic organisation needs both. It should be able to ask:

Did we execute this work effectively? But also:

Was this the right architecture?

Was this the right role?

Was authority placed correctly?

Was this the right model?

Was this organisational structure itself sensible?

The organisation therefore becomes more than malleable software. It becomes:

a malleable, learning and adapting organisation.

This matters because adaptation without learning simply produces repeated reconfiguration. Learning allows the organisation to become wiser about how and why it changes.

Memory is part of the culture

Learning requires memory, but memory is not simply an archive. Human societies preserve memory through stories.

Successes are remembered. Failures are remembered. Triumphs and catastrophes become part of collective identity. Over time they may become stories, proverbs, songs, poems, rituals and norms. Collective memory provides context, story and wisdom. It becomes part of the culture.

There is a parallel here for agentic organisations. The organisation needs to retain enough of its history to understand why it is the way it is. Why does this policy exist? Why is this authority boundary here? Why did we stop using that approach? Why is this architectural principle important? What happened the last time we tried something similar? Not everything needs to be remembered. Human cultures do not remember everything either. What persists tends to be that which repeatedly proves important to survival, growth, resilience, identity and the judgement of the wider society in which the organisation exists.

The market provides one source of that feedback. Customers provide another. Wider society provides another still. Governance constrains all of them. This is how organisational memory can become wisdom rather than merely stored data.

Small organisations may feel the effect first

History provides a pattern for technological disruption. Smaller organisations frequently exploit new technologies earlier because they carry less organisational inertia. They have fewer embedded systems, fewer established processes and fewer legacy incentives. Fewer people whose identity and livelihood depend upon existing ways of working.

Smaller organisations can move quickly. The agentic organisation may amplify that advantage. A small organisation may be able to access analytical, development, operational and administrative capability that previously required a much larger workforce. Its effective organisational capacity may become significantly greater than its human headcount implies. That creates obvious opportunities for new entrants and disruption.

But scale of course is relevant and has its advantages. Over time, large organisations adapt too. Their access to capital, the size of their established distribution and relationship networks, brand strength and accumulated knowledge all benefit the large organisation. The history of disruption is rarely simply one of small replacing large. New operating models emerge. Innovators exploit them. Early adopters follow.

What is actually new?

It is worth being careful here. Conway’s Law is not new. The Inverse Conway Manoeuvre is not new. Agile is into its third decade. Team Topologies and organisational learning as concepts are not new. The idea that organisations should evolve is certainly not new. Even the idea of an “agentic organisation” is already being discussed.

The interesting development is the conscious synthesis of these ideas under a new technological condition.

For the first time, we can increasingly orchestrate software agents through recognisable organisational roles. Those agents can operate independently within a plan or roadmap. They can work within defined constraints. They can collaborate with humans and other agents. They can produce artefacts. They can inspect and review one another’s work. And they can participate directly in producing products and services for which customers will pay. The models underneath those roles can increasingly be treated as replaceable infrastructure. This makes increasing portions of organisational topology executable.

That is the important shift. Because those executable parts of the organisation can potentially change at software speed, the economics of Conway’s Law begin to change too. The organisation no longer has to be the comparatively rigid half of the relationship. Both the product and the organisation can become malleable.

From constraint to design principle

There is a useful progression here. Conway observed that:

organisation ↓ architecture

The Inverse Conway Manoeuvre suggested:

desired architecture ↓ deliberately shaped organisation

Team Topologies developed the idea further by treating organisational boundaries and interaction modes as things that should evolve continuously to support flow.

Agentic software introduces another possibility:

product architecture ↕ software-defined organisational architecture ↕ customer / market / human feedback

The important word is not autonomous. It is adaptive.

The organisation can adapt as the product adapts. The product can evolve with awareness of the organisational capability available to build and operate it. Both remain connected to human intent, customer value, governance and evidence. Conway’s Law therefore becomes something more than a warning about the organisational structures we have inherited. It becomes something we can consciously work with.

The organisation and product can begin to be considered together as parts of the same design problem.

The organisation is still social

A reasonable objection to all of this is that organisations are social systems, not software systems. That objection is correct. Organisations exist to transform work into human value. Human value is ultimately determined by people. Taste is human. Mood is human. Trust is human. Relationship and connection are human. Much of organisational life will continue to involve the messy, complex and sometimes irrational work of people interacting with people.

The proposition is not that software replaces the social organisation. It is that software agents can now perform meaningful parts of the organisational work required to transform intent into value. The emerging organisation may therefore be both:

social + software-defined

The interesting design question becomes how to make those two forms of work operate in parallel, in sync and complement one another. The goal is not the elimination of humans. It is a better allocation of human attention and agentic capability.

Humans should not be pushed out of the places where human qualities create value merely because software can participate in the organisation. The more useful objective is to allow each to contribute where it is strongest.

Something interesting becomes possible

I do not know whether organisations will ultimately evolve in precisely this direction. The technology is moving quickly. Some present capabilities will prove transient. Some apparently promising approaches will fail. Models will change. Standards will emerge. Economics and regulation will change. Human preferences will matter. So this should not be read as a prediction that “the future of organisations will be” a particular thing. It is a narrower observation. Something interesting has become possible.

When the product is software and increasing parts of the organisation producing it can also be software, the relationship between organisation and architecture changes. We may be entering a period in which both sides of Conway’s Law become substantially more malleable. If so, organisations may be able to bring their own topology into the same feedback loops they already use to improve their products.

Build. Observe. Learn. Adapt the product; adapt the organisation. Repeat.

The development organisation becomes something we consciously design alongside the product it exists to create. This is not a rejection of Conway’s Law. It is an opportunity to take it seriously and leverage it.

Perhaps the most useful question changes. Instead of asking only:

How should we organise people around the system we are building?

we can begin asking:

What organisation does this product need — and how deliberately can we design both together?

References and intellectual lineage

This essay builds consciously on existing ideas rather than claiming them as new.

Melvin E. Conway, How Do Committees Invent? (1968) — the original formulation of what became known as Conway’s Law. https://www.melconway.com/Home/pdf/committees.pdf

Jonny LeRoy and Matt Simons — associated with the formulation of the Inverse Conway Manoeuvre: deliberately shaping organisational structures to encourage a desired architecture. https://martinfowler.com/bliki/ConwaysLaw.html

Matthew Skelton and Manuel Pais, Team Topologies — organisational design around team boundaries, cognitive load, interaction modes and the fast flow of value. https://teamtopologies.com/key-concepts-content

Manifesto for Agile Software Development and the accompanying Twelve Principles — incremental delivery, customer collaboration, inspection, adaptation and responsiveness to change. https://agilemanifesto.org

Chris Argyris — particularly the distinction between single-loop and double-loop organisational learning. https://online.hbs.edu/blog/post/single-loop-and-double-loop-learning

Peter Senge and the broader literature on learning organisations — organisations capable of continually learning and adapting as systems.

The proposition explored here is narrower:

When meaningful parts of organisational structure become software-defined and agentic, both product architecture and organisational architecture become more malleable. This creates the possibility that Conway’s Law can increasingly be used as part of a continuous, Agile process of co-design and adaptation rather than experienced primarily as a constraint imposed by relatively rigid organisational structures.

Share

Previous

## Curator pin

"A software agent does not experience organisational redesign as a loss of status, identity, career progression or social belonging. Its role, authority, infrastructure and scope can easily be changed. Its relationship with other roles can change. A different model may replace the model currently performing the role. A new role may be instantiated and an obsolete one retired. The organisational topology itself becomes more malleable and something interesting therefore becomes possible."
