# Help build Goobi

A useful first contribution is trying the [install guide](README.md#install-in-chrome) on a fresh Chrome profile. If you get stuck, [tell us which step](https://github.com/JohnRiceML/goobi/issues/new/choose). A short description with fictional examples is enough. Keep keys, account exports and screenshots of real conversations private. See [security reporting](SECURITY.md) for sensitive issues.

## Make a change

1. Fork this repo, clone your fork and create a branch. Use Node.js 22 and run `npm run setup`.
2. Run `npm run verify`. This checks types, runs the offline test suites, builds the extension and checks the manifest and files. No provider keys are needed.
3. Load `extension/dist` unpacked in a separate Chrome profile. Use **Try a sample** to exercise the free flow. See the [feature guides](docs/flows/README.md) and [developer handoff](HANDOFF.md) for connected features and watch mode.
4. Add a regression test for behavior changes. If the shipped files change, run `npm run package:chrome` and include the ZIP and checksum. Otherwise run `node extension/scripts/package-chrome.mjs --check` after verification.
5. Open a pull request with what changed, how to try it and any limitations. Use fictional data in screenshots.

## Design principles

- Keep the first five useful without keys. Label features that can cost money before users enable them.
- Leave posting, liking, following and sending messages to the user.
- Show the evidence behind a recommendation. Distinguish observed replies from guesses and local completion marks.
- Keep credentials, live data and watch builds out of commits. Update the [privacy notice](PRIVACY.md) when data handling changes.
