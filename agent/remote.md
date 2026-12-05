# The phone remote

With the [agent remote](https://everleaf-app.xyz/agent) you can watch, chat with and steer Leafy from your phone. The agent runs on your computer; the remote only talks to it.

## Pairing

1. In Leafy, open **Remote**, set the relay to `https://everleaf-app.xyz` (or a relay you run yourself) and turn the link on. Your computer dials out; nothing opens on it.
2. Ask for a **pairing code**. Leafy shows the code and a QR code.
3. Scan the QR with your phone's camera: it opens everleaf-app.xyz/agent with the code filled in. Or open that page, sign in and type the code.
4. Check that the six digits on both screens match, then approve on the computer.

A pairing code is valid for five minutes. You can pair up to five computers per account and remove a phone or browser at any time.

## What a phone may do

Everything is off until you switch it on at the computer, one area at a time: chat, trading, launches, the vault, approvals. A phone can never change its own permissions.

## Sealed end to end

Your phone and your computer talk through the relay, but every message is encrypted between the two ends. The relay cannot read them and never stores them.

## Codes for big actions

Moving money, launching and other big actions from a phone need a six-digit code from your authenticator app, which can only be added at the computer. One code unlocks big actions for the window you chose; reloading the page asks again. Five wrong codes in a row lock code entry for five minutes. Limits set at the computer cannot be loosened from the remote.

## Phone first

The remote is made for your phone: add it to your home screen. On a computer, the agent page opens only after you turn on **Use on a computer** in the phone app, which asks for an authenticator code.

## If it will not pair

Check that the link is on in Leafy's Remote app and the relay is `https://everleaf-app.xyz`. A pairing code closes after five minutes; ask for a new one.
