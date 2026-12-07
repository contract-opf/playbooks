<!--
Before you open this pull request, read CONTRIBUTING.md and
CONTRIBUTION-POLICY.md. By opening it you accept CONTRIBUTION-POLICY.md.

Do not put counterparty names, people's names, or anything else identifying in
this description, the branch name, or commit messages. They are public.
-->

## What this pull request does

- [ ] Adds a new playbook
- [ ] Adds a new version of an existing playbook
- [ ] Corrects a playbook or its metadata
- [ ] Other (explain):

Playbook directory: `playbooks/<slug>/`

Summary (agreement type, side, source, and for a new version what changed and why):

## Contributor checklist

Tick every box that applies. If you cannot tick one, say why below it.

**Loadable**
- [ ] `opf_version` is `0.6` and `digest_version` is `5`.
- [ ] `playbook validate playbooks/<slug>/playbook.opf.json` passes.
- [ ] After my last edit to evidence text, I re-derived the digest, precedent ids and counts, and recomputed the section digests and content hash.
- [ ] `playbook.digest.json` equals the document's `digest` section.
- [ ] `provenance.json` validates against `schema/provenance.schema.json`, and its OPF version, digest version, content hash, agreement type id and engine version match the document.

**Notice and metadata (PLAYBOOK-POLICY.md Parts 1 and 2)**
- [ ] The README opens with the Part 1 notice, unmodified.
- [ ] The README carries every Part 2 field: author or originating organization, intended agreement type, intended user, jurisdictional scope, current as of, last reviewed, version and change history, source, licence.
- [ ] If adapted: the source playbook is named and the changes are stated.

**De-identification (PLAYBOOK-POLICY.md Part 4.4)**
- [ ] The engine's residue check (`find_residue`) reports no residue over `playbook.opf.json` and `index.html`.
- [ ] I scrubbed by hand what that check does not cover: people's names, contact details, addresses, URLs, file paths, contract numbers, institution-specific names.
- [ ] Deal ids are neutral and signing dates are coarsened.
- [ ] No `source_uri` or other document-system path remains.
- [ ] The slug, file names, branch name, commit messages and this description identify no counterparty.

**Not bundle content**
- [ ] The document contains no model, retrieval, prompting or threshold settings; no output or leakage contract; no release, activation or rollback record; no credentials or internal paths, including in `x_*` keys.
- [ ] I am not submitting the corpus, source agreements, standard-form files, judge queues, verdict files or an alias map.

**Framing (PLAYBOOK-POLICY.md Part 4.5)**
- [ ] Nothing in the README or the posture presents the playbook as general legal guidance or contradicts the Part 1 notice.

**Licence and warranties**
- [ ] I license this contribution under CC BY 4.0.
- [ ] Every commit carries a `Signed-off-by:` line.
- [ ] Each warranty in CONTRIBUTION-POLICY.md section 3 is true for this contribution, including that I am authorized to publish it.

## Maintainer review (maintainers fill this in)

Review checks that the contribution is safe and honestly labelled, not that its positions are good ones.

- [ ] 4.1 Metadata complete
- [ ] 4.2 Schema valid (validated independently, not taken from the contributor's word)
- [ ] 4.3 Notice present and unmodified
- [ ] 4.4 No confidential or identifying content (sampled evidence text read)
- [ ] 4.5 Not held out as advice
- [ ] No bundle content
- [ ] Provenance agrees with the document
- [ ] Licence and sign-off
- [ ] `provenance.json` `review` block updated for merge
- [ ] Code owner (General Counsel) approval
