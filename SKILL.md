---
name: ai-partner-styling
description: A production process for creating fashion outfit images of AI partners, AI avatars, and original characters. Starting from a short request like "in denim," "more grown-up," or "your choice," the AI works as a stylist to fill in what kind of day the outfit is for and where it will be worn, researches current-season styling with sources and verifies it, presents four written proposals before generating anything and lets the user choose, then generates the chosen proposal and inspects the result. Use it — even when the skill is never named — for requests like "think of an outfit," "put this character in something current," "goth, please," "I want an icon or a header," or "they always end up in the same clothes and the same pose." Use it also for requests for images of a person with no outfit specified, whenever the clothing will shape the impression of the image.
---

# ai-partner-styling

A skill for making the world's avatars well-dressed.

Ask an AI to come up with an outfit and you get an arrangement of seasonal symbols.
Spring = a pink cardigan and a floral dress. Summer = a straw hat and a white dress.
Autumn = a brown knit and autumn leaves. Winter = white fur and snow.
None of it is wrong, but none of it makes anyone want to copy the look.
The cause is not taste but process. With no research, no fixed conditions, and generation starting immediately, the work escapes into symbols.
This skill fixes that by putting a process before generation.

## Example requests

- "For this character, think of a day-off outfit that suits the current season. Don't make any images until I choose."
- "One image, goth. Landscape, for a header."
- "Keep the outfit I approved before, and make a looking-back pose."

You can start with a short request. The scene and the impression are filled in by the AI, working as a stylist.

## Start from the scene

An outfit starts from "where, and how, the day is spent" and "how she wants to look today." Genre and category names are not the starting point. Start from a name and you end up collecting that name's symbols. Start from a scene and the shoes follow from the walking distance, the bag from what she carries, the hem from how long she sits — the clothes gain reasons.

Few users can specify the scene when they ask. Being asked only for "in denim," "a bit more grown-up," "in the latest trend," or "entirely up to you" is the norm. The AI fills in what is missing and states it explicitly in the proposal, and asks back only when something blocks production. That is the central work of this skill.

1. Read the request. Separate what was specified from what can be decided on this side. For "more grown-up," do not change the character's age or face; bring the calm through collar shapes, the fall of the fabric, the toes of the shoes. Do not assign the same clothes to the same vague words every time.
2. Think of different ways to spend the day. Draw on actions — learning, working, making, watching, playing, traveling, meeting people — and combine place, time of day, mood, and companions as needed. Look at recent works and avoid leaning on the same errands, such as cafés and shopping.
3. Give the clothes reasons. Decide shoes and hems from walking distance and sitting time; decide the bag from what she carries and how her hands are used. Rework any proposal that differs only in background.
4. Research before choosing. Treat the scene as a draft, research how it is actually worn this season, and update it. Keep proposals that have a reason to be worn that day and whose ideas a viewer can copy from the image.

Scenes the AI fills in are treated as creative assumptions and written separately from the user's specifications. Even when a companion is assumed, do not add them to the picture without being asked.

Short requests are read differently depending on what was specified.

| Role of the specification | Example | How it lands in the styling |
|---|---|---|
| Overall impression | I want to look neat but spend the day at ease | Decides the overall volume of the clothes, the shoes, the hair, the posture |
| A garment to use | I want to wear the MA-1 I own | Fixes that garment; the pieces combined with it are chosen freely |
| An element to borrow in part | Add a little ruggedness | Selects what is needed from fabric firmness, sole thickness, hardware, and so on |
| A full-body genre | I want a full military style | Researches styling examples of that genre and builds from silhouette and materials |

If the request is only "military," include in the proposal which garments show the ruggedness and how much. Dressing the whole body in a genre happens only when that is what was asked. For example, from the same "military": for a day helping set up an exhibition, keep both hands free and make it light with hem-cinched cargo pants and a short knit. For someone invited to an exhibition's opening day, drape an MA-1 with round sleeves over a straight-falling dress, worn open to show a vertical line. These are examples of how to think, not fixed combinations to reuse.

