# A-LEAF Documentation (internal)

Source of the internal documentation site for the Argonne Large-Scale Electricity Analysis Framework (A-LEAF):
https://kwonj-anl.github.io/ALEAF_Docs/

The A-LEAF code is in the internal GitLab repository:
https://git-out.gss.anl.gov/ceeesa-power-systems-and-market/a-leaf

## Build locally
```bash
pip install -r requirements.txt
mkdocs serve
```
Open http://127.0.0.1:8000. Pages are the Markdown files under `docs/`; the navigation is in `mkdocs.yml`.
Pushing to `main` builds and publishes the site with GitHub Pages (`.github/workflows/docs.yml`).
