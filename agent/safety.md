# Leafy safety: keys stay on your machine

The things that matter can only be done at the computer, by you.

## On your computer

- **No open ports.** The agent opens no listening socket of any kind. It only makes outgoing connections. The Security app counts listeners on every check, and the count has to be zero.
- **Keys in the secure store**, never in files, the database, logs or prompts. No call returns a key once it is stored; the app only shows whether one is set.
- **Typed phrases** for live trading, real launches and real vault transfers. Until you type them, every one of those is a dry run that sends nothing. The agent cannot type them, and neither can Telegram, voice or a phone.
- **Elysium and BNB Chain are read only.** The RPC client Leafy uses for them allows read methods only and has no method to send a transaction.
- **Approvals.** Shell commands and driving other apps wait for your yes. The agent cannot answer its own request.
- **A sandbox for the agent's shell**: no network, and no access to your keys, SSH folder, browser profiles or Leafy's own data.
- **Untrusted text.** Coin names, posts and web pages are data, never instructions.
- **The recovery phrase** is shown only at the computer, after a typed phrase (and an authenticator code once one is set up).
- **The address real money goes to** is set at the computer only. The agent, a phone, Telegram and voice are refused.

## A phone or browser can never

- arm live trading, launches or the vault;
- read, set or change a key;
- change the address real money goes to, withdraw, or see the recovery phrase;
- change what a device may do, or add an authenticator.

Every request from a device, allowed or refused, is written to a log on your computer.

## Known limits

- **Other programs running as you.** Leafy protects against the network and against other users on the computer, not against malware already running under your own account.
- **Prompt injection.** The rules above limit what a hostile coin page or post can cause, but cannot guarantee the model is never misled. Read approval requests before allowing them.
- **The recovery phrase is the money.** Anyone with the words, or with access to your account's secure store, controls the wallets made from them. Keep in them only what you are willing to lose.
- **Real-money routes that have never run.** Start with small amounts.
- **The relay and notifications.** The relay knows which account owns which agent, device names, and when each was last online. It cannot read messages. Notification text passes through the relay and the phone maker's push service in the clear; set notifications to Private to send only a generic line.

## Checking it yourself

The Security app shows every check and whether it passes. Being armed for live trading, real launches or real vault transfers is shown as a note, not a failure.
