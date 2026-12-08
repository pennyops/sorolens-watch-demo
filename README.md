# sorolens-watch-demo

A live, read-only demo of [sorolens](https://github.com/pennyops/sorolens) `watch` running on GitHub Actions.

Every hour, [the workflow](.github/workflows/watch-escrow.yml) polls a Trustless Work escrow on Stellar mainnet
(`CCY4B3Y7G3ED3FZDVTNBEIKG74NI4STDCSVMFKKM3ZH3ARIIPWNZQT4I` by default) with `sorolens watch --once`, keeps the
last milestone board in the Actions cache, and prints one JSON line per change (approved, released, disputed,
resolved, completed). The run fails, so GitHub emails the repo owner, when a new dispute shows up.

The first run only records a baseline. See the [Actions tab](../../actions) for the run history.

To use it for your own escrows: copy the workflow file into your repo and set a repository variable `ESCROWS`
to space-separated escrow contract IDs. No API key is needed and nothing is signed.
