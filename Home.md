Design review and threat modelling for an architecture, inside VS Code. You describe the system as a
graph; the tool shows it as a holographic map, asks for the security facts it doesn't have, and lists
the threats, the controls already in place and what to do about the rest.

![The map and side bar in VS Code](images/overview.png)

## What you get

| Output | What it shows |
|---|---|
| Map | A 3D map of the architecture that you can rotate and rearrange |
| Components | Every element with its security properties |
| Questions | What is missing, ordered by how much the answer could change the risk |
| Threats | STRIDE threats, with the risk the facts confirm and the risk that is still possible |
| Interview | One question at a time on the map, starting with what decides the Criticals |
| Attack paths | Routes from outside the system to its data |
| Existing controls | What already protects it, and the evidence for that |
| Mitigations | What to change, with the risk before and after |
| Process | Sign-offs, exit criteria, AI proposals and what changed since the last signature |

## Start here

1. [Installation](Installation)
2. [Using the map](Using-the-map)
3. [Views and tables](Views-and-tables)
4. [Answering questions](Answering-questions)
5. [Review your own architecture](Review-your-own-architecture)
6. [How threats are judged](How-threats-are-judged)
7. [Command line and HTML report](Command-line-and-report)
8. [Process, sign-off and AI](Process-and-sign-off)

## State of the project

This is a personal lab project at an early stage.

- **AI only proposes.** A model can draft the system from a diagram and suggest threats and mitigations. A person accepts each.
- **One example.** The AWS order-processing scenario in `reviews/reference-aws`.
- **AWS and Kubernetes** have links to vendor controls. Other platforms get the threats without them.
- **The rules, severities and risk weights are unreviewed drafts.** Treat the results as prompts for your own judgement.
