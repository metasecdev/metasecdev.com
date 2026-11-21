# metasecdev.com — local static skeleton

This is a local, unpublished static skeleton for metasecdev.com. It is plain HTML and CSS, with no build step.

**Do not host, deploy, or push this to GitHub unless Brian asks.** There is a local git history only. No remote is configured.

## Preview

Open `index.html` in a browser, or from this folder run:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080` on the same machine. That is a local preview only.

## Files

- `index.html` — single page
- `assets/style.css` — styles
- `README.md` — this file (open decisions and checks)
- `.gitignore`

## Source of the copy

Section wording comes from Quantum Foundations Lab’s combined draft site copy (21 November 2026), lifted into HTML. The draft page’s own address is not included anywhere in this folder.

Editorial review notes that were not site copy (the “For Brian to confirm” checklist) are recorded here instead of on the page.

## What is on the page vs. placeholders

Copied from the draft, with small verification edits noted below:

- About (tagline, Brian B Taylor as CEO and CISO, practice description)
- Research intro, plus cards for quantum foundations, cosmology, and mathematical proofs
- Security research cards: threat intelligence, malware analysis, LLM security / sensor behavior
- How we work
- Publications
- Contact (brian.taylor@metasecdev.com and the public GitHub organization)

Left as clearly marked notes on the page:

- **Services wording** — placeholder only. The draft does not invent services, clients, credentials, or history.
- **Geometric line** — one “in preparation” sentence under Mathematical proofs, flagged as an open decision. No results are stated.
- **Medium article** — included because it is in the draft and listed on the public math-proofs README, but marked “unverified by fetch” because an unauthenticated request returned HTTP 403 (the host blocks bots).

Small wording adjustments from the draft, still based on public or draft facts:

- Paper license is written “CC BY 4.0” (as in the public math-proofs README) rather than the shorter “CC-BY”.
- “Last reviewed” on each section is 21 November 2026 (the draft itself said “draft”).
- Link-check status is noted under each public URL, for review. Those status lines can be removed before a live site.
- The draft’s editorial checklist, and the names of repositories that are not public, are not on the page.

Not included, by design:

- Any repository that is not publicly resolvable
- Internal change numbers, hostnames, addresses, credentials, or markings above TLP:GREEN
- Lab operations, tool or assistant names, or the draft page’s own address

## Open decisions for Brian

1. **Services / business line.** Supply or confirm the one-line offer that follows the About paragraph.
2. **Geometric line.** Include or leave out the “In preparation” Mobius / Klein-bottle sentence under Mathematical proofs.
3. **Which repositories to make public.** `metasecdev/math-proofs` is already public and is linked. Other research repositories are not public (unauthenticated fetches return 404) and are not named or linked on the page. Decide which, if any, should later be made public or mirrored, and only then add links.
4. **Where to host.** When you say go: a static site (this plain HTML is enough; Astro or Hugo is optional) on Cloudflare Pages or GitHub Pages, in its own public-safe repository, with DNS records for SPF, DKIM, and DMARC for mail from the domain.
5. **Medium post.** Confirm that the 1 November 2026 BBP article should appear on the live site. It could not be verified by automated fetch from this environment.
6. **Contact mailbox.** The page lists brian.taylor@metasecdev.com, as in the draft. Do not put the site live until that mailbox exists and mail authentication (SPF, DKIM, DMARC) is in place. A `security.txt` file (RFC 9116) is described on the page as something to publish once the site is live; it is not in this skeleton yet.

## Link checks (unauthenticated, 21 November 2026)

| URL | Result |
|---|---|
| https://github.com/metasecdev | HTTP 200, public |
| https://github.com/metasecdev/math-proofs | HTTP 200, `private: false` via the public GitHub API; Apache-2.0 |
| https://doi.org/10.5281/zenodo.23867088 | HTTP 200, redirects to https://zenodo.org/records/23867088 (version 1.0.1) |
| https://doi.org/10.5281/zenodo.23867087 | HTTP 200, concept DOI, also resolves to the same current record (not linked on the page; the draft uses the version DOI) |
| Medium article (URL as in the draft and the public math-proofs README) | HTTP 403; host blocks bots; included and marked unverified by fetch |

Four organization repositories returned HTTP 404 to an unauthenticated fetch. They are not linked or named on the page, and their paths are omitted from this folder. They are listed in the handoff report.

