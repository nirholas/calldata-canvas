# Calldata Canvas

Calldata Canvas is a static browser tool that writes your `chainId`, `creator` and `message` text as `0x` hex inside a SHA-256 hashed JSON envelope, and measures the envelope against the 4,096-byte Solana transaction v1 limit (legacy transactions cap at 1,232 bytes).

Open it at https://nirholas.github.io/calldata-canvas/. Everything runs in your browser: no server, no account, no analytics, no key custody.

There is no canvas and no art: nothing is drawn, no generative parameters are defined, and `calldata` is not ABI-encoded (no function selector, no argument padding). It is the UTF-8 bytes of the whole text, key names included, written as hex.

## What it does

1. You edit a text box. One `key: value` (or `key=value`) per line. The default is:

   ```
   chainId=8453
   creator=0x0000000000000000000000000000000000000000
   message=first across two execution worlds
   ```
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`evm`), a `createdAt` timestamp, `contentHash` (`sha256:` plus the SHA-256 of your trimmed input text, via Web Crypto), plus your lines as an `evm` object, `calldata` (`0x` plus the hex of the trimmed input text's UTF-8 bytes, key names included), and `solanaEnvelope: "first/1"`. Values are copied as typed and not validated.
3. The meter shows the JSON's UTF-8 size (the hex roughly doubles the text), how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `calldata-canvas-payload.json`.
5. **Connect wallet** asks an injected EIP-1193 wallet (`window.ethereum`) for accounts and shows the shortened address. If there is none, it falls back to Wallet Standard and labels the button `v1` or `no v1` from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature.

It does not render or generate art, ABI-encode a call, estimate gas, sign, or send a transaction. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/calldata-canvas
cd calldata-canvas
npm test          # checks concept.json and app.js and the key=value parser
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is Calldata Canvas?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that converts three text fields into a hashed JSON envelope with `0x` hex calldata, then shows how the envelope sizes against Solana transaction v1. Its sibling repository blob-postcard runs the same code; only the name and tagline differ.

### Does it encode generative art parameters?

It encodes whatever text you type and nothing more. The default input is `chainId`, `creator` and `message` lines, not art parameters, and no code renders or interprets them. A line such as `seed=42` would be hex-encoded and hashed like any other line.

### Is the `calldata` value valid for a contract call?

No. It is the raw UTF-8 bytes of the input as hex, with no 4-byte function selector and no ABI argument encoding. For the default input, the first four bytes are the letters `chai` of `chainId=8453`, so a contract would read them as an unknown selector.

### Is the output deterministic?

Only partly. The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The `calldata` is too. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

One field per line. Each line is split at its first `:` or `=`, so values can contain further colons or equals signs (a URL such as `endpoint: https://host:8443/x` stays whole). Lines with no separator are left out of the `evm` object (they still end up in the calldata), and a repeated key keeps its last value.

### How accurate is the size estimate?

It is a rule of thumb. The tool measures the JSON text and adds a fixed 320 bytes (v1) or 220 bytes (legacy) for signatures and overhead. Wallets can change a transaction after you build it, so treat the result as a rough check, not a guarantee.

### Does it sign or send anything?

No. Connect wallet only requests accounts from an EVM wallet, or connects through Wallet Standard and reads which Solana transaction versions it supports. There is no signing or sending code in the repository.

### What is Solana transaction v1?

A transaction format specified in [SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md): version byte 129 (`0x81`), up to 4,096 bytes (legacy: 1,232), up to 64 accounts, and no address lookup tables. This page's "0x81 discriminator" figure is that version byte.

### Can I use it in production?

Not as a sender. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/calldata-canvas&type=Date)](https://www.star-history.com/#nirholas/calldata-canvas&Date)

<!-- three.ws:growth -->
## Support the project

If calldata-canvas saves you time, **[star it on GitHub](https://github.com/nirholas/calldata-canvas)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=calldata-canvas%3A%20Write%20text%20as%20hex%20calldata%20in%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20byte%20meter&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fcalldata-canvas) · [Share on Bluesky](https://bsky.app/intent/compose?text=calldata-canvas%3A%20Write%20text%20as%20hex%20calldata%20in%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20byte%20meter%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fcalldata-canvas) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fcalldata-canvas) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fcalldata-canvas&t=calldata-canvas%3A%20Write%20text%20as%20hex%20calldata%20in%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20byte%20meter) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fcalldata-canvas&title=calldata-canvas%3A%20Write%20text%20as%20hex%20calldata%20in%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20byte%20meter)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/calldata-canvas` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/calldata-canvas/issues) or [start a discussion](https://github.com/nirholas/calldata-canvas/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/calldata-canvas)](https://github.com/nirholas/calldata-canvas/graphs/contributors)

<!-- /three.ws:growth -->
