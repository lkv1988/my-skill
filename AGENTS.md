# Working in This Repository

The author leads the content and refinement of these skills. Help polish wording, correct obvious mistakes, and identify omissions. Discuss substantive additions or changes of viewpoint with the author.

## Skill Sources and Layout

- Keep this repository as the source of truth for its skills.
- Place each skill in `skills/<skill-name>/`, with `SKILL.md` as its entry point.
- Keep each skill focused on a clear purpose or set of related work scenarios.
- Add scripts and supporting material when they serve the workflow.

## Editing

- Keep changes small and the process lightweight.
- Refine instructions based on actual use; distinguish tested behavior from unverified guidance.
- Provide a matching `.zh.md` Chinese review version for every Markdown document except `AGENTS.md`, and keep both versions in sync when making changes.
- Write README files for people discovering and using the skills. Keep repository maintenance instructions here.

## Adding or Renaming a Skill

A skill is not delivered until every surface that mentions it is updated; a stale index or an unlisted skill is easy to miss because nothing fails loudly. In the same change:

1. Add `skills/<skill-name>/SKILL.md` plus the matching `SKILL.zh.md`.
2. Add the skill to the table in both `README.md` and `README.zh.md` (name, link, one-line purpose).
3. Keep the README install section collection-wide and skill-agnostic: use the `--skill <skill-name>` placeholder rather than enumerating every skill or singling one out as the install path.
4. Register the skill on skills.sh, which discovers skills through install telemetry rather than crawling GitHub:

   ```bash
   npx skills add lkv1988/my-skill --skill <skill-name>
   ```

   Run it in a throwaway directory if you do not want the skill installed locally, then confirm the skill appears at `https://www.skills.sh/lkv1988/my-skill`.

5. Keep the README badges pointed at the repository page (`https://www.skills.sh/lkv1988/my-skill`), not at an individual skill, and only keep badges whose target actually shows something about this repository. skills.sh has no per-skill audit report, so an audits badge would link to a leaderboard these skills are absent from.

On rename or removal, update the same surfaces; a skill listed in the README but absent from `skills/` (or the reverse) is a defect.

## Commits

Commit or push only when the author explicitly requests it. Make each commit a coherent, reviewable improvement.
