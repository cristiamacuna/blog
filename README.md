# Cristiam Acuña

Personal blog and homelab notes, published at [blog.cristiamacuna.com](https://blog.cristiamacuna.com).

The writing is a DevSecOps homelab series. It starts with a highly available load balancer in front of k3s and continues through storage, GitOps, and hardening.

## Stack

- [Hugo](https://gohugo.io/) static site generator
- [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme, checked out as the `themes/PaperMod` git submodule
- [Azure Static Web Apps](https://azure.microsoft.com/products/app-service/static) for hosting
- GitHub Actions for build and deploy

Hugo is pinned to **0.171.0** in the deploy workflow (`HUGO_VERSION`). Use that version locally so the build matches production.

## Run locally

Clone with the theme submodule:

```bash
git clone --recurse-submodules https://github.com/cristiamacuna/blog.git
cd blog
```

If the repository is already cloned:

```bash
git submodule update --init --recursive
```

From the repository root:

```bash
hugo server
```

Hugo serves the site at [http://localhost:1313/](http://localhost:1313/). It rebuilds as you edit. `hugo server -D` also renders posts whose front matter sets `draft: true`. A production build is `hugo`, which writes the site to `public/` (that directory is gitignored).

## Deploy

Pushes to `main` run [`.github/workflows/azure-static-web-apps-orange-bush-019897410.yml`](.github/workflows/azure-static-web-apps-orange-bush-019897410.yml).

The workflow:

1. Checks out the repository, including submodules.
2. Builds the site with Hugo 0.171.0.
3. Deploys the `public` directory with [`Azure/static-web-apps-deploy`](https://github.com/Azure/static-web-apps-deploy).

The Azure deployment token is a GitHub Actions secret referenced by the workflow. It is not stored in the repository. Pull requests against `main` get a preview environment. Closing a pull request runs a second job that takes that preview down.

## License

This repository does not ship a `LICENSE` file yet. Suggested terms:

- **Content** (posts and other prose): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Copyright © 2026 Cristiam Acuña.
- **Code** (layouts, configuration, CSS, and the GitHub Actions workflow): [MIT](https://opensource.org/license/mit). Copyright © 2026 Cristiam Acuña.

The PaperMod submodule remains under its own license. The vendored Mermaid bundle in `static/js/` remains under the MIT license in `static/js/mermaid.LICENSE`.
