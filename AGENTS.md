# Working on find-where

Edit the CommonJS entry point in `index.js` and add regression cases to `test.js`.

The exported function calls Array.find with the matcher from `@jonkemp/package-utils`. Cover multiple matches to check that the first matching object is returned. Include a case with no match and expect undefined.

## Verification

Use Node 24 for local checks. From the repository root, run `npm ci`, then `npm run lint` and `npm test`. The suite uses Node’s built-in test runner.

Run `npm run build` separately to verify the Rollup UMD bundle in `umd/`. Make changes in the source and regenerate the bundle.
