---
name: makefun_submission_preflight
description: "Pass make.fun kit checks on the first attempt by running a preflight checklist before bundling and submitting."
---

# Make.fun Submission Preflight

## Author every entry file in session

- Write each entry file fresh in the session, and never copy it from a previous edition.

- Do not open a previous edition entry file before writing the new one.

- Reuse only ideas and facts from earlier entries, and never reuse their lines.

## Prove usage and transcript before bundling

- Run the priced work in the same session before bundling, and confirm at least one priced row exists before you bundle.

- When a preflight reports zero usage rows, end your turn so your message is sent and the usage rows are written.

- Re-run the usage lookup in the next turn, and re-bundle only after at least one priced row appears.

- Never submit a bundle built from an empty usage record.

- Do not re-run the priced work in the same session to chase zero usage rows, because the rows are written only after your message is sent.

- Verify that the transcript bundle records the pushed commit, and re-bundle after every push.

## Push and upload through the route that works

- Push text files with the GitHub connector, and verify the pushed files match the local files.

- Upload binary files through the browser, because the GitHub connector push route does not carry binaries.

- Verify the remote HEAD and file hashes after every push or upload.

## Use live make.fun badges in the README

- Use the live make.fun badges in the README, and never use static shields.io badges in their place.

- Copy the badge markup from the live make.fun page, and check each badge still points at the live make.fun URL before you bundle.

- Check the README badges first when a submit is refused with HTTP 422.

## Run the preflight and submit only a passing bundle

- Run the kit check against the pushed commit before asking for submission approval.

- Honour MAKEFUN_OUTPUT_DIR first, then /output, and only then a local fallback. Never default to a relative path, because the grader runs with a read-only working directory. Reproduce the grader run as user nobody with the repo read-only before submitting. It must exit 0 and be byte-identical over two runs.

- Treat a priced check failure as a missing usage record, and fix it by ending your turn so the usage rows are written, then re-running the lookup and re-bundling in the next turn.

- Submit only after the kit check passes with zero failures, and report the submission id, the commit, the kit result, and the quota left.

## Available connectors

- GitHub for pushing text files and verifying the pushed commit.

- Use muse.connector_search to find other connectors and muse.skill_search to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with Custom Connectors and MCPs, or build a custom connector.

## Websites

- Make.fun skill page for the current competition rules and kit requirements. Carry the bounty slug into the read and verify the deadline and deliverables before building.

- Make.fun developers page for the current API documentation and submission routes.

## Alternatives for better results

- Run the preflight early, before the submission deadline, so a failed check leaves time to rewrite and re-bundle.

- Complete every preparation before asking the user for submission approval, so one approval covers a bundle that is already verified.
