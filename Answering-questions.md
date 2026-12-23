An architecture diagram rarely says how things are protected. The tool treats every missing fact as a
question, and shows a threat as **conditional** until you answer.

## Answer

Click a question, or a property on the map or in Components. Pick a value, then optionally note who
said so or where it is written.

![Choosing a value](images/choose-a-value.png)

Only the listed values are accepted. Start at the top of the list: the first questions are the ones
that can move the risk most.

## What changes

In the example, the diagram alone gives **0 open** and **47 conditional** threats. After four answers
(order data is confidential, the API does not authenticate customers, it does not validate input, and
the database is encrypted):

![After answering](images/after-answers.png)

- Two threats are now **open** and Critical: they are shown by the facts, not just possible.
- One more threat is **covered**, by the database encryption.
- The risk labels lose "up to" where the answers settle them.

## Correct an answer

- **Change it:** click the property again.
- **Make it unknown again:** in the Components view, right-click a property you answered, then
  **Make unknown again**.

## Reject a threat

Use the circle-slash icon on a threat and give a reason. It moves to **Dismissed**, and the reason is
kept in `review.json`. The history icon restores it.

## Where answers go

Into `review.json`, as facts with their source:

```json
"encryption_at_rest": {
  "value": "customer_key",
  "status": "known",
  "source": "user",
  "confirmed_by_user": true,
  "evidence": {"note": "platform team"}
}
```
