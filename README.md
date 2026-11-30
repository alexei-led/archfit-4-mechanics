# archfit-4-mechanics
Archfit 4 milestone 0: GitHub mechanics test. No product code, no secrets.

- `.archfit.yaml` is the repository policy. The Archfit App reports its verdict as `archfit/gate`.
- `.github/fixtures/measure-policy.yml` is the Q1 rehearsal policy. It contains `status: waiting` or `status: pass`.
- `measure` records what a pull request run sees. If the target branch has a rehearsal policy, the probe fails unless that policy says `pass` at the tip of the branch. Without a rehearsal policy, it runs the Archfit check without uploading a result.
- `recheck` reruns `measure` on open pull requests when the rehearsal policy changes on `master`.
- `gate-state`: sets the check `archfit/gate` on a commit with `GITHUB_TOKEN`.

Findings: `archfit-4-team/reports/a4-gh-mechanics-findings.md`.
