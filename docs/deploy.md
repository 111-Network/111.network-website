# Deploying

The site is a folder of files. `pnpm build` writes it to `dist/`, and the Cloudflare Worker `111-network` serves it. The Worker has no code of its own.

| Push to | Result |
|---|---|
| `main` | production, https://111.network |
| any other branch | a preview with its own address |

Cloudflare's GitHub app is connected to this repository (Workers Builds) and builds each push. The build installs from the lockfile and fails if the copy check fails. A failed build changes nothing online.

| Build setting | Value |
|---|---|
| Production branch | `main` |
| Root directory | `/` |
| Build command | `pnpm run build` |
| Deploy command | `pnpm cf deploy ./dist` |
| Preview command, other branches | `pnpm cf previews deploy ./dist` |
| Variables and secrets | none |

## Where things are set

- `cloudflare.config.ts`: account, Worker name, how addresses map to files. There is no Wrangler file.
- `public/_headers`: security headers and caching. When several rules match an address their values are joined, so never set `Cache-Control` on `/*`.
- `.nvmrc`, `packageManager` in `package.json`: the Node and pnpm versions.
- The build settings above: in the Cloudflare dashboard, Workers, `111-network`, Settings, Build. No file here holds them.
- The domain is connected in the Cloudflare dashboard, **not** in `cloudflare.config.ts`: a `domains` entry there would be applied by the next deploy.

Everything in Cloudflare that belongs to this site and can carry a tag has `project: 111-network`: the Worker, the domain, its DNS records and its header ruleset. The custom domain, the certificates and the Web Analytics entry can't be tagged. Tags are set in Cloudflare, not in this repository.

The site needs no environment variables and no secrets. The Cloudflare key belongs to the build in Cloudflare, never in this repository.

The Cloudflare Web Analytics script must stay off for this domain, including its automatic setup: the Terms say there is no analytics script, and SECURITY.md that no script comes from another domain. Cloudflare's own request counts need no script.

## Check before a push

```sh
pnpm check          # ends with a deploy dry run, which needs no key
pnpm start          # http://localhost:3000, same address and header rules as Cloudflare
```

## Check a deploy

1. The commit on GitHub shows Cloudflare's check. Its details lead to the build log.
2. In the Cloudflare dashboard, Workers, `111-network`, Deployments, the newest entry belongs to that commit.
3. https://111.network answers, `/demo` loads, and an unknown address gives the 404 page.

## Undo a deploy

Revert the commit on `main` and push. If it cannot wait for a build, choose an earlier version in the Cloudflare dashboard: Workers, `111-network`, Deployments.
