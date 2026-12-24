# Wiki staging (internal)

Public-facing wiki pages for `2DAICommunity/2dai-cloud-sdk`, staged here in the
monorepo `-local` folder. **Push target:** the separate
`git@2DAICommunity-GitHub:2DAICommunity/2dai-cloud-sdk.wiki.git` repo (GitHub
wikis are their own git repo), with the `2DAITeam <admin@2dai.io>` identity — see
`../PLAN.md`. Not committed to the public SDK repo itself.

Pages (GitHub wiki names): `Home`, `Getting-Started`, `Generating`, `Uploads`,
`Cloud-Drive`, `Downloading`, `Stats-and-Wallet`, `TIXI-Chats`, `Studio`,
`About-the-Models`, `Keys-and-Scopes`, `Errors`, `Troubleshooting`, `Recipes`,
`API-Reference`, `REST-API`, plus `_Sidebar` for navigation.

Version markers: a change not yet on npm is written « SDK > <last released version> »;
at release, replace it with the released version (« SDK ≥ x.y.z »). All content is public-facing usage docs only — no
internal/technical decision material.

To publish, clone the wiki repo, copy these `*.md` files in **except this
`README.md`** (internal — `rsync -a --exclude=.git --exclude=README.md`), and push
as `2DAITeam`. The public wiki must not carry a README page (removed 2026-09-19).
