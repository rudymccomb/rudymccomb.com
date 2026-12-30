---
layout: post
title: "How to Upscale Your Engineering Org"
date: 2026-12-30
redirect_from:
  - /2026/12/30/how-to-upscale-your-engineering-org.html
---


## Leverage, not headcount

Every CEO and VP of Infrastructure I talk to is asking some version of the
same question. The roadmap is bigger than the team. Production is more
complicated than it was two years ago. AI has landed in every department at
once, usually before anyone wrote a policy for it. And the obvious answer —
hire — is slow, expensive, and strangely unreliable. You open the requisitions,
you wait, you onboard, and a year later delivery is not obviously faster. In
some orgs it is slower, and nobody can quite say why.

I have spent my career on the other side of that question: running
infrastructure where downtime made headlines. At Mirantis I led U.S. OpenStack
operations and escalation for telecom customers, where a platform failure was
not an internal inconvenience but a carrier's problem. At Microsoft and
Bethesda I led the Kubernetes platform team for streaming video and AAA games,
supporting 49 million players across AWS, Azure, GCP, and on-premises
datacenters. At Harbor Freight the constraints were different again. The
settings changed. The pattern did not. The orgs that scaled were not the ones
with the most engineers. They were the ones where each engineer carried the
most leverage.

That is what upscaling an engineering org actually means. Not adding people to
the same system, but changing the system so the people you have — and the
people you eventually hire — produce more, break less, and spend less of their
week waiting on each other.

This essay is about how that works, where it usually goes wrong, and why AI
has made the old mistakes more expensive.

## 1. Headcount is not capacity

Hiring feels like capacity because headcount is the number you can put in a
plan. Capacity is something else. Capacity is finished, running, supportable
work per unit of time, and it is governed by things headcount does not fix:
how long it takes code to reach production, how many systems nobody fully
owns, how much senior time leaks into review queues and incident bridges, and
how many different ways your teams have invented to do the same thing.

Add engineers to a system with those constraints and you do not get linear
output. You get more handoffs. More environments that drift apart. More
services with unclear owners. More meetings to coordinate the people you hired
to reduce the need for meetings. Senior engineers — the scarcest resource in
any mid-market org — get consumed by unblocking, reviewing, and rescuing,
which is precisely the work that does not compound.

None of this means do not hire. It means hiring is the last lever, not the
first, and it only pays off when the system underneath can absorb new people
without taxing everyone already there. If a new engineer needs months to ship
safely because the path to production is tribal knowledge, the constraint is
not headcount. It is the path.

## 2. What actually breaks as you grow

In my experience the same five things break, in roughly this order.

**The path to production multiplies.** Early on, one team deploys one way and
it works. Then each team optimizes locally: its own pipeline, its own
infrastructure patterns, its own exceptions. Locally rational, globally
expensive. You end up paying for the path to production over and over — in
cloud spend, in on-call pages, and in the calendar time between "code done"
and "customers using it." Security and compliance review becomes archaeology,
because there is no single place where the truth about production lives.

**Ownership thins out.** Systems outlive the teams that built them. Clusters
get inherited. The person who understood the networking model leaves. What
remains is production infrastructure that everyone depends on and nobody would
volunteer to rebuild. Thin ownership is invisible until an incident, an audit,
or a migration forces the question, and by then the answer is expensive.

**Senior time leaks.** Your best engineers become the routing layer for the
org: the reviewers, the escalation point, the people pulled into every
migration and every vendor evaluation. That looks like importance. It is
actually a tax. Every hour a senior engineer spends as a human API between
teams is an hour not spent removing the reason teams needed routing.

**Spend detaches from outcomes.** Cloud bills grow, but nobody can attribute
them to a workload, a team, or a result. AI spend is worse: per-team
subscriptions, token usage nobody owns, GPU clusters bought for a pilot and
idle between experiments. I call the AI version dark tokens — usage that is
real, growing, and unowned. An org that cannot attribute its spend cannot
make tradeoffs about it, so it makes none, and the bill makes the decisions
instead.

