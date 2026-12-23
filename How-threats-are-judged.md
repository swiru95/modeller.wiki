## Method

**PASTA** gives the order of work and the link to the business. **STRIDE** finds the threats inside it.

| PASTA stage | In the tool |
|---|---|
| 1 Objectives | `objectives` in the review |
| 2 Technical scope | Boundaries and elements |
| 3 Decomposition | The graph, its properties and what is missing |
| 4 Threat analysis | STRIDE rules on elements, calls, connections and boundaries |
| 5 Weaknesses | Vendor controls that match each element |
| 6 Attack modelling | Attack paths from outside to data |
| 7 Risk and impact | Scores, existing controls and mitigations |

There are 32 rules, in `framework/catalog/stride_rules.json`. No AI takes part.

## Status of a threat

Each rule names one property that closes the threat.

| Status | Meaning |
|---|---|
| Open | The property is known and unsafe |
| Conditional | The property is unknown. A range shows what the answers allow |
| Covered | The property is safe |
| Dismissed | You rejected it, with a reason |

## Risk score

**Likelihood** (0 to 4) comes from how exposed the target is and how callers authenticate.
**Impact** (1 to 4) comes from the rule's severity and the class of the data, raised for administrator
or account-wide reach. Their product gives the band:

| Score | 10 or more | 6 to 9 | 3 to 5 | 1 to 2 | 0 |
|---|---|---|---|---|---|
| Band | ◆ Critical | ▲ High | ■ Medium | ● Low | ○ Info |

- A public, unauthenticated target holding confidential data, or giving admin rights, is always Critical.
- A control that is in place caps the risk at Low.
- Threats to availability and logging ignore the data class.

## Missing information

Unknown exposure and authentication count as the worst case, so early results run high. Questions
are ordered by how far the answer could move the risk, with more weight on High and Critical.

## Limits

- The weights and band limits are a draft and have not been calibrated against real cases.
- The rules, their severities and their links to vendor controls have not been reviewed.
- Privacy threats are not analysed yet.
- A design review is not a penetration test.
