# Contributing a playbook

> **DRAFT — pending GC sign-off.** Contributions are not accepted until
> [CONTRIBUTION-POLICY.md](CONTRIBUTION-POLICY.md) is approved.

This repository publishes negotiation playbooks in the
[Open Playbook Format (OPF)](https://github.com/contract-opf/opf). Two
documents govern it:

- [PLAYBOOK-POLICY.md](PLAYBOOK-POLICY.md): the notice, metadata and review
  policy every published playbook meets.
- [CONTRIBUTION-POLICY.md](CONTRIBUTION-POLICY.md): the terms you accept by
  contributing, including your warranties.

Read both before you open a pull request. This file is the practical guide.

## Who may contribute

Anyone with a GitHub account, provided that:

- you have the right to publish the playbook under CC BY 4.0. If it records an
  organization's positions, or is derived from an organization's agreements,
  that organization has authorized you to publish it;
- you can make every warranty in CONTRIBUTION-POLICY.md section 3.

You may contribute under a pseudonym. The GitHub account that opens the pull
request is accountable for the warranties.

## What a submission must contain

One directory per playbook, under `playbooks/<slug>/`, where `<slug>` is
lower-case words joined by hyphens, naming the agreement type and the side
(for example `mutual-nda-discloser`). It must not name a counterparty.

| File | Required | What it is |
|---|---|---|
| `playbook.opf.json` | yes | The canonical OPF document |
| `playbook.digest.json` | yes | A copy of the document's `digest` section, byte-identical in content |
| `provenance.json` | yes | Provenance metadata, valid against [`schema/provenance.schema.json`](schema/provenance.schema.json) |
| `README.md` | yes | The Part 1 notice, unmodified, then the Part 2 metadata table, then a change history |
| `index.html` | no | The single-file page from `playbook view bundle`, if you want one published |

Nothing else. In particular, no corpus, no source agreements, no standard-form
`.docx`, no judge queues or verdict files, and no alias map.

### Loadable: the mechanical requirements

A playbook is *loadable* when a conformant OPF consumer can read it without
error. That means:

1. **OPF 0.6.** `opf_version` is `"0.6"` and the digest's `digest_version` is
   `"5"`. Earlier versions are not accepted; consumers refuse them.
2. **Schema-valid.** The document validates against the engine's published
   schema,
   [`playbook.schema-0.6.json`](https://contract-opf.github.io/playbook-engine/spec/playbook.schema-0.6.json),
   and passes the engine's normative checks:

   ```bash
   playbook validate playbooks/<slug>/playbook.opf.json
   ```

3. **Digest matches.** The `digest` section equals the reference construction
   over the document. If you edited any evidence text after compiling
   (redaction, de-identification), you re-derived the digest, precedent ids
   and counts afterwards. `playbook validate` rejects a stale digest.
4. **Hash matches.** `identity.content_hash` and `identity.section_digests`
   are recomputed over the final document, after every edit.
5. **Provenance agrees with the document.** In `provenance.json`,
   `opf.opf_version`, `opf.digest_version`, `opf.content_hash`,
   `agreement_type.id` and `engine.version` equal the corresponding values in
   `playbook.opf.json`.

### Not bundle content

OPF carries negotiation knowledge and intent: evidence, posture, floor,
perspective, de minimis. How a particular deployment *runs* a playbook belongs
to that deployment's release bundle, not to OPF (see the engine's
[OPF ↔ bundle boundary](https://github.com/contract-opf/playbook-engine/blob/main/docs/OPF-BUNDLE-BOUNDARY.md)).
A submission must contain none of the following, whether at the top level or
in an `x_*` extension key:

- model, retrieval, prompting or threshold settings;
- an output shape, leakage or redaction contract for a deployment;
- release, sign-off, activation, rollback or quarantine records;
- `corpus.documents[].source_uri` or any other path or URI into a document
  system (the OPF spec requires a publisher to strip it);
- credentials, hostnames, account identifiers or internal paths.

### De-identification

The engine's born-safe pseudonymization replaces only the counterparty names
you registered, and the engine has no command that anonymizes a playbook for
public release. Before you submit:

1. Run the engine's residue check (`find_residue`, documented in the
   `playbook-from-corpus` skill, Step 9) over `playbook.opf.json` and
   `index.html`. It must report no residue.
2. Scrub by hand what the residue check does not cover: people's names,
   e-mail addresses, phone numbers, postal addresses, URLs, file paths,
   contract numbers, and institution-specific names of schools, departments,
   programs and sites. Use labelled placeholders (`[name]`, `[address
   redacted]`, `[redacted]` and so on).
3. Use neutral deal ids (`deal-01`, …) and coarsen signing dates to the month.
4. Re-derive the digest and recompute the content hash (steps 3 and 4 above).
5. Record what you did in the `anonymization` block of `provenance.json`.

## The review process

1. **Open a pull request** using the template. Tick every box that applies,
   and explain any box you cannot tick.
2. **Mechanical checks.** Metadata completeness, schema validity, digest and
   hash agreement, provenance agreement, notice present. Until these are
   automated in CI, a maintainer runs them by hand.
3. **Maintainer review.** A maintainer reads the README, the provenance
   record and a sample of the evidence text for identifying content and for
   framing that holds the playbook out as advice.
4. **Code owner approval.** [`CODEOWNERS`](.github/CODEOWNERS) assigns every
   playbook, policy and schema path to the General Counsel. A pull request
   cannot merge without that approval.
5. **Merge and publish.** On merge, the playbook appears on the published
   site. The provenance record's `review` block is updated in the merge.

Review checks that a contribution is **safe and honestly labelled**, not that
its positions are good ones (PLAYBOOK-POLICY.md Part 4).

### Review checklist

Each item maps to PLAYBOOK-POLICY.md Part 4 or to this file.

- [ ] **4.1 Metadata complete** — every Part 2 field present and plausible in
      the README; `provenance.json` validates.
- [ ] **4.2 Schema valid** — `opf_version` 0.6, `digest_version` 5;
      `playbook validate` passes; digest and content hash recomputed.
- [ ] **4.3 Notice present** — the Part 1 notice, unmodified, at the top of the
      README.
- [ ] **4.4 No confidential or identifying content** — residue check clean;
      manual scrub done; no counterparty identifiable directly or in
      combination; slug, file names and commit messages clean.
- [ ] **4.5 Not held out as advice** — nothing in the README or the posture
      contradicts Part 1.
- [ ] **No bundle content** — none of the items listed under *Not bundle
      content*; no `source_uri`.
- [ ] **Provenance agrees** — the five fields in *Loadable* step 5 match the
      document.
- [ ] **Licence and sign-off** — CC BY 4.0; every commit signed off.
- [ ] **Adaptations** — if adapted, the source playbook is named and the
      changes are stated.

## What gets rejected

- A playbook that fails any loadable requirement.
- A playbook that identifies a counterparty, directly, in combination, or by
  slug, folder, file name, commit message or example text.
- A playbook derived from agreements the contributor cannot lawfully publish
  positions from, or that contains confidential or privileged material.
- A playbook presented as general legal guidance rather than as one
  organization's positions, or with the notice removed or altered.
- A submission that carries deployment or bundle content.
- A submission with unsigned commits, or offered under any licence other than
  CC BY 4.0.
- A submission that includes the corpus, source agreements, judge queues,
  verdict files or an alias map.

The maintainers may also decline a contribution for any other reason
(CONTRIBUTION-POLICY.md section 6).

## Corrections and takedown

Open a **Correction or takedown request** issue. If the request itself would
reveal confidential or identifying information, use the private contact named
in that form instead of a public issue. Response times are in
CONTRIBUTION-POLICY.md section 5.

## Sign-off

Every commit must end with a line of the form:

```
Signed-off-by: Your Name or Pseudonym <address you can be reached at>
```

`git commit -s` adds it. By adding it you certify that:

> (a) I have read CONTRIBUTION-POLICY.md, and each warranty in its section 3
> is true for the contribution in this commit; and
>
> (b) I license the contribution in this commit under CC BY 4.0, and I
> understand that it, my sign-off and the metadata I supplied are public and
> may be kept and redistributed indefinitely.

This certificate is modelled on the Developer Certificate of Origin, adapted
for playbooks.
