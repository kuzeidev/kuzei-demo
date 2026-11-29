# kuzei-demo

Static, read-only demos served at https://demo.kuzei.dev via GitHub Pages.

- `index.html`: the landing page (edit it here).
- `suite/`: built by the business suite repo's "Static demo" workflow. Don't edit by hand.
- `analyzer/`: built by kuzei-git-analyzer's "Static demo" workflow. Don't edit by hand.

The demos have no backend. Each app's demo build answers its API calls in the
browser from bundled sample data and refuses every write. The source workflows
push here with a write deploy key, whose private half is the `DEMO_DEPLOY_KEY`
secret in each source repository.
