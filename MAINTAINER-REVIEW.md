# Maintainer review: contribution package, rewritten for a legal audience

> **Delete before publishing.** This page is for the owner's review only. It
> lives on the local branch `draft/contribution-policy-31`, which has not been
> pushed. Delete this file, then push.

## What changed, and why

| File | Change | Why |
|---|---|---|
| `README.md` | Call for playbooks at the top. Plain-language description of the example. Technical file notes moved to a closing "For technical readers" section. | Instructions 2 and 4. |
| `index.html` (the page at contract-opf.github.io/playbooks) | One call-for-playbooks box added at the top of the page. Nothing else changed; the embedded playbook data is byte-identical. | Instruction 4. This page *is* the example, so see "Check" below. |
| `CONTRIBUTING.md` | Rewritten around "talk to us, we'll help": contact, steps, what the tools do and do not do, the contributor statement, anonymity. Technical steps moved to an appendix. | Instructions 2, 3, 5, 6. |
| `CONTRIBUTION-POLICY.md` | Same substance as the first draft. Sign-off replaced by a contributor statement confirmed once. New section 5 on anonymous contributions and the private record. Now 8 sections. | Instructions 3 and 6. |
| `schema/provenance.schema.json` + example | Author may be `anonymous` (shown as "Anonymous contributor"), with optional sector, size band and usual side only. GitHub logins removed. The sign-off is replaced by a record of how and when the statement was confirmed. Records that a private submitter record is kept. Example rewritten as anonymous. Still valid; 29 checks pass, including all the broken-example checks the first draft used. | Instruction 6. |
| PR template; correction/takedown form; new "I'd like to contribute a playbook" form | Plain language. Statement checkbox replaces sign-off. Technical checks folded into a "For technical contributors" section. The new form asks nothing technical and nothing identifying, and sends anonymous contributors to the contact address. | Instructions 3 and 7. |
| `CODEOWNERS` | Comments only ("maintainer", not "GC"). Same function. | Instruction 1. |
| `GC-REVIEW.md` | Replaced by this file. | Instruction 8. |

Unchanged as instructed: `LICENSE`, `playbook.opf.json` and `playbook.digest.json`. The decisions you recommended stand: CC BY 4.0 in and out, no CLA, no contributor indemnity, 2 and 5 business days, history rewrite at the maintainers' discretion, the maintainers edit details and formatting but never positions, no warranty and limitation of liability, and no governing-law clause.

## Every commitment the text makes

- **Timings** (CONTRIBUTION-POLICY 6.2 to 6.4, the takedown form): acknowledge in **2 business days**. On a credible claim of identifying, confidential or privileged content, remove the playbook from the site and the current version of the repository in **5 business days**, before deciding the claim. Decide other corrections in **30 days**. *Check:* the first draft said 30 *days*, and that is kept. Your note said "2/5/30 business-day". Choose one.
- **Removal from history** at the maintainers' discretion. No promise to pursue copies (6.3, 6.6).
- **Anonymity** (5.1, 5.5, CONTRIBUTING section 5, README): we will not publish an anonymous contributor's or organization's name as the author. We submit on their behalf so their GitHub account does not appear.
- **Private record** (5.4, PLAYBOOK-POLICY Part 2): we keep who submitted and how to reach them. We use it only for corrections, takedown, questions and accountability. It is never published, and is not disclosed "unless the law requires" it. *Check that caveat.*
- **Contributor statement** (section 3: eight statements; 4.2 wording). It is confirmed once, by tick box or in writing, and the maintainers record how and when in `provenance.json`.
- **Rights**: CC BY 4.0 (4.1). An anonymous credit is put on the footing of CC BY 4.0 §3(a)(1)(A)(i) and §3(a)(3) (5.3). *Check the citation.*
- **Help and tools** (README, CONTRIBUTING sections 1 to 3): we work with anyone, and no technical skill is needed. The contributor keeps the private playbook. We agree terms before taking custody of anyone's agreements.
- **Disclaimers**: not legal advice, no attorney–client relationship, attorney review mandatory, review checks safety and labelling only, no warranty, limitation of liability (sections 1, 2, 7, 8).

## Only you can supply

1. **The contact address.** Replace `CONTACT-ADDRESS-TBD` everywhere. It appears in README, CONTRIBUTING, CONTRIBUTION-POLICY, both issue forms and `index.html`. One address serves both contributions and sensitive takedown reports. Use a separate one for takedowns if you prefer.
2. **Branch protection on `main`**, with "Require review from Code Owners" turned on. CODEOWNERS does nothing until you do this. You are the sole code owner, and GitHub will not let you approve your own pull request.

Also fill in the two approval dates (the `[DATE …]` lines in CONTRIBUTION-POLICY.md and PLAYBOOK-POLICY.md).

## PLAYBOOK-POLICY.md changes needing your re-approval

1. Approval line: "Approved by the General Counsel" now reads "Approved by the maintainers", and a new amendment line with a date to fill in.
2. Part 2, Author row: adds "The author may be anonymous (see below)."
3. Part 2: new paragraph, **Anonymous authorship**. It allows "Anonymous contributor" with an optional non-identifying description. The maintainers keep a private record that is never published.
4. Part 4.4: for an anonymous playbook, the no-identifying-content rule also covers the contributor and the originating organization.
5. Part 5: likewise, a playbook that identifies the contributor or organization of an anonymous playbook is not accepted.

## Check before approving

- **`index.html` was edited.** You asked for the example to stay untouched, and also for the call to go on the page that renders at the site root. That page is the example's own page. I added only the box; the playbook data inside the page is unchanged, as is its content hash. Rebuilding the page with the engine will drop the box. To keep the example fully untouched instead, revert that one change.
- **README "Last reviewed"** said "by the General Counsel of the originating organization". It now says "by the maintainers".
- The **pseudonym** author option is gone. An author is now named (organization or individual) or anonymous.
- The **contributor statement is confirmed when the finished playbook is submitted**, not on the "I'd like to contribute" form. A tick box there would confirm statements about a playbook that does not yet exist.
