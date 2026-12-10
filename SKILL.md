# Documentary Video Prompts

## Shape the prompt

- Build every prompt from the same five parts in this order.

  - A one line premise that names the performer, the place, and the documentary framing.
  - Timed scenes such as 0 to 2 seconds, 2 to 8 seconds, and 8 to 10 seconds, with one clear action in each scene.
  - A cinematography part that names the camera behavior, the lighting, the skin detail, and the color treatment.
  - An audio part that lists only the environmental sounds you want and states that no one speaks.
  - A negative prompt that names everything to exclude, such as plastic skin, beauty filters, dialogue, singing, narration, subtitles, and watermarks.

## Keep it documentary real

- Write the performer as an ordinary person first, with relaxed shoulders, natural arm movement, and an unhurried pace, and let confidence appear only after the stage lights hit.

- Ask for visible pores, fine facial hairs, subtle skin imperfections, natural blinking, and small muscle movements, and forbid polished skin and exaggerated expressions.

- Keep every interaction unscripted in feel, with small smiles and brief nods instead of posed gestures.

- Keep the camera handheld and observational, with natural shake and continuous movement, and forbid music video framing and artificial slow motion.

## Keep a series continuous

- Carry the same performer across clips by naming identical facial identity, hairstyle, makeup, stage outfit, and body proportions in every prompt.

- Treat the same performer as the default for every prompt in this style, unless the user says otherwise, and resume from the latest snapshot without being asked.

- Never let the outfit change between clips, and state that rule in the prompt itself.

- Continue a series by passing the latest snapshot id as `resume_from_snapshot_id` to `media.generate_video`, so the next clip keeps the same performer and setting.

- Remember that one clip runs about 10 seconds, so time the scenes to fit, and make at most 6 videos per user message.

## Stage interactions one at a time

- Let only one person approach and interact with the performer at a time.

- Finish each interaction completely before the next person appears, with a clear interval between them.

- Never let several people approach at once, surround the performer, or touch the performer at the same time.

- Keep the performer walking forward through every interaction, responding with small smiles and nods without stopping.

## Handle reference images

- Pass a supplied image as a `kind: image` entry in the prompt, and state in the text entry exactly what it is a reference for.

- Treat an uploaded photo as a reference for the stage type only, such as the domed stadium, the long runway, the multi-tier seating, and the light stick ocean, unless the user says otherwise.

- Never take people, clothing, dance moves, or text and logos from a stage reference image.

## Generate and deliver

- Send the user request to `media.generate_video` verbatim as a single text entry, with image entries in the order the user gave them, and do not rewrite, expand, or summarize it.

- Present the finished clip with one markdown image line on its own line, using the sandbox URL built from the returned local path.

- Tell the user when a multi-scene request was squeezed into one 10 second clip, and offer to make each scene its own clip.

## Fix what came out wrong

- When the user flags a problem, such as a changed outfit, regenerate that clip with an explicit lock instruction added to the prompt.

- Resume from the snapshot whose outfit is correct, so the fix keeps the right clothing.

- Change only what the user flagged, and leave the rest of the prompt untouched.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Split a long sequence into timed 10 second clips, one per beat, and resume each from the previous snapshot to keep the series seamless.

- Offer to redo a single beat when one interaction comes out crowded or one detail is wrong, instead of regenerating the whole sequence.
