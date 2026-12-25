A review ends when the risk owner has signed it, and starts again when something changes. The **Process** view in the
side bar shows where you are; the **Open Process and Sign-off** button above it shows the same as a table.

![Sign-offs, exit criteria and proposals](images/process.png)

## Sign-offs

| Gate | Signed by | What is signed | It lapses when |
|---|---|---|---|
| 1 | Business owner | Objectives and data classification | They change or need confirming again |
| 2 | System owner | The model matches the system | An element, flow or boundary changes |
| 3 | Reviewer | Every proposal is kept or rejected | A new proposal arrives |
| 4 | Risk owner | Decisions, accepted risk and accepted unknowns | A threat is new, higher, reopened, newly accepted, dismissed or gone, or gate 1, 2 or 3 is no longer signed |
| 5 | Reviewer | Evidence is checked | A covered High or Critical has no evidence |

A gate can be signed once nothing is in its way. The seven exit criteria below the gates say when the review is good
enough; they are listed in the
[process description](https://github.com/swiru95/modeller/blob/main/docs/threat-modelling-process.md).

## Decide on a threat

Right-click a threat:

| Action | Effect |
|---|---|
| **Accept Risk** | Accepted for up to two years, unknowns included. It comes back when the date passes or the risk rises |
| **Plan Mitigation** | An owner, a due date within two years and how it will be checked. It reopens if the date passes |
| **Report Mitigation Done** | Records the recommended value as your answer, so the threat is covered |
| **Verify with Evidence** | Attach a file of code, configuration or test output. If it changes, the threat reopens |

## When something changes

Use **Record a Change** above the Process view and pick the parts it touched. Their earlier answers become claims to
confirm again, decisions and evidence on them reopen, and **Changed since gate 4** lists what moved. A data change also
asks for gate 1 again, a design change for gate 2.

## AI steps

**Run AI Step** offers four tasks. Nothing a model returns counts until a person accepts it. For `decompose`, fill in the
[architecture reference template](https://github.com/swiru95/modeller/blob/main/examples/README.md):
one document with your diagrams as pictures, which go to the model with it.

| Task | What you get |
|---|---|
| `decompose` | A draft of the system from diagrams or documents, in `draft.json`. Read it, then accept it |
| `threats` | Threats the rules do not cover. Keep, confirm or reject each |
| `mitigations` | Better mitigations for open threats |
| `challenge` | What looks wrong or missing in the review |

`opus`, `sonnet` and `haiku` are built in and use the `claude` command, with no tools. To add your own, including a
self-hosted one, write `~/.config/threat-model/models.json`:

```json
{"models": {"local": {"kind": "openai", "model": "my-model", "base_url": "http://localhost:8080/v1", "self_hosted": true}}}
```

If the server needs a key, add `"api_key_file": "~/path/to/key"` or `"api_key_env": "VARIABLE_NAME"`. `"max_tokens"` raises a
server's reply limit.

A review marked `"private": true`, one under `reviews/private/`, or a step given a document from there goes only to a
self-hosted model on your own network. Before anything goes to a hosted model, the extension asks you.

## Limits

- A name is what somebody typed. Nothing authenticates it. Keep reviews in version control.
- Evidence is checked for being there and unchanged, not for what it says.
- A drafted diagram is taken as given once you accept it. Read it first.
- Nothing watches your systems: a person records each change.
