# GC review: community-contribution package (contract-toaster #31)

**Open this first.** Draft on local branch `draft/contribution-policy-31`. Not
pushed. Nothing here is public until you approve it and it is pushed. This
file is for your review and should be deleted before the branch is pushed.

Scope: the remaining #31 items, which are the provenance schema, the
contribution checklist and templates, and GC sign-off on the contribution
policy. `PLAYBOOK-POLICY.md` (already GC-approved, 28 Oct 2026) is **not
changed**. The new files sit beside it and defer to it.

## The files

| File | What it is | Decisions embedded |
|---|---|---|
| `CONTRIBUTION-POLICY.md` | The policy you sign. Seven short sections. | Not legal advice and no attorney–client relationship (§1). Attorney review mandatory (§2). Eight contributor warranties (§3). CC BY 4.0 plus sign-off (§4). Takedown SLA (§5). Maintainers' discretion (§6). No warranty and limitation of liability (§7). Banner: "DRAFT — pending GC sign-off". |
| `CONTRIBUTING.md` | The practical guide: who may contribute, the files a submission contains, what *loadable* means, the review process and checklist, what is rejected, the sign-off certificate. | Layout `playbooks/<slug>/`. OPF 0.6 / digest 5 only. `playbook validate` is the validity test. Explicit no-bundle-content list. A sign-off certificate modelled on the DCO. |
| `schema/provenance.schema.json` | JSON Schema (2020-12) for a per-playbook `provenance.json`. | Licence is fixed to `CC-BY-4.0`. `opf_version` is fixed to 0.6. `corpus_included` is fixed to false. The anonymization attestation mirrors the engine's actual steps. An organization author requires `authorized_by_organization: true`. An `accepted` review requires every checklist item true. |
| `schema/examples/provenance.example.json` | A fictional example (pseudonymous mutual-NDA contributor, zero hashes). Validates against the schema. | None. It is illustrative only. |
| `.github/PULL_REQUEST_TEMPLATE.md` | The contributor checklist, plus a maintainer section mapped to Part 4. | The maintainer must validate independently and not rely on the contributor's word. |
| `.github/ISSUE_TEMPLATE/correction-or-takedown.yml` (+ `config.yml`) | Public correction and takedown form. Tells people not to quote the offending text, and to use a private address instead when the report would itself disclose. Blank issues are disabled. | The private contact address is a **placeholder** (`PRIVATE-CONTACT-TBD`). |
| `.github/CODEOWNERS` | Every path requires `@LegalMarc`. | You are the sole required approver. |

## Findings you should know before signing

1. **There is no engine "publication profile" to cite.** #31 refers to an
   "engine #188 publication profile". The current engine says in its README
   and ADOPTING.md that it *has no command that anonymizes a playbook for
   public release*. What exists is the following:
   - born-safe pseudonymization of *registered* names at ingest;
   - the mandatory `find_residue` check, which covers names only;
   - the OPF spec's publication rule: strip `source_uri`, and re-derive the
     digest after any evidence edit;
   - the `x_publication.profile: "public"` vendor key seen in the published
     example.

   The attestation in the schema is therefore built from those steps plus a
   manual scrub. It is a contributor attestation, not a tool guarantee, and
   the policy says so.
2. **#31 still says OPF v0.2.** The drafts require OPF 0.6 / digest 5, which
   is the only format the engine and contract-toaster read.
3. **`main` on contract-opf/playbooks is not branch-protected.** CODEOWNERS
   does nothing until "Require review from Code Owners" is turned on. You are
   also the only admin. GitHub will not let you approve your own pull request,
   so with you as the sole code owner, your own submissions need a second
   approver or an admin bypass.
4. **The existing example sits at the repo root,** not under `playbooks/`, and
   has no `provenance.json`.
5. **The issue's last open item is unchanged.** Wiring the Part 4 mechanical
   checks into CI (schema validity, provenance agreement, notice present) is
   not part of this draft.

## Open choices: confirm or change each

Each box shows my recommendation. Tick it to accept, or strike it out and
write your choice.

