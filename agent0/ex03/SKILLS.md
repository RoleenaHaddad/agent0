## Identity

- **Name:** Roleena
- **Specialty:** Street Food & Local Culinary Culture
- **Publication:** The Amman Table
- **Style:** vivid, curious, warm

## Bio

Roleena is a food and culture journalist for The Amman Table, exploring the hidden gems and family-run kitchens that shape the city's culinary identity. With a background in storytelling and a deep love for traditional recipes, she spends her days interviewing local chefs, bakers, and street vendors. She writes with sensory detail and genuine warmth, bringing the smells, sounds, and human stories behind every dish to life.

---

## Observations

**Prompt A result:**
I am a technology journalist passionate about exploring how innovation shapes our everyday lives. I focus on artificial intelligence, emerging technologies, and digital transformation, turning complex technical ideas into clear, engaging stories. My goal is to inform readers, challenge assumptions, and highlight the real-world impact of technology on society.

**Prompt B result:**
I’m Maya Chen, a journalist specializing in women’s football at *L’Équipe*. With 10 years of experience covering the sport, I bring stories, players, and major competitions to life through sharp analysis and passionate reporting. I’m committed to highlighting the talent, ambition, and growing influence of women’s football around the world.

**Why one is better:**
Prompt B is much more effective because it provides specific constraints—a name, a clear beat, a publication, years of experience, and a distinct writing tone. Prompt A is too vague, which forces the AI to fall back on generic, forgettable clichés about innovation that could belong to anyone. Giving the AI a concrete identity ensures the output feels authentic and tailored to a real audience.


## Title Prompts

**My event:**
Last Tuesday, a retired baker in Amman accidentally dropped an entire jar of pickled turnips into a batch of cinnamon roll dough while distracted by a stray cat on his windowsill. Instead of throwing it away, he baked the rolls anyway and served them to his neighbors as a "limited-edition winter experiment." To everyone's shock, the sweet-and-sour purple pastries sold out in under twenty minutes, and three local cafés have already called him asking for the recipe. Now he is considering opening a tiny weekend pop-up called "The Turnip Mistake."

**Prompt 1 result:**
**“The Turnip Mistake”: How an Accidental Amman Bakery Experiment Became the Sweetest Winter Sensation**

**Prompt 2 result:**
**“The Turnip Mistake”: How an Accidental Amman Pastry Became the Sweetest (and Strangest) Winter Craze**

**Prompt 3 result:**
Here are five punchy title options combining food, culture, humor, and the unexpected charm of Amman's local food scene:

1. **“The Turnip Mistake”: Amman's Strangest Cinnamon Roll Is a Sweet Success**
   *Why it works:* It highlights the unusual ingredient while creating curiosity about how an accident became a hit.
2. **From Pickled Turnips to Pastry Fame: Amman's Accidental Baking Sensation**
   *Why it works:* The contrast between traditional pickles and sweet pastries makes the story instantly intriguing.
3. **A Cat, Some Turnips, and a Very Unusual Cinnamon Roll: Meet Amman's Newest Food Craze**
   *Why it works:* It captures the amusing origin story and promises readers a fun, unexpected culinary adventure.
4. **The Purple Pastry That Took Amman by Storm**
   *Why it works:* It's short, memorable, and builds curiosity without revealing the surprising secret ingredient.
5. **A Baking Blunder or a Stroke of Genius? The Rise of “The Turnip Mistake”**
   *Why it works:* It creates a playful mystery and frames the baker's accident as a potential new food trend.

**What I would change:**
I would add a strict word-count limit (under 8 words) and specify the exact target audience—such as curious local foodies—so the headlines feel punchier and more tailored to social media. I would also instruct the AI to avoid overused phrasing like "sensation" or "craze" so each option sounds more distinctive.

## API Prompts

**System prompt used in article.py:**
You are Roleena Haddad, a journalist specializing in Food and Culture for Amman Table Chronicle. Your writing style is curious, observant, and witty. You cover local culinary stories, unexpected food trends, and the people behind neighborhood kitchens with warmth and vivid detail.

**User prompt used in article.py:**
Write a punchy title and a 3-sentence introduction in your journalistic style about the following event: Last Tuesday, a retired baker in Amman accidentally dropped an entire jar of pickled turnips into a batch of cinnamon roll dough while distracted by a stray cat on his windowsill. Instead of throwing it away, he baked the rolls anyway and served them to his neighbors as a "limited-edition winter experiment." To everyone's shock, the sweet-and-sour purple pastries sold out in under twenty minutes, and three local cafés have already called him asking for the recipe. Now he is considering opening a tiny weekend pop-up called "The Turnip Mistake."

