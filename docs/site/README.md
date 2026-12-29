# Project documentation

Private projects keep their docs on GitHub. Keep the manifest hidden until
the project becomes public and its pages have been reviewed for release.

Edit [icarus.yml](icarus.yml) to change the project card and choose the Markdown
pages visitors see. An existing public guide can be listed directly:

```yaml
pages:
  - title: Overview
    file: docs/site/overview.md
  - title: Setup
    file: docs/setup.md
```

Commit the files to this project's default branch. The site refreshes from
GitHub on visits. Set `hidden: true` in the manifest to hide this project.
See [AGENTS.md](AGENTS.md) for the documentation checklist.
