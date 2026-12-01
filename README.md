# IPO Monopoly — Apply. Block. Allot. Own.

An educational browser game that follows an Indian fresh-issue IPO application through a demat account: from a retail investor's bank account, through UPI-ASBA blocking and the basis of allotment, to the issuing company and the investor's demat account.

**Play:** https://anshul-30-as.github.io/Work/ (desktop or laptop browser; sound recommended)

## What is inside

- Eight screens: The Grand Entrance, Meet the Investors, The Royal Exchange, The Royal Briefing, The Opening Bell, The Royal Money Trail, The Verdict and The Royal Ledger, plus Reality Check and an institution explorer.
- A 16-space board with four animated trails: green for money, blue for information, gold for securities and purple for regulatory oversight.
- Every transfer on the board waits for **Tap for next step**, so a presenter can explain each hop. Settings → Money trail → Auto-play makes it advance by itself.
- Gallery Demo Mode: a predetermined classroom demonstration (AUREON full allotment, NEXORA partial, VERDANT none) that you tap through at your own pace.
- All artwork is SVG and all sound is synthesised in the browser with the Web Audio API — there are no image or audio files to break.

## Files

The site lives in [`docs/`](docs/):

| File | Purpose |
| --- | --- |
| `index.html` | The game — screens, financial engine, audio and sequencing |
| `Portrait.dc.html`, `Crest.dc.html`, `Token.dc.html`, `Emblem.dc.html`, `Outcome.dc.html`, `Num.dc.html` | Art components the game loads |
| `AssetManifest.dc.html` | Gallery of every artwork and its key |
| `dc-runtime.js`, `support.js` | The Design canvas runtime (bundles React 18) that renders the `.dc.html` files |

To run it locally, serve the folder over HTTP — the components are fetched, so opening the file directly will not work:

```bash
cd docs && python3 -m http.server 8000
```

Then open http://localhost:8000/.

## Notes

- Every company, price, objective, risk and allotment outcome is a fictional educational example. Outcomes are simulated and are not how real IPO allotment works.
- Institution profiles cite regulations as suggested sources to verify; each profile has a field for the verified reference.
- `dc-runtime.js` contains React (MIT licence, header retained) and the Design canvas template engine it was built for.
