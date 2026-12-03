# Marxet

Marx + market. A platform where every public project is a company that anyone can take over.

- Possible taglines: "Compete as teams. Earn as equals." / "Take the hill."
- **Hammer & Stock** is reserved as the name of the future index fund (see below).

## The idea in one paragraph (the north star)

This is the founder's own description and the reference for every rule. Every rule should fit inside it. If a rule needs a long explanation, it's probably wrong.

> Imagine GitHub, but every public project is a real company. Anyone can contribute. AI agents measure how much each person or team adds, based on the work itself and on actual growth like revenue and users. Whoever is top of the leaderboard runs the company and takes about 99% of its profits for as long as they stay on top. If someone else outbuilds them, the top spot and the money go to the new leader.
>
> The twist is that you can team up with as many people as you like, and everyone on the team splits the money exactly equally. There's no pay hierarchy at all. It's a capitalist skeleton with a communist heart: teams compete like companies, but nobody inside a team competes with each other.
>
> The platform legally owns every company and takes a small fee from each one. The winning teams get a profit-sharing deal, a bit like tenants subletting a house. Later on, outsiders could invest in an index fund of every company on the platform. It's like Y Combinator with no application process, where any idea can be taken over by whoever builds it better.

## The concept

### Projects are companies
- Every public project on Marxet is a real company. Anyone can contribute by forking and opening pull requests, the same way as on GitHub.
- Ideas are openly takeable. If you think you can build someone's idea better, you compete on that same project, and if you outscore them you take it over.

### The leaderboard decides who runs it
- Contributors (solo or in teams) earn points for the value they add: the quality of the work plus its real impact (revenue, users, growth). Points measure the total value contributed, not the rate.
- Whoever leads the leaderboard are the project's "CEOs". They run the business and receive about 99% of its profit while they stay on top.
- If you lose the top spot, you stop earning. You can keep fighting to win it back or walk away.

### Equal split inside a team (the headline)
- Teams can be any size, from 1 person to a million.
- Everyone on a team earns exactly the same: 1/N each. There is no wage hierarchy and no role that pays more.
- Adding a member dilutes everyone equally, so teams only add people who bring in more than they cost.
- Salespeople, designers and so on are team members on the same 1/N. There are no outside employees.
- "Capitalist skeleton, communist heart": teams compete like companies, and nobody competes inside a team.

### The platform owns, the leaders earn
- Marxet (a fund or holding company) holds 100% of the equity of every project and acts as its legal board.
- The leading team gets a profit-sharing agreement for about 99% of the profit, like subletting a house. Marxet keeps a small cut.
- Because Marxet owns every company, a team can't break away and hire people outside the system: the board decides who gets paid.
- Business model: a small cut of every company on the platform, which adds up to an index of everything built on it. Later, outside investors could buy into that index (working name: Hammer & Stock).
- Be openly transparent with contributors about this deal. Trust is the product.

### AI agents keep score and pay out. They don't manage.
- Agents measure contributions (the quality of the work and its effect on growth metrics) and compute points.
- Agents decide which contributions are kept. The leading team cannot reject work: if a challenger's work improves the product, the AI orchestrators keep it, whoever it comes from. (Decided.)
- The leading team runs the company and sets its direction. The AI keeps a contribution when it fits that direction and its real results (revenue, users, growth) back it up: the work itself plus actual growth, as the pitch says. (Decided.)
- Agents run the payouts (the treasury).
- Agents do not run the business day to day. That's the leading team's job.
- Humans are the legal owners and directors. Agents are orchestrators.

## Open decisions
- **How non-coders earn points.** Merged code is easy to score. Sales, design and marketing work needs its own way to earn points.
- **Payout curve when the leader changes.** Losing by a single point shouldn't be a cliff. Options: winner-takes-most (for example 60/25/15), payouts proportional to points, seasons (the leader is locked in for a season such as a month), a founder royalty. Current lean: seasons plus winner-takes-most. Not decided.
- **Scoring.** What exactly counts, how to stop people gaming the judge, and publishing the rubric so people trust it.
- **Continuity across takeovers.** Customer commitments, contracts and brand changes need rules that hold whoever is on top.
- **Legal.** The holding structure, the profit-sharing contracts, and unpaid-labor law (frame contributions and payouts as prizes or bounties). Needs a lawyer before real money is involved.
- **Team size.** Big teams have an edge. The working view is that team size follows success, so it should mostly balance itself.

## Build path
1. **Scoreboard.** A GitHub App that scores merged pull requests on a repo and shows a live leaderboard. No money and no legal setup.
2. **Dogfood.** Run Marxet on its own repo and let contributors compete for the top spot.
3. **Funded prize seasons** on one real project that earns revenue.
4. **Legal fund** and profit-sharing contracts, then open the platform to anyone.

Current focus: perfecting the rules (the "recipe") before building anything (the "cement"). Work through the open decisions one at a time, record each one as it's made, and test the rules cheaply (a simulation, a small game with friends) before building step 1.