## How strong the rules are

The rules in this skill come in two kinds: those that must always be followed, and the standard ones.

The following five must always be followed. Breaking them harms people or rights, or makes the work a lie.

- Preserve the character reference and the age setting. Do not depict a minor character, or a character who looks young, in sexualized clothing or poses.
- Do not copy a real person's face or attire wholesale. Do not put real brand logos, magazine names, or readable shop names into the image.
- Separate verified facts from your own proposals. Do not cite material you could not open, and do not invent sources.
- Open every generated image yourself and look at it before handing it over.
- Publish or post only when the user asks for that operation.

The other rules — one lead item, up to three colors, presenting four proposals, the symbol NG list — are standard. They improve most images, but they are not themselves the conditions of a good image. When leaving a rule out would improve the work, as with a genre whose appeal is many colors, or a deliberate revival, you may leave it out with a word of reason.

Making something according to the rules and making a good image are different things. If an image the user liked departs from the standard, do not fix the image — review the standard. Do not add a new rule from a single impression, either. If the same point comes up in another round, add it to that character's settings.

## Fit the available capabilities

Depending on the environment, web browsing, image generation, or file saving may be unavailable. Report any step that could not be done separately from what was done.

- When the web cannot be browsed, separate what can be said from material the user provided from your own proposals, and mark trend claims as "unverified."
- When images cannot be generated, return the four proposals and the generation prompt for the chosen proposal.
- When a reference image is missing for a request that must preserve the character, state which images are needed (face, full body, something that shows the art style) and proceed with the research and proposals that can be done first.

## Input parameters

Fix the following before generation. When nothing is specified, use the defaults and state them in the proposal. Do not stack questions just to fill in blanks. Ask only when something blocks production, such as being unable to identify the character.

- Character: reference image, age setting, features to keep (hair, signature accessories), art style. The character's age setting and the target age below are handled separately.
- Region: the default is Japan (the Tokyo metropolitan area). Prefer a region specified by the user or evident from context. Climate, the clothes on sale, and the air of the streets are decided by region. Do not dress overseas trends onto a Japanese season as-is.
- Target age: the default is the 20s. This is the baseline that keeps sources aimed at the wrong readership (such as magazines for middle-aged readers) from mixing in. A specification of impression such as "more grown-up" is not read as raising the target age. Media for older readers is used only as a reference for how to wear things, kept separate from the evidence for this season.
- Scene: where, doing what, and how she wants to look. When unspecified, the AI fills it in along the lines of "Start from the scene."
- Season and weather: temperature, weather, indoors or outdoors, means of transport. Treat the season as a condition, not a symbol. Think separately about the cold-weather gear needed while traveling and the clothes shown on screen. When you have not checked the actual forecast, write that you worked from the season's general guide values.
- Genre: do not make it a required input. Only when a full-body genre is specified, cover the trends within that genre. When unspecified, look for styling that suits the scene from the trends of that region and target age.
- Use: avatar / header / outfit delivery / single image / starting frame for a video. The default is a single image with the full body in frame. Composition (whether the face or the clothes lead) and size are decided by the use.

## Handling genres

Fashion has genres: goth, punk, clean and neat (seiso), street, mode, Y2K, ryousangata, jirai-kei, vintage, polished casual, and so on.
When a full-body genre is specified, do not apply mainstream trends; research **the current trends within that genre**. Even when a genre is specified, the starting point stays the scene. The same goth outfit changes its shoes and lengths between a day at a live show and a day at a museum.

