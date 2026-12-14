Trusted Advisor
On the FBI's Countershift, and where it stops too soon

"There's a fire outside. Should we call 911?"

My wife tapped me on the shoulder to say it. A scorched afternoon in Las Cruces, my headphones on, deep in work.

A power line behind our house had snapped. Sparks fell into the dry landscaping next to the shed where we kept a can of gasoline. I grabbed the hose, dragged it thirty feet, and started spraying. My neighbor came around the other side with his. My wife, still on the phone, canceled the fire department.

From "there's a fire" to "fire contained": 180 seconds.

Nobody approved anything during those 180 seconds. Every decision that mattered had already been made. The hose was hooked up. Calling 911 was muscle memory. The neighbor knew what a hose was for.

I opened my book, *Break the Chain*, with that afternoon, because it's the whole argument in three minutes. The fire will start. What decides the outcome is what you settled before it did.

Most security teams haven't settled it.

## The arithmetic

The book breaks response into three terms:

**time to containment = detection + decision + execution**

If that sum is less than the time an attack needs to complete, you can contain it. If it's greater, you're doing forensics.

The baseline in the book is five hours to detect, two to decide, four to execute. Eleven hours against an autonomous attack that can finish in fifteen minutes is a factor of 44. The FBI's own number isn't comforting either: in some of the cases it worked, attackers went from targeting an organization to privileged access in under three hours.

