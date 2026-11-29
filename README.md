# kuzei-demo

Static, read-only demos served at https://demo.kuzei.dev via GitHub Pages.

- `index.html`: the landing page (edit it here).
- `suite/`: built by the business suite repo's "Static demo" workflow. Don't edit by hand.
- `analyzer/`: built by kuzei-git-analyzer's "Static demo" workflow. Don't edit by hand.

The demos have no backend. Each app's demo build answers its API calls in the
browser from bundled sample data and refuses every write. The source workflows
push here with `DEMO_PUBLISH_TOKEN`, a fine-grained token limited to this
repository (Contents read/write), stored as a secret in both source
repositories. It expires; renew it in both places together.