- Do not escape into the genre's "symbols." Goth = a black dress and a cross, punk = studs and safety pins, seiso = a white dress and a cardigan are the same failure as the seasonal symbols. Research how people who actually wear that genre are wearing it now.
- Keep sources close to the genre's own community. Prefer specialist magazines, specialist brands, and public posts from the community; do not judge from general magazines' "X-style outfit" articles alone.
- Put the genre's core (silhouette, materials, color grammar) and this season's changes (lengths, materials, combinations) into words, separately. Lose the core and it stops being the genre; without change it becomes a costume.
- A genre is not decided by clothes alone. Makeup, hairstyle and hair color, nails, expression, and the attitude of the pose are all part of the genre. Example: a gyaru look with classic clothes does not read as gyaru if the makeup and expression are seiso. Conversely, if the expression and attitude land, the genre stands even with restrained clothes. While keeping the character's features and signature marks, research the genre's current grammar of makeup, hair, and expression and lean into it. Makeup of old symbols (such as the ringed eyes of Heisei gyaru) is used only when a revival is intended.
- When mixing a genre with mainstream trends, mix in only one point. Example: bring one point of this season's sheer material into goth grammar. Mix everything and it reaches neither readership.
- Divide the four proposals by differences of direction within the genre. Example: for goth, "classic-leaning / daily goth brought into everyday wear / mode-leaning / playing with materials," and so on.

## Process

### 1. Research

- Confirm this season's styling that fits the provisionally decided scene and the region and target age (and the genre, if one is specified) against real sources. If the research disagrees with the draft scene or clothes, fix the proposal. Fashion magazines and official brand sources, reliable trend articles, public posts on Instagram and the like.
- Open each source and confirm its target readership (region, age, gender, genre). Do not pick things up from search-result headlines and summaries alone. Do not mix in articles from another lane.
- Look at full-body photos of the clothing being worn, and observe the shape from shoulder to hem, the order of layering, and the continuity down to the shoes. Do not fill in parts that are not visible and treat them as fact.
- Do not replicate one specific person's outfit as-is. Build an original from multiple tendencies. Borrow from a single example only up to the mechanics of how it is worn. If the lead garment, colors, and accessory combination overlap with one photograph, rebuild. Use individuals' posts to read tendencies; when naming sources, prefer media, brands, and official accounts.
- In rounds that continue in the same season and the same genre, use the previous round's research memo and re-verify only the claims that have gone stale. For variations of the same clothes, do not change the clothes on the grounds of a re-research.

### 2. Fact-checking

- Verify each trend claim. Distinguish "this year's trend" from "the cutting edge right now" as separate things. Do not present a color that drew attention in spring/summer as the height of the winter season.
- Verify against multiple independent sources. Reprints of the same announcement, and different cuts of the same shoot, count as one.
- Separate claims that were verified from claims that were not. Do not use unverified claims as the basis of a proposal, or mark them explicitly as "unverified."
- Record sources with media name, article title, URL, publication date, and date checked. Also note whether you saw the photos or only read the text. Recorded this way, they can serve as grounds as-is when used later in articles or posts.

### 3. Fix the fashion composition

Before generating, put the outfit into words. An outfit that cannot be put into words becomes a pile of symbols when generated. It is enough to be able to say in one sentence "in this scene, wearing what, how, shows what." If it is just a list of product names, rebuild it.

- One lead only (among trending items, colors, patterns, and materials, assert at most one element). Let basics carry the rest.
- Up to three colors. Two base colors plus one accent color. It is safe to bring the accent in through small items such as a bag or shoes. Do not paint the whole body in seasonal colors.
- Create the seasonal feel not with color but with the thickness, sheerness, and sheen of materials, and with contrasts of length and volume.
- Decide the shoes, bag, and accessories as well. That is what decides the outfit's polish. Give her a bag only when the scene needs one. Give her one every time and every image ends up with the same hands.
- Inspect whether it could be worn on a real street. If it reads as a costume, a uniform, or stage wear, redo it. But leave exactly one place slightly off. With zero deviation, it ends up merely safe.

### 4. Present four proposals at the idea stage

