# Agent notes

By The Sea Inn & Café: Squarespace site for bytheseainnandcafe.ca. This repo tracks the customizations that can live outside the CMS (see [README.md](README.md)). Tasks live in GitHub Issues.

## Hard rules

- Nothing here deploys. `custom.css` is pasted into Squarespace (Design, Custom CSS) by a person; never claim a change is live until it has been pasted and checked on bytheseainnandcafe.ca.
- Keep the readable source in `custom.css`; do not commit Squarespace's compiled one-line output.
- Never change production, DNS, hosting or billing settings without Adam's explicit go-ahead.
- Secrets only through `.env` and the client's own secret store. Never commit them.
- Missing facts are flagged, not invented.

## Decisions

Docs policy: [`.cursor/rules/docs.mdc`](.cursor/rules/docs.mdc). Open decisions go in `docs/open-decisions.md`; made decisions go in the doc they change plus one dated line in `docs/DECISIONS.md`. Create either file when first needed.
