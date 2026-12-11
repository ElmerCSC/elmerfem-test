# elmerfem-test

Repository for testing purposes. It currently holds a copy of the license-related files of ElmerCSC/elmerfem (branch `SmootherContrib`) and a test version of the contributor-license-agreement (CLA) workflow:

- `license_texts/`, `LICENSE.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `.github/PULL_REQUEST_TEMPLATE.md`: copied unchanged. `license_texts/ElmerIndividualCLA.md` is the Markdown text of the individual CLA that the bot links to; it must be readable by contributors, so it lives in this (public) repo.
- `.github/workflows/cla.yaml`: the `cla` check. Signatures are stored in `signatures/cla.json` on the branch `test-signatures` of the private repo ElmerCSC/elmerfem-cla. The logins exempt from signing are read from `allowlist.txt` on the main branch of that repo.
- `elmerice/`: placeholder used to test the exemption (PRs touching only `elmerice/` or `contrib/` need no CLA).

## Setup needed once
1. In elmerfem-cla create the branch `test-signatures` (`git push origin main:test-signatures`).
2. Create a fine-grained token with Contents read/write on ElmerCSC/elmerfem-cla only and store it as the secret `CLA_SIGNATURES_TOKEN` in this repo.
3. Settings, Actions, General: allow GitHub Actions; workflow permissions "Read and write".

## Test cases
| Case | Expected |
|---|---|
| PR from a contributor not in the allowlist changing more than 10 lines outside `elmerice/` | `cla` fails; bot comment with the CLA link |
| Same PR after the comment `I have read the CLA Document and I hereby sign the CLA` | `cla` passes; entry added to `signatures/cla.json` |
| PR with several commit authors, one unsigned | fails until that author signs |
| PR touching only `elmerice/` | passes without signing |
| PR changing 10 lines or fewer | passes without signing |
| PR by a login listed in `allowlist.txt` | passes |
| PR from a fork | no secrets exposed; check passes or fails as above |
