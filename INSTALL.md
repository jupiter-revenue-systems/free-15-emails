# How to install the fifteen-emails skill

A skill is a folder of instructions Claude keeps on hand and uses when the job comes up. You add it once.

The skill is the folder `skill/fifteen-emails/`. Inside it is one file, `SKILL.md`.

Menus in Claude change from time to time. If a name below doesn't match what you see, look for the word **Skills** in Settings.

## Claude.ai (web and desktop app)

1. On your computer, zip the `fifteen-emails` folder so you have `fifteen-emails.zip`. The zip should hold the folder with `SKILL.md` inside it.
2. In Claude, open **Settings**.
3. Open **Capabilities** and find **Skills**.
4. Choose **Upload skill** and pick `fifteen-emails.zip`.
5. Make sure the skill is switched on.
6. Open a new chat and type: `Use the fifteen-emails skill.`

If you don't see Skills in your settings, your plan may not include them yet. Use the paste method at the bottom.

## Claude Cowork

1. Zip the `fifteen-emails` folder the same way.
2. Open **Settings**, then find **Skills**.
3. Upload `fifteen-emails.zip` and switch it on.
4. Start a new task and type: `Use the fifteen-emails skill.`

## Claude Code

Skills live in a folder called `.claude/skills` in your home folder. Copy the skill there.

On Mac or Linux, open Terminal in the folder where you unzipped this download and run:

```
mkdir -p ~/.claude/skills
cp -R skill/fifteen-emails ~/.claude/skills/
```

Then start Claude Code and type:

```
Use the fifteen-emails skill.
```

To use it in one project only, copy the folder into `.claude/skills/` inside that project.

## The paste method (works anywhere, including ChatGPT)

1. Open `skill/fifteen-emails/SKILL.md` in any text editor.
2. Copy everything in it.
3. Paste it as the first message in a new chat.
4. Add your offer, your link and your writing samples.

You get the same 15 emails. The only difference is you paste the file each time.

## Check it worked

Ask: `What does the fifteen-emails skill do?` Claude should describe a 15 email follow-up sequence and ask about your offer.
