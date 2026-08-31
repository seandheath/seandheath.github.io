# Sean Heath's blog

This directory is both the Obsidian vault and the Hugo source repository.

## Writing and previewing

- Open this directory as a vault in Obsidian.
- Create posts in `content/posts`. Templater applies `templates/post.md` and moves each post to `content/posts/<slug>/index.md`.
- Attachments are stored beside each post's `index.md`, making the directory a Hugo page bundle.
- Preview drafts locally with `hugo server -D`. On this NixOS system, use `nix shell nixpkgs#hugo -c hugo server -D` if Hugo is not installed in your profile.
- Change `draft` to `false` when a post is ready.

## Publishing

Press `Ctrl+Shift+U` (`Cmd+Shift+U` on macOS) to run Obsidian Git's **Commit-and-sync** command. A push to `main` triggers `.github/workflows/hugo.yml`, which builds Hugo and deploys the artifact to GitHub Pages.

Before the first push, open the repository's **Settings → Pages** screen on GitHub and change **Source** to **GitHub Actions**. Keep `seandheath.com` configured there as the custom domain.

The generated `public` and `resources` directories are intentionally ignored. The `legacy-public` directory is a local, ignored backup of the former generated-site checkout and can be removed after the new deployment has been verified.
