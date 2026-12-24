## Method

**PASTA** gives the order of work and the link to the business. **STRIDE** finds the threats inside it.

| PASTA stage | In the tool |
|---|---|
| 1 Objectives | Criticality, threat actors, multi-tenancy, data categories and availability need |
| 2 Technical scope | Boundaries and elements; anything left out needs a reason |
| 3 Decomposition | The graph, its properties and what is missing |
| 4 Threat analysis | STRIDE rules on elements, calls, connections and boundaries |
| 5 Weaknesses | Vendor controls that match each element (a list to verify, not an automated check) |
| 6 Attack modelling | Paths from outside, from stolen administrator access and from suppliers to data |
| 7 Risk and impact | Scores, existing controls and mitigations |

The rules are in `framework/catalog/stride_rules.json`. Only these rules compute risk; a model can [propose threats](Process-and-sign-off) for a person to keep or reject.

## Status of a threat

| Status | Meaning |
|---|---|
| Open | The property is known and unsafe |
| Conditional | The property is unknown. It shows how bad it could be |
| Assumed | A document suggests it is safe. Nobody has confirmed it, so it is not counted as closed |
| Covered | Confirmed safe, or guaranteed by the service itself |
| Dismissed | You rejected it, with a reason |

## Confirmed and possible

A threat has two risks:

- **Confirmed** is what the known facts prove. Only an **open** threat can have it, and only when a
  person, or the service itself, vouches for the unsafe value. What a document says is not enough.
- **Could be** is the worst that the missing facts still allow. The explanation says what that takes
  for granted, for example “worst case, if the data is regulated”.

An open threat can be both, such as a confirmed High that could be Critical.

Confirmed rests only on what somebody, or a service, vouches for. It is not lowered by later answers.
What it takes as given is the drawing itself: the components and arrows, including the ones listed
under “please confirm”.

Two things can raise what a threat could be: answering an objective (how critical the system is, who
attacks it), which is never guessed, and an answer that contradicts an earlier one.

## Who can reach it

A drawing can raise a risk but never cap it. Until somebody confirms that a subnet is private, the
worst case treats what is in it as reachable from the internet, even if the diagram calls it private.
The same goes for a data store whose network restriction is unknown, and for a load balancer or
gateway that nothing is drawn calling: the tool asks who can reach it.

## Risk score

**Likelihood** (0 to 4) comes from how exposed the target is and how callers authenticate.

- Outside input reaches past the first element: what sits behind an entry point counts as
  indirectly reachable.
- A queue or service that only accepts signed requests is taken at its word once its access policy
  is known not to be public. Until then that protection shows as **assumed**.
- Threats that need a foothold first (stealing a secret, escaping a container) count one step less
  exposed than their target.

**Impact** (1 to 4) comes from the rule's severity and the data: its class for confidentiality, its
availability need for outages. Personal, card, health and credential data set a minimum class, and a
business-critical system adds one.

| Likelihood × impact | 10 or more | 6 to 9 | 3 to 5 | 1 to 2 | under 1 |
|---|---|---|---|---|---|
| Band | ◆ Critical | ▲ High | ■ Medium | ● Low | ○ Info |

- A public, unauthenticated target holding confidential data, or giving admin rights, is always Critical.
- A confirmed control lowers likelihood to 0.5, or to 1 for weaker controls such as a signed token,
  input validation or rate limiting. High-impact data then stays at Medium.
- A partial control, such as a blocking web firewall or a private endpoint, lowers likelihood one step.

## Attack paths

Paths start outside: a caller (drawn or not), someone who stole a user's password, a leaked secret or
static key, a stolen administrator sign-in, an open network or a compromised supplier.

A compromised workload uses its own legitimate access without breaking anything, so securing one link
does not remove a path that goes through the application. Only taking control of a new workload needs
a weakness. A path is rated by its hardest weakness, is confirmed only when every weakness on it is,
and only the twelve highest are shown.

## Silence is not safety

**Objectives and limits** lists what was not assessed: STRIDE categories with no rule for an element,
security controls that are not targets themselves, and everything you left out.

## Limits

- The weights and band limits are a draft and have not been calibrated against real cases.
- The rules, their severities and their links to vendor controls have not been reviewed.
- Privacy threats are not analysed, and vendor controls exist only for AWS and Kubernetes.
- A design review is not a penetration test.
