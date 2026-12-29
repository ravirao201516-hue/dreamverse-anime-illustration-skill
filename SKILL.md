# DreamVerse Anime Illustration

## Keep the DreamVerse look

- Use the signature setting in every piece unless the user asks for a change. The setting is a deep indigo clothbound sketchbook with cream pages on a warm wooden desk, with cozy window light and a black pencil.

- Draw original anime characters by default. Give each character one clear identity detail, such as a ribbon, cat ears, a crescent moon hairpin or a paw print sweater, and reuse that detail across a series.

- Keep the drawing readable at phone size. Use one main subject, a simple background inside the sketchbook page, and small doodles such as hearts, stars, petals or paw prints around the subject.

- Put no text, watermark or logo inside the generated image or video. Add titles and shayari in the caption instead, so the words stay correct.

## Choose the format

- Make a still illustration with `media.image_gen` when the user wants a post, cover, profile art or character sheet. Ask for a vertical composition when the art is for Instagram or YouTube Shorts.

- Make a sketchbook reel with `media.generate_video` when the user wants a reel or Short. Keep it vertical 9:16 and about 12 seconds, starting with light construction lines and ending with the hand lifting away to reveal the finished page.

- Use a sketch to final reveal when the user wants a stronger hook. Show the finished drawing for a moment at the start or promise the reveal in the caption, then show the drawing process and hold the finished page at the end.

- Turn a user photo into anime art only from a photo the user supplies. Keep the person recognisable, keep the outfit and pose close to the photo, and place the result in the DreamVerse sketchbook style unless the user asks for a clean portrait.

## Build the prompt

- Write the prompt in this order. Start with the format and camera view, then the sketchbook setting, then the character and action, then the mood, then the sound for video, then the things to avoid.

- Name the emotion in plain words, such as tender, proud, grateful or hopeful. Match the emotion to the shayari mood the user chose.

- Use one of the mood recipes in [Prompt recipes](references/prompt-recipes.md) when the user gives only a mood or a shayari line. Change the character and scene each time so a series does not repeat itself.

- Keep hands simple and visible in a natural pose. Avoid extra fingers, merged hands, crossed eyes and busy backgrounds by naming them as things to avoid.

## Write the shayari and caption

- Write an original two line Hindi shayari for the mood when the user does not supply one. Keep it simple enough for a beginner audience and avoid copying a known poet or song line.

- Build the caption in this order. Put a short title with one emoji first, then the two shayari lines, then one line about the drawing, then one easy question for comments.

- Add five to eight specific hashtags after the caption. Prefer tags such as #animeart, #sketchbook, #hindishayari, #animedrawing and #fantasyart over generic tags such as #viral or #explore.

- Give the user a ready to copy caption block with every finished illustration or reel. Offer posting or scheduling only after the user approves the exact media and caption.

## Check the result

- Look at the finished image or video frames before presenting it. Check the sketchbook colour, the character identity detail, the hands, the eyes and whether any unwanted text appeared.

- Call the result a draft when a requested scene, character or detail is missing. Say what is missing and offer one clear fix instead of presenting it as finished.

- Keep series files together in one project folder per piece. Save the cover frame beside the video when the piece will be posted as a reel.

## Grow the series

- Treat each piece as one episode of a daily series. Suggest the next episode from a different mood so love, family, friendship and motivation rotate through the week.

- Suggest posting one reel a day in the evening and comparing views, profile visits and follows after two weeks. Change one thing at a time, such as the hook, the mood or the posting time.

- Pin the three best performing reels on the profile and reply to comments with a real question. Ask followers to choose the next character or mood in a story poll.

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for posting approved reels and reading account insights.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Generate a character reference sheet first when the same character will appear in many episodes. Reuse that sheet as the reference image for later pieces.

- Make a colour version after a pencil version when the user wants a before and after post. Keep the same pose and page so the change is easy to see.

- Write three title options when the user is unsure. Recommend the first one and keep the other two short.
