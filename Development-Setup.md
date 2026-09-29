Built with React 18, TypeScript and Vite. Node LTS is recommended.

```bash
npm install
npm run dev      # local dev server
npm test         # unit tests (vitest)
npm run check    # balance check: 9,000 seeded simulated runs
npm run build    # typecheck + single-file build in dist/
npx playwright install chromium   # once
npm run e2e      # full playthrough in headless Chromium
```

`dev`, `build`, `test` and `check` run `npm run media` first to generate the media data.

## The build
`dist/index.html` is one self-contained file with React and the fonts inside. It works offline and makes no third-party requests.

## CI
CI runs tests, the balance check, build and e2e. On `main` it deploys to GitHub Pages once everything passes. Feature branches skip the Chromium playthrough since [#28](https://github.com/nanox333/major-mayhem/issues/28).

## Contributing
See [CONTRIBUTING.md](https://github.com/nanox333/major-mayhem/blob/main/CONTRIBUTING.md). Issues labelled `good first issue` are a good start.