Look at the middle term alone, the one I call [time to good decision](https://medium.com/@chrisperkins505/time-to-good-decision-307710ad7a84). Two hours of decision is eight times the length of the whole attack. Set detection and execution to zero and a two-hour approval chain still loses. No faster detection tool fixes an unchanged approval chain. Only deciding earlier does.

## The worst case

A motivated actor hits a few soft targets at once. A handful of local school districts. A piece of an electric grid. A few more places, coordinated, that share almost nothing except the people who depend on them. Then it floods the gap with deepfakes, misinformation and disinformation, so nobody can tell which outage is real, which statement is true, or whether that call really came from the district office.

The target is our collective capacity to decide.

[Ambient Breach](https://kinetic-trust-protocol.net/research/ambient-breach) puts one ratio on it:

**ρ = Z / μ**

Z is the rate at which **action-relevant ambiguity** arrives: the things somebody has to resolve before anyone can safely act.

μ is the most your people and tools can durably repair in the same time.

Each service also has a reserve threshold, θ = 1/K, where K is how critical the service is; staying under it keeps the reserve that service needs.

When ρ passes θ, you're in ambient breach.

The queue may still be draining and every dashboard can still be green, but the margin this service requires is gone. If ρ stays above 1, unresolved ambiguity keeps piling up.

The page models a county of 50,000 people whose two-person IT team also runs the school district's network. What those two people can durably repair is μ. The actor's whole job is to drive Z up everywhere at once while their repair capacity stays fixed. ρ passes the reserve for every one of those places at the same moment, and it does it at machine speed.

Agents push Z up too. Every agent that reads an inbox, a ticket queue or another agent's output turns more of the world into something someone has to resolve.

We cannot outprevent an actor like that. We can out decide one.

Out deciding means the decisions are already made when the fog comes in: who can act, what each agent may do, who answers, and what holds when the evidence goes bad.

## What Countershift gets right

[Countershift](https://www.fbi.gov/investigate/cyber/countershift) is an FBI-led national cyber defense and resilience campaign. It builds on Operation Winter SHIELD and names six shifts in how attackers work, each paired with a countershift: what defenders do about it.

The first is "Defend at machine speed," and the launch video says what that means: "deciding in advance which protections can take effect automatically and who can authorize a response that could interrupt an essential service." That's the most important sentence in the campaign. It's the only one aimed at the decision term.

The fourth covers AI tools, which the page calls "super intelligence (SI)": "limit what they're allowed to do, and require a person's approval for important decisions." I agree with this one most. A trusted advisor recommends. A person decides.

The page is short, plain and correct. Two of the six, on trusted updates and on recovery, it covers well. In the other four it stops too soon, and the gap is the same each time. It says what to decide in advance. It stops before how that decision holds once an agent is acting thousands of times a day. A trusted advisor tells you that part too.

## Approval at machine speed

Put the first and fourth countershifts side by side. If a person's approval happens in the moment, it lands in the decision term, and the arithmetic says you lose. The FBI's answer is to decide in advance, which leaves you to work out what an advance decision looks like for an agent.

A person approves the bounds before the agent acts, signs them, and answers for them. Inside the bounds, the environment decides each action: what's true on this system, this hour, under this load. Outside them, the agent advises and the person decides.

That takes the person out of the decision term without taking the person out of the decision. People set and renew the bounds at human speed. The check runs at machine speed, every time. In [The Short Lease](https://www.linkedin.com/pulse/short-lease-chris-perkins-uiaxc) I wrote that machine authority should run down unless someone renews it. Here the lease runs in seconds.

That check has to exist in four places Countershift doesn't reach.

## Where it stops too soon

### It stops at theft

"Know what each of those keys can reach and how to shut it off if it's stolen" assumes the problem is a stolen key. Plenty of damage involves nothing stolen.

In [The Meter Is Not a Bound](https://www.linkedin.com/pulse/meter-bound-chris-perkins-rocgc) I called it **authorized inappropriate execution:** the key works as issued, the action is wrong for this moment, and it runs anyway, because the only thing positioned to object is a credential, and a credential doesn't object.

*What goes there:* authority computed from the environment at the moment of the act. One open protocol specifies how. Its tier thresholds, sampling rates and proof lifetimes are design parameters, not field measurements, and you can check each one. The public form is one line:

**E_trust = E_base × (1 − R)**

E_base is the agent's earned standing from its history. R is environmental stress, from 0 to 1. The result picks the tier: 72 or more can change configurations, 58 or more can read, 22 or more can only watch and log, and below that the agent hibernates. A tier caps a grant the agent already holds. It never creates one.

Take an agent with an E_base of 80. At R = 0.1, it scores 72 and can change configurations. At R = 0.2, it scores 64 and can only read. At R = 0.3, it scores 56 and can only watch. Same agent, same key. And well before any tier drops, as an action gets close to what the environment can support, the protocol deautomates: it raises supervision and brings a person in before the action runs. A stress input the system can't observe counts as 1, never 0, so a blind spot shrinks authority instead of granting it.

**This week (4 to 6 hours):** you can't shut off a key nobody owns. Export every account from one system, your directory, your cloud IAM, or your most critical application. Sort by last authentication. Flag anything idle for 90 days. Mark which ones hold admin rights and which ones have no known owner. Include the service accounts and API keys; "last used" is the column you want, and "owner" is the one that will be empty.

Before you disable anything, confirm the owner and what's scheduled against it. Idle for 90 days is a flag, not a verdict: some accounts run once a quarter, or only in a recovery. Then disable one, with a tested way to restore it in under five minutes, and watch through its whole operating cycle. If nothing breaks, do more.

### It stops at the approval

"Require a person's approval" is necessary, and it decays. When every important act asks, people stop reading and start clicking, the veto fatigue I described in The Short Lease. And a person handed a finished recommendation is anchored before they say a word. An advisor worth trusting shows its sources, its uncertainty, and the options it rejected.

*What goes there:* review in proportion to power. A person reviews a random sample, and the sample grows with what the agent can do: none for an agent that only watches, 0.1% for read-only work, 1% for an agent that can change configurations, 10% at admin level. The agent can't predict which action a person will see.

Run the numbers at 1%. The chance that none of an agent's actions gets reviewed is 0.99 to the power of the number of actions. Over 100 actions that's 37%. Over 300 it's 5%. Over 1,000 it's 0.004%. Sampling catches patterns, not single acts. A single bad action has a 99% chance of going unreviewed. That's why sampling can't stand alone, and why the per-action check above has to.

**This week:** list every AI tool or agent with write access to anything. Next to each, write two things: the person who answers for it, and the decisions it may never make alone. If you can't fill in the first column, you've found your important decision. It's the roster from [Machine Gods](https://www.linkedin.com/pulse/machine-gods-chris-perkins-cfvkc).

### It stops at the off switch

"Cut off an attacker's access when an account is taken over" ends new access. It doesn't end what's already running: a token already minted, a job already scheduled, a subagent on its own clock. The Short Lease called this the kill switch without a handback.

*What goes there:* authority that steps down instead of switching off. As R rises, authority drops to the tier current conditions permit. On each drop the agent cancels the scheduled work the new tier doesn't allow, notifies the systems that depend on it, and continues in-flight work only while current authorization still permits it. If an action outlives its proof, the agent gets a new proof or stops through a safe transition it declared in advance. That's still the agent checking itself, and someone outside has to verify the handoff, which is where [Self-Destructing Agents](https://www.linkedin.com/pulse/self-destructing-agents-chris-perkins-pazhc) left it.

**This week (2 hours):** pick one incident that repeats, a deception alert on a critical pathway or an admin login from a new location, and write the playbook down:

Trigger: what fires.  
Action: what happens automatically.  
Notification: who hears about it, after.  
Rollback: how it undoes itself if it was wrong.

Run it in observation mode for two weeks, logging what it would have done. Then compare: "The playbook would have triggered in 30 seconds. Our manual response took 4 hours." Observation shows when it would fire, not that it would work, so test the action and the rollback in a controlled exercise before you let it run.

### It stops at the door

"Confirm who someone is before giving them access" covers the door. The page doesn't say how authority gets checked once the person, or the agent, is inside.

For people, the book's answer is the golden path, a pre-authorized workflow:

An on-call engineer, a P1 incident: four hours of read-only production access, granted automatically in 30 seconds, every query logged, expiring on its own. Speed is the reason people use it instead of working around it. Expiry is the security. That turns a compromised credential into a time-based blast radius, not a permanent one. The window closes on time. Whatever was read inside it stays read.

*What goes there,* for agents: a proof for every action, bound to that action's hash, usable once, and valid for ten seconds at most. A stolen proof can authorize only the action it's bound to, and only until it expires. The damage from that one action can last much longer, which is why the check happens before it runs. Four hours is already a big improvement on permanent. Ten seconds is 1,440 times smaller again.

**This week (3 to 4 hours):** find the access request that takes days and should take minutes. Ask your developers; they'll know. Document today's steps and approvals, the ideal version, what could be pre-approved, and the cost: requests per month, times hours lost, times the hourly rate.

Pick one of the four this week, not all four. Three come from [Break the Chain](https://breakthechainbook.com), with the scripts for what to tell your manager on Friday. The book is not-for-profit: all proceeds go to buying books at cost and giving them to students.

## Who owns it, and how you'd know

Someone has to own all of this. The book calls for a chief resilience officer who reports to the CEO or the board, not the CTO or the CIO, with a Trust and Access Office as its operational arm. The SOC asks, "Did this violate a rule?" The TAO asks, "Should this access be trusted right now?" The TAO grants the short lease, and it checks against the part most programs skip: a written record of what was declared.

![The ODAM ecosystem: purpose and accountable authority set the bounds; Declared, Join and Observed hold the evidence; the Action Gateway and Infrastructure Layer evaluate each action; the trust protocol bounds the authority; measurements feed review](images/figure-01.png)

*The [ODAM ecosystem](https://odam.community/reference/ecosystem): the end-state map of how an outcome, its evidence and the authority to act connect.*

- **Declared** holds what the organization committed to, written by the people accountable for the outcome. It's the hose that was already hooked up.
- **Observed** holds what the evidence shows, with sources, times and limits, including what's missing.
- **Join** compares the two and records findings.
- And **comparison grants no authority**: a finding informs a decision, it doesn't authorize an action.

Authorization runs on its own path, one action at a time, against the declared limits and current conditions. "Conditions tighten granted authority; they never widen it." Without enforcement at the action, the lease is only a promise; the protocol enforces it inside a [Blue Zone](https://kinetic-trust-protocol.net/specs/blue-zones), and I made the [longer case](https://chrisperkins505.medium.com/blue-zones-where-agentic-trust-becomes-enforceable-6d273c0a2a02) on Medium.

---

An illustrative case from the site.

- Declared: a vendor's bank details change only after out-of-band verification.
- Observed: an AI agent updated the details from an emailed request, with no record of the verification.
- Join: the required verification isn't evidenced.

The payables lead holds the payment and calls back. No alert fired and nothing was stolen; the agent did what its credential allowed. Only the declared record knew it was wrong.

Remember the call from the district office. It's observed, not missing. But the declared record says a change like the one it asks for needs out-of-band verification, and Join records that the verification isn't there. Until it arrives, the call alone can't authorize anything, however real it sounds.

The TAO keeps three numbers for the board. Each measures whether you decided in advance.

**[Days at Risk](https://medium.com/@chrisperkins505/days-at-risk-how-complacency-fuels-catastrophic-outcomes-80576b12a450)** counts from the earliest record that shows you knew to the day the exposure was mitigated. A slow acknowledgment never shortens it.

**[Time to Good Decision](https://kinetic-trust-protocol.net/writing/time-to-good-decision)** runs from first signal to a decision that holds through its stated window, per incident class, at the 90th percentile. Show the reversals that came from bad judgment apart from the changes that new conditions forced.

**[Ambient Breach](https://kinetic-trust-protocol.net/research/ambient-breach)** is ρ, measured before you add agents, not after. A flat backlog doesn't prove the reserve is safe.

## Real talk

Every failure in this piece is happening somewhere today. An attack that finishes in fifteen minutes. A response that takes eleven hours. A key that works as issued while the action it allows is wrong. A backlog that looks flat while the margin underneath it is gone.

None of this is a forecast. It's the afternoon we're already in.

When the fog comes, what the system can't observe counts as maximum stress, so every agent's authority shrinks on its own, before anyone calls a meeting. Nothing gets bolder because the world got harder to read.

And we're adding agents faster than we're deciding anything about them. Every one is another power line over dry ground. Plenty have no hose hooked up, no name written next to them, and nobody who decided in advance what they may do when the wind picks up.

That fire in my backyard didn't go out because I had a fire truck or a team of professionals. It went out because the decisions were already made, and because my neighbor came around the other side with his own hose. I dedicated the book to people like him: "the communities that defend each other without being asked."

That's who we have to be now. People who decided earlier, and who show up for each other.

The fire is going to start. If your ρ is past your reserve, it already has, and every dashboard you own is still green.

Which of your important decisions has a person already made?

I stand for questions.
