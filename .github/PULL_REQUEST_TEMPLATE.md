<!--
This pull request is public, and so are the branch name and every commit
message. Do not put counterparty names, people's names or anything else
identifying in any of them.

To contribute anonymously, do not open a pull request yourself: write to the
maintainers (see the call for playbooks in README.md) and they will submit it
for you.

By submitting, you accept CONTRIBUTION-POLICY.md. CONTRIBUTING.md explains the
steps.
-->

## What this pull request does

- [ ] Adds a new playbook
- [ ] Adds a new version of an existing playbook
- [ ] Corrects a playbook or its details
- [ ] Other (explain):

Playbook: `playbooks/<slug>/`

In a few sentences: the agreement type, which side the playbook is for, where
its positions came from, and, for a new version, what changed and why.

## Contributor statement

- [ ] I have read the contribution policy. Each statement in its section 3 is
      true for this contribution, and I license it under CC BY 4.0.

(If a maintainer is submitting on a contributor's behalf, tick this only if
the contributor has confirmed the statement in writing, and record that in
`provenance.json`.)

## Contributor checks

Tick every box that applies. If you cannot tick one, say why beneath it.

**Notice and details (PLAYBOOK-POLICY.md Parts 1 and 2)**
- [ ] The playbook's README opens with the Part 1 notice, unmodified.
- [ ] The README gives every Part 2 detail: author (or "Anonymous contributor"), agreement type, intended user, jurisdiction, current as of, last reviewed, change history, source, licence.
- [ ] If adapted from another playbook: that playbook is named and the changes are stated.

**Nothing identifying (PLAYBOOK-POLICY.md Part 4.4)**
- [ ] I have read the version to be published, and it identifies no counterparty, directly or in combination.
- [ ] If anonymous: it identifies neither me nor my organization, and `provenance.json` holds no name, e-mail address or GitHub account.
- [ ] The playbook's title, folder and file names, this description and the commit messages identify no one.

**Framing (PLAYBOOK-POLICY.md Part 4.5)**
- [ ] Nothing presents the playbook as general legal guidance or contradicts the Part 1 notice.

<details>
<summary><strong>For technical contributors</strong>: format and de-identification checks (CONTRIBUTING.md appendix)</summary>

**Loadable**
- [ ] `opf_version` is `0.6` and `digest_version` is `5`.
- [ ] `playbook validate playbooks/<slug>/playbook.opf.json` passes.
- [ ] After my last edit to evidence text, I re-derived the digest, precedent ids and counts, and recomputed the section digests and content hash.
- [ ] `playbook.digest.json` equals the document's `digest` section.
- [ ] `provenance.json` validates against `schema/provenance.schema.json`, and its OPF version, digest version, content hash, agreement type id and engine version match the document.

**De-identification**
- [ ] The engine's residue check (`find_residue`) reports no residue over `playbook.opf.json` and `index.html`.
- [ ] I scrubbed by hand what that check does not cover: people's names, contact details, addresses, URLs, file paths, contract numbers, institution-specific names (and, if anonymous, my own organization's names).
- [ ] Deal ids are neutral and signing dates are coarsened.
- [ ] No `source_uri` or other document-system path remains, and `x_publication.profile` is `"public"`.

**Not bundle content**
- [ ] No model, retrieval, prompting or threshold settings; no output or leakage contract; no release, activation or rollback record; no credentials or internal paths, including in `x_*` keys.
- [ ] I am not submitting the corpus, source agreements, standard-form files, judge queues, verdict files or an alias map.

</details>

## Maintainer review (maintainers fill this in)

Review checks that the contribution is safe and honestly labelled, not that
its positions are good ones.

- [ ] 4.1 Details complete
- [ ] 4.2 Format valid (checked independently, not taken from the contributor's word)
- [ ] 4.3 Notice present and unmodified
- [ ] 4.4 Nothing identifying (sample of the evidence text read)
- [ ] 4.5 Not held out as advice
- [ ] No bundle content
- [ ] Provenance record agrees with the playbook
- [ ] Licence and contributor statement confirmed; confirmation recorded in `provenance.json` (`submission.contributor_statement`)
- [ ] If anonymous: private record of the submitter kept outside the repository
- [ ] `provenance.json` `review` block updated for merge
- [ ] Maintainer (code owner) approval
