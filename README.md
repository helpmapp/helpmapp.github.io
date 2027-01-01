# HelpmApp Help Centre — published site

This repository contains the generated static VitePress site published at <https://helpmapp.github.io/>.

## Source of truth

The editable documentation source is maintained in the main HelpmApp monorepo:

- Repository: <https://github.com/helpmapp/HelpmApp>
- VitePress source: `apps/docs/src`
- Build command: `pnpm docs:build` from the monorepo root
- Generated output: `apps/docs/src/.vitepress/dist`

The main repository includes this repository as a Git submodule at `apps/public-site`. The parent repository pins an exact commit of this repository. Keep the generated site and parent gitlink in sync through reviewed pull requests.

## Updating the site

1. Update Markdown or VitePress configuration in the main repository's `apps/docs/src`.
2. Run `pnpm docs:build` and review the generated output.
3. Create a branch in this repository and replace generated files with the reviewed build output. Preserve `.git`, `.gitignore` and this README only. Do not retain manually curated legacy HTML archives in the public site; keep historical/internal material in the private source repository.
4. Commit and push the generated site changes, then open a pull request.
5. After merging, update the submodule pointer in the main repository to the exact merged commit.

Do not hand-edit generated HTML as the source of a documentation change. Do not commit secrets, private user information or unreviewed source datasets.

## Useful links

- [Live Help Centre](https://helpmapp.github.io/)
- [Main HelpmApp platform](https://helpmapp.org/)
- [Main repository](https://github.com/helpmapp/HelpmApp)
- [Contribution guide](https://github.com/helpmapp/HelpmApp/blob/master/CONTRIBUTING.md)
- [Repository hygiene standard](https://github.com/helpmapp/HelpmApp/blob/master/docs/REPOSITORY-HYGIENE.md)
