<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../brand/leafy-lockup-on-dark.svg">
    <img src="../brand/leafy-lockup-on-light.svg" alt="Leafy" width="300">
  </picture>
</p>

# Leafy, the desktop agent

Leafy is an AI trading agent that runs on your own computer. It watches coins as they trade, trades paper money by rules you set, remembers every trade, and shows you its work. It also holds the keys for your Leaf Vault. The Everleaf site is its remote.

> **Paper money first.** Leafy trades paper money until you arm live trading with a typed phrase at the computer. On Elysium and BNB Chain it is paper only: live trading there is not built. On Solana the paper results so far are losses, and live trading has never been run. Nothing here is financial advice.

- [Safety: keys stay on your machine](safety.md)
- [RPC failover](rpc-failover.md)
- [Vault Mover](vault-mover.md) (beta)
- [The phone remote](remote.md)

## What it is

Two parts that run on your own machine:

- **The agent**, a background process. It shows the market on fifteen chains through the relay at everleaf-app.xyz. For its rule-based trader it reads two chains itself: every Pump.fun trade on Solana, or every new coin on the BNB Chain launchpads (Four.meme and Flap) through public nodes. It scores coins, runs the trader, keeps the memory, and talks to you by chat, voice, Telegram and your phone.
- **The desktop**, a window onto the agent, laid out as a small operating system: every tool is an app in a window, and the orb at the bottom is the agent itself.

The agent opens no network ports: it only makes outgoing connections. Keys stay in your system's secure store.

## What you get

| | |
| --- | --- |
| **Feed** | Trending coins, launchpad lanes (new, near migration, migrated), a page per coin with its top holders, and search, a few seconds behind the chain. One dropdown switches to any of the fifteen chains. |
| **Paper trading on the relay chains** | On Elysium, HyperEVM, Base, Ethereum, Robinhood Chain, Arbitrum, Avalanche, Arc and Stable you place paper trades in paper dollars, priced from relay data. Monad, X Layer, MegaETH and Tron have coin pages and search only. |
| **Two chains read directly** | BNB Chain (Four.meme, Flap) and Solana (Pump.fun), trade by trade, with a score and the flags that count against each coin. Each keeps its own paper account, in BNB or SOL. |
| **A rule-based trader** | On BNB Chain or Solana, not yet on Elysium. Fourteen strategies, a hard stop, fee checks, and no entries while the feed runs behind the chain. |
| **Sim Lab** | Record the live feed to a tape, then race every strategy on it. The same tape, seed and settings always give the same result. |
| **Memory and Brain** | Every closed trade is filed with its reasons, and drawn as a map you can walk. |
| **Chat, voice, Telegram** | Talk to the agent. Risky actions wait for your approval. |
| **Launch** | Launch on Pump.fun (Solana), a dry run until you arm it. Launching on the Everleaf contracts happens on the site, not from Leafy. |
| **Phone remote** | Reach your agent from a phone through [everleaf-app.xyz/agent](https://everleaf-app.xyz/agent), end-to-end encrypted. |
| **Leaf Vault and Vault Mover** | Holds your vault's leaf keys, and moves funds off exposed wallets into a vault once vaults are live. |

## Install

| Your computer | Status |
| --- | --- |
| Mac, Apple silicon or Intel | Download from [everleaf-app.xyz](https://everleaf-app.xyz/docs/mac-app#install). macOS 13 Ventura or newer. |
| Windows 10/11, x64 | Installer and zip are built; not run on a real Windows machine yet and not published yet. |
| Linux, x64 | AppImage and .deb are built; not run on a real Linux machine yet and not published yet. |

The download carries its own runtime: no Node.js and no terminal needed. There are no automatic updates yet; to update, download again and replace the app. Your data stays where it is.

- **Mac:** open the download and drag **Leafy** into **Applications**. The first time, right-click it and choose **Open**: the app has a local signature only and is not notarized by Apple yet. If macOS says the app "is damaged and can't be opened", run `xattr -dr com.apple.quarantine` on the app in Terminal, then open it again.
- **Windows:** the installer is not signed yet, so SmartScreen asks once (**More info**, then **Run anyway**).
- **Linux:** make the AppImage executable and run it, or install the .deb. Keys go to the desktop keyring; without one, Leafy keeps them in a file sealed with a passphrase it asks for at start.

## What you need

- An API key for one of the supported model providers (OpenRouter, for example), for chat and for explaining its picks. The Feed, the paper trader and the Sim Lab run without one.
- An internet connection. Your own Solana RPC is strongly advised if the trader works on Solana: the public one runs seconds to a minute behind, and the trader refuses to buy while the feed is more than 4 seconds late.

Everything else is optional: your own Elysium or BNB Chain RPC, a market data key, an X key, a Telegram bot token, a voice key.

## The first hour

1. The **Feed** opens with trending coins, the launchpad lanes and a page per coin.
2. Paper trade in **Positions**, and read every decision with its reason in the **Recorder**.
3. Ask the agent what it is doing: "why did you skip that one?" You can change a rule the same way.
4. Open the **Sim Lab**, record the live feed to a tape and race the strategies on it.
5. Open **Remote**, turn the link on, and pair your phone. See [The phone remote](remote.md).

## Your data

Everything lives on your computer: `~/Library/Application Support/Everleaf` on a Mac, `%APPDATA%\Everleaf` on Windows, `~/.local/share/everleaf` on Linux. Keys live only in the system's secure store: the macOS Keychain, Windows DPAPI or the Linux keyring.

## Not done yet

- **No Elysium trading engine.** The trader does not run on Elysium, and only paper-trades BNB Chain. This is a trader gap, not a contracts gap.
- **No strategy has shown a repeatable edge.** Paper results on Solana are losses. There are no BNB Chain paper results yet.
- **Live trading has never been run.** Real swaps, real launches, vault transfers and fee claims have only been tested against stand-ins. Each carries a "never used with real money" flag until its first real success on your machine.
- **Vault Mover sends nothing by default**: vault sending is switched off in this release until it has been run with real money; the factory itself is deployed.
- **Windows and Linux** builds have not been run on real machines yet.
- **Not notarized** by Apple, and no automatic updates.
- Voice input (listening) is macOS-only for now; speaking works everywhere.
