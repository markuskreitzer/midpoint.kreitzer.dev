# sv

Everything you need to build a Svelte project, powered by [`sv`](https://github.com/sveltejs/cli).

## Creating a project

If you're seeing this, you've probably already done this step. Congrats!

```sh
# create a new project
npx sv create my-app
```

To recreate this project with the same configuration:

```sh
# recreate this project
npx sv@0.12.8 create --template minimal --types ts --no-install .
```

## Developing

Use Node.js 22.17 or newer and pnpm 10.34.10 (the version pinned in package.json). Enable Corepack if it is available, or install that exact pnpm version first.

```sh
pnpm install --frozen-lockfile
pnpm check
pnpm dev
```

## Building

```sh
pnpm build
pnpm preview
```

The production build uses the Vercel adapter with a Node.js 22 runtime.