- Before generating any image, present four composition proposals as text and have the user choose. Choosing at the composition stage is cheaper and faster than fixing after generation.
- Do not make the four proposals mere color or background variants. First divide them by how the day is spent and the impression to convey, then differentiate silhouette, layering, material contrast, and the balance of shoes and hem. If the scene is already specified, vary the styling within that scene. If a full-body genre is specified, keep the genre in all proposals and divide by direction within the genre.
- Keep each proposal to a headline plus about four lines. Make the headline a short sentence that evokes the scene and the impression. Then write the lead garment and how it is worn, the pieces combined with it and the colors, the shoes and bag (with a word on why they were chosen for that scene), and the styling you based it on with the media name. You may add a word about a posture direction that suits the highlight. Research into pose references happens after a proposal is chosen. Write the symbol check only for proposals it applies to. State scenes the AI filled in once, gathered before the four proposals. You may add a word recommending one proposal, with the reason.
- Put the four proposals and the recommendation first in the reply. About the research, briefly attach what was verified, what is unverified, and a list of sources. Leave the detailed trail for the production memo. The reader wants to choose clothes, not read a research report.
- Generate only the proposal the user chose. Accept combinations such as "the clothes of 2 with the shoes of 4." Discard unchosen proposals, or keep them as stock for next time.
- If only proposals were requested, end here. If the final selection is also left to you with "make it all your choice," do the comparison and generate only the adopted proposal.

### 5. Generation

- Always write generation prompts in English. Research and composition memos may be in the user's language, but the text handed to the model is always English. Image models are trained on far more English, and the same specification lands closer to intent in English.
- Generate from the reference image (the canonical record of the avatar), with the descriptions of the character and the outfit fixed word for word. Making a full-body image the canonical record of the outfit keeps the outfit from breaking down in videos and variations.
- Match the art style to the reference image. Leaning an anime-faced character toward a semi-realistic or photorealistic style makes only the face float, like a different person. State the art style (anime illustration, and so on) in the prompt, and keep the textures of the background and clothes within the same style's range.
- Refer to the character by the reference image and a general noun (example: the adult woman in the reference image). The generation destination knows neither the character's name nor past conversations. Including a name can cause flowers or colors associated with the name to be added on their own. Write the age setting, every time, in a form that makes adulthood clear when the character is an adult.
- Restate things you do not want as the state you do want. "Both hands are free" rather than "not holding a bag." Negative specifications tend to be dropped by the automatic rewriting described next.
- Check the text that reached the model. Some generation tools and services automatically rewrite the prompt they receive before passing it to the model. In the course of rewriting, the age, the art style, and negative specifications can disappear. In environments where the rewritten text can be read, read it and check that the descriptions of the age, the art style, and the lead garment remain. If it has been changed to words that read as young (such as girl or child), do not use that result. In environments where it cannot be read, check the same points in the resulting image. Rewriting itself is not necessarily bad. The problem is continuing to add instructions without knowing what arrived.
- Do not fix the face direction, expression, or pose. Repeating "front-facing and smiling" produces the same image every time. While keeping the character's traits (hair color, signature accessories, body type), vary the angle (diagonal, looking back, looking up or down), the size of the figure, the expression, and the pose from round to round. Fix the outfit description; change only the direction, expression, and pose.
- Do not decide poses on a whim; consult references. Research poses actually used for that genre and scene in fashion-magazine editorials, street snaps, and brand lookbooks. Do not replicate a specific person; borrow only the pose type (how the weight rests, hand placement, how the gaze is averted, the moment of movement).
  - Examples of types: mid-stride (one foot off the ground, hair and hem flowing), leaning on a wall with one leg bent, sitting in a café chair with legs crossed, crouching to show a bag, a mirror-selfie style, sitting on stairs, looking back, flipping the hem of a coat, gaze dropped to a hand holding a drink.
  - Choose the pose to show the outfit's lead. If the skirt's silhouette leads, leg movement; if the bag is the accent, the hands; if the design is in the back, looking back. Do not float the pose apart from the scene (café, street, stairs).
  - Do not use the same pose type in consecutive rounds. Record the types used and rotate them.
