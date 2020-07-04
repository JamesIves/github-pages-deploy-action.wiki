# `Is it possible to lock the action to a specific version?`

It's possible to lock the action to a specific version, in general this way of configuring a workflow is preferred as it prevents new releases from creating bugs in your workflow.

You can lock the action to [any tagged version](https://github.com/JamesIves/github-pages-deploy-action/releases) like so:

```yml
- name: Deploy to GitHub Pages
  uses: JamesIves/github-pages-deploy-action@3.5.6
```

