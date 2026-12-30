Terra Incognita, Unknown Land
On the islands your systems believe in

On the night of September 8, 1923, a column of U.S. Navy destroyers ran south along the California coast at twenty knots, in fog.

The lead ship, the *Delphy*, carried the squadron's navigator. He was working by dead reckoning.

> **Dead reckoning:** working out where you are without a new measurement. Take your last known position, add your speed, your heading and the time that has passed, and draw where you must be now. Sailors were using the phrase by 1613. You may hear that it's short for "deduced reckoning," but there's no good evidence for that. The story just got copied.

Dead reckoning is how ships crossed oceans for centuries. Its weakness is that every hour since the last real measurement gives error more room to grow.

There were real measurements on offer. A radio station on shore sent bearings that put the squadron somewhere it didn't believe it was. Radio direction finding was new. Bearings were doubted, one was misread, and the flagship broadcast a position that was wrong. Slowing to take soundings, to measure the depth of the water, would have cost time on a speed run, and the *Delphy* didn't slow.

At nine o'clock the *Delphy* turned east for the Santa Barbara Channel. The channel was where the chart said it was. The squadron wasn't. The ship hit the rocks at Honda Point at full speed, and ship after ship behind her, following the leader as they had been trained to, turned where she turned. Seven destroyers were lost. Twenty-three sailors died.

