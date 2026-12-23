An architecture diagram rarely says how things are protected. The tool treats every missing fact as a
question, and shows a threat as **conditional** until you answer.

## Interview mode

**Interview** on the map, or **Interview me** in the Review view, asks one question at a time. The
camera moves to the object in question. Pick an answer and the next one appears.

![The first question](images/interview-start.png)

It works in three rounds, so that the answers that matter most come first:

| Round | Asks |
|---|---|
| 1 | The objectives, then every fact that decides whether a possible Critical is real |
| 2 | What decides the possible Highs |
| 3 | Everything else |

When a round is done it says where you stand and offers the next one.

![The end of round 1](images/interview-round-done.png)

| You want to | Do |
|---|---|
| Leave a question for later | **Skip**; the end of the round offers the skipped ones again |
| Return to an answer | **← Back** |
| Ask one team only | Pick the team at the bottom of the panel |
| Look at something on the map | Click it. The interview pauses; **Resume interview** continues it |
| Pause | **Esc** or **×** |
| Stop | **Finish**, which shows what changed |

![What changed](images/interview-summary.png)

The interview stays where it was if you move the map to its own window.

## Other ways to answer

- **On the map:** click an object, then a property.
- **In the side bar or a table:** click a question or a property. **Don't know yet** is listed first,
  so pressing Enter never records a risky value by accident.

![Choosing a value](images/choose-a-value.png)

Every way offers the same things:

| Choice | Effect |
|---|---|
| A value | Recorded as your answer |
| **Don't know yet** | Stays unknown and moves to **Waiting for an answer**, with who to ask |
| **Doesn't apply…** | Needs a reason; the threat is left out and listed as not assessed. A data class marked this way is treated as confidential, never as public |
| **Same answer for N similar** | Applies it to the other objects with the same question (offered after you pick a value) |

## Questions about the design

Gaps in the drawing, such as no identity provider or no administrator path, are listed first in the
side bar. Click one and record what you found. It moves to **Resolved**, can be reopened, and comes back by itself if the gap it
described changes. If the answer adds a
component or a connection, add it to `review.json` as well: a note alone does not change the analysis.

## Send questions to a team

**Copy Questions for a Team** (the copy icon on the Questions view) puts one team's open questions on
the clipboard as Markdown.

## A drawing is not proof

A fact read from a diagram, such as "HTTPS" on an arrow, shows as **assumed, to confirm**. It does not
close a threat until you confirm it.

## What changes

After round 1 of the example, with mostly safe answers but no authentication, input validation or
rate limiting on the API, the four Criticals that remain are **confirmed**: they follow from the
facts, not from what might be. Everything else that could have been Critical is cleared.

![After answering](images/after-answers.png)

## Correct an answer

- **Change it:** click the property again.
- **Make it unknown again:** in the Components view, right-click a property you answered, then
  **Clear Answer**.

## Reject a threat

Dismiss it with a reason (the circle-slash icon, the table, or the map panel). The reason is kept in
`review.json`, and it can be restored.
