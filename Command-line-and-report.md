Everything the extension does goes through one command line. Run it from the repository folder.

    PY=data-schema/.venv/bin/python

    $PY framework/tm.py validate reviews/reference-aws     # check review.json
    $PY framework/tm.py run reviews/reference-aws          # write results.json and report.html

## Change facts

    $PY framework/tm.py answer reviews/reference-aws orders.classification confidential --note "product owner"
    $PY framework/tm.py answer reviews/reference-aws 'customer~order-api.authentication' token
    $PY framework/tm.py answer reviews/reference-aws rds.backup --waiting --note "asked the platform team"
    $PY framework/tm.py answer reviews/reference-aws rds.backup --not-applicable "rebuilt from source"
    $PY framework/tm.py answer reviews/reference-aws order-api.security_logging security_events --also order-worker.security_logging
    $PY framework/tm.py clear reviews/reference-aws orders.classification
    $PY framework/tm.py resolve reviews/reference-aws design:admin-path --note "break-glass role with MFA"
    $PY framework/tm.py dismiss reviews/reference-aws queue-block:sqs --reason "handled by the consumer"
    $PY framework/tm.py restore reviews/reference-aws queue-block:sqs

Answer ids are shown under each question in the report and the Questions table. `caller~target` means a request from one
element to another; keep the quotes.

Decisions, sign-offs, change triggers and the AI steps are commands too: see
[Process, sign-off and AI](Process-and-sign-off).

## HTML report

`run` writes `report.html` in the review folder: the map and all tables in one file that works
offline, to send to someone without VS Code. In the extension, use **Open HTML Report in Browser**.

The report contains your architecture and its weaknesses. Share it accordingly.

## Tests

    $PY -m unittest discover -s framework/tests
    python3 extension/test/run.py      # opens a temporary VS Code window