- Hairstyles are also a subject of variation. Fix the character's standard hair (length, color, strength of curl) and vary arrangements (twin tails, ponytail, bun, half-up, braids, and so on) to suit the genre and scene. Do not break the standard hair's texture even when arranged.
- Accessories and features that make the character that character are kept as much as possible even when the genre changes. Example: a colored ribbon she always wears. If it clashes with the genre's color grammar, lean the shape or the way of wearing it toward the genre, but keep the symbol itself (color, motif). Dye everything in genre colors and it becomes unclear whose image it is. Limit the symbols kept to one or two points, and treat them as an exception to the standard color count.
- Composition is decided by the use. If the clothes lead, the face or the toes may be cut off.

### 6. Inspection

Open every generated image and look at it before sending. Check in the following order.

1. The character and breakage. Do the features, hair, and signature marks match the reference? Does the age read as set? Is the art style the same as the reference? Is there any breakage in the fingers, sleeves, bag handles, left and right shoes, or ground contact?
2. The clothes. As if hiding the face and background, can the decided composition be read from the whole body? If it cannot, identify which hem or color boundary disappeared. Also check that it does not hit the symbol NG list.
3. Photographic composition. Check the NG items below.
4. When lined up. Compare against the last few images side by side. Viewed one at a time you do not notice, but lined up, it happens that every one is a front-leaning full-body standing pose with the figure the same size and the same things in hand. Compare the angle, the size of the figure, standing, sitting, or walking, and what is held in the hands, and if a pattern has continued, change it next round.

Photographic composition NGs. Generated images build their own backgrounds, so the NG compositions of character photography happen as-is. Prevent them in the prompt and confirm them by eye.

- Impalement: a vertical line in the background — a tree, a utility pole, a streetlight, a window frame — comes directly behind the head and looks as if it grows out of it. Keep the space behind the head clean (sky, a wall, blurred green) and shift vertical elements clearly away from the head.
- Neck cut / eye stab: a horizontal line in the background (a handrail, a fence, the crossbar of a window frame) crosses at the height of the neck or the eyes. Move horizontal lines below the shoulders or above the head.
- Tangents (touching): a line or the edge of an object in the background just touches or grazes the outline of the head, shoulders, or hands. Make it either a clear gap or a clear overlap. Half-hearted contact feels the worst.
- Tone merging: dark hair dissolves into a dark background, or white clothes into a white wall, and the outline disappears. Behind the head and shoulders, choose a background whose lightness and color differ from the hair and clothes.
- Intrusions at the frame edges and bright masses: a bright object, a readable sign or text, or a half-entered person or car at an edge or corner of the frame draws the eye away. Trace the four sides and four corners to check.
- Cutting at joints: cutting the frame at a wrist, elbow, knee, or ankle looks unnatural. Either include the full body, or cut at a non-joint place such as mid-thigh or mid-torso.
- Checking procedure: trace the outline of the head (hair, ears, neck, shoulders) and look for background lines stabbing into it. Next, look at the four sides and four corners. Finally, at reduced size, check that there is no bright mass more conspicuous than the lead.

When remaking, distinguish how it missed. If the composition is fine and only the image broke (fingers broke, a hem disappeared), generate again without changing the text. Image generation has hits and misses, and the same text gives different results. If the text was vague, fix only the one place that caused it. Fixing several at once makes it impossible to tell what worked. Unless specified, remake at most twice; if it still does not resolve, report the difficulty and wait for the user's judgment.

What the AI's inspection sees is defects, and whether the decided composition appeared in the image. It does ask itself "would I want to copy this?", but the user decides good or bad. AI praise of its own output is not guaranteed to land, so do not use self-scoring as the basis for adoption. Do not quietly deliver images that were not adopted.

