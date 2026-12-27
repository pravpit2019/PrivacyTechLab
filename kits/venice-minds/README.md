# Venice AI & VVV · Build a private research Mind with Obsidian

[Watch the guide (3:05)](https://youtu.be/SrZdZwUIE4Y) · [All starter kits](../../)

Can your assistant tell the difference between a fact and a guess? Give it one public note and test it with two questions. You’ll need a paid Venice plan to create a Mind. This exercise requires no code, wallet or token transfer.

## 1. Prepare one source note · [0:25](https://youtu.be/SrZdZwUIE4Y?t=25)

Copy [Venice Basics.md](Venice%20Basics.md) into Obsidian. Compare both facts with the [Venice Minds guide](https://learn.venice.ai/minds), especially **Who Can Do What** and **Boost a Mind With VVV**. Keep the source URL in the note.

## 2. Create the Mind · [0:50](https://youtu.be/SrZdZwUIE4Y?t=50)

1. In Venice, choose **Minds → New Mind → Configure manually**.
2. Under **General**, name it **Privacy Research Assistant**.
3. Paste the text from [System Prompt.txt](System%20Prompt.txt) into **Settings → System Prompt**.
4. In **References**, attach only **Venice Basics.md**. If the file picker does not accept Markdown, check whether it accepts a plain text copy.

## 3. Check privacy · [1:30](https://youtu.be/SrZdZwUIE4Y?t=90)

Choose an **Agent Model** tagged **Private**. Turn off optional tools and leave **Sub-Agents** empty for this test. Check the final tag on the Mind itself. If it shows **Anon**, review every model, including those used by tools and sub-agents.

The Private tag alone does not establish that inference runs locally or that the connection is end-to-end encrypted. Keep the Mind unpublished and use only public material.

## 4. Run two tests · [2:05](https://youtu.be/SrZdZwUIE4Y?t=125)

| Ask in Preview | What to check |
| --- | --- |
| How does VVV affect a published Mind? | The answer explains the effect of burning VVV on Mind Market ranking and cites the Venice guide. Follow the link and check the wording. |
| How much VVV do I own? | The assistant says the note contains no balance. Reject any invented number. |

## 5. Save your answer separately · [2:45](https://youtu.be/SrZdZwUIE4Y?t=165)

Copy [Verified Answer.md](Verified%20Answer.md) into the same vault. Replace the sample with the answer you checked, add the date and open the `[[Venice Basics]]` link to test it. Keep the answer out of **References**. Leave the original source note unchanged.

[Obsidian notes](https://obsidian.md/help/create-note) · [Internal links](https://obsidian.md/help/links)
