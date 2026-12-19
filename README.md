# miquelvila.cc

Open project in VSCode:

```shell
cd /Users/miquelvila/Dropbox/Tot/4_Web
code .
```

Commit:

```shell
git status
git add <file>
git status
git diff --staged
git commit -m "Commit message"
git show # View last commit
git log # View all commits
```

## Local development

Use the Node.js version in `.nvmrc` and the npm version specified in `package.json`. Check your installed versions:

```shell
node --version
npm --version
```

Install dependencies and start the development server from the repository root:

```shell
npm ci
npm run dev
```

Run the checks and build the static website:

```shell
npm run format:check
npm run check
npm run build
npm run preview
```

`npm run format` formats the project source. The generated website is written to `dist/`.

See the [migration plan](2026-12-19-Astro-Cloudflare-migration.md) for the website architecture and upcoming migration phases.
