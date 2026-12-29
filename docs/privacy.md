# Privacy

English · [한국어](privacy.ko.md) · [Dember](../README.md)

Dember has no server and no account of its own. It collects no statistics.

## What it reads

- The session files that omp writes, on this Mac and on the servers you choose. It never changes them.
- The environment variables of running omp processes, on this Mac and on those servers. They can hold API keys. Dember looks only for the Orca tab of the session, and neither keeps nor sends anything else from them.
- Whether there is unfinished text in the input box of that tab, before it sends an answer there.
- The names of servers in your SSH config, Orca, NetBird and Tailscale. It connects only to those you choose.

## What it sends

| Where | What | When |
|---|---|---|
| Anthropic’s Claude Sonnet, through your omp login | The end of a finished reply, up to 6,000 characters, also from your servers. The model tells whether it is a question and prepares two answers. This counts towards your limits or your API bill | After every finished reply, and at the start for those that have come in meanwhile |
| The providers of your models, through omp | A request for how much of your limits is used | Every minute while the token page is open |
| The npm registry | The download of tokscale, by Bun, on this Mac and on servers that have Bun. tokscale only counts and submits nothing | When you open the token page, and every 10 minutes while it is open |
| LiteLLM (on GitHub), OpenRouter and models.dev | Requests for their price lists, by tokscale, on the same machines | The same |
| tokscale.ai | A request for your public profile there | The same, only if you have [set its address](guide.md#token-use) |
| The servers you choose, over SSH | The program that reads the sessions there, the name you gave the server, and your hidden words, so that hidden work never leaves it | While Dember runs |

The first of these cannot be switched off yet. You can keep some of your work out of it.

## What it keeps

Your settings and what the model said about your latest replies, on this Mac.

## Keep something out

Add a word under **Settings › Connections › Hidden Words**. Sessions with this word in their folder name or title are neither shown nor sent.
