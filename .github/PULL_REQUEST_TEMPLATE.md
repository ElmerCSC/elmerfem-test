<!-- Thank you for contributing to ElmerFEM! See CONTRIBUTING.md for details.
     Target branch should be `devel`. Delete the sections that do not apply. -->

## Summary
<!-- What does this PR do and why? One or two sentences. -->

## Type of change
- [ ] Bug fix
- [ ] Improvement to an existing solver / library routine
- [ ] Completely new module / library routine 
- [ ] Build, CI or test infrastructure

## Maturity level of a new model
<!-- Only for new solver modules. See CONTRIBUTING.md. -->
- [ ] New or changed keywords are listed in `fem/src/SOLVER.KEYWORDS`
- [ ] Candidate (test with reference norms, keywords and a documentation page)
- [ ] Stable (in addition: manual page, parallel test where relevant, maintainer sign-off)

## Checklist
- [ ] Branch is based on an up-to-date `devel`
- [ ] The code builds without new warnings and `ctest` passes (state what you ran below)
- [ ] If applicable, a small regression test was added under `fem/tests/<Name>/` with reference norms from a real run
- [ ] Documentation was added or updated 
- [ ] New source files carry the contribution header 
- [ ] No unrelated reformatting or whitespace-only changes

## Testing
<!-- Commands run and results, e.g. `ctest -R MyTest`, number of tests passed, platforms/compilers tried. -->

## License, authorship and credits
<!-- Elmer is distributed under the LGPL (solver library, matc, fhutiter) and the GPL (most modules), see
     license_texts/ElmerLicensePolicy.md. Non-trivial contributions to the ElmerSolver library and the modules
     require a signed Contributor License Agreement (CLA), based on the Apache CLA. Contributions to `elmerice`
     and `contrib` do not need a CLA. -->
- [ ] **Contributor License Agreement:** I have signed the Elmer CLA, [individual](license_texts/ElmerIndividualCLA.pdf) or, if my employer holds rights to my work, I am covered by the [corporate CLA](license_texts/ElmerCorporateCLA.pdf), and sent it to elmeradm@csc.fi. I retain the copyright to my contribution and license it to CSC - IT Center for Science Ltd. under the CLA. <!-- Not needed for trivial changes (typos, comments) or for changes only under `elmerice/` or `contrib/`; tick "not required" below instead. -->
- [ ] A CLA is not required for this PR (trivial change, or only `elmerice/` or `contrib/`).
- [ ] I am the author of this contribution, or have the right to submit it. If I wrote it for an employer or a funder, they permit this contribution under the CLA.
- [ ] I did not copy code from sources whose license is not compatible with the license of the files I change (for example proprietary code). Third-party code that I include is listed here with its license:
<!-- third-party code / license: -->
- [ ] New files begin with the header below. When I modify an existing file I leave its header and license as is and add myself to its `Authors:` block; the file as a whole stays under its existing license.
```
! Copyright (c) <year> <Your Name> [, <Organization>]
! SPDX-License-Identifier: <LGPL-2.1-or-later for the solver library, GPL-2.0-or-later for modules>
! Part of Elmer, a finite element software for multiphysical problems.
!
! Authors: <Your Name>
! Original Date: <date>
```
- [ ] I would like to be listed in `CREDITS` as: <!-- Name, role/modules, optional affiliation. Leave empty to be listed in AUTHORS only by commit history. -->

## AI assistance
<!-- Using AI tools is welcome. Please be open about it; the human submitter remains responsible for the contribution. -->
- [ ] No AI tools were used
- [ ] AI tools were used (tool/model and extent, e.g. "<assistant/model>, drafted the module and test; I reviewed and ran all tests"):
- [ ] I have read and understood all submitted code, and ran the tests myself

## Related issues / forum threads
<!-- e.g. Fixes #123, https://www.elmerfem.org/forum/... -->
