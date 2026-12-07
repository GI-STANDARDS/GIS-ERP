# Paste-in blocks for the ERP repo

Three blocks: a README section, a one-line version, and a per-file source header. Fill the
`{PLACEHOLDERS}` first.

> [!WARNING]
> **Filename matters for the styling to render.** Save the license as `LICENSE.md` — with the
> `.md` extension. If you name it `LICENSE`, `LICENSE.txt`, or `COPYING`, GitHub renders it as
> **plain text** and every `#` and `**` shows up literally on the page. That is the usual reason a
> license looks broken on GitHub. The content is identical either way; only the extension changes
> the rendering.

---

## 1. README block

Put this in `README.md` under a `## License` heading, near the top so people see it before cloning.

```markdown
## License

**{SOFTWARE_NAME} is source-available, not open source.** The code is published so it can be read
and studied. Seeing it does not mean you may use it.

| Your situation | Can I use it? |
| --- | --- |
| School, college, university, or teaching institute | Free — see the attribution rule |
| An individual learning the code | Free |
| Student coursework | Free |
| Running it in a business — warehouse, factory, shop, office | **Paid license required** |
| Adapting it to a company's inventory, accounts, or workflows | **Paid license required** |
| Freelance or contract work for a client | **Paid license required** |
| Selling it, hosting it for others, or offering it as a service | **Paid license required** |

There is no free commercial tier and no freelance tier. Modifying the software does not create a
right to use it — a derivative is covered by the same terms.

**Educational users:** credit {COMPANY_NAME} in every lecture or course module where the software
appears — *"This software is provided by {COMPANY_NAME} — {REPO_URL}"*. Full conditions in
[LICENSE.md](LICENSE.md).

**Commercial users:** email {CONTACT_EMAIL} with the intended use, the organisation, and the number
of users or sites. Pricing is quoted individually.
```

---

## 2. Short version

For a footer, an About box, or a docs page:

```markdown
Source available for study and teaching. Commercial, business, and client use requires a paid
license — contact {CONTACT_EMAIL}. See [LICENSE.md](LICENSE.md).
```

---

## 3. Per-file header

Paste at the top of source files. This is what makes a copied file traceable if someone strips the
repo. Comment style by language: `//` for C#, Java, PHP, JS · `#` for Python, Ruby, Shell · `--`
for SQL · `<!-- -->` for HTML/XML.

```text
{SOFTWARE_NAME} — {MODULE_OR_FILE_DESCRIPTION}
Copyright (C) {YEAR} {COPYRIGHT_HOLDER}. All rights reserved.

Source-available. Free for study and for use by recognised teaching institutions, subject to the
attribution and no-redistribution conditions in LICENSE.md at the repository root.

NOT free for commercial use. Running this code in, for, or adapted to any business — including
internal stock, warehouse, factory, accounting, or logistics use — and any freelance or client
work requires a written commercial license.

Commercial licensing: {CONTACT_EMAIL}
Full terms: {REPO_URL}/blob/main/LICENSE.md
```

---

## 4. GitHub-specific notes

- **The license badge will read "Custom" or "Unknown".** Expected. GitHub only names licenses it
  recognises from SPDX, and a custom license is not one of them. It does not weaken the document,
  and `LICENSE.md` still appears in the repo header as "License".
- **`> [!IMPORTANT]` / `[!NOTE]` / `[!WARNING]` are GitHub-native callouts.** They render as colored
  boxes on GitHub.com. On a plain CommonMark renderer (VS Code preview, some static sites) they
  degrade to an ordinary blockquote — the text stays readable, so nothing breaks if you copy the
  file elsewhere.
- **Placeholders use `{CURLY_BRACES}`, not angle brackets.** Angle brackets were the original form
  and they are risky: GitHub's HTML sanitizer treats `<SOMETHING>` as a raw HTML tag and can drop
  it from the rendered page, silently deleting your contact email or company name from the published
  license.
- **Do not put GPL anywhere in this repo.** A GPL file, or a GPL header on even one source file,
  hands everyone a free commercial right and contradicts everything above. Delete the `LICENSE.txt`
  GNU text from the repository entirely.
- **Add a real marker inside the software.** Clause 2.2(d) protects a marker that must first exist.
  Put something harmless and identifying in the app — a comment block, a version string, a column
  name in the default schema, a constant in a settings table — that a company would have no reason
  to change. It turns "they copied my code" into something you can show.
- **Attribution is honour-based.** You will not detect a lecture that skipped the credit line. Its
  value is that it documents the software as yours, which makes "we never heard of you" hard for a
  company to claim later.
- **Enforcement is a business step.** This license is enforceable as a copyright grant, but if a
  company ignores it your options are a written demand or a lawsuit. Decide in advance which you
  would actually do.
- **Placeholders to fill:** `{SOFTWARE_NAME}`, `{COMPANY_NAME}`, `{COPYRIGHT_HOLDER}` (your legal
  name, or the registered company), `{YEAR}`, `{CONTACT_EMAIL}`, `{REPO_URL}`, `{JURISDICTION}`
  (your country or state, for clause 7.1), and `{MODULE_OR_FILE_DESCRIPTION}` in the file header.
