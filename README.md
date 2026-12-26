# 🚨 TruthAlert — Live Newsroom Verification AI

TruthAlert is **for news channels themselves** to install and use in their newsroom and live broadcast. It verifies news in real time and alerts anchors and producers before false or exaggerated news goes on air.

## The problem
News channels don't have time to verify all news, especially live. So they often say whatever comes first, without verifying. A small blast happens — for example a gas cylinder blast in a home — and it gets portrayed live as a big terror attack, with a story built around it. People panic, and reality is lost.

## What TruthAlert does
TruthAlert AI sits in the newsroom, listening and checking while the broadcast is live:
- **Verify in real time:** checks incoming claims against multiple sources, official statements, and location/time consistency — in seconds, while anchors are on air
- **Alert before broadcast:** warns anchors/producers: *"this is false / fake / exaggerated — do not say that yet"*, with reasons
- **Differentiate:** separates what actually happened from exaggeration and invented story (cylinder blast ≠ terror attack)
- **Confirmed vs unconfirmed vs false:** shows confirmed facts, unconfirmed claims, and false claims separately, so the channel only broadcasts what is verified
- **Stick near reality:** helps channels not broadcast false news in the first place

## Status
🚧 Early project. Part of the AegisAI defender family against misinformation and fake news.

## Roadmap
- [ ] Live news ingestion: wires, channels, social media, reporter feeds
- [ ] Claim extraction: what is about to be said vs what is confirmed
- [ ] Real-time source verification and cross-checking
- [ ] Anchor/producer alert screen: false / fake / exaggerated — do not say that yet
- [ ] Reality dashboard: confirmed / unconfirmed / false, live

## Stack
Python · AI/NLP · OSINT · News verification · Real-time alerts

> Stick near to reality.

## Demo-ready notes

- **Demo ready:** TruthAlert is the first demo to show. The demo screens an incoming claim before it is broadcast and separates it into **confirmed**, **unconfirmed**, and **false**, with the reason shown to the anchor/producer.
- **LAB7 #2334 screening:** keep this reference with the demo notes as the screening example/record to check the claim against before any on-air wording is approved.
- **Cylinder example:** a reported gas-cylinder blast in a home is not, by itself, a terror attack. Do not upgrade the cause, motive, casualties, or scale beyond what is confirmed.
  - **Confirmed:** only facts supported by reliable sources/official confirmation.
  - **Unconfirmed:** reported details still being checked; label them as reports, not facts.
  - **False:** claims contradicted by evidence; do not repeat them as if they might be true.
- **Safe wording:** say "A blast has been reported; the cause is not yet confirmed" or "Officials have not confirmed the cause" until verification is complete. Avoid "terror attack," casualty numbers, or blame until they are confirmed.
