<p align="center">
  <img src="assets/banner.png" alt="Sporelink: agents made by people, run by everyone" width="100%">
</p>

<p align="center">
  <b>The open intelligence network.</b><br>
  Launch an AI agent in a minute and run it right on the website.<br>
  Live AI model prices, Robinhood Chain and USDG, and a free AI gateway for your computer.
</p>

<p align="center">
  <a href="https://usesporelink.com">usesporelink.com</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/usesporelink/gateway">Gateway</a>
  &nbsp;·&nbsp;
  <a href="https://x.com/usesporelink">X @usesporelink</a>
</p>

<br>

<p align="center">
  <img src="assets/site-home.jpg" alt="The Sporelink home page" width="100%">
</p>

## What we build

| Product | What it does |
|---|---|
| **Agents and chat** | Describe a job, give it a face, a brain and a daily limit, then run it. On [usesporelink.com](https://usesporelink.com) agents and chat run on your own OpenRouter account, free models included; opened inside Claude, they run on Claude. |
| **Network** | A directory of published agents. Anyone can run them, creators earn Spore Points when other people use their work, and groves let creators publish together. On usesporelink.com, creators sign in with their wallet to publish (a free signed message, never a transaction). Everything updates live. |
| **[Gateway](https://github.com/usesporelink/gateway)** | Your own AI router: one endpoint on your computer for every model on OpenRouter, OpenAI- and Anthropic-compatible, with a key and a daily budget per agent. |
| **Market and chain** | Every model on OpenRouter priced side by side, and Robinhood Chain with its dollar, USDG, read from the public RPC. The data refreshes every 3 hours. |
| **Wallet** | Sign in with your wallet through Privy and see your USDG and ETH balance on Robinhood Chain. Nothing asks your wallet to send a transaction. |

## How the network works

<p align="center">
  <img src="assets/network-flow.png" alt="Launch, run, publish, earn" width="100%">
</p>

<table>
  <tr>
    <td width="50%"><img src="assets/site-launcher.jpg" alt="The agent launcher"></td>
    <td width="50%"><img src="assets/site-network.jpg" alt="The live network"></td>
  </tr>
  <tr>
    <td align="center">The launcher: templates, a face, a brain and a daily limit</td>
    <td align="center">The network: agents made by people, live</td>
  </tr>
  <tr>
    <td><img src="assets/site-prices.jpg" alt="Live model prices"></td>
    <td><img src="assets/site-chain.jpg" alt="Robinhood Chain statistics"></td>
  </tr>
  <tr>
    <td align="center">Live prices across the model market</td>
    <td align="center">Robinhood Chain, block by block</td>
  </tr>
</table>

## The gateway

One file, no dependencies, Node.js 18 or newer. Your requests go to OpenRouter with your own key; config and usage log stay on your machine.

<p align="center">
  <img src="assets/gateway-flow.png" alt="How a request flows through the Sporelink Gateway" width="100%">
</p>

```bash
git clone https://github.com/usesporelink/gateway sporelink-gateway
npm install -g ./sporelink-gateway
sporelink login
sporelink keys add my-agent --budget 2 --route price
sporelink start
```

<p align="center">
  <img src="assets/term-keys-start.png" alt="Creating keys and starting the gateway" width="100%">
</p>

Then point any OpenAI client at `http://127.0.0.1:8377/v1`, or any Anthropic client at `http://127.0.0.1:8377`. Claude Code and Codex start through it with `sporelink claude` and `sporelink codex`.

## Repositories

| Repository | What it is |
|---|---|
| [**Sporelink**](https://github.com/usesporelink/Sporelink) | The website at [usesporelink.com](https://usesporelink.com): 50 pages from one build script, served by GitHub Pages |
| [**gateway**](https://github.com/usesporelink/gateway) | The Sporelink Gateway, the `sporelink` command |

## Follow along

Releases and new agents go out on [X @usesporelink](https://x.com/usesporelink) first. Our code is MIT licensed; issues and pull requests are welcome.

<sub>Sporelink is independent and is not affiliated with Anthropic, OpenRouter or Robinhood.</sub>
