# Contributing to Instagram DM Filter

Start with [the setup guide](README.md). For an issue, include the Node.js version, event shape and mocked action. Use the smallest reproducible example. Report sensitive problems privately using [the security guide](SECURITY.md).

## Before a pull request

Use mocked events and stub external services. Keep real messages, handles, notification topics and tokens out of fixtures. Compare the Vitest results with the documented baseline.

```sh
npm ci
npm test
```

Keep the change focused, describe what you tested and note anything you could not verify. Update the relevant example or screenshot when behavior changes.
