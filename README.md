# Chaos HQ public link

Permanent entry point: https://jim-starace.github.io/chaos-hq-redirect/

The permanent link redirects to the Chaos HQ site on Tailscale Funnel at
https://ai-server.tailb4913b.ts.net/. Visitors use a regular browser. The
playbook prompts for its existing login.

GitHub Actions publishes `index.html` and `404.html` to GitHub Pages after
changes to either file on `main`. Update both pages together when changing the
destination. `404.html` handles direct visits to deep links. The inline script
preserves the path, query, and fragment. The pages also have a timed redirect
and a clickable link.

`redirect.template.html` is retained for Quick Tunnel rollback.

The host-side source and operations guide live in the local `ai-server` and
`chaos-hq` workspaces. This repository contains only public redirect files.
