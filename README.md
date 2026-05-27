# Svelte Autopilot — demo

A tiny SvelteKit-style repo that shows [Svelte Autopilot](https://github.com/marketplace/actions/svelte-autopilot)
reviewing Svelte 5 footguns on a pull request.

Open the demo pull request and watch the bot flag a leaked `$env/static/private` import,
a top-level `window` access that crashes SSR, an `{@html}` XSS hole, and an `$effect`
used where a `$derived` belongs.
