# Faceless long video: a free Claude skill

A set of instructions that makes Claude plan **one faceless long YouTube video** (8 to 12 minutes) with you, step by step: a topic picked from data, a script with sources, footage you are allowed to use, and a checklist before you publish.

Made by [Ask Max](https://www.youtube.com/@AskMaxTV). Free to use, change and share.

- Video where I build a video with this recipe: https://youtu.be/0c8h1Pziiu0
- Page with a copy button and the full text: https://claude.ai/artifact/3Uz5YtwFbE6Yo2p3tXp5kg

## What Claude does with it

| Step | What happens |
|---|---|
| 1. The idea | Looks for topics where small channels already got big long videos in the last 3 months. It never guesses. No data tool? There is a free way with plain YouTube search. |
| 2. The script | Reads real sources first, keeps a table of every number with its link, then writes 1,300 to 1,600 words with a six-part recipe. |
| 3. Voice and pictures | Only footage you may use, with a credits list from the first download. |
| 4. The edit | A new picture every 4 to 6 seconds, every spoken number on screen, 8 minutes or more without padding. |
| 5. Upload | Title, thumbnail, description with sources and credits, private first. |

Claude stops after each step and waits for your OK.

## Get it

**With the file**

1. Download [`faceless-long-video.skill`](https://github.com/miraskoda/video_skills/raw/main/faceless-long-video.skill).
2. In Claude, open your skills, choose to add one, and upload the file.
3. If Claude asks for a ZIP file, rename the file to `faceless-long-video.zip`. It is a ZIP file with a different ending.

The menu for skills has moved a few times. The current steps are in Anthropic's help article [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude). Skills need "Code execution and file creation" to be turned on.

**Without a file**

1. Open the [page](https://claude.ai/artifact/3Uz5YtwFbE6Yo2p3tXp5kg) and press **Copy the skill**.
2. Paste the text into Claude and add: `Save this as a skill called faceless-long-video.`

**No skills in your Claude?** Paste the text at the start of a chat and ask Claude to follow it. That works for one conversation.

## Use it

Start a new chat and write, with your own niche:

```
Use the faceless-long-video skill. My niche is deep-sea animals.
```

Claude first asks for your niche, your language and the tools you have. Then it goes through the five steps.

## What is inside

```
faceless-long-video/
├── SKILL.md                  the five steps
└── references/
    ├── recipe.md             the six-part script recipe
    └── checklist.md          checks before you publish
```

A `.skill` file is a ZIP file. You can open it and read or change every line.

## Honest notes

- It does not promise views or money. It says what similar videos did, and that most videos do less.
- It does not invent numbers. Every number in the script needs a source link.
- It only works with footage you are allowed to use, and it keeps the credits.
- YouTube's rules change. Check the current rules on reused content and altered content yourself before you publish.
- One video at a time. Look at the real numbers after 30 days before you make the next ten.

## Questions

Ask in the comments under the [video](https://youtu.be/0c8h1Pziiu0).
