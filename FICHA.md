# Ficha — PowerBI-Deneb

> Ficha of this repo. Its experto (`.claude/agents/experto.md`) reads it on every PR.
> Maintained with the maintainer's internal rules.
> The parent tool or the maintainer approves it in the `Aprobada:` line: the date first, then an optional
> parenthesis with who approved. Changing the ficha requires a new approval.

## Qué es

- **What it builds and for whom:** the free public gallery of Deneb templates for Power BI (Vega and Vega-Lite specs, PBIP packages and legacy `.pbix` files) that csalcedodatabi.com/deneb links to for download.
- **Role** (`repo-roles`): published output (not a tool).
- **Public/private twin:** the website repo that builds the gallery pages and packages new visuals; this repo only hosts the published files.

## Norte

- **Current plan:** keep every published download working. New visuals arrive as PBIP packages (`<Folder>/<Folder>.zip` with `pbip/` and the loose `<slug>.json`); an already published visual is improved and moved to a bilingual PBIP (pages «Español» and «English») without removing any of its features, while its `Files/` folder and its `.pbix` stay untouched (decision 2026-12-09, which replaces the 2026-11-30 one that kept the `.pbix` templates unconverted).
- **What this repo is NOT:** not where visuals are designed or built; not a tool with code to release; not a place for client data.

## Zonas protegidas

What is not touched without a plan step that names it:

- Folder names and file paths of published templates (`<Folder>/Files/*.pbix`, `<Folder>/<Folder>.zip`, `*.json` specs) — the website (`pbixUrl`, `pbipUrl`) and old blog posts link to them by raw URL; a rename breaks a download.
- The `.pbix` files and their `Files/` folders — never edited, moved or deleted. Converting a published visual adds a `pbip/` package next to them; it never simplifies the visual or drops a feature.
- `README.md` gallery and each folder's `preview.png` / `card.png` — enforced by `tools/check-gallery.ps1`.
- Data in any package: sample or Contoso-Retail only; no client data, local disk paths, secrets or `.pbi/cache.abf`.

## Capa y feedback

- **Node layer** (ADR 0023): none.
- **Feedback skill:** none (problems with the tools that build the visuals go through those tools' own feedback skills).

## Check y experto

- **Required CI check:** none (published-output repo, no ruleset). The experto runs the gallery check locally instead.
- **Test suite:** `pwsh -NoProfile -File tools/check-gallery.ps1`
- **Runner:** GitHub (public repo); none in use.
- **Formato de tag:** none (published output, no releases).
- **Experto:** `.claude/agents/experto.md`
- **Directory plugin?:** no
- **Visible parts Cristóbal approves:** new visuals and their screenshots (he sees them on the website gallery); a repackaging of an existing template does not need his OK.

## Aprobación

Aprobada: 2026-12-09 (AI-Factory, por delegación de Cristóbal: «son versiones bastante viejas publicadas… ya las conoce la comunidad… no a una versión mucho más simple… sí se puede mejorar y actualizar la versión, eso sí, y pasarlas a un PBIP»)
