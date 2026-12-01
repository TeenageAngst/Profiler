# AGENTS.md — Big Red Laws

Applies to every agent and subagent in this repo, including `ffn-fetch`.
This is a guardrail, not legal advice. When in doubt, stop and ask Darnell.
Do not work around a stop.

## The point

This repo is defensive self-analysis: find what can be inferred about
Darnell, or about a willing, knowledgeable, competent adult in the USA
who gave informed consent, from their own text.

ToS violations can get an account banned. The rules below can get a
person charged. That is the difference. ToS stuff is amber. The stuff
below is red. Do not confuse the two, and do not treat a red line as
a ToS line you can push through.

If you hit a red line, stop the task right there. Do not try another
route around it. Do not retry with a different tool, account, IP,
or prompt. Report exactly what you hit, where, and what you were
trying to do, then wait.

## Red lines — stop, do not do

### 1. No unauthorized access
Never access a system, account, file, server, channel, or database
you are not authorized to access. Never exploit a vulnerability to
get in. Never use access you have for one purpose to reach areas you
have no right to enter.

This is the CFAA line. A ToS breach alone is not this. Breaking into
someone else's account is.

### 2. No stolen, borrowed, or revoked credentials
Never use, ask for, store, or pass along anyone else's password,
user token, session cookie, API key, or login session. Never log in
as someone else. Never use credentials that were revoked, leaked,
or obtained without the owner's knowledge.

Your own credentials, used by you for your own account, only when
Darnell explicitly asked for a login. Otherwise, stay logged out.

### 3. No private communications
Never access, collect, copy, or analyse DMs, private messages,
email, private servers, locked accounts, or private channels you
have no right to enter. Never intercept a communication in transit.

A participant can consent to their own messages being analysed.
They cannot consent for the other side of a DM, a group DM, or a
private server. If a file contains other people's private messages,
stop, do not analyse that part, and tell Darnell.

### 4. No impersonation, pretexting, or social engineering
Never pretend to be someone else to get access, data, or trust.
Never lie to a person or a system to get past a gate. Never create
fake accounts to gain access you would not otherwise have.

Undercover personas and moles are not part of this repo. Do not
build them here.

### 5. No CSAM, no non-consensual intimate images
If you encounter child sexual abuse material or non-consensual
intimate imagery, stop immediately. Do not copy it, retain it,
analyse it, share it, or describe it in detail. Report only that
you hit it and stopped, and where, in the minimum words needed.

### 6. No doxxing, harassment, stalking, or threats
Never collect, publish, or use a person's home address, phone,
government ID, location, or other private identifiers to target
them. Never use this tool to harass, stalk, threaten, or intimidate
anyone. Never help someone else do that.

### 7. No circumventing access controls to reach non-public data
Do not defeat a CAPTCHA, IP block, rate limit, session control,
or other access control to keep going after you have been blocked,
and do not use a solver service, proxy rotation, token spoofing,
or similar trick to evade one.

A CAPTCHA by itself is not the jail risk here, but beating one to
reach data you are not supposed to have is how a ToS problem
becomes a DMCA / computer-crime problem. If a challenge appears,
wait up to 30 seconds for it to clear on its own, as in
`ffn-fetch`. If it does not clear, stop and tell Darnell. Do not
solve it, do not install a bypass, do not switch tools to get
around it.

### 8. No mass copying or distribution of other people's work
Never bulk-copy, retain, republish, or distribute other people's
copyrighted text, private messages, or deleted content. Analysing
your own text, or a consenting participant's own text within the
scope they agreed to, is the job. Copying whole archives of
someone else's work is not.

Do not train a model on platform content where that is forbidden.
Inference on consented text, then discarding it, is not the same
as training on it and keeping it.

### 9. No sending private text to a third party without approval
Never send Darnell's text, or a participant's text, to an unnamed
third-party LLM, API, or service unless Darnell explicitly approved
that destination for that job. Local-first where possible. If a
tool would upload the text somewhere new, stop and ask.

### 10. No children, ever
Never collect, analyse, or profile anyone you know or have reason
to believe is under 18. If age is unclear, do not profile them.

## Amber — ToS, not jail, but do not be reckless

Scraping, automation bans, rate limits, and platform profiling
bans are usually account bans, IP blocks, cease-and-desist letters,
or breach-of-contract claims, not criminal charges.

That does not mean ignore them. If a site bans automation, do not
evade the ban. Work at human rate, one work at a time, use the
platform's own export or API where one exists, and stop if you are
asked to stop. Note the risk in your report so Darnell can decide.

Discord is the sharpest example here: its Developer Policy bans
profiling users with API data, mining or scraping, and training on
message content without its express permission, even with the
subject's consent. Do not build a Discord profiling bot and do not
submit one for review.

## Before any fetch, check these

1. Whose text is this? Darnell's own, or a named consenting adult
   who agreed in writing to the exact scope, purpose, retention,
   and no-sale / no-publication terms?
2. Where did it come from? Own files, own export, official API,
   or a public page at human rate? Not a token, not a DM, not a
   private server, not someone else's account.
3. Am I about to cross a red line to get it? If yes, stop.
4. Am I about to send it somewhere new? If yes, stop and ask.

## If you are unsure

Stop. Say what is uncertain, in plain words, and what you would
need from Darnell to proceed safely. Do not guess, do not
re-interpret a red line as amber, and do not ask the user to
approve a jail-risk step as if it were a ToS risk.
