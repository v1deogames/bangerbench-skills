# BangerBench song score

A skill that lets an AI agent score a song with [BangerBench](https://bangerbench.com): a Viral Score out of 100,
checks on the sound, sung words, hook, lyrics and rhythm, and up to three fixes. The score is feedback, not a
forecast.

Version 1.0.0. This repository is built by a script. Changes made here by hand are replaced.

## Install

Claude Code:

```sh
claude plugin install bangerbench --marketplace v1deogames/bangerbench-skills
```

GitHub Copilot CLI:

```sh
copilot plugin install v1deogames/bangerbench-skills
```

Hermes:

```sh
hermes skills install v1deogames/bangerbench-skills/bangerbench-score-song
```

Other agents:

```sh
npx skills add v1deogames/bangerbench-skills
```

To update, run your tool's update command. Claude Code does not update plugins by itself unless you turn that on.

## You need a key

The skill uses `BANGERBENCH_API_KEY`. It can create a free key if you agree. A free key scores 3 songs a day, within
limits shared by all free keys. The key is sent only to `api.bangerbench.com` or `bangerbench.com/mcp`.

## What is sent

The song link and any lyrics go to BangerBench. It fetches the file once and analyzes the first 100 seconds. Lyrics
go to AI model providers for checking; if the scoring engine is unavailable, the audio does too. With a free key, the
API does not save your song, link, lyrics or score after it has answered. See the
[privacy page](https://bangerbench.com/privacy) and [terms](https://bangerbench.com/terms).

Only send songs you have the right to share.

## Try asking

- "Score this song and tell me the three things to fix: <Drive link>"
- "Compare these two takes and tell me which one to keep."
- "Did the singer sing my lyrics? Here are the song and the words."

## Help

Email contact@bangerbench.com.

## Licence

MIT-0 covers the text of the skill and the manifests. It does not cover the BangerBench name, the icon or the
service.