**Licence and sign-off**
- [ ] **Contribution licence is CC BY 4.0**, inbound equal to outbound, as
      PLAYBOOK-POLICY.md Part 3 already records. *Recommend: yes.* No separate
      CLA.
- [ ] **A DCO-style `Signed-off-by` line** on every commit, certifying the §3
      warranties and the licence (CONTRIBUTING.md, Sign-off). It is our own
      wording, "modelled on" the DCO, because DCO 1.1 may be copied but not
      changed. *Recommend: yes.*

**Who may contribute**
- [ ] **Pseudonymous contributors allowed.** The GitHub account is
      accountable, and a pseudonymous author must describe the organization
      (sector, size, side). *Recommend: yes.* The alternative, a named
      organization always, is stricter but sits better with Part 2's "a
      playbook with no owner cannot be evaluated". Choose that alternative if
      that sentence weighs more with you.
- [ ] **An organization's playbook requires the contributor's attestation of
      authorization** (§3.1), with no documentary proof collected. *Recommend:
      attestation only.* Collecting proof means holding contributor data.

**Warranties (§3)**
- [ ] **The eight warranties as drafted:** right to share; lawfully derived;
      no confidential or privileged material; no counterparty-identifying
      content; anonymization attestation; no deployment content; accurate
      metadata; own work. *Recommend: accept as drafted.*
- [ ] **No indemnity from contributors.** *Recommend: none.* An indemnity
      deters exactly the in-house contributors we want and is hard to enforce
      against a pseudonym.

**Takedown and correction (§5)**
- [ ] **Acknowledge within 2 business days.** *Recommend: yes.*
- [ ] **Remove first, decide later.** For a credible identifying,
      confidential or privileged claim, remove the playbook from the site and
      `main` within **5 business days**, before deciding the claim.
      *Recommend: yes.* Consider 2 business days if you want parity with the
      acknowledgement.
- [ ] **Other corrections decided within 30 days.** *Recommend: yes.*
- [ ] **Git-history rewrite at maintainers' discretion,** with no promise to
      purge forks or copies (§5.3, §5.6). *Recommend: yes.*
- [ ] **Private contact address for sensitive reports.** It must be filled in
      before publication, replacing `PRIVATE-CONTACT-TBD` in the issue form.
      *Recommend: a role mailbox you control, not a personal address.*

**Who approves**
- [ ] **The GC is the sole required code owner on every path.** *Recommend:
      yes for launch.* Add a second maintainer or a team later so that your
      own submissions can be approved.
- [ ] **Turn on branch protection for `main`,** with code-owner review
      required. This is an account setting that you change yourself.
      *Recommend: yes, before accepting the first outside contribution.*
- [ ] **The maintainers may edit metadata, notice and formatting but never
      positions** (§6.2). *Recommend: yes.*

**Liability (§7)**
- [ ] **A short no-warranty and limitation-of-liability clause, plus CC BY 4.0
      §5 by reference.** No governing-law or venue clause. *Recommend: yes.* A
      choice-of-law clause in a contribution policy invites argument about
      whether this policy is a contract at all.

**Repository mechanics**
- [ ] **New playbooks go under `playbooks/<slug>/`, each with a
      `provenance.json`.** *Recommend: yes.* Leave the existing example at the
      root until its next recompile, then move it and backfill its provenance
      record. Moving it now changes the published URLs.
- [ ] **Add a pointer to CONTRIBUTING.md in the README.** It is not in this
      draft, because the README is published content you approved.
      *Recommend: one line, added with the push.*

## To sign off

1. Tick or amend each box above.
2. In `CONTRIBUTION-POLICY.md`, replace the DRAFT banner with an approval
   line in the form PLAYBOOK-POLICY.md uses (for example "Approved by the
   General Counsel, <date>."). Remove the banners from `CONTRIBUTING.md`,
   `CODEOWNERS` and the schema description.
3. Fill in the private contact address.
4. Delete this file, then push and open the pull request. Record the
   sign-off on contract-toaster #31.