**Policy lags practice.** Especially with AI. Engineers adopt tools because
the tools help, and they should. But adoption without written policy means
company IP flowing into outside models on individual judgment, evaluation
skipped because a demo looked good, and a dozen incompatible answers to the
question "where are our models allowed to run?" Improvisation is a fine way to
discover value. It is a poor way to run production.

Notice that none of these five is solved by a requisition. Each is a property
of the system. That is good news: systems can be changed faster than org
charts.

## 3. A platform is leverage you can own

The highest-leverage change most mid-market orgs can make is a single paved
path to production: a platform, built on open-source foundations, run through
GitOps, that every team deploys through by default. Kubernetes is usually the
substrate, not because it is fashionable but because it is the common language
across clouds and on-premises datacenters, and because the ecosystem around it
— ArgoCD, Prometheus, the GPU Operator, KServe — is where production AI
infrastructure is actually being built.

Three properties matter more than any specific tool choice.

First, **you own it.** No proprietary platform, no lock-in, no renting back
your own infrastructure from a vendor whose roadmap is not your roadmap. If
the platform is open-source and your team holds the keys, a change in any
vendor's pricing or strategy is an inconvenience, not a hostage negotiation.

Second, **it is one path, with exceptions that are explicit.** A paved path
does not mean every workload is identical. It means the default is shared, and
deviating from it is a decision someone signs, not an accident nobody notices.
That is what makes security review, compliance evidence, and cost attribution
tractable: there is a place where the truth lives.

Third, **it is operable by the team you have.** A platform that requires a
large specialist org to run is the wrong platform for a mid-market company,
however elegant it looks in a reference architecture. The test is not whether
it can be built. The test is whether your engineers can run it on a bad night,
six months after the people who built it have moved on.

Done well, this is where upscaling becomes visible. Deployment stops being a
craft project and becomes a routine. New engineers ship safely sooner because
the path is documented in code, not in someone's memory. Senior engineers stop
being the routing layer because the platform answers the recurring questions.

## 4. Seniority at the point of friction

Mid-market organizations — hundreds to a few thousand employees, production
Kubernetes or AI workloads, thin platform depth — face a specific trap. They
have enterprise-shaped problems without an enterprise-sized platform org, and
the consulting ecosystem was not built for them. The big firms price them out
or hand them playbooks. Staff augmentation gives them more hands without more
judgment. Hiring a full platform team takes longer than the roadmap allows,
assuming the candidates exist in their market at all.

The alternative is seniority applied at the point of friction: a small number
of senior platform engineers, SREs, and forward-deployed engineers embedded
with your team where the work actually stalls. Production Kubernetes. AI
infrastructure. The migration nobody wants to own. The compliance boundary
that has to hold up in an audit. Embedded, not adjacent — reporting into your
leadership, working on your outcomes, with knowledge transfer as an explicit
deliverable rather than a hope.

The distinction that matters is augment, not replace. Outside senior help
should make your team more capable, not more dependent. Every engagement
should end with your engineers owning more of the platform than they did at
the start: runbooks written, documentation transferred, GitOps workflows in
your repos, decisions explained in terms your team can defend after we leave.
If an engagement ends and the org cannot run what was built, the org did not
upscale. It rented capacity and returned it.

This is also the honest answer to the build-versus-buy question. Build the
capability that is core to your business and that your team will operate for
years. Bring in senior help for the platform work that is urgent, specialized,
and episodic — standing up production AI infrastructure, migrating off a
platform whose economics changed, hardening a control plane for regulated
workloads. Then hand over the keys, or have the platform operated for you,
whichever fits the team you actually have. Both are legitimate. Dependency by
default is not.

## 5. AI changes the org chart whether you plan it or not

AI is where upscaling stops being an infrastructure topic and becomes an
org-design topic.

Every team now has access to models that can write code, summarize documents,
and answer customer questions. That is real leverage, and the orgs that
capture it will outrun the ones that ban it or ignore it. But unmanaged
adoption recreates every failure in section two, faster. Spend detaches from
outcomes — dark tokens. Policy lags practice — IP in prompts, evaluation
skipped, data boundaries crossed by accident. Ownership thins — nobody can say
which models run where, on what data, under whose approval.

