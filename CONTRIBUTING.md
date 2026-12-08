# Contributing a playbook

We are looking for example playbooks, and you do not need any technical skill
to contribute one. Tell us you are interested and the maintainers will work
through it with you.

Two documents set the rules:

- [CONTRIBUTION-POLICY.md](CONTRIBUTION-POLICY.md): the terms you accept by
  contributing, including the contributor statement you confirm.
- [PLAYBOOK-POLICY.md](PLAYBOOK-POLICY.md): what every published playbook
  must carry, and what the maintainers check before publishing.

This guide explains the practical steps. Most contributors only need the
first five sections. The appendix at the end is for technical contributors
who want to prepare a submission themselves.

## 1. Talk to us

Write to the maintainers at legalmmarc@gmail.com. Tell us, in general terms,
what type of agreement you have negotiated and roughly how many. Do not send
any agreements or confidential material at this stage.

If you use GitHub, you can instead open a
[request to contribute a playbook](https://github.com/contract-opf/playbooks/issues/new?template=contribute-a-playbook.yml).
GitHub requests are public and show your account name, so write to us instead
if you want to stay anonymous.

## 2. What happens next

1. **We agree the scope.** Which agreement type, which side you usually take,
   and whether you want to be named or anonymous.
2. **We build your private playbook together.** The project's tools read a set of your
   negotiated agreements (the signed copies and the drafts exchanged along the
   way) and build a playbook from them: for each clause, what you usually sign,
   what you have conceded, and what you have refused, each point tied to the
   agreement it came from. This full version is yours to keep and use. It is
   never published.
3. **We prepare the public version.** From the private playbook, the
   project's tools and a review the maintainers carry out with you produce a
   separate, de-identified public version. Section 3 explains what the tools do
   and what still has to be checked by people.
4. **You check it and confirm.** You read the public version and confirm the
   contributor statement (section 4), including that it contains nothing that
   identifies anyone you negotiated with or, if you are anonymous, you or your
   organization.
5. **We review and publish.** The maintainers review it against
   PLAYBOOK-POLICY.md and publish it on this project's website.

**Where your agreements go.** The tools run on a computer you control. Some
steps use an AI model (Anthropic's Claude) through your own Claude account,
which means parts of your agreements are sent to that service. Check that your
organization's policies allow this, as you would for any AI tool. The
maintainers guide you through setting the tools up and running them, so your
agreements need not leave your organization (apart from that AI service). If
you would like the maintainers to handle any part of the work themselves, we
will agree how, and on what terms, before you share anything.

## 3. What the tools do, and what they do not

The project's tools replace the counterparty names you list (with neutral
labels such as "Counterparty-1") and check for any trace of them. The
maintainers then take the remaining publication steps with you: removing
references to where your files are stored, updating the playbook's short
summary to match any edits, and marking the file as the public version.

There is no single command that turns a private playbook into a publishable
one. The tools catch only the counterparty names you tell them about. They
do not catch your own organization's name or its affiliates' names, people's
names, addresses, contact details, contract numbers, institution-specific
names (schools, departments, programs, sites), or details that identify
someone only in combination. Those are found by reading,
which the maintainers do with you. The final confirmation that nothing
identifying remains is yours (contributor statement, 3.5).

## 4. The contributor statement

Before a playbook is published, you confirm the contributor statement once.
It is set out in full in
[CONTRIBUTION-POLICY.md section 3](CONTRIBUTION-POLICY.md#3-the-contributor-statement).
In short, you confirm that you have the right to publish the playbook, that
nothing forbids it, that it contains no confidential or privileged material
and nothing identifying, that its details are accurate, and that you license
it under CC BY 4.0.

You confirm by ticking the box in the submission form or pull request, or by
writing to the maintainers. The confirmation reads:

> I have read the contribution policy. Each statement in its section 3 is true
> for this contribution, and I license it under CC BY 4.0.

The maintainers record that you confirmed, how and when, in the playbook's
provenance record. There is no other paperwork to sign.

## 5. Staying anonymous

You may contribute anonymously. If you do:

- the playbook is credited to "Anonymous contributor", and neither your name
  nor your organization's is published as its author;
- the playbook may carry a short, optional description to help readers judge
  it: a broad sector, a size band, and which side you usually take. You choose
  whether to include any of it;
- the maintainers submit the playbook on your behalf, so your GitHub account
  (if you have one) does not appear;
- the playbook is published without the digital fingerprints of your source
  agreements and standard forms (see below);
- the maintainers keep a private record of who you are and how to reach you,
  used only for takedowns and correspondence about your contribution. It is
  never published. It is disclosed only to a successor maintainer bound by the
  same rules, with your consent, or where the law requires it, and it is
  deleted three years after the playbook stops being published
  (CONTRIBUTION-POLICY.md 5.4).

**Fingerprints.** A playbook normally records a digital fingerprint (a
SHA-256 hash) of every source agreement and standard form it was built from,
so that someone holding the original file can confirm a citation. Anyone who
holds an identical copy can compute the same fingerprint, and a counterparty
holds a copy of every agreement it signed with you and of the forms you sent
it. Matching a single fingerprint would show it whose playbook this is. So an
anonymous playbook is published without them. You keep the fingerprints in
your private version, and the maintainers remove them from the public version
during the review with you. Where the format requires a fingerprint, the
maintainers remove or replace it by whatever means the format allows.

Anonymity in the credit line only helps if the playbook's content does not
point back to you, which is why the review in section 3 also looks for
details that identify your own organization, and why the fingerprints are
removed.

## What the maintainers check

The maintainers check that a playbook is **safe and honestly labelled**, not
that its positions are good ones (PLAYBOOK-POLICY.md Part 4). Before
publishing they confirm that:

- the required details are complete: author (or the anonymous description),
  agreement type, intended user, jurisdiction, dates, source and licence;
- the playbook is in the published format and opens without error;
- the PLAYBOOK-POLICY.md Part 1 notice is carried, unmodified;
- nothing in it identifies a counterparty, or an anonymous contributor or
  their organization;
- nothing presents it as general legal advice;
- the contributor statement has been confirmed and recorded.

## What we cannot accept

- A playbook built from agreements you cannot lawfully publish positions from,
  or that contains confidential or privileged material.
- A playbook that identifies a counterparty, directly or in combination,
  including through its title or file names.
- A playbook presented as general legal guidance rather than one
  organization's positions, or with the notice removed or altered.
- A playbook offered under any licence other than CC BY 4.0, or without a
  confirmed contributor statement.
- The source agreements themselves, or any working files from building the
  playbook. Only the playbook and its details are published.

The maintainers may also decline a contribution for any other reason
(CONTRIBUTION-POLICY.md section 7).

## Corrections and takedown

Use the
[Correction or takedown request](https://github.com/contract-opf/playbooks/issues/new?template=correction-or-takedown.yml)
form. If the request itself would reveal confidential or identifying
information, write to legalmmarc@gmail.com instead. If you are the anonymous contributor
of a playbook, always write rather than use the form. Response times are in
CONTRIBUTION-POLICY.md section 6.

---

## Appendix: for technical contributors

This appendix is for contributors who build the playbook themselves with
[`playbook-engine`](https://github.com/contract-opf/playbook-engine) and
submit it as a GitHub pull request. Everything above still applies. If you
want to stay anonymous, send the finished files to the maintainers instead of
opening a pull request yourself.

### A. What a submission contains

One directory per playbook, `playbooks/<slug>/`. The `<slug>` is lower-case
words joined by hyphens, naming the agreement type and the side (for example
`mutual-nda-discloser`), never a counterparty.

| File | Required | What it is |
|---|---|---|
| `playbook.opf.json` | yes | The canonical OPF document |
| `playbook.digest.json` | yes | A copy of the document's `digest` section, identical in content |
| `provenance.json` | yes | The provenance record, valid against [`schema/provenance.schema.json`](schema/provenance.schema.json). The maintainers complete its `submission` and `review` blocks. |
| `README.md` | yes | The Part 1 notice, unmodified, then the Part 2 details table, then a change history |
| `index.html` | no | The single-file page from `playbook view bundle`, if you want one published |

Nothing else: no corpus, source agreements, standard-form `.docx`, judge
queues, verdict files or alias map.

For an anonymous author, `provenance.json` sets `author.kind` to `anonymous`
and `author.display_name` to `Anonymous contributor`, with only the optional
`author.context` fields. It never holds a person's or organization's name, an
e-mail address or a GitHub login. See
[`schema/examples/provenance.example.json`](schema/examples/provenance.example.json).

### B. Loadable: the mechanical requirements

A playbook is *loadable* when a conformant OPF consumer can read it without
error:

1. **OPF 0.6.** `opf_version` is `"0.6"` and the digest's `digest_version` is
   `"5"`. Earlier versions are refused.
2. **Schema-valid.** The document validates against
   [`playbook.schema-0.6.json`](https://contract-opf.github.io/playbook-engine/spec/playbook.schema-0.6.json)
   and passes `playbook validate playbooks/<slug>/playbook.opf.json`.
3. **Digest matches.** The `digest` equals the reference construction over the
   document. If you edited any evidence text after compiling (redaction,
   de-identification), re-derive the digest, precedent ids and counts.
   `playbook validate` rejects a stale digest.
4. **Hash matches.** `identity.content_hash` and `identity.section_digests`
   are recomputed over the final document, after every edit.
5. **Provenance agrees.** In `provenance.json`, `opf.opf_version`,
   `opf.digest_version`, `opf.content_hash`, `agreement_type.id` and
   `engine.version` equal the corresponding values in `playbook.opf.json`.

### C. Not bundle content

OPF carries negotiation knowledge and intent. How a deployment runs a playbook
belongs to that deployment, not to OPF (see the engine's
[OPF ↔ bundle boundary](https://github.com/contract-opf/playbook-engine/blob/main/docs/OPF-BUNDLE-BOUNDARY.md)).
A submission contains none of the following, at the top level or in an `x_*`
key: model, retrieval, prompting or threshold settings; an output, leakage or
redaction contract; release, activation, rollback or quarantine records;
`corpus.documents[].source_uri` or any other document-system path;
credentials, hostnames, account identifiers or internal paths.

### D. De-identification steps

The engine pseudonymizes only the counterparty names listed under
`provenance.known_entities` in the engine's `playbook.config.yaml` (a setting
of the engine, not a field of this repository's `provenance.json`), when the
corpus is read ("born-safe"), and has no command that anonymizes a playbook
for public release. Before you submit:

1. Run the engine's residue check (`find_residue`, in
   `playbook_engine/entity_registry.py`; documented in the
   `playbook-from-corpus` skill) over `playbook.opf.json` and `index.html`.
   It must report no residue.
2. Scrub by hand what it does not cover: people's names, e-mail addresses,
   phone numbers, postal addresses, URLs, file paths, contract numbers,
   institution-specific names, and, for an anonymous contribution, anything
   naming your own organization or its affiliates (including `perspective.party`
   and `baseline.template_ref.source`). Use labelled placeholders (`[name]`,
   `[address redacted]`, `[redacted]`).
3. Use neutral deal ids (`deal-01`, …) and coarsen signing dates to the month.
4. Strip `corpus.documents[].source_uri` (the OPF publication rule) and set
   `x_publication.profile` to `"public"`.
5. For an anonymous contribution, remove the source fingerprints (section 5):
   `corpus.documents[].version_files`, `corpus.snapshot` (its
   `manifest_hash` is computed from them) and `baseline.template_ref.sha256`
   are optional in OPF 0.6 and are removed. A `baseline.prior_templates[].sha256`
   is required by the format (spec §3.4 and `playbook validate`) for any
   supplied former form the playbook cites; the maintainers remove or replace
   it by whatever means the format allows. Then re-derive `provenance_index`,
   which repeats the fingerprints and must equal its recomputation.
6. Re-derive the digest and recompute the content hash (B.3 and B.4). There
   is no single engine command for this step; the maintainers can do it with
   you.
7. Record what you did in the `anonymization` block of `provenance.json`.

### E. The pull request

Open a pull request using the template, and tick the contributor statement
box in it. A maintainer runs the mechanical checks independently (until they
are automated), reads the README, the provenance record and a sample of the
evidence text, and records the review in `provenance.json`.
[`CODEOWNERS`](.github/CODEOWNERS) requires a maintainer's approval before
anything is published.