They were experienced sailors, working with familiar instruments. [The Navy's own history](https://www.history.navy.mil/research/library/online-reading-room/title-list-alphabetically/h/honda-pedernales-point-california-disaster-8-september-1923.html) blames unusually strong currents and "navigational complacency." Experience did not save them from trusting the wrong account of where they were: a position built from the past, over a measurement taken in the present. Down the column, ships inherited that account from the one ahead.

Your systems are steaming in column right now. Some of them are AI agents, acting on a map another system drew, at a speed no navigator in 1923 could imagine.

## Two ways a map lies

Old mapmakers had a phrase for the edge of their knowledge: *terra incognita*, unknown land. The label didn't describe the land. People lived there; rivers ran there. It described the map: this is where our information stops.

A map can be wrong in two directions.

It can show something that isn't there. In 2012 an Australian research ship, the *Southern Surveyor*, was working in the Coral Sea. Scientific databases and Google Earth showed an island there, a dark shape about fifteen miles long. The ship's navigational charts didn't, and showed water about 1,400 meters deep. The ship passed about three miles from where the island should have been. The crew looked out at... open ocean.

"Sandy Island" traced back to a whaler's report in 1876. It reached a British Admiralty chart in 1908. Later charts printed two letters beside it: ED, *existence doubtful*. The French hydrographic service removed it in 1974, and the Australians followed in 1985.

But when paper charts were converted into a digital shoreline database, the island came along, and in the data built from it the island was simply land. The correction existed. It didn't travel as well as the error. The scientists published its [obituary](https://doi.org/10.1002/2013EO150001) in April, 2013.

The map at the top of this piece has a false island of its own. It was drawn in 1630, and it shows California cut off from the mainland. It also runs the Rio Grande, the river of my home state, into the wrong sea.

Or a map can leave out something that is there, and not say so. That is the blank nobody labeled.

Every IT and security team I have worked with has both.

**Sandy Islands** are things your systems say are there that aren't:

- the server in the asset inventory database that was decommissioned two years ago;
- the service account that still belongs to someone who left;
- the vendor still marked active after the contract ended; or
- the API in an agent's tool registry that was retired last quarter.

**Terra incognita** is the territory your map doesn't cover. The danger begins when the map doesn't admit it:

- the SaaS app someone put on a corporate card;
- the automation a team built because the ticket queue was too slow;
- the agent a developer wired up on Friday afternoon; or
- the data that left through a tool nobody registered.

I wrote about this terrain three years ago in *[Mapping the Cyber Terrain](https://medium.com/@chrisperkins505/mapping-the-cyber-terrain-the-intersection-of-cartography-and-cybersecurity-69ab57843be1)*, when the hard part was drawing the map at all. The hard part has moved. We can draw maps now faster than anyone can check them, and the readers acting on those maps are no longer only people.

## Why the reckoning wins

If the measurements were available at Honda Point, why did the reckoning win? Three reasons, and all three are in your environment.

**Reckoning feels like knowledge** - A dead-reckoning position is a calculation, and calculations look precise. The radio bearing that disagreed looked like noise. Every stale entry in your asset inventory has the same advantage: it's in the system, formatted, with a last-modified date, and the alert that contradicts it is one signal among thousands. That's navigational complacency, with a dashboard.

**Measuring costs time** - Slowing down for soundings meant missing the schedule. Verifying an inventory means someone walks the data center, queries the cloud account, asks the owner. It is never in the daily standup meeting. The map is free to consult, and the measurement isn't.

**Followers copy the leader** - Most of the ships behind the *Delphy* followed her into the turn. Copying is how Sandy Island outlived its own correction. Agents are built to follow. A planning agent reads the inventory and writes a task list, and five other agents execute it. None of them takes a sounding. They inherit the map, the way the column inherited the turn.

In *[The Cost of Free Maps](https://medium.com/@chrisperkins505/the-cost-of-free-maps-c2c611a5b659)* I argued that when a map costs nothing to produce, the tie between map and ground breaks. Agents drive the cost down twice. They make maps cheap, and they make acting on those maps cheap. Checking the ground still costs us something.

## The map that writes the land

Sandy Island has one more thing to teach us.

When the scientists reported that the island wasn't there, some other scientists didn't believe them. The doubters had evidence. Several data sets showed it, including sea surface temperatures derived from satellites. There were no temperatures over Sandy Island, which is what you'd expect over land.

Then people looked at how the data was made. Early in the processing, a mask had been applied to separate land from water. The error in the shoreline database had carried into the mask. The map said land, so the water there was left out. The missing water looked like land.

The map had decided where to look, and the blank it left behind looked like proof. A false island had made its own terra incognita.

Maps push back on the ground they describe. A risk score decides which transaction gets reviewed, and the review decides what the fraud team learns next. What happens when a threat actor learns which transactions never get reviewed?

An agent pushes harder. Say a vendor's contract ends, and an administrator removes its access. The inventory still lists the vendor as active. An agent sees the mismatch and restores the access. A scanner, working perfectly, confirms the access is there. The compliance dashboard turns green.

Now the map and the ground agree... and the vendor is back inside. The next survey confirms what the first map invented. A fresh measurement can tell you what is there. It can't tell you whether it **ought** to be.

## Who gets to change the ground?

You will never have a complete map, and the old mapmakers knew it. A record alone shouldn't be enough to change the ground. The fix is to reverse which way authority flows: let the territory decide how far the traveler goes, not the other way around.

That is the idea behind the [Kinetic Trust Protocol](https://kinetic-trust-protocol.net) (KTP), and navigation is the simplest way I know to say it.

A navigator has two ways to know where the ship is. Dead reckoning carries the past forward: where you've been, how fast, how long. A fix comes from the present: star sights, radio bearings and landmarks, with soundings to check them. Neither is enough alone. Reckoning drifts. A fix without a track tells you where you are but not where you're headed. Good navigators use both, and the longer it has been since the last fix, the less they trust the reckoning.

KTP scores trust the same way. An agent's trust score starts with its standing, what it has done and who answers for it, and scales that by the present conditions of the environment it is about to act in:

**E_trust = E_base × (1 − R)**

E_base carries that standing forward. R is what the latest soundings tell us about the conditions ahead. When the water gets shallow, trust falls, however good the history was.

Then [the Zeroth Law in KTP-Core](https://github.com/nmcitra/ktp-rfc/blob/v3.0.0/rfc-src/ktp-core.md#the-zeroth-law) sets the limit on what the agent may do:

**A ≤ E**

A is the risk of the action the agent wants to take. For an AI agent, E is the trust score above: its standing, scaled by conditions measured now. A can't exceed E. Deep water doesn't grant permission to sail anywhere. It only tells you how deep it is.

Go back to the vendor. The inventory says active. The scanner says the access is there. Where is the grant that says the vendor may have it today? If that grant ended with the contract, no amount of agreement between the inventory and the scanner can bring it back. KTP [checks for a current grant](https://github.com/nmcitra/ktp-rfc/blob/v3.0.0/rfc-src/ktp-enforce.md) as well as the depth of the water.

In charted deep water, an agent with good standing can move fast. In fog, near rocks, or past the edge of the map, its autonomy shrinks until someone takes a new measurement. Honda Point is what happens when the order runs the other way, when the speed is set by the schedule and the reckoning, and the sea is expected to agree.

> Five fresh permissions based on one stale map are still one stale map.

Now put those agents back in column. KTP doesn't hand out standing permission. An agent's request carries a [short-lived proof](https://github.com/nmcitra/ktp-rfc/blob/v3.0.0/rfc-src/ktp-core.md#lifetime) of where that agent stands, good for ten seconds at most, and the proof alone doesn't authorize anything. The action still has to be checked, for that agent, in the conditions around it right now. The agent can't inherit the leader's proof.

But fresh isn't the same as independent. If five agents query the same inventory, you get five answers, five timestamps and one source. That is one sounding, heard five times. So for its trust scores, KTP also calls for [independent sources](https://github.com/nmcitra/ktp-rfc/blob/v3.0.0/rfc-src/ktp-core.md#multi-dimensional-scoring), checked against each other. Sources that share a mistake will still agree, while independent ones give you a chance to hear the disagreement.

I left something out about Honda Point. Toward the back of the column, [people started checking](https://magazine.atavist.com/2023/dead-reckoning-honda-point-navy-disaster-1923). The captain of the *Stoddert* broke the order against navigating on his own and asked the shore station for bearings. The navigator of the *Paul Hamilton* suspected trouble ahead and spoke up. The captain of the *Thompson*, last in line, saw the confusion in front of him and slowed to take soundings.

Those three ships never made the turn. They had been told to follow. They were still responsible for where they were going.

## Monday morning

You can start without a protocol. Measure something, and label your blanks.

- **Print your terra incognita** - Every inventory, asset register and agent tool registry should carry a coverage line: where its view stops. "Cloud accounts outside the org: not covered." A labeled blank is a finding.
- **Sail to three islands** - Pick three entries this week and verify them against the ground: the server, the account, the vendor. Count how many match the ground. Three is too few to grade the whole inventory. It's just enough to find out whether you can verify three entries. Then work in the other direction: discover something independently and see whether the map contains it.
- **Put an age on the chart** - Any authority derived from a map should expire. If an agent acts on an inventory entry, the entry's last verification date is part of the decision, and past a threshold, the agent stops and asks.
- **Make every ship take its own sounding** - In multi-agent workflows, no agent should inherit another agent's permission. Each one checks the environment before it acts. Then trace the sounding back: take three systems that agree on something important and find out where each one got it. If they share a source, you have one sounding. **Ask, too, whether one of them created the condition the others are confirming.**
- **Slow for soundings when the fog comes in** - When conditions degrade during an incident, an outage, or anything unexplained, reduce agent autonomy automatically. Don't just raise an alert and keep the speed.

## Mark Twain

On the Mississippi, a steamboat in uncertain water carried a leadsman at the bow. He dropped a weighted line and called the depth back to the pilot. "Mark twain" meant twelve feet. Samuel Clemens piloted those boats before he became a writer, and those two words became his pen name.

The call told the pilot how deep the water was. It didn't say whether the boat would fit. In twelve feet of water, a boat that needs six goes through. A boat that needs fourteen runs aground. Same river, same call, different boat.

Now make the boat an action. An agent asks to read a log file, and there's plenty of water. The same agent, a minute later, asks to delete a database. Nothing about the agent or the conditions has changed. The action needs more water than there is. That is A ≤ E.

The leadsman kept calling, because the river kept moving. Yours does too. The vendor contract ended Friday. The incident started ten minutes ago.

When the call comes back shallow, will your agents still make the turn?

I stand for questions.
