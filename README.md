# contract-opf / playbooks

Published negotiation **playbooks**: records of how an organization has
actually negotiated one type of agreement, built from its own negotiated
agreements and published as examples of the
[Open Playbook Format (OPF)](https://github.com/contract-opf/opf). Every
playbook here is published under **[PLAYBOOK-POLICY.md](PLAYBOOK-POLICY.md)**.

## Call for playbooks

**We are looking for example playbooks.** A playbook records how an
organization negotiates one type of agreement: what it usually signs, what it
has conceded, and what it has refused, clause by clause.

- **No technical skill needed.** The maintainers will work with anyone willing
  to contribute one, step by step.
- **We have the tools.** The project has tools to build a playbook from your
  own negotiated agreements, and to produce a separate public version for
  publication.
- **You keep the full version.** If you work with us and contribute, you keep
  your own private playbook, built from all of your data, for your own use.
  It is never published.
- **All we ask in return** is that you publish the de-identified (anonymized)
  version.
- **You can stay anonymous.** We accept anonymous submissions. We will not
  publish your name or your organization's as the author. The playbook's
  content is also checked for details that point back to you (see below).

The public version is produced with the project's tools and a review the
maintainers carry out with you. The tools do not catch everything on their own,
so before anything is published you confirm that it contains nothing that
identifies you, your organization or anyone you negotiated with.

**Get in touch:** write to legalmmarc@gmail.com. If you use GitHub, you can
also [ask to contribute a playbook](https://github.com/contract-opf/playbooks/issues/new?template=contribute-a-playbook.yml);
GitHub requests are public, so write to us instead if you want to stay
anonymous. [CONTRIBUTING.md](CONTRIBUTING.md) explains what happens next.

## Important notice

> **Not legal advice.** This playbook is a reference artifact describing one
> organization's negotiating positions for one type of agreement. It is not
> legal advice, and it is not a substitute for it.
>
> **No attorney-client relationship.** Publishing, reading, downloading,
> adapting, or executing this playbook creates no attorney-client relationship
> with its author, its originating organization, or any contributor.
>
> **No warranty.** It is provided as-is. No warranty is given that it is
> current, complete, accurate, or suitable for any particular transaction,
> counterparty, industry, or jurisdiction. Law changes; positions that were
> sound when recorded may not be sound now.
>
> **Attorney review is mandatory.** Any output produced by executing this
> playbook is a tool recommendation only and must be reviewed and approved by a
> qualified attorney before it is relied on or sent to a counterparty.
>
> **Modification changes legal effect.** Adapting a playbook — adding,
> removing, or altering positions, thresholds, or rules — can change the legal
> effect of the output it produces. An adaptation is the adapter's
> responsibility alone.
>
> **No endorsement of adaptations.** Neither the original author nor the
> originating organization endorses, reviews, or is responsible for any
> adapted, derived, or downstream version.

## The published example: Educational Affiliation Agreement

**[Open the playbook](https://contract-opf.github.io/playbooks/)** to read it
in a browser, clause by clause.

It was built by the project's tools from 44 negotiated educational-affiliation
agreements (161 negotiation versions) between Exos and university and college
counterparties, then de-identified for publication.

| Field | Value |
|---|---|
| **Author / originating organization** | Exos |
| **Intended agreement type** | Educational Affiliation Agreement for Student Internships: a clinical or practicum placement agreement between a host facility and a university or college |
| **Intended user** | The **host facility** (the side that places students on site) reviewing a school's draft or defending its own form. The positions are directional: read from the school's side, they invert. |
| **Jurisdictional scope** | United States only, with no single governing law. The counterparties are public and private institutions in many states, and most deals that carry a governing-law clause (14 of 17) apply the institution's own state's law. Several public institutions also carry their state's immunities and public-records statutes. Not written for any non-US jurisdiction. |
| **Current as of** | May 2026, the latest signing date in the corpus (deals signed May 2023 to May 2026) |
| **Last reviewed** | 28 October 2026, by the maintainers (the previous version). The 6 November 2026 version follows the same de-identification rules and has not yet had its own review. |
| **Version and change history** | See [Changes](#changes) below |
| **Source** | Derived by the project's tools (`playbook-engine` 2.0.0) from the organization's negotiated agreements, not written by hand. The agreements themselves are private and are not included. |
| **License** | [CC BY 4.0](LICENSE) (see PLAYBOOK-POLICY.md Part 3) |

**What it is, and is not.** This is an **evidence-only** playbook. For each
clause it records what the 44 deals signed, what they opened with and what was
refused, with every text cited to its source. It contains **no negotiating
instructions and no hard lines**: nobody has written down what the
organization intends to do or will never accept. A reader gets the precedent
record and nothing telling them what to do with it.

**How it was de-identified.** The underlying agreements are private. Every
counterparty is replaced by a neutral label (`Counterparty-N`) or by its role
("the Institution"). The following are replaced by labelled placeholders:

- institution and hospital names, and the names of colleges, schools,
  departments and programs (`[college]`, `[school]`, `[department]`, `[program]`)
- people's names (`[name]`)
- cities and street addresses (`[place]`, `[address redacted]`)
- e-mail addresses, web addresses, phone numbers and file locations (`[redacted]`)
- contract numbers
- state-specific statutes and programs that would narrow down a public
  counterparty (`[state law]`)
- two forms of the organization's own affiliate names (`[Exos affiliate]`)

Deals are numbered neutrally (`deal-01` to `deal-44`), and signing dates are
shown by month only. Exos, the publishing party, and its other affiliates are
named deliberately. The only other names kept by design are standard contract
vocabulary, federal statutes (HIPAA, FERPA, Title IX, ADA) and state names:
in governing-law, venue and sovereign-immunity terms, and where an institution
describes itself under its state's law. Dates inside clause text are kept as
signed.

## Changes

- **6 November 2026 (this version).** Rebuilt from the same agreements by a
  newer version of the tools, in the same format. What you can see: a refused
  ask is now shown in the counterparty's own words; a text drawn from several
  clauses cites all of them; where a deal's signed copy is an amendment or a
  cover sheet over other terms, the playbook now says it cannot verify that a
  clause was absent, rather than recording it as absent, and makes no claim
  that the clause was struck before signing. Some counts differ from the
  previous version as a result.
- **28 October 2026.** Rebuilt from the current agreements in the 0.6 format:
  a neutral precedent record for each deal and clause, with no stance or risk
  verdicts. Each record shows what the deal opened with, what it signed and
  the asks refused before signing. Also added:
  - each non-standard text compared with the organization's standard, part by
    part
  - the organization's former standard forms, reconstructed from the deals
  - confirmed absences (a clause checked for and not found)
  - signing dates by month

  Replaced the July 2026 example. Two kinds of summary in that example no
  longer exist, because the format dropped them, and dates are now months, not
  quarters.
- **July 2026.** First published example (format 0.3).

## Policies and how to take part

- [PLAYBOOK-POLICY.md](PLAYBOOK-POLICY.md): the notice, details and review
  standard every published playbook meets.
- [CONTRIBUTING.md](CONTRIBUTING.md): how to contribute a playbook, with or
  without technical help.
- [CONTRIBUTION-POLICY.md](CONTRIBUTION-POLICY.md): the terms of
  contributing, including the contributor statement.
- To ask for a correction or for a playbook to be taken down, use the
  [Correction or takedown request](https://github.com/contract-opf/playbooks/issues/new?template=correction-or-takedown.yml)
  form, or write to legalmmarc@gmail.com if the request is itself sensitive.

---

## For technical readers

| File | What it is |
|---|---|
| [`index.html`](https://contract-opf.github.io/playbooks/) | The single-file playbook page: the Playbook and Evidence views per clause, with the canonical JSON embedded |
| `playbook.opf.json` | The canonical OPF 0.6 document (`agreement_type.id` `educational-affiliation`): evidence (the per-deal precedent record and verified absences), the digest, the manifest and dossiers, the corpus audit trail and the content hash |
| `LICENSE` | The full legal code of CC BY 4.0 |
| `NOTICE` | Copyright, what the licence covers, and the notice a redistributor must keep |
| `playbook.digest.json` | A convenience copy of the document's `digest` section (`digest_version` 5, about 37K tokens): the compact model-facing projection. The canonical copy is inside `playbook.opf.json`. |

Compiled by [`playbook-engine`](https://github.com/contract-opf/playbook-engine)
2.0.0 (OPF 0.6, `digest_version` 5). The 6 November 2026 version changed
whole-number scores to integers, among the changes listed above; the
28 October 2026 version (engine 1.0.1) replaced the OPF 0.3
`summary.historical_stance` and `observed_positions`, which the format retired.

The page embeds the canonical JSON verbatim in a
`<script id="opf-canonical" type="application/json">` block. Extract it, parse
it, and verify `identity.content_hash`. `identity.supersedes` names the private
artifact this public profile was derived from.

The banner at the top of the page (the call for playbooks) sits outside that
block and is not part of the playbook.

Format spec: [`contract-opf/opf`](https://github.com/contract-opf/opf).
Compiler: [`contract-opf/playbook-engine`](https://github.com/contract-opf/playbook-engine).
Contribution provenance schema: [`schema/provenance.schema.json`](schema/provenance.schema.json).
