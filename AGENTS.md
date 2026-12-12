# satococoa.dev

This Astro site runs on Cloudflare Workers. Use the pnpm version pinned in `package.json`. CI uses Node 22 and `pnpm install --frozen-lockfile`.

- Run `pnpm check` and `pnpm build` for code changes. For layout changes, inspect the affected pages at mobile and desktop widths with `pnpm dev`.
- The article list loads `/api/writings.json` at runtime. For feed changes, verify the endpoint and the populated, empty, and error states in `src/components/WritingList.astro`. A build alone does not exercise the fetch.
- Both `pnpm upload` and `pnpm deploy` send builds to Cloudflare. Use them only when requested.