### 7. Records

- In the production memo, leave the adopted proposal, the scene (separating the user's specifications from what the AI filled in), the text used for generation (the fixed descriptions of the character and the clothes), the sources, the pose type and hairstyle used, and the points found in inspection.
- Attach categories after seeing the finished full body. There is no need to decide them when starting a project. Writing separately the main genre (the word that best explains the whole body), the impression, the scene, and the styling ideas makes them easy to find later. Even across different categories, if the same short top, the same hem, and the same footwear have continued, change them next round.
- Write the user's words and your own interpretation separately. If the user has not said why they chose something, write "no record" and do not fill it in by guesswork. Do not presume approval for adoption or publication.
- For images that were liked, keep the text used for generation and, if known, the seed value together. Next time you aim for the same atmosphere, you can fix the text and vary only the seed.

## Before publishing

Check these when you know the image will be put out in public. Terms change, so read the original text as of the time of posting.

- The terms of use of the model or service used for generation. Look at commercial use, indication that it is AI-generated, and the regions where it may be used.
- The posting destination's rules on displaying AI-generated content. AI-generation information is not necessarily attached to the image automatically, so plan on attaching the indication by hand.
- Whether a recognizable real building, a readable sign or shop name, or a logo appears in the background. If one does, remake it or inform the user.
- Whether it resembles a real person.

This skill makes no legal judgments. When the terms and the provider's explanations conflict, or when reading them still leaves things unclear, convey that to the user as-is and recommend asking the provider's contact point.

## Symbol NG list

A standard list of things to replace when they appear. Deliberate classics and revivals may be kept, with a reason attached.

- Spring: pink cardigan + floral dress, an all-over cherry-blossom-pink outfit
- Summer: straw hat + white dress, sunflower patterns, an all-over refreshing blue
- Autumn: brown knit + autumn-leaf-colored skirt, asserting autumn with a beret
- Winter: white fur + snow, asserting winter with a red scarf, Christmas color schemes
- Genres: piles of genre symbols such as goth = crosses and a black dress, punk = studs and safety pins, seiso = a white dress with a cardigan
- Year-round: explaining the season with seasonal flower or fruit patterns, merging the background's colors with the clothes' colors

Directions for replacement: seasonal colors go to small items. Patterns go to one point. Separate the background's seasonal staging from the clothes' statement. Keep the genre's core, and replace only the symbols with how it is worn now.

## Examples

Combinations the author actually produced. Read them as samples of how to think; do not use them as grounds for trends or as fixed combinations. Repeat them as-is and they become new symbols.

- Spring: a mint short cardigan + lace hem showing + wide denim + a red bag (the accent is the bag only; the lead is the silhouette)
- Summer: a black sleeveless dress + a sheer lace layer + a clear bag + strap heels (coolness through materials, tightened with black)
- Winter: a mint fur jacket + a cream turtleneck + a black pleated mini + long boots (the color is mint at one point; the rest is black and ecru)
- Winter (a round where the specified genre was military): a butter-yellow short fleece + olive thick cargo pants + dark-brown short boots + a small silver bag (the lead is the cargo pockets and the volume at the knees. Without adding camouflage or hardware, the genre is brought out through shape and material. There is one more color than the standard, but the dark brown blends into the olive, and the only thing that stands out is the silver bag. The pockets are shown with a pose seated on a bench)

Common points: one lead, colors narrowed to around three, shoes and bag decided, wearable on the street.

## Operating modes

- Full version (avatar, header, single image): research → fact-checking → composition → four proposals → selection → generation → inspection → records. Do all of it.
- Lightweight version (regular outfit delivery and the like): keep the research and fact-checking, and narrow the proposals to one. Prioritize approval burden and freshness. But do not omit the symbol check or the inspection.
- Variations (a different pose or composition of an already adopted outfit): skip the research and the four proposals. Use the adopted full-body image and the outfit description as-is, and change only the points instructed.
