<p align="center">
  <img src="docs/brand/goobi.svg" width="100%" alt="Goobi — Five conversations worth your time.">
</p>

<p align="center">
  <strong>Turn a pile of X bookmarks into five people to catch up with today.</strong><br>
  Goobi lives in your Chrome side panel. You choose who matters and write the replies.
</p>

<p align="center">
  <a href="https://github.com/JohnRiceML/goobi/raw/refs/heads/main/downloads/goobi-chrome.zip"><img src="docs/brand/download.svg" width="270" alt="Download Goobi for Chrome (ZIP)"></a>
</p>

<p align="center">
  <a href="#install-in-chrome">Install</a> &nbsp;·&nbsp;
  <a href="#your-daily-five">Daily Five</a> &nbsp;·&nbsp;
  <a href="#optional-connections">Optional AI</a> &nbsp;·&nbsp;
  <a href="PRIVACY.md">Privacy</a> &nbsp;·&nbsp;
  <a href="CONTRIBUTING.md">Contribute</a>
</p>

## Install in Chrome

**Free, open source, desktop Chrome beta.** Try it without signing in, buying API credits or opening a terminal.

1. [Download the install ZIP](https://github.com/JohnRiceML/goobi/raw/refs/heads/main/downloads/goobi-chrome.zip) and extract it into a folder you’ll keep, such as **Documents → Goobi**. Use this download instead of GitHub’s green **Code** menu.
2. Paste `chrome://extensions` into Chrome’s address bar. Turn on **Developer mode** in the top right.
3. Click **Load unpacked**. Choose the extracted folder containing `manifest.json`. Keep the folder in place.
4. The welcome tab opens in **Free mode**. Click **Try a sample**. To reopen Goobi, click the puzzle piece in Chrome’s toolbar, pin Goobi and click its coral icon.

If your browser is managed and Developer mode is unavailable, check with your administrator. [Chrome’s installation guide](https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world#load-unpacked) · [ZIP checksum](downloads/goobi-chrome.zip.sha256)

## Your Daily Five

<p align="center">
  <img src="docs/images/free.png" width="44%" align="top" alt="Free mode with a box for X links and a Try a sample button">
  &nbsp;
  <img src="docs/images/sample.png" width="44%" align="top" alt="Daily Five showing five fictional posts, a favorite and the Skip and Done controls">
</p>

**Try it in a minute.** In the sample, star someone you’d like to hear from again. Skip a post and watch the next one take its place. Click **Done**, then **Undo**. Choose **Exit sample** when you’re ready for your own list.

1. **Save a thought.** On X, choose Share → Copy link. Paste up to 50 public post links into Goobi, one per line. Add a space and a note after any link, like “ask how the launch went.”
2. **Make your five.** Click **Add posts**. Goobi puts starred people first, then newer posts, with one spot per author. Open a handle to read and reply on X yourself.
3. **Call it a day.** Mark a conversation **Done** or use **Skip** to bring in the next person. The list resets at local midnight. Your stars stick around.

[First-run walkthrough](docs/flows/x-onboarding.md) · [Meet Goobi, the pixel pet](docs/goobi.md) · [All features](docs/flows/README.md)

## Optional connections

Want Goobi to find posts in your feed or suggest a short reply? Open **Set up AI**. Connected features use your own provider accounts and may cost money. You can use the local list indefinitely for free.

| Feature | What you need |
| --- | --- |
| Free Daily Five, stars, notes, progress and sample | Just Chrome. Links stay local until you open them. |
| Automatic feed scoring and reply drafts | **Set up AI → Claude only** and your own billed Anthropic API key. |
| Optional Jev analysis with Claude drafts | TypeSafe and Anthropic API keys. |
| Optional public timeline and reply-history checks | Saved X handle and a compatible twitter241 RapidAPI plan. Provider quotas and charges vary. |

Chat subscriptions don’t cover API usage. With the copilot enabled, feed analysis can spend credits automatically. Drafts run on request. **Returning to Free mode leaves previously enabled integrations active.** Turn them off in Settings to stop scans.

<details>
<summary>See the optional setup screen</summary>

<img src="docs/images/setup.png" alt="Provider choices and billing disclosure in Goobi" width="360">

</details>

### Automatic Daily Five

After setup, open Goobi on X. People who repeatedly reply to your posts can move up the list as Goobi gathers history. It starts with posts already loaded on the page. **Scan page** checks what’s available. With authorized X data access and enough history, Goobi can also check up to 12 returning commenters’ timelines without scrolling. A check can use up to 24 data lookups and score up to 18 additional posts. You may see fewer than five if there aren’t enough good matches.

Choose **Draft** to review and edit a suggestion. You decide what to write and post. Goobi never follows, likes, sends messages or publishes on your behalf. **Showed up** holds replies and mentions. **Replies** opens the wider queue. [How ranking works](docs/flows/reciprocity.md)

**Platform limits** · The optional integrations read website content and add interface elements. They are independent of X and LinkedIn. Only enable integrations you have authorization to use. Review [X’s automation rules](https://help.x.com/en/rules-and-policies/x-automation) and [LinkedIn’s extension restrictions](https://www.linkedin.com/help/linkedin/answer/a1341387/prohibited-software-and-extensions). Account restrictions are possible. A third-party API subscription does not establish permission from a platform. Free mode works with both integrations off.

## Updates and help

- **Update** by replacing the contents of the same folder with the new ZIP contents. Open `chrome://extensions`, click Goobi’s reload arrow, and refresh open X or LinkedIn tabs. Unpacked builds do not update automatically. Removing the extension can erase local settings and history.
- **Missing manifest** usually means you selected the ZIP, a parent directory, or the full source download. Select the folder where you can see `manifest.json`.
- **No suggestions yet?** Use **Try a sample** in Free mode. For automatic picks, check your provider billing, saved focus, signed-in X account and pause state. A new account won’t have returning-commenter history yet.
- **Questions or bugs** go to [GitHub Issues](https://github.com/JohnRiceML/goobi/issues). Omit keys, private messages and identifying screenshots. See [security reporting](SECURITY.md).

## Build from source

With Git and Node.js 22 installed, run these commands in a terminal.

```sh
git clone https://github.com/JohnRiceML/goobi.git
cd goobi
npm run setup
npm run verify
```

Load `extension/dist/` in Chrome. Run `npm run package:chrome` with zip and unzip installed to rebuild the download. Development builds can include a local settings seed. Never distribute a watch build or commit your keys.

[Contributing](CONTRIBUTING.md) · [Architecture](docs/ARCHITECTURE.md) · [Release checks](docs/RELEASE-CHECKLIST.md) · [Changelog](CHANGELOG.md) · [MIT license](LICENSE)

<p align="center">
  <a href="https://github.com/JohnRiceML/goobi/actions/workflows/verify.yml"><img src="https://github.com/JohnRiceML/goobi/actions/workflows/verify.yml/badge.svg?branch=main" alt="Check the build, tests and Chrome download"></a>
</p>
