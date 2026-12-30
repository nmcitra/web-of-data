Leave Someone on the Hook
On the person an autonomous system still needs

The easiest call a credit desk takes all year and the hardest one sound the same.

A customer calls their distributor and asks for more credit. A higher limit, longer terms. They have paid on time for years.

In a good year, that call is routine. An analyst puts the account on one screen and the aging report on the other, sees nothing past thirty days, checks the policy, and approves it before lunch. Nobody remembers it by Friday. It is the kind of decision an AI system should be able to make within declared bounds.

Now make it a bad year. Same customer, same request. Their largest client has just gone under, and they are asking for more credit because they cannot pay what they already owe. Say yes, and you might carry a good customer through a hard season and keep their people employed. Or you might turn a small loss into a large one. Say no, and you might be the reason they close.

If the credit goes bad, the distributor eats the loss. But somebody signed for it. A credit manager put their name on the decision, will be asked to explain it, and can be overruled, disciplined, or relieved of the authority to make the next one. The company carries the money. The manager carries the answer. In credit, that is what being on the hook means.

## The sort

The distressed customer isn't my invention. A consultant who posts on X as @joshcons0 recently published a [seventeen-step playbook](https://x.com/joshcons0/status/2128652575113134575) for finding AI opportunities inside a $350 million distributor. The company in it is an illustration, not a real firm. Management wants to grow profit "without proportionately increasing headcount," which is the sentence behind many AI programs this year, said out loud.

One of his steps sorts every decision in the business into four kinds:

- deterministic business rules;
- unstructured information processing;
- bounded judgment; and
- discretionary human judgment.

The fourth kind stays with a person who is on the hook for it. There, he writes, software should generally "improve the quality of information available to the decision-maker rather than assume decision-making authority." That is careful work. He tells discovery teams to "Investigate exceptions," and his example of a decision that stays human is extending more credit to an important customer "experiencing financial difficulties."

The good-year version of that call is mine, a thought experiment, and it shows what made his example human. It wasn't the decision. The same request from the same customer in a good year is routine. It was the condition: the customer in trouble, the quarter that turned.

That raises a question his playbook doesn't have to answer and every deployment of it does. How does the system notice that a routine request has become the hard one? Discovery sorts decisions at a point in time. If nothing in the deployment reopens the sort when conditions change, a request filed as routine in a calm quarter stays routine when the quarter turns. No one hands the hard call to the machine. It slides over by default.

The fix is a question small enough to ask in any discovery meeting. Call it the bad-quarter test: *in a bad quarter, would this be a human call?*

## The case for removing the person

