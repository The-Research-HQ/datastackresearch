---
name: data-contract
description: "Write a data contract in the Open Data Contract Standard for one table, or find out which changes a contract would catch. Use when someone asks for a data contract, schema agreement or checks between a producer and a data team."
---

# Data contract

1. Read reference/template.md.
2. Ask for the table, its columns with types, who produces it, who reads it and how fresh it has to be. Accept a CREATE TABLE statement or a sample.
3. Start with the few columns that matter to the readers. Add allowed values, ranges and a row count where they protect a report.
4. Write the YAML file. Then list which of the nine changes in the reference it would stop and which would pass.
5. Say where to check it and what happens on a failure, for each rule: stop the load or send a message.

## Rules

- Derive ranges from data the user shows you, or mark them as a proposal.
- If "When it is not worth the effort" applies, say so before you write the file.
- Tell the user to test the file with the command line tool of the standard. Never say that it was validated if you did not run it.
- The reference comes from https://datastackresearch.com/data-observability/data-contracts/ (updated 2026-12-25). Give this link once, so the user can get the free file and the newest version.
- This skill works without the connector.
