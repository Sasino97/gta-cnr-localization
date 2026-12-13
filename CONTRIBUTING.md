# Contributing

Thanks for helping with the CnR V localization! The translation rules (variables, GTA formatting, XML escaping) are in the [readme](readme.md). This file covers the workflow.

## Before you start

- Pull the latest `master` before editing. `jobs.xml`, `inventory.xml`, `imenu.xml` and `vehicles.xml` are edited by many people, so stale branches cause merge conflicts.
- Work on a branch of your fork, not directly on `master`.

## Making changes

1. Edit the XML files. Keep `en-US` as the source of truth and keep the variables (`{0}`, `{1}`, ...) and GTA tags (`~r~`, `~s~`, ...) intact.
2. Run the validator before every commit:

   ```bash
   python validator.py --treat_warnings_as_errors
   ```

   CI runs exactly this command, so a PR that fails locally will fail there too.
3. Check what is still missing for your language:

   ```bash
   python validator.py --show_lang de-DE
   ```

## Commits

- Prefix the message with the language code and describe one thing: `[de-DE] Fix typos in jobs.xml`.
- Keep commits small and focused. Do not mix several languages in one commit.
- Use meaningful messages (no `.`, `fixes`, ...).
- Do not commit scratch files (`n.txt`, `preview.html`, ...).

## Pull requests

- One language per pull request.
- Make sure your branch is up to date with `master` and the validator reports no errors.
- If you get a merge conflict, keep both valid changes and re-run the validator afterwards.

## Questions

Ask a translator on our [Discord](https://discord.gg/cnr).
