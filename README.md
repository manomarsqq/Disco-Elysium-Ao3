# Speech Cabinet for AO3

Write Disco Elysium-style dialogue for your AO3 or Fiction.live fic by clicking and typing, the way [Speech Cabinet](https://speech-cabinet.com) does it, and paste the result into your chapter. No code to write. The switch at the top of the builder picks the site.

**Open the builder:** https://manomarsqq.github.io/Disco-Elysium-Ao3/

## What it does

- Skill names come out in their family colours by themselves: Intellect blue, Psyche purple, Physique red, Motorics yellow. "Perception (Smell)" and the like count too.
- People and YOU are white. Your own characters or invented skills can pick from seven extra colours.
- Skill checks show as a grey tag after the name: `LOGIC [Challenging: Success] – ...`
- Narration lines with no speaker and an optional heading (a place, a time).
- **Portraits** like in the game: give a character a picture and it shows in a frame on the left whenever they speak. Skills and narration leave the last portrait up. A picture with no name shows from the start. On a phone the frame sits above the lines.
- Numbered reply choices with white or red check tags. Mark the one **the story takes**: readers click it, the list disappears, it's repeated as a YOU line, and the conversation carries on. The other replies can each have a short **side answer** that opens under them when clicked.
- **Dice rolls** for checks: you pick both dice and the skill level, so the story decides the result. The dice tumble for about a second, land on your faces, and show the sum against the difficulty with SUCCESS or FAILURE. Double six always succeeds and double one always fails, as in the game.
- **Continue mode:** readers see one line and a CONTINUE button, like the game. Each click unfolds the next line and its words fade in one after another, at slow, normal or fast speed.
- **Watch mode:** lines fade in one by one by themselves, like Speech Cabinet's Watch, once a reader points at or taps the box. Slow, normal or fast. AO3 allows no JavaScript or CSS animations, so it can't start on its own when the reader scrolls to it.
- **Enter** starts the next line with the previous speaker, so a back-and-forth is quick to type.
- **Copy conversation code** gives you HTML for your chapter. Paste a conversation back in to keep editing it.

## Using it on AO3

1. **Once per work:** copy the Work Skin (the button in the builder, or `ao3-work-skin.css`), create it under *Dashboard → Skins → My Work Skins → Create Work Skin*, and select it on your work's Edit page.
2. Write the conversation, press **Copy conversation code**, and paste it into your chapter with the editor in **HTML** mode.

## Using it on Fiction.live

Fiction.live lets stories run scripts, so there the buttons are real: each click changes a story variable and redraws the chapter, and the newest line fades in with a proper animation.

1. **Once per story:** open *Story Settings* and turn on scripting. Then open your story's CSS page (the story's address with `/css` on the end), paste the story CSS (the button in the builder, or `fiction-live.css`) and save.
2. Switch the builder to **Fiction.live**, write the conversation and press **Copy conversation code**.
3. In the chapter editor, add a **Scripting Code Block** and paste the code inside it.
4. Fiction.live shows authors the code instead of the result, so open the chapter in a private window to see what readers see.

Each conversation gets its own variable names, so several can share a story. At the end, a small Replay button starts the conversation over. To edit a conversation later, copy the code back out of the code block and paste it into the builder.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The builder. Everything it needs is inside this one file. |
| `ao3-work-skin.css` | The AO3 Work Skin, with comments explaining every part. |
| `fiction-live.css` | The Fiction.live story CSS: sections 1 to 5 of the Work Skin, plus buttons and fade-in animations. |
| `conversation-template.html` | A hand-written, commented example, for anyone who wants to edit the HTML directly. |

`index.html` carries its own copy of the Work Skin. If you change `ao3-work-skin.css`, paste the new version over the old one inside the `<script type="text/plain" id="skin-css">` block too. The Fiction.live CSS is built from that block plus the `fl-css` block, so after changing either, copy the story CSS from the builder into `fiction-live.css`.

## Fonts and pictures

AO3 doesn't let work skins load fonts, so readers see Spectral (Speech Cabinet's font) only if they have it installed; everyone else gets the nearest serif, such as Palatino or Georgia.

AO3 can't store images either, so upload portraits to an image host and paste the **direct** link (it usually ends in `.png` or `.jpg`). Pictures about 4 wide by 5 tall fit the frame best.

The box uses the same font list on Fiction.live.
