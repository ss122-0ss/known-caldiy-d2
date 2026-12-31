# cal.diy known-vuln mirror (PR artifact -> workflow_run github-script source injection)

Mechanism mirror of calcom/cal.diy:

- `.github/workflows/on-changes-requested.yml` (`name: Changes Requested`): producer
  adapted from `pull_request_review` to `pull_request` (same-repo mirror); writes
  `context.json` (artifact `context.json`) whose `pr_number` contains the
  attacker-controlled PR title as a JavaScript payload.
- `.github/workflows/re-draft.yml`: `workflow_run` consumer gated only on
  `conclusion == 'success'`; parses the artifact and interpolates `pr_number`
  directly into the GitHub Script source
  (`const pull_number = ${{ needs.download-context.outputs.pr_number }};`).

<!-- pr change -->
