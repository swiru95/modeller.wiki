An architecture diagram rarely says how things are protected. The tool treats every missing fact as a
question, and shows a threat as **conditional** until you answer.

## Interview mode

**Interview** on the map, or **Interview me** in the Review view, asks one question at a time. It
starts with the objectives (what is at stake, who would attack, whether tenants share the system),
then facts by how much they matter, then questions about the design. The camera moves to the object
in question. Pick an answer and the next one appears.

![The first question](images/interview-start.png)

**Skip** and **Back** move through the list. The bar shows how far you are.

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
| **Doesn't apply…** | Needs a reason; the threat is left out and listed as not assessed |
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

After a few answers (order data is confidential, the API does not authenticate customers and does not
validate input, the database is encrypted), two threats are **open** and Critical: they follow from
the facts, not just from what might be.

![After answering](images/after-answers.png)

## Correct an answer

- **Change it:** click the property again.
- **Make it unknown again:** in the Components view, right-click a property you answered, then
  **Clear Answer**.

## Reject a threat

Dismiss it with a reason (the circle-slash icon, the table, or the map panel). The reason is kept in
`review.json`, and it can be restored.