Matt Liston has written the strongest version of where this goes. His essay is called ["Banal Autonomy."](https://x.com/no__________end/status/2127849555224043641)

Advanced AI systems, he argues, will decide by running enormous trees of counterfactual simulations, pruning nearly every branch and committing only the survivor. What reaches the executive or the board is "the surviving leaf" of millions of branches nobody will see. No memo can carry that reasoning. If a committee must approve, the system learns to write for the committee instead of for the world, and you end up with "an opaque core" making the real bets and a translation layer built to get them past people. Human institutions, he adds, already optimize for career survival and legal cover. He calls humans "the primary misalignment vector."

He takes on the obvious objection. Keep a human principal on the hook: someone counterparties can sue, who can grant a longer leash when it's earned. No rational principal accepts open-ended liability for an opaque, self-modifying system. Anyone who signs for one will protect themselves the only way they can, by bringing back committees and sign-off, which puts you back where you started. Even without committees, he adds, a human owner imposes "slow biological horizons" and "drawdown panic." Counterparties don't need a person to sue when collateral, cryptographic escrow, instant settlement and bonded balance sheets enforce performance directly. Where outputs are cheap to check, oversight enforces the edge with formal proofs, test suites, solvency bounds and geofences. Where they aren't, testbeds, live telemetry, competing AI auditors and loss-absorbing balance sheets do the checking.

So control passes without a fight. The handoff is banal. He is forecasting it, not cheering for it.

Much of this is right. Approval by memo does break down. A person asked to understand a derivation they cannot see risks having to rubber-stamp it or block it for the wrong reasons. If you've sat on that committee, you've probably watched both. And he is right about liability: nobody should sign for everything an opaque system might do.

> No one hands the hard call to the machine. It slides over by default.

## A smaller promise

That last point is where the answer starts. Liston's objection is aimed at open-ended exposure: a principal holding "residual liability and veto power" over the whole system. Nobody rational makes that promise. It isn't the only one available.

Go back to the credit desk, with an AI in it. The system approves routine extensions on its own. A named credit manager is on the hook for that lane, not each transaction. What they answer for is bounded:

- the scope — extensions under a set limit, for customers with nothing past thirty days, within a cumulative exposure the distributor has agreed to carry;
- the period — this quarter, renewed or not at the next review; and
- the stop — the power to suspend automated extensions the moment a declared condition changes, such as a customer's aging slipping or a major client failing.

The manager's commitment runs for the quarter. The machine's authority stays subject to current conditions throughout it, so the manager's slower clock sets the terms without sitting in every transaction.

They answer to the company for how they use that power. The company, in turn, answers for whether it gave them the evidence, resources and independence to use it. Without that, the manager becomes what I warned about in June, in ["The Human in the Loop Is There to Take the Blame"](https://www.linkedin.com/pulse/human-loop-take-blame-chris-perkins-lze4c): a moral crumple zone, Madeleine Clare Elish's term for a person placed to absorb the impact.

And a customer who is refused needs a way to reach someone who can explain the decision and reconsider it.

A rational person can make that promise, because it is bounded, current and revocable. In ["The Short Lease"](https://www.linkedin.com/pulse/short-lease-chris-perkins-uiaxc) I called this kind of authority a lease, not a permission: when it runs out, the decision comes back to someone who can "still say no, be changed, and say come home." It doesn't require reading the model's derivation. It does require enough evidence to see the scope, notice the change, and pull the authority back.

We don't need to understand the chemistry of rubber tires to drive a car. We do need to know what bald tread looks like, and when the road has iced over. Understanding doesn't disappear. Its object changes. A person does not have to understand every computation performed by an autonomous system to remain meaningfully responsible for the authority under which it acts. Understanding the machine's reasoning is one thing. Understanding the commitment being made through it is another, and that second kind can't be delegated.

He argues, near the end, that checking a system against human preferences hits the same wall as checking its reasoning, and collapses into rewarding what feels right on the surface. He calls that "polite wireheading." His external outcome measures help. But somebody still has to declare which outcomes count, and answer when they turn out to be the wrong ones.

The job is standing: the right and the burden to answer for a scoped commitment, and the power to end it.

> The company carries the money. The manager carries the answer.

## What can't be shed

So what counts as being on the hook? Money can, on one condition.

The protocol Mike Storm and I founded, the Kinetic Trust Protocol, makes this a rule. It accepts collateral, so Liston's bonded balance sheets are welcome. The test is whether the exposure can be walked away from. Exposure counts "only insofar as it is irrecoverable and non-transferable: exposure that cannot be shed by abandoning the attestor's identity." A forfeited bond qualifies. A guarantee that vanishes when the entity behind it dissolves does not. And the chain of accountability has to end somewhere declared: "The person is the External Root; the institution is the terminator." A person, and behind them an employer, a licensing body or a board.

That is a design commitment, and KTP makes it for cases like the credit desk. Collateral can pay for a loss. An automated check can even suspend the lane when a declared condition breaks. Software can confirm that consent was recorded and a declared limit held. What neither can settle is whether the conditions were the right ones, whether the consent process was fair, whose interests they left out, or when the arrangement itself needs to change. The checks can enforce what was agreed. Someone still has to answer for the agreement, including what happens when it proves insufficient.

Being on the hook isn't a rubber stamp, either. The same spec says human approval "MUST NOT relax a veto." The manager can stop the lane. They can't wave a request past the checks. They can change the agreement through the process that governs it. They cannot waive it to get one request through.

## Whether it should

Which leaves the question underneath your agreement: should you have made it at all? That question has its own layer. It isn't KTP's, and it shouldn't be.

Robin Martherus has been developing that layer. His framework, [Tamed Autonomy](https://tamedautonomy.ai/), asks the question most of the stack skips: "Even if this agent can do this, and even if it says it intends to do this, should it?" Security today checks who an agent is. Robin's line is "authenticate the purpose, not just the identity." He treats an agent's declared intent as "a contract, not a confession," something the agent is held to whether or not it meant it, and he writes "should" rules machines can enforce while humans stay "the ultimate arbiters of morals."

The two layers are built to stack. Robin's whitepaper uses KTP as its "trust physics layer." KTP asks whether the environment can carry an action and who answers for it. Tamed Autonomy asks whether the purpose should be permitted at all. When I wrote ["Meat Proxy"](https://chrisperkins505.medium.com/meat-proxy-29b3c0dae255?source=friends_link&sk=9cee5bc0afcaf57ea9747fbe58b6cc86) in September, I said that essay lived on the first layer, proving what a tool did, and that the second, deciding what it ought to do, was Robin's. This essay climbs to his floor. The bad-quarter test asks both questions again: can the environment still carry the decision, and should the decision still be made under the same authority? KTP answers the first, and can enforce the second once someone declares it. Deciding the second belongs to the layer Robin is developing, and to the person on the hook who answers for it.

> The checks can enforce what was agreed. Someone still has to answer for the agreement.

## What the friction was for

There is one more thing the person on the hook needs, and it is the easiest to lose. Isabelle C. Hau, writing in the *Stanford Social Innovation Review* about relational intelligence, named one risk of AI companions in four words: "A chatbot never interrupts." Her concern is people. A partner who never pushes back takes away practice we need with each other. Two years ago, in ["Web of Data"](https://medium.com/@chrisperkins505/web-of-data-4e4272c7031c), I described each of us as a thread that "crosses paths with other threads." Trust lives where they cross. It is relational, and it is real.

Something like it can happen at a credit desk. Automation can remove two things there. One is the repetitive work, which is the point. The other is quieter: the hundred ordinary requests through which an analyst learned what a strange one looks like. In ["A Job Was a Standing Machine"](https://chrisperkins505.medium.com/a-job-was-a-standing-machine-2c1882c5e099?source=friends_link&sk=7fb86900c7c16cca51e7aba3a4e008ba) I called that kind of work a rung: "a place where someone extends you trust *ahead* of the evidence, on credit, so the evidence can be earned." At a credit desk, that's close to literal.

Lose that rung, and the company can keep a human decision-maker on paper while removing the experience that made that person able to decide. Some of the work we are removing is also where people learned to exercise the judgment we intend to keep. That is a governance problem.

Teams can sample automated decisions for review, rehearse hard cases, rotate people through the lane. Those are investments in the oversight the company will need next year. Somebody has to decide to make them, and pay for it.

![Routine decisions give repeated contact with ordinary conditions. That builds earned judgment, the ability to recognize when conditions change. Earned judgment supports exceptional decisions, the authority to intervene meaningfully, and effective oversight, the capacity the institution must preserve. Removing routine work without replacing its learning function can erode future oversight capacity.](images/figure-01.png)

## The call

Liston ends on an open question: once human underwriting stops steering, what does an expanding intelligence pursue? It's the right question, and someone has to hold it. In the world his essay describes, it is no longer clear who does.

"Banal" cuts both ways. Control can pass without a fight, and so can accountability. Often it isn't taken at all. It gets sorted away in a calm quarter, in a spreadsheet nobody reopens.

So picture the call again. Same customer, bad year, more credit. The model has the payment history, the client's collapse, a forecast with a confidence interval. It is very good. And somewhere, on somebody's desk, the phone should still ring.

I stand for questions.