The fix is not a cheaper model. It is a deliberate split, written down as
policy. Some workloads belong on hosted models — Claude, OpenAI, AWS Bedrock,
and their peers — with governance, evaluation, and cost discipline around
them. Some workloads should not leave your perimeter at all, and those belong
on open-weight models — Kimi, GLM, MiniMax, Qwen, Gemma, and their peers —
running on GPU infrastructure you control, built on the same Kubernetes
platform as everything else. Most organizations land on a hybrid. The
important word is deliberate. A hybrid you chose, with unit economics per
workload and evaluation gates before production, is an architecture. A hybrid
that happened to you is an incident report waiting for a date.

This is also why platform and AI strategy cannot be separate conversations.
The GPU cluster, the inference serving layer, the observability, the cost
attribution — that is platform work. Orgs that treat AI as a procurement
decision end up with subscriptions. Orgs that treat it as production
infrastructure end up with capability.

## 6. Regulated work raises the stakes, not the headcount

For organizations with STIG, FedRAMP, or CMMC obligations, everything above
applies with less room for improvisation. Compliance evidence has to come from
the platform itself — how it is built, how changes flow through GitOps, where
the control plane sits, who can touch what — not from a binder assembled
before an audit. A single paved path is not just leverage in that world; it is
the difference between evidence that regenerates itself and evidence that has
to be reconstructed under deadline.

The mistake I see is treating compliance as a reason to slow down and staff
up. It is better treated as a design constraint that rewards exactly the
discipline upscaling requires anyway: explicit ownership, written policy,
infrastructure as code, and a platform your team can explain to an auditor
because they run it every day. Readiness is an engineering property before it
is a paperwork property.

## 7. The sequence

If I had to compress this into an order of operations, it would be this.

**Map first.** Where does production actually run? Where does spend actually
go, cloud and AI alike? Where does senior time actually leak? Which systems
have no owner who would rebuild them? Most orgs discover the binding
constraint is not the one they were about to hire for. Mapping is unglamorous
and it is the highest-return work in the whole sequence, because every later
decision inherits its quality.

**Fix the path.** One paved path to production, open-source, GitOps-run,
owned by your team. Collapse the multiplied paths into it, with explicit
exceptions. This is the leverage everything else stands on.

**Put seniority at the friction.** Embed senior platform and forward-deployed
engineers where work stalls, with transfer of ownership as a deliverable.
Augment the team you have while you decide what to hire permanently.

**Write the AI policy.** Hosted versus perimeter, evaluation gates, cost
attribution per workload, what may never enter a prompt. Turn improvisation
into policy while adoption is still young enough to shape.

**Then hire, into a system that can absorb people.** Now headcount compounds
instead of taxing. New engineers onboard onto a documented path, seniors
mentor instead of rescue, and the org chart finally matches the capacity it
was supposed to buy.

That mapping step is what THNKBIG's [Production AI/Kubernetes Readiness
Assessment](https://www.thnkbig.com/assessment/) does: a paid engagement, typically four to five weeks, time and
materials against a scoped proposal. It ends with a plan your team can execute
with us or without us. I am biased, obviously — it is my firm — but the
sequence does not depend on who runs it. Map, fix the path, apply seniority,
write the policy, then hire. In that order.

## 8. How you know it worked

Upscaling is measurable without inventing benchmarks. Watch the direction of
five things. Lead time from code done to production. Senior hours spent on
rescue and routing versus building. Spend you can attribute to a workload and
an owner, cloud and tokens alike. Systems with a named owner who could
rebuild them. And the one I trust most: whether your team can run the platform
on a bad night without calling the people who built it.

If those move the right way, the org has upscaled, whatever the headcount did.
If they do not, more hiring will only make the same system more expensive.

The orgs I have seen scale well — at carrier scale, at game-launch scale, at
mid-market scale — shared one conviction: leverage first, headcount second,
ownership always. Build the platform your team owns. Put senior judgment where
the friction is. Write the policy before the practice hardens. Then grow.

If you are deciding whether to hire a platform team, bring in senior help, or
rebuild the path to production first, that is the conversation worth having
before the requisitions open: https://www.thnkbig.com/contact/