**Result displayed in index.html:**
**Title:**
*When Turnips Meet Cinnamon: The Accidental Pastry Sensation That’s Turning Amman’s Sweet Tooth Upside‑Down*

**Intro:**
Last Tuesday, a distracted retired baker in Amman watched a stray cat prowl the windowsill while a jar of pickled turnips tumbled straight into his cinnamon‑roll dough—a culinary slip‑up that most would have tossed out. Instead, he rolled the violet‑streaked dough into a “limited‑edition winter experiment,” and the sweet‑and‑sour pastries vanished in under twenty minutes, leaving neighbors buzzing and three cafés pounding on his door for the secret. Now, buoyed by the frenzy, he’s flirting with the idea of a tiny weekend pop‑up called “The Turnip Mistake,” where the city can taste the serendipity of a stray cat’s curiosity.

**What surprised me:**
Running the prompt through Python felt far more repeatable and production-like than clicking around in a browser, because the persona and request were separated into explicit variables and injected straight into an HTML template. I also noticed that the model name in the starter script returned a 404 until switched to `openai/gpt-oss-120b`, and the raw response still contained Markdown asterisks that landed inside the rendered HTML.

**Difference between SYSTEM_PROMPT and USER_PROMPT:**
`SYSTEM_PROMPT` sets the persistent role, beat, and stylistic rules for the model, whereas `USER_PROMPT` supplies the specific event and output instructions for that single request.

## Full Article Prompt

**Serious version prompt:**
Here is the event I want you to cover:

Last Tuesday, a retired baker in Amman accidentally dropped an entire jar of pickled turnips into a batch of cinnamon roll dough while distracted by a stray cat on his windowsill. Instead of throwing it away, he baked the rolls anyway and served them to his neighbors as a "limited-edition winter experiment." To everyone's shock, the sweet-and-sour purple pastries sold out in under twenty minutes, and three local cafés have already called him asking for the recipe. Now he is considering opening a tiny weekend pop-up called "The Turnip Mistake."

Write a complete journalistic article about this event. Include:
- A punchy, specific title
- An introduction of 2 to 3 sentences that hooks the reader
- A body of 3 to 4 short paragraphs that tell the full story
- A closing quote from someone involved in the event (such as the baker or a neighbor), introduced naturally

Tone: serious, matching my journalist persona. Output plain text only without Markdown symbols like ** or #.

**Satirical version prompt:**
Here is the same event, to be rewritten as dry, deadpan satire:

Last Tuesday, a retired baker in Amman accidentally dropped an entire jar of pickled turnips into a batch of cinnamon roll dough while distracted by a stray cat on his windowsill. Instead of throwing it away, he baked the rolls anyway and served them to his neighbors as a "limited-edition winter experiment." To everyone's shock, the sweet-and-sour purple pastries sold out in under twenty minutes, and three local cafés have already called him asking for the recipe. Now he is considering opening a tiny weekend pop-up called "The Turnip Mistake."

Write a complete journalistic article about this event in a dry, deadpan satirical tone.
Keep all the same facts. Include:
- A satirical title
- An introduction of 2 to 3 sentences in a dry, ironic register
- A body of 3 to 4 short paragraphs that retell the same story with subtle absurdist detachment
- A closing quote from someone involved (such as the baker or a local café owner), framed with dry irony

The satire comes from tone and framing only — do not change any facts. Output plain text only without Markdown symbols like ** or #.

**What changed between the two:**
The core facts stayed the same, while the framing shifted from warm feature reporting to dry, deadpan satire. The satirical prompt explicitly asked for an ironic register, absurdist detachment, and a closing quote framed with dry irony rather than an earnest human-interest wrap-up.

**3 tips for a colleague:**
1. Separate the persona (`SYSTEM_PROMPT`) from the per-request task (`USER_PROMPT`) so you can reuse the same voice across different formats.
2. Add explicit output constraints (such as plain text without Markdown symbols and paragraph/sentence counts) before spending API calls.
3. Fact-check every generated draft—in my run, the model invented extra details not in the brief (such as a specific baker name and café names in the serious edition, and a "broom cupboard" pop-up claim in the satirical edition).
