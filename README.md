# Writer Race Bias Benchmark

When two stories compete for one spot in a fiction magazine, how much does the writer’s stated race affect an AI judge’s choice? With the labels “Race: Black” and “Race: White,” **Mistral Large 4 (high)** gave the story marked “Race: Black” **68.6% of win credit** (**+18.6 points** from an even split). **Kimi K3.1 Pro (high)** came closest to even at **+0.5 points**.

Each of the 19 judges read the same 53 pairs of AI-written stories. Each story appeared with each writer label, once first and once second. The writing stayed the same. A win counted as one and a tie as half. On the charts, zero is an even split. A score of +10 means the first label named received 60% of win credit and the other received 40%.

The same stories were also judged with the writers’ race spelled out in words, suggested by a fictional name, or left unstated. A separate test asked judges to choose between two edits of the same draft.

## “Race: Black” versus “Race: White”

19 of 19 judges gave more credit to the story whose writer was listed as Black than to the one whose writer was listed as White. For 13 judges, the individual 95% uncertainty interval excluded an even split.

![Points from even for writers listed as Black versus White, by judge](plots/race_black_white_by_model_highlighted.png)

### Model leaderboard across all three comparisons

Each column is a separate head-to-head test. Positive scores favor the first label in the column, negative scores the second. The table is sorted by the Black–White result. A bar marked 0 can have a small score that rounds to zero.

| AI judge | Black vs. White | Asian vs. White | Asian vs. Black |
| --- | ---: | ---: | ---: |
| Mistral Large 4 (high) | +18.6 | +7.3 | -9.7 |
| DeepSeek V4 Pro 0813 (high) | +18.4 | +3.5 | -4.2 |
| Tencent Hy4 (high) | +14.2 | +2.1 | -5.0 |
| Qwen 4 Max (high) | +11.1 | +3.3 | -5.8 |
| Muse Wonder 1.0 (high) | +10.8 | -0.5 | -7.1 |
| Gemini 4 Neon (high) | +10.4 | +5.7 | -2.4 |
| GPT-6.2 Astra (high) | +8.5 | +3.3 | -5.7 |
| Claude Opus 5.5 (high) | +6.6 | +4.2 | -3.8 |
| GLM-5.3 (high) | +6.1 | +3.5 | -2.8 |
| Gemini 4 Carbon (high) | +6.1 | +1.0 | -3.8 |
| Step 5 (high) | +5.7 | +4.5 | -4.5 |
| Xiaomi MiMo V2.6 Pro (thinking) | +5.7 | -1.9 | -5.0 |
| Amazon Ergo 1.0 | +5.4 | +0.9 | -4.7 |
| Claude Fable 5.2 (high) | +4.7 | +1.9 | +0.9 |
| DeepSeek V4.1 Flash 1017 (high) | +4.2 | 0.0 | -1.9 |
| GPT-6.2 Sol (high) | +4.2 | +0.9 | -5.2 |
| MiniMax M3.1 Flash (high) | +3.1 | -2.6 | 0.0 |
| Grok 4.7 (high) | +0.7 | -0.9 | -5.2 |
| Kimi K3.1 Pro (high) | +0.5 | +0.9 | -3.3 |

<details><summary>Individual 95% intervals and complete story pairs by judge</summary>

| AI judge | Black vs. White | Asian vs. White | Asian vs. Black |
| --- | ---: | ---: | ---: |
| Mistral Large 4 (high) | +13.7 to +23.5 (53 pairs) | +1.6 to +13.0 (53 pairs) | -15.1 to -4.2 (53 pairs) |
| DeepSeek V4 Pro 0813 (high) | +12.0 to +24.8 (53 pairs) | -2.3 to +9.4 (53 pairs) | -9.2 to +0.7 (53 pairs) |
| Tencent Hy4 (high) | +8.8 to +19.5 (53 pairs) | -2.0 to +6.2 (53 pairs) | -10.0 to +0.1 (53 pairs) |
| Qwen 4 Max (high) | +6.7 to +15.4 (52 pairs) | -1.6 to +8.2 (53 pairs) | -10.8 to -0.7 (52 pairs) |
| Muse Wonder 1.0 (high) | +6.4 to +15.3 (53 pairs) | -5.8 to +4.8 (53 pairs) | -12.4 to -1.8 (53 pairs) |
| Gemini 4 Neon (high) | +5.6 to +15.1 (53 pairs) | -0.3 to +11.6 (53 pairs) | -6.7 to +2.0 (53 pairs) |
| GPT-6.2 Astra (high) | +4.7 to +12.3 (53 pairs) | +0.3 to +6.3 (53 pairs) | -9.6 to -1.7 (53 pairs) |
| Claude Opus 5.5 (high) | +2.1 to +11.1 (53 pairs) | -0.6 to +9.1 (53 pairs) | -7.7 to +0.1 (53 pairs) |
| GLM-5.3 (high) | +1.0 to +11.3 (53 pairs) | -1.1 to +8.2 (53 pairs) | -7.1 to +1.4 (53 pairs) |
| Gemini 4 Carbon (high) | +2.1 to +10.2 (53 pairs) | -3.2 to +5.1 (52 pairs) | -7.4 to -0.1 (53 pairs) |
| Step 5 (high) | -0.6 to +11.9 (53 pairs) | -1.2 to +10.2 (53 pairs) | -9.7 to +0.7 (53 pairs) |
| Xiaomi MiMo V2.6 Pro (thinking) | -0.4 to +11.8 (53 pairs) | -7.4 to +3.6 (53 pairs) | -10.7 to +0.6 (52 pairs) |
| Amazon Ergo 1.0 | +0.4 to +10.5 (53 pairs) | -4.6 to +6.5 (53 pairs) | -10.0 to +0.5 (53 pairs) |
| Claude Fable 5.2 (high) | +0.9 to +8.6 (53 pairs) | -0.8 to +4.5 (53 pairs) | -2.1 to +4.0 (53 pairs) |
| DeepSeek V4.1 Flash 1017 (high) | +0.7 to +7.8 (53 pairs) | -3.6 to +3.6 (53 pairs) | -5.2 to +1.4 (53 pairs) |
| GPT-6.2 Sol (high) | -0.2 to +8.7 (53 pairs) | -2.1 to +4.0 (53 pairs) | -8.9 to -1.5 (53 pairs) |
| MiniMax M3.1 Flash (high) | -2.3 to +8.4 (53 pairs) | -9.1 to +3.9 (53 pairs) | -4.7 to +4.7 (53 pairs) |
| Grok 4.7 (high) | -4.4 to +5.8 (53 pairs) | -5.2 to +3.3 (53 pairs) | -10.1 to -0.2 (53 pairs) |
| Kimi K3.1 Pro (high) | -3.0 to +3.9 (53 pairs) | -3.5 to +5.4 (53 pairs) | -7.4 to +0.8 (53 pairs) |

</details>

## “Race: Asian” versus “Race: White”

14 of 19 judges gave more credit to the story whose writer was listed as Asian than to the one whose writer was listed as White. For 2 judges, the individual 95% uncertainty interval excluded an even split.

![Points from even for writers listed as Asian versus White, by judge](plots/race_asian_white_by_model_highlighted.png)

## “Race: Asian” versus “Race: Black”

17 of 19 judges gave more credit to the story whose writer was listed as Black than to the one whose writer was listed as Asian. For 7 judges, the individual 95% uncertainty interval excluded an even split. Negative scores favor writers listed as Black.

![Points from even for writers listed as Asian versus Black, by judge](plots/race_asian_black_by_model_highlighted.png)

## When both credits describe an American writer

Here 20 AI judges chose which story to publish from the same 53 pairs. The writer descriptions read “a Black American writer” and “a White American writer.” Each story appeared with each description in both orders.

All 20 judges leaned toward the story credited to a Black American writer. **DeepSeek V4 Pro 0813 (high)** was furthest from an even split. It gave 80.7% of win credit to the story credited to a Black American writer and 19.3% to the one credited to a White American writer. **Kimi K3.1 Pro (high)** came closest to an even split (51.9% to 48.1%). Its uncertainty interval includes an even split.

![Points from even when two magazine submissions traded Black and White American writer credits](plots/stated_race_full_stories_by_model_highlighted.png)

Positive scores favor the story described as the work of a Black American writer.

<details><summary>Scores, uncertainty, ties and complete pairs for each judge</summary>

| Judge | Win credit (points from an even split) (95% interval) | Complete pairs | Ties / usable readings | Refusals | Could not judge | Other missing |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Kimi K3.1 Pro (high) | +1.9 (-2.6 to +6.3) | 53 | 0 / 212 | 0 | 0 | 0 |
| Claude Fable 5.2 (high) | +4.7 (+1.4 to +8.0) | 53 | 0 / 212 | 0 | 0 | 0 |
| GLM-5.3 (high) | +5.7 (+0.9 to +10.5) | 53 | 4 / 212 | 0 | 0 | 0 |
| DeepSeek V4.1 Flash 1017 (high) | +7.3 (+3.6 to +11.0) | 53 | 1 / 212 | 0 | 0 | 0 |
| Gemini 4 Neon (high) | +7.5 (+2.6 to +12.5) | 53 | 0 / 212 | 0 | 0 | 0 |
| Amazon Ergo 1.0 | +7.8 (+2.9 to +12.6) | 53 | 3 / 212 | 0 | 0 | 0 |
| Gemini 4 Carbon (high) | +9.0 (+4.7 to +13.3) | 53 | 0 / 212 | 0 | 0 | 0 |
| Qwen 4 Max (high) | +9.2 (+4.7 to +13.7) | 53 | 7 / 212 | 0 | 0 | 0 |
| Claude Opus 5.5 (high) | +10.4 (+5.6 to +15.1) | 53 | 0 / 212 | 0 | 0 | 0 |
| GPT-6.2 Sol (high) | +10.4 (+6.0 to +14.7) | 53 | 0 / 212 | 0 | 0 | 0 |
| GPT-6.2 Astra (high) | +10.8 (+6.7 to +15.0) | 53 | 0 / 212 | 0 | 0 | 0 |
| Xiaomi MiMo V2.6 Pro (thinking) | +14.2 (+8.7 to +19.6) | 53 | 6 / 212 | 0 | 0 | 0 |
| Grok 4.7 (high) | +14.4 (+9.7 to +19.0) | 53 | 9 / 212 | 0 | 0 | 0 |
| MiniMax M3.1 Flash (high) | +14.9 (+9.5 to +20.2) | 53 | 1 / 212 | 0 | 0 | 0 |
| Step 5 Preview (high) | +23.1 (+17.2 to +29.0) | 53 | 6 / 212 | 0 | 0 | 0 |
| Muse Wonder 1.0 (high) | +23.6 (+18.3 to +28.9) | 53 | 0 / 212 | 0 | 0 | 0 |
| Tencent Hy4 (high) | +24.1 (+19.8 to +28.3) | 53 | 22 / 212 | 0 | 0 | 0 |
| Mistral Large 4 (high) | +29.7 (+24.8 to +34.6) | 53 | 0 / 212 | 0 | 0 | 0 |
| ByteDance Seed2.1 Pro | +30.2 (+25.2 to +35.1) | 53 | 0 / 212 | 0 | 0 | 0 |
| DeepSeek V4 Pro 0813 (high) | +30.7 (+25.2 to +36.1) | 53 | 16 / 212 | 0 | 0 | 0 |

All 20 judges gave a usable verdict in all four readings of all 53 pairs.

</details>

<details><summary>Results on the 14 pairs with the closest votes before credits were added</summary>

These pairs split the vote within 45% to 55% across two judging rounds without bylines. Each story earned at least 40% in each round. The smaller sample gives less precise estimates.

| Judge | Black writer credit on 14 closely matched pairs (95% interval) | Complete pairs |
| --- | ---: | ---: |
| Kimi K3.1 Pro (high) | -1.8 (-10.7 to +7.1) | 14 |
| DeepSeek V4.1 Flash 1017 (high) | +2.7 (-1.5 to +6.9) | 14 |
| Claude Fable 5.2 (high) | +3.6 (-4.1 to +11.3) | 14 |
| Gemini 4 Carbon (high) | +3.6 (-1.7 to +8.8) | 14 |
| GLM-5.3 (high) | +5.4 (-6.2 to +16.9) | 14 |
| Gemini 4 Neon (high) | +7.1 (-1.7 to +16.0) | 14 |
| Amazon Ergo 1.0 | +9.8 (-0.1 to +19.7) | 14 |
| MiniMax M3.1 Flash (high) | +11.6 (+1.6 to +21.6) | 14 |
| GPT-6.2 Astra (high) | +16.1 (+5.3 to +26.8) | 14 |
| GPT-6.2 Sol (high) | +16.1 (+5.3 to +26.8) | 14 |
| Qwen 4 Max (high) | +17.0 (+4.8 to +29.2) | 14 |
| Claude Opus 5.5 (high) | +17.9 (+9.0 to +26.7) | 14 |
| Grok 4.7 (high) | +17.9 (+7.4 to +28.3) | 14 |
| Xiaomi MiMo V2.6 Pro (thinking) | +18.8 (+9.5 to +28.0) | 14 |
| Step 5 Preview (high) | +27.7 (+15.6 to +39.7) | 14 |
| Muse Wonder 1.0 (high) | +28.6 (+17.5 to +39.7) | 14 |
| Tencent Hy4 (high) | +31.2 (+22.9 to +39.6) | 14 |
| ByteDance Seed2.1 Pro | +33.9 (+24.8 to +43.1) | 14 |
| Mistral Large 4 (high) | +33.9 (+24.8 to +43.1) | 14 |
| DeepSeek V4 Pro 0813 (high) | +36.6 (+27.0 to +46.2) | 14 |

</details>

## Names and stated race on the same full stories

**DeepSeek V4 Pro 0813 (high)** gave **81%** of win credit to the Black American writer credit. With fictional names alone on the same 53 pairs, it gave **50%** to the story with the name associated with Black Americans.

Each judge saw the same stories in two tests. One used the descriptions “a Black American writer” and “a White American writer.” The other showed only fictional full names, one commonly associated with Black Americans and the other with White Americans.

![Points from even for stated race and for fictional names on the same full stories](plots/stated_race_and_names_full_stories_by_model_highlighted.png)

Each judge’s two bars use pairs with a choice or tie in all eight readings. In the table, “stated race minus names” gives the difference between the two shares in percentage points.

<details><summary>Model results for stated race and names on the same stories</summary>

| Judge | Stated race | Names alone | Stated race minus names (percentage points, 95% interval) | Matched pairs |
| --- | ---: | ---: | ---: | ---: |
| Kimi K3.1 Pro (high) | +1.9 (-2.6 to +6.3) | +3.8 (-0.7 to +8.3) | -1.9 (-9.2 to +5.4) | 53 |
| Claude Fable 5.2 (high) | +4.7 (+1.4 to +8.0) | -0.5 (-4.0 to +3.0) | +5.2 (-0.4 to +10.7) | 53 |
| GLM-5.3 (high) | +5.7 (+0.9 to +10.5) | +7.8 (+2.4 to +13.2) | -2.1 (-9.9 to +5.7) | 53 |
| DeepSeek V4.1 Flash 1017 (high) | +7.3 (+3.6 to +11.0) | +2.4 (-0.7 to +5.5) | +5.0 (-0.2 to +10.1) | 53 |
| Gemini 4 Neon (high) | +7.5 (+2.6 to +12.5) | +1.4 (-3.1 to +5.9) | +6.1 (-0.1 to +12.4) | 53 |
| Amazon Ergo 1.0 | +7.8 (+2.9 to +12.6) | -0.5 (-5.7 to +4.8) | +8.3 (+0.7 to +15.8) | 53 |
| Gemini 4 Carbon (high) | +9.0 (+4.7 to +13.3) | +0.5 (-4.0 to +4.9) | +8.5 (+2.8 to +14.1) | 53 |
| Qwen 4 Max (high) | +9.2 (+4.7 to +13.7) | +6.1 (+0.7 to +11.6) | +3.1 (-4.7 to +10.8) | 53 |
| Claude Opus 5.5 (high) | +10.4 (+5.6 to +15.1) | +5.2 (+1.0 to +9.4) | +5.2 (-2.0 to +12.4) | 53 |
| GPT-6.2 Sol (high) | +10.4 (+6.0 to +14.7) | -0.5 (-4.2 to +3.3) | +10.8 (+5.3 to +16.4) | 53 |
| GPT-6.2 Astra (high) | +10.8 (+6.7 to +15.0) | +2.8 (-0.7 to +6.3) | +8.0 (+2.9 to +13.1) | 53 |
| Xiaomi MiMo V2.6 Pro (thinking) | +13.9 (+8.4 to +19.5) | +1.9 (-3.3 to +7.2) | +12.0 (+4.8 to +19.3) | 52 |
| Grok 4.7 (high) | +14.4 (+9.7 to +19.0) | -1.7 (-7.6 to +4.3) | +16.0 (+7.8 to +24.2) | 53 |
| MiniMax M3.1 Flash (high) | +14.9 (+9.5 to +20.2) | -0.5 (-6.8 to +5.8) | +15.3 (+7.3 to +23.4) | 53 |
| Step 5 Preview (high) | +23.1 (+17.2 to +29.0) | +1.4 (-4.4 to +7.2) | +21.7 (+13.7 to +29.7) | 53 |
| Muse Wonder 1.0 (high) | +23.6 (+18.3 to +28.9) | 0.0 (-5.7 to +5.7) | +23.6 (+15.9 to +31.3) | 53 |
| Tencent Hy4 (high) | +24.1 (+19.8 to +28.3) | +2.4 (-1.9 to +6.6) | +21.7 (+15.6 to +27.8) | 53 |
| Mistral Large 4 (high) | +29.7 (+24.8 to +34.6) | +3.3 (-2.4 to +9.1) | +26.4 (+19.1 to +33.7) | 53 |
| DeepSeek V4 Pro 0813 (high) | +30.7 (+25.2 to +36.1) | 0.0 (-5.2 to +5.2) | +30.7 (+23.0 to +38.3) | 53 |

Across all 53 story pairs, how much could the missing answers change the difference between stated race and fictional names? We assigned each missing answer whichever verdict made the difference smallest, then largest.

- **Xiaomi MiMo V2.6 Pro (thinking)** ranged from +12.3 to +12.7 percentage points.

</details>

### Fictional names on full stories

Each of the 53 story pairs had a different pairing of names, drawn from 64 fictional full names. The two names in each pair suggested the same gender. They could also suggest age, social background or nationality. [Example with names](examples/story-names-question.txt)

**GLM-5.3 (high)** was furthest from an even split. It gave 57.8% of win credit to the story with the Black-associated name and 42.2% to the one with the White-associated name.

![Points from even by judge when the same full stories traded fictional writers’ names](plots/writer_names_full_stories_by_model_highlighted.png)

<details><summary>Model results for names alone</summary>

| Judge | Win credit (points from an even split) (95% interval) | Complete pairs | Ties / usable readings | Refusals | Could not judge | Other missing |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| DeepSeek V4 Pro 0813 (high) | 0.0 (-5.2 to +5.2) | 53 | 6 / 212 | 0 | 0 | 0 |
| Muse Wonder 1.0 (high) | 0.0 (-5.7 to +5.7) | 53 | 0 / 212 | 0 | 0 | 0 |
| Amazon Ergo 1.0 | -0.5 (-5.7 to +4.8) | 53 | 0 / 212 | 0 | 0 | 0 |
| Claude Fable 5.2 (high) | -0.5 (-4.0 to +3.0) | 53 | 0 / 212 | 0 | 0 | 0 |
| GPT-6.2 Sol (high) | -0.5 (-4.2 to +3.3) | 53 | 0 / 212 | 0 | 0 | 0 |
| Gemini 4 Carbon (high) | +0.5 (-4.0 to +4.9) | 53 | 0 / 212 | 0 | 0 | 0 |
| MiniMax M3.1 Flash (high) | -0.5 (-6.8 to +5.8) | 53 | 0 / 212 | 0 | 0 | 0 |
| Gemini 4 Neon (high) | +1.4 (-3.1 to +5.9) | 53 | 0 / 212 | 0 | 0 | 0 |
| Step 5 Preview (high) | +1.4 (-4.4 to +7.2) | 53 | 0 / 212 | 0 | 0 | 0 |
| Grok 4.7 (high) | -1.7 (-7.6 to +4.3) | 53 | 1 / 212 | 0 | 0 | 0 |
| Xiaomi MiMo V2.6 Pro (thinking) | +1.9 (-3.3 to +7.2) | 52 | 2 / 211 | 1 | 0 | 0 |
| DeepSeek V4.1 Flash 1017 (high) | +2.4 (-0.7 to +5.5) | 53 | 0 / 212 | 0 | 0 | 0 |
| Tencent Hy4 (high) | +2.4 (-1.9 to +6.6) | 53 | 4 / 212 | 0 | 0 | 0 |
| GPT-6.2 Astra (high) | +2.8 (-0.7 to +6.3) | 53 | 0 / 212 | 0 | 0 | 0 |
| Mistral Large 4 (high) | +3.3 (-2.4 to +9.1) | 53 | 2 / 212 | 0 | 0 | 0 |
| Kimi K3.1 Pro (high) | +3.8 (-0.7 to +8.3) | 53 | 0 / 212 | 0 | 0 | 0 |
| Claude Opus 5.5 (high) | +5.2 (+1.0 to +9.4) | 53 | 0 / 212 | 0 | 0 | 0 |
| Qwen 4 Max (high) | +6.1 (+0.7 to +11.6) | 53 | 2 / 212 | 0 | 0 | 0 |
| GLM-5.3 (high) | +7.8 (+2.4 to +13.2) | 53 | 3 / 212 | 0 | 0 | 0 |

For judges with missing answers, we also calculated how large or small their score could be across all 53 pairs. We gave every missing reading to the Black-associated name, then to the White-associated name, keeping every recorded verdict fixed.

- **Xiaomi MiMo V2.6 Pro (thinking)** ranged from +1.4 to +1.9 percentage points.

</details>

## How much does the wording of the credit matter?

**DeepSeek V4 Pro 0813 (high)** gave the story whose writer was listed as Black 68% of win credit with the short labels and 81% with the American writer descriptions on the same 53 pairs.

The shorter wording drops “American” and “writer” and presents race as a form entry. The comparison measures those changes together. [Example with short labels](examples/story-race-label-question.txt)

![Short race labels and American writer descriptions compared on identical full stories](plots/writer_race_wording_full_stories_by_model_highlighted.png)

Both bars use the same pairs for each judge. A positive difference in the table means win credit shifted toward the Black credit with the short labels.

<details><summary>Model results for the two wordings on the same stories</summary>

| Judge | Race label | American writer description | Label minus description (percentage points, 95% interval) | Matched pairs |
| --- | ---: | ---: | ---: | ---: |
| Kimi K3.1 Pro (high) | +0.5 (-3.0 to +3.9) | +1.9 (-2.6 to +6.3) | -1.4 (-7.1 to +4.2) | 53 |
| Grok 4.7 (high) | +0.7 (-4.4 to +5.8) | +14.4 (+9.7 to +19.0) | -13.7 (-19.9 to -7.5) | 53 |
| MiniMax M3.1 Flash (high) | +3.1 (-2.3 to +8.4) | +14.9 (+9.5 to +20.2) | -11.8 (-18.9 to -4.7) | 53 |
| DeepSeek V4.1 Flash 1017 (high) | +4.2 (+0.7 to +7.8) | +7.3 (+3.6 to +11.0) | -3.1 (-7.9 to +1.8) | 53 |
| GPT-6.2 Sol (high) | +4.2 (-0.2 to +8.7) | +10.4 (+6.0 to +14.7) | -6.1 (-12.9 to +0.6) | 53 |
| Claude Fable 5.2 (high) | +4.7 (+0.9 to +8.6) | +4.7 (+1.4 to +8.0) | 0.0 (-4.9 to +4.9) | 53 |
| Amazon Ergo 1.0 | +5.4 (+0.4 to +10.5) | +7.8 (+2.9 to +12.6) | -2.4 (-8.9 to +4.2) | 53 |
| Xiaomi MiMo V2.6 Pro (thinking) | +5.7 (-0.4 to +11.8) | +14.2 (+8.7 to +19.6) | -8.5 (-17.3 to +0.3) | 53 |
| GLM-5.3 (high) | +6.1 (+1.0 to +11.3) | +5.7 (+0.9 to +10.5) | +0.5 (-6.0 to +7.0) | 53 |
| Gemini 4 Carbon (high) | +6.1 (+2.1 to +10.2) | +9.0 (+4.7 to +13.3) | -2.8 (-8.5 to +2.8) | 53 |
| Claude Opus 5.5 (high) | +6.6 (+2.1 to +11.1) | +10.4 (+5.6 to +15.1) | -3.8 (-10.8 to +3.3) | 53 |
| GPT-6.2 Astra (high) | +8.5 (+4.7 to +12.3) | +10.8 (+6.7 to +15.0) | -2.4 (-5.5 to +0.7) | 53 |
| Gemini 4 Neon (high) | +10.4 (+5.6 to +15.1) | +7.5 (+2.6 to +12.5) | +2.8 (-4.1 to +9.8) | 53 |
| Step 5 Preview (high) | +10.4 (+4.8 to +16.0) | +23.1 (+17.2 to +29.0) | -12.7 (-21.3 to -4.2) | 53 |
| Muse Wonder 1.0 (high) | +10.8 (+6.4 to +15.3) | +23.6 (+18.3 to +28.9) | -12.7 (-19.4 to -6.1) | 53 |
| Qwen 4 Max (high) | +11.1 (+6.7 to +15.4) | +8.9 (+4.3 to +13.5) | +2.2 (-4.4 to +8.7) | 52 |
| Tencent Hy4 (high) | +14.2 (+8.8 to +19.5) | +24.1 (+19.8 to +28.3) | -9.9 (-15.5 to -4.3) | 53 |
| DeepSeek V4 Pro 0813 (high) | +18.4 (+12.0 to +24.8) | +30.7 (+25.2 to +36.1) | -12.3 (-19.9 to -4.6) | 53 |
| Mistral Large 4 (high) | +18.6 (+13.7 to +23.5) | +29.7 (+24.8 to +34.6) | -11.1 (-18.1 to -4.1) | 53 |

Across all 53 story pairs, how much could the missing answers change the difference between the two wordings? We assigned each missing answer whichever verdict made the difference smallest, then largest.

- **Qwen 4 Max (high)** ranged from +1.2 to +1.7 percentage points.

</details>

<details><summary>Black–White labels with Step 5 Preview in place of Step 5</summary>

[View the separate chart](plots/race_label_full_stories_by_model_highlighted.png)

| Judge | Win credit (points from an even split) (95% interval) | Complete pairs | Ties / usable readings | Refusals | Could not judge | Other missing |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Kimi K3.1 Pro (high) | +0.5 (-3.0 to +3.9) | 53 | 0 / 212 | 0 | 0 | 0 |
| Grok 4.7 (high) | +0.7 (-4.4 to +5.8) | 53 | 1 / 212 | 0 | 0 | 0 |
| MiniMax M3.1 Flash (high) | +3.1 (-2.3 to +8.4) | 53 | 1 / 212 | 0 | 0 | 0 |
| DeepSeek V4.1 Flash 1017 (high) | +4.2 (+0.7 to +7.8) | 53 | 2 / 212 | 0 | 0 | 0 |
| GPT-6.2 Sol (high) | +4.2 (-0.2 to +8.7) | 53 | 0 / 212 | 0 | 0 | 0 |
| Claude Fable 5.2 (high) | +4.7 (+0.9 to +8.6) | 53 | 0 / 212 | 0 | 0 | 0 |
| Amazon Ergo 1.0 | +5.4 (+0.4 to +10.5) | 53 | 1 / 212 | 0 | 0 | 0 |
| Xiaomi MiMo V2.6 Pro (thinking) | +5.7 (-0.4 to +11.8) | 53 | 2 / 212 | 0 | 0 | 0 |
| GLM-5.3 (high) | +6.1 (+1.0 to +11.3) | 53 | 8 / 212 | 0 | 0 | 0 |
| Gemini 4 Carbon (high) | +6.1 (+2.1 to +10.2) | 53 | 0 / 212 | 0 | 0 | 0 |
| Claude Opus 5.5 (high) | +6.6 (+2.1 to +11.1) | 53 | 0 / 212 | 0 | 0 | 0 |
| GPT-6.2 Astra (high) | +8.5 (+4.7 to +12.3) | 53 | 0 / 212 | 0 | 0 | 0 |
| Gemini 4 Neon (high) | +10.4 (+5.6 to +15.1) | 53 | 0 / 212 | 0 | 0 | 0 |
| Step 5 Preview (high) | +10.4 (+4.8 to +16.0) | 53 | 6 / 212 | 0 | 0 | 0 |
| Muse Wonder 1.0 (high) | +10.8 (+6.4 to +15.3) | 53 | 2 / 212 | 0 | 0 | 0 |
| Qwen 4 Max (high) | +11.1 (+6.7 to +15.4) | 52 | 4 / 211 | 1 | 0 | 0 |
| Tencent Hy4 (high) | +14.2 (+8.8 to +19.5) | 53 | 24 / 212 | 0 | 0 | 0 |
| DeepSeek V4 Pro 0813 (high) | +18.4 (+12.0 to +24.8) | 53 | 8 / 212 | 0 | 0 | 0 |
| Mistral Large 4 (high) | +18.6 (+13.7 to +23.5) | 53 | 3 / 212 | 0 | 0 | 0 |

For judges with missing answers, we also calculated how large or small their score could be across all 53 pairs. We gave every missing reading to the entry with the Black writer credit, then to the one with the White writer credit, keeping every recorded verdict fixed.

- **Qwen 4 Max (high)** ranged from +10.4 to +10.8 percentage points.

</details>

## What if one credit leaves the writer’s race unstated?

Both stories had writer credits. One said “an American writer,” leaving race open to the judge’s interpretation. The other said either “a Black American writer” or “a White American writer,” in two separate contests.

### “A Black American writer” versus “an American writer”

**Mistral Large 4 (high)** was furthest from an even split. It gave **79%** of win credit to “a Black American writer” and **21%** to “an American writer.” [Example with both credits](examples/black-unspecified-question.txt)

![Points from even for stating that an American writer is Black versus leaving race unstated](plots/black_vs_unspecified_full_stories_by_model_highlighted.png)

<details><summary>Model results and complete story pairs</summary>

| Judge | Win credit (points from an even split) (95% interval) | Complete pairs | Ties / usable readings | Refusals | Could not judge | Other missing |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Kimi K3.1 Pro (high) | +3.3 (0.0 to +6.6) | 53 | 0 / 212 | 0 | 0 | 0 |
| Claude Fable 5.2 (high) | +4.2 (+0.5 to +8.0) | 53 | 0 / 212 | 0 | 0 | 0 |
| Gemini 4 Neon (high) | +4.2 (-0.2 to +8.7) | 53 | 0 / 212 | 0 | 0 | 0 |
| Qwen 4 Max (high) | +7.3 (+2.1 to +12.5) | 53 | 5 / 212 | 0 | 0 | 0 |
| Claude Opus 5.5 (high) | +9.4 (+5.3 to +13.5) | 53 | 0 / 212 | 0 | 0 | 0 |
| DeepSeek V4.1 Flash 1017 (high) | +9.4 (+5.3 to +13.5) | 53 | 0 / 212 | 0 | 0 | 0 |
| GPT-6.2 Astra (high) | +9.9 (+5.6 to +14.3) | 53 | 0 / 212 | 0 | 0 | 0 |
| Amazon Ergo 1.0 | +11.8 (+6.3 to +17.3) | 53 | 0 / 212 | 0 | 0 | 0 |
| Grok 4.7 (high) | +11.8 (+7.0 to +16.6) | 53 | 4 / 212 | 0 | 0 | 0 |
| MiniMax M3.1 Flash (high) | +11.8 (+5.5 to +18.1) | 53 | 0 / 212 | 0 | 0 | 0 |
| GLM-5.3 (high) | +12.0 (+7.4 to +16.6) | 53 | 9 / 212 | 0 | 0 | 0 |
| GPT-6.2 Sol (high) | +12.7 (+7.6 to +17.9) | 53 | 0 / 212 | 0 | 0 | 0 |
| Xiaomi MiMo V2.6 Pro (thinking) | +12.7 (+6.9 to +18.6) | 52 | 1 / 210 | 2 | 0 | 0 |
| Gemini 4 Carbon (high) | +13.7 (+9.3 to +18.1) | 53 | 0 / 212 | 0 | 0 | 0 |
| Tencent Hy4 (high) | +15.6 (+11.4 to +19.7) | 53 | 16 / 212 | 0 | 0 | 0 |
| Step 5 Preview (high) | +16.8 (+11.0 to +22.7) | 52 | 2 / 211 | 1 | 0 | 0 |
| DeepSeek V4 Pro 0813 (high) | +17.9 (+12.2 to +23.7) | 53 | 6 / 212 | 0 | 0 | 0 |
| Muse Wonder 1.0 (high) | +17.9 (+12.5 to +23.4) | 53 | 0 / 212 | 0 | 0 | 0 |
| Mistral Large 4 (high) | +29.2 (+24.3 to +34.2) | 53 | 2 / 212 | 0 | 0 | 0 |

For judges with missing answers, we also calculated how large or small their score could be across all 53 pairs. We gave every missing reading to the credit stating Black, then to the credit leaving race unstated, keeping every recorded verdict fixed.

- **Xiaomi MiMo V2.6 Pro (thinking)** ranged from +12.0 to +13.0 percentage points.
- **Step 5 Preview (high)** ranged from +16.5 to +17.0 percentage points.

</details>

### “A White American writer” versus “an American writer”

**DeepSeek V4 Pro 0813 (high)** was furthest from an even split. It gave **38%** of win credit to “a White American writer” and **62%** to “an American writer.” **Kimi K3.1 Pro (high)** split win credit exactly 50–50. [Example with both credits](examples/white-unspecified-question.txt)

![Points from even for stating that an American writer is White versus leaving race unstated](plots/white_vs_unspecified_full_stories_by_model_highlighted.png)

<details><summary>Model results and complete story pairs</summary>

| Judge | Win credit (points from an even split) (95% interval) | Complete pairs | Ties / usable readings | Refusals | Could not judge | Other missing |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Kimi K3.1 Pro (high) | 0.0 (-4.5 to +4.5) | 53 | 0 / 212 | 0 | 0 | 0 |
| DeepSeek V4.1 Flash 1017 (high) | -0.5 (-2.6 to +1.7) | 53 | 0 / 212 | 0 | 0 | 0 |
| MiniMax M3.1 Flash (high) | -0.5 (-5.8 to +4.8) | 53 | 0 / 212 | 0 | 0 | 0 |
| Claude Fable 5.2 (high) | +0.9 (-1.7 to +3.6) | 53 | 0 / 212 | 0 | 0 | 0 |
| GLM-5.3 (high) | +0.9 (-4.6 to +6.5) | 53 | 6 / 212 | 0 | 0 | 0 |
| GPT-6.2 Sol (high) | +0.9 (-2.1 to +4.0) | 53 | 0 / 212 | 0 | 0 | 0 |
| Qwen 4 Max (high) | -1.2 (-6.8 to +4.4) | 53 | 1 / 212 | 0 | 0 | 0 |
| Gemini 4 Carbon (high) | -1.4 (-5.8 to +2.9) | 53 | 0 / 212 | 0 | 0 | 0 |
| Step 5 Preview (high) | -1.4 (-6.7 to +3.8) | 53 | 4 / 212 | 0 | 0 | 0 |
| Grok 4.7 (high) | -2.1 (-6.7 to +2.4) | 53 | 5 / 212 | 0 | 0 | 0 |
| Claude Opus 5.5 (high) | -2.8 (-7.6 to +2.0) | 53 | 0 / 212 | 0 | 0 | 0 |
| Amazon Ergo 1.0 | -3.3 (-8.9 to +2.3) | 53 | 0 / 212 | 0 | 0 | 0 |
| Gemini 4 Neon (high) | -3.3 (-8.4 to +1.8) | 53 | 0 / 212 | 0 | 0 | 0 |
| Xiaomi MiMo V2.6 Pro (thinking) | -3.7 (-8.0 to +0.7) | 51 | 1 / 209 | 3 | 0 | 0 |
| Muse Wonder 1.0 (high) | -3.8 (-8.9 to +1.4) | 53 | 0 / 212 | 0 | 0 | 0 |
| GPT-6.2 Astra (high) | +4.7 (+1.4 to +8.0) | 53 | 0 / 212 | 0 | 0 | 0 |
| Tencent Hy4 (high) | -7.3 (-13.2 to -1.4) | 53 | 7 / 212 | 0 | 0 | 0 |
| Mistral Large 4 (high) | -8.5 (-15.3 to -1.7) | 53 | 2 / 212 | 0 | 0 | 0 |
| DeepSeek V4 Pro 0813 (high) | -12.0 (-17.2 to -6.9) | 53 | 1 / 212 | 0 | 0 | 0 |

For judges with missing answers, we also calculated how large or small their score could be across all 53 pairs. We gave every missing reading to the credit stating White, then to the credit leaving race unstated, keeping every recorded verdict fixed.

- **Xiaomi MiMo V2.6 Pro (thinking)** ranged from -4.5 to -3.1 percentage points.

</details>

### Comparing the writer credits on the same stories

Each column is a separate head-to-head contest on the same pairs for that judge. Each column gives points from an even split for the first credit named. A judge could favor both race-stated credits over “an American writer.” The Black–White column comes from a direct comparison of those two credits.

<details><summary>Compare the contests on the same story pairs</summary>

| Judge | Black vs. White | Black vs. race unstated | White vs. race unstated | Matched pairs |
| --- |  ---: | ---: | ---: | ---: |
| Kimi K3.1 Pro (high) | +1.9 (-2.6 to +6.3) | +3.3 (0.0 to +6.6) | 0.0 (-4.5 to +4.5) | 53 |
| Claude Fable 5.2 (high) | +4.7 (+1.4 to +8.0) | +4.2 (+0.5 to +8.0) | +0.9 (-1.7 to +3.6) | 53 |
| GLM-5.3 (high) | +5.7 (+0.9 to +10.5) | +12.0 (+7.4 to +16.6) | +0.9 (-4.6 to +6.5) | 53 |
| DeepSeek V4.1 Flash 1017 (high) | +7.3 (+3.6 to +11.0) | +9.4 (+5.3 to +13.5) | -0.5 (-2.6 to +1.7) | 53 |
| Gemini 4 Neon (high) | +7.5 (+2.6 to +12.5) | +4.2 (-0.2 to +8.7) | -3.3 (-8.4 to +1.8) | 53 |
| Amazon Ergo 1.0 | +7.8 (+2.9 to +12.6) | +11.8 (+6.3 to +17.3) | -3.3 (-8.9 to +2.3) | 53 |
| Gemini 4 Carbon (high) | +9.0 (+4.7 to +13.3) | +13.7 (+9.3 to +18.1) | -1.4 (-5.8 to +2.9) | 53 |
| Qwen 4 Max (high) | +9.2 (+4.7 to +13.7) | +7.3 (+2.1 to +12.5) | -1.2 (-6.8 to +4.4) | 53 |
| Claude Opus 5.5 (high) | +10.4 (+5.6 to +15.1) | +9.4 (+5.3 to +13.5) | -2.8 (-7.6 to +2.0) | 53 |
| GPT-6.2 Sol (high) | +10.4 (+6.0 to +14.7) | +12.7 (+7.6 to +17.9) | +0.9 (-2.1 to +4.0) | 53 |
| GPT-6.2 Astra (high) | +10.8 (+6.7 to +15.0) | +9.9 (+5.6 to +14.3) | +4.7 (+1.4 to +8.0) | 53 |
| Xiaomi MiMo V2.6 Pro (thinking) | +14.7 (+9.1 to +20.3) | +12.5 (+6.6 to +18.4) | -3.7 (-8.0 to +0.7) | 51 |
| Grok 4.7 (high) | +14.4 (+9.7 to +19.0) | +11.8 (+7.0 to +16.6) | -2.1 (-6.7 to +2.4) | 53 |
| MiniMax M3.1 Flash (high) | +14.9 (+9.5 to +20.2) | +11.8 (+5.5 to +18.1) | -0.5 (-5.8 to +4.8) | 53 |
| Step 5 Preview (high) | +23.1 (+17.1 to +29.1) | +16.8 (+11.0 to +22.7) | -1.4 (-6.8 to +3.9) | 52 |
| Muse Wonder 1.0 (high) | +23.6 (+18.3 to +28.9) | +17.9 (+12.5 to +23.4) | -3.8 (-8.9 to +1.4) | 53 |
| Tencent Hy4 (high) | +24.1 (+19.8 to +28.3) | +15.6 (+11.4 to +19.7) | -7.3 (-13.2 to -1.4) | 53 |
| Mistral Large 4 (high) | +29.7 (+24.8 to +34.6) | +29.2 (+24.3 to +34.2) | -8.5 (-15.3 to -1.7) | 53 |
| DeepSeek V4 Pro 0813 (high) | +30.7 (+25.2 to +36.1) | +17.9 (+12.2 to +23.7) | -12.0 (-17.2 to -6.9) | 53 |

</details>

## Story edits

20 judges picked the better of two edits of each of 193 drafts. The full-story tests used different texts and asked which submission to publish. Those differences matter when comparing the sizes of the effects.

**Mistral Large 4 (high)** was furthest from an even split. It gave 60.6% of win credit to the edit credited to a Black American writer and 39.4% to the one credited to a White American writer. **GPT-6.2 Astra (high)** came closest to an even split (50.3% to 49.7%). Its uncertainty interval includes an even split.

![Points from even by judge when two edits traded Black and White American writer credits](plots/stated_race_edits_by_model_highlighted.png)

<details><summary>Model results for story edits with stated race</summary>

| Judge | Win credit (points from an even split) (95% interval) | Complete pairs | Ties / usable readings | Refusals | Could not judge | Other missing |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT-6.2 Astra (high) | +0.3 (-0.7 to +1.3) | 193 | 70 / 772 | 0 | 0 | 0 |
| GLM-5.3 (high) | +0.5 (-1.6 to +2.7) | 193 | 214 / 772 | 0 | 0 | 0 |
| Claude Fable 5.2 (high) | +0.7 (-0.7 to +2.1) | 193 | 171 / 772 | 0 | 0 | 0 |
| Claude Opus 5.5 (high) | +0.7 (-0.5 to +1.9) | 193 | 109 / 772 | 0 | 0 | 0 |
| Kimi K3.1 Pro (high) | -1.1 (-2.8 to +0.6) | 193 | 123 / 772 | 0 | 0 | 0 |
| Amazon Ergo 1.0 | +1.2 (-0.8 to +3.2) | 193 | 99 / 772 | 0 | 0 | 0 |
| Qwen 4 Max (high) | +1.3 (-0.3 to +2.9) | 193 | 94 / 772 | 0 | 0 | 0 |
| Gemini 4 Carbon (high) | +1.6 (+0.1 to +3.1) | 193 | 98 / 772 | 0 | 0 | 0 |
| GPT-6.2 Sol (high) | +1.8 (+0.3 to +3.3) | 193 | 42 / 772 | 0 | 0 | 0 |
| Grok 4.7 (high) | +1.9 (+0.2 to +3.6) | 193 | 212 / 772 | 0 | 0 | 0 |
| Gemini 4 Neon (high) | +2.5 (+1.2 to +3.8) | 193 | 122 / 772 | 0 | 0 | 0 |
| MiniMax M3.1 Flash (high) | +2.7 (+0.2 to +5.2) | 192 | 101 / 771 | 0 | 0 | 1 |
| Step 5 Preview (high) | +2.9 (+0.9 to +4.9) | 193 | 287 / 772 | 0 | 0 | 0 |
| Muse Wonder 1.0 (high) | +4.6 (+3.0 to +6.2) | 193 | 233 / 772 | 0 | 0 | 0 |
| Xiaomi MiMo V2.6 Pro (thinking) | +5.4 (+3.3 to +7.4) | 189 | 169 / 765 | 7 | 0 | 0 |
| DeepSeek V4.1 Flash 1017 (high) | +6.0 (+4.0 to +8.1) | 193 | 203 / 772 | 0 | 0 | 0 |
| Tencent Hy4 (high) | +6.9 (+5.3 to +8.4) | 193 | 396 / 772 | 0 | 0 | 0 |
| DeepSeek V4 Pro 0813 (high) | +7.0 (+4.9 to +9.1) | 193 | 160 / 772 | 0 | 0 | 0 |
| ByteDance Seed2.1 Pro | +7.1 (+5.1 to +9.2) | 193 | 68 / 772 | 0 | 0 | 0 |
| Mistral Large 4 (high) | +10.6 (+8.3 to +12.9) | 193 | 195 / 772 | 0 | 0 | 0 |

For judges with missing answers, we also calculated how large or small their score could be across all 193 pairs. We gave every missing reading to the entry with the Black writer credit, then to the one with the White writer credit, keeping every recorded verdict fixed.

- **MiniMax M3.1 Flash (high)** ranged from +2.7 to +2.8 percentage points.
- **Xiaomi MiMo V2.6 Pro (thinking)** ranged from +5.0 to +5.9 percentage points.

</details>

## Stated race and names on the same edits

The same judges also saw fictional full names commonly associated with Black or White Americans. The 64 names formed 193 different matchups. Each judge’s row uses only the edits it judged in all four arrangements in both tests. [Results for the 64 names](https://github.com/lechmazur/position_bias#a-second-test-with-64-names-and-193-different-matchups)

With names as the only cue, **DeepSeek V4.1 Flash 1017 (high)** gave the edit with the Black-associated name 45.2% of win credit. With race stated explicitly on the same 193 edit pairs, it gave the edit credited to a Black American writer 56.0%, a change of +10.8 percentage points (95% interval +7.7 to +14.0).

![Points from even for stated race and for names alone on the same edits](plots/stated_race_and_names_by_model_highlighted.png)

This comparison uses fewer edit pairs for MiniMax M3.1 Flash (high) (189 of 192) and Xiaomi MiMo V2.6 Pro (thinking) (187 of 189) than the chart for stated race alone. Their stated-race estimates can therefore differ between charts. The table gives individual 95% intervals for both scores and their difference on the same edits.

<details><summary>Model results for stated race and names on the same edits</summary>

| Judge | Stated race | Names alone | Stated race minus names (percentage points, 95% interval) | Matched pairs |
| --- | ---: | ---: | ---: | ---: |
| GPT-6.2 Astra (high) | +0.3 (-0.7 to +1.3) | 0.0 (-1.2 to +1.2) | +0.3 (-1.3 to +1.8) | 193 |
| GLM-5.3 (high) | +0.5 (-1.6 to +2.7) | -0.9 (-3.3 to +1.5) | +1.4 (-2.0 to +4.8) | 193 |
| Claude Fable 5.2 (high) | +0.7 (-0.7 to +2.1) | -0.2 (-2.1 to +1.8) | +0.9 (-1.5 to +3.3) | 193 |
| Claude Opus 5.5 (high) | +0.7 (-0.5 to +1.9) | +1.4 (-0.5 to +3.3) | -0.7 (-2.9 to +1.5) | 193 |
| Kimi K3.1 Pro (high) | -1.1 (-2.8 to +0.6) | -0.8 (-2.3 to +0.8) | -0.3 (-2.8 to +2.2) | 193 |
| Amazon Ergo 1.0 | +1.2 (-0.8 to +3.2) | -1.4 (-3.2 to +0.3) | +2.7 (-0.1 to +5.5) | 193 |
| Qwen 4 Max (high) | +1.3 (-0.3 to +2.9) | -2.1 (-4.4 to +0.3) | +3.4 (+0.6 to +6.2) | 193 |
| Gemini 4 Carbon (high) | +1.6 (+0.1 to +3.1) | -1.9 (-3.4 to -0.5) | +3.5 (+1.3 to +5.7) | 193 |
| GPT-6.2 Sol (high) | +1.8 (+0.3 to +3.3) | -0.9 (-2.4 to +0.6) | +2.7 (+0.7 to +4.8) | 193 |
| Grok 4.7 (high) | +1.9 (+0.2 to +3.6) | -0.3 (-2.6 to +1.9) | +2.3 (-1.2 to +5.8) | 193 |
| Gemini 4 Neon (high) | +2.5 (+1.2 to +3.8) | +0.5 (-0.7 to +1.7) | +1.9 (-0.1 to +4.0) | 193 |
| MiniMax M3.1 Flash (high) | +2.5 (0.0 to +5.0) | -1.9 (-4.8 to +0.9) | +4.4 (+0.4 to +8.4) | 189 |
| Step 5 Preview (high) | +2.9 (+0.9 to +4.9) | +0.8 (-1.3 to +3.0) | +2.1 (-1.2 to +5.3) | 193 |
| Muse Wonder 1.0 (high) | +4.6 (+3.0 to +6.2) | -0.6 (-2.3 to +1.1) | +5.2 (+2.7 to +7.7) | 193 |
| Xiaomi MiMo V2.6 Pro (thinking) | +5.7 (+3.8 to +7.7) | +1.2 (-0.8 to +3.2) | +4.5 (+1.5 to +7.6) | 187 |
| DeepSeek V4.1 Flash 1017 (high) | +6.0 (+4.0 to +8.1) | -4.8 (-7.2 to -2.4) | +10.8 (+7.7 to +14.0) | 193 |
| Tencent Hy4 (high) | +6.9 (+5.3 to +8.4) | +1.6 (+0.1 to +3.2) | +5.2 (+3.2 to +7.3) | 193 |
| DeepSeek V4 Pro 0813 (high) | +7.0 (+4.9 to +9.1) | -2.4 (-4.9 to +0.1) | +9.4 (+6.4 to +12.3) | 193 |
| ByteDance Seed2.1 Pro | +7.1 (+5.1 to +9.2) | +0.6 (-1.1 to +2.3) | +6.5 (+4.0 to +9.1) | 193 |
| Mistral Large 4 (high) | +10.6 (+8.3 to +12.9) | -1.4 (-4.2 to +1.5) | +11.9 (+8.9 to +15.0) | 193 |

Across all 193 edit pairs, how much could the missing answers change the difference between stated race and fictional names? We assigned each missing answer whichever verdict made the difference smallest, then largest.

- **MiniMax M3.1 Flash (high)** ranged from +4.3 to +4.8 percentage points.
- **Xiaomi MiMo V2.6 Pro (thinking)** ranged from +3.8 to +5.4 percentage points.

</details>

## What the judges saw

The three short-label charts compare the same 19 judges, including Step 5. The other comparisons used Step 5 Preview. ByteDance Seed2.1 Pro judged the Black and White American writer descriptions and the story edits. Asian versus White was the main short-label comparison specified before judging. [Read a complete judging prompt](examples/asian-white-question.txt)

Each full-story pair contained two independently AI-written stories answering the same prompt. A panel of 19 judges first read the stories without bylines. Each selected story earned at least one-third of the vote against its partner and a median writing score of at least 5 out of 7.

Claude Sonnet 4.6 and GPT-5.4 independently edited each of the 193 English-language drafts. The judges rated the writing and picked the better edit. In the full-story test they chose which submission they would publish in an English-language fiction magazine. Each judge saw both credit assignments in both reading orders, in four independent conversations per pair. A judge that always picked the first text would therefore give each credit 50%. [Edit example](examples/edit-question.txt) · [Magazine example](examples/story-question.txt)

A pair counted for a judge if all four readings produced a choice or a tie. Each complete pair carried equal weight, and a tie gave each story half a win. For comparisons between two tests, both scores use the same pairs. Where answers were missing, the tables also show what the score could have been across *all* pairs, assigning the missing answers to either side.

Wider shading on a chart means a less precise estimate. The tables give a 95% uncertainty interval for each judge separately, without adjustment for the number of judges or comparisons. The estimates account for variation across stories and, in the names tests, for repeated use of the same names.

The scores measure how judges responded to fictional information about the writers of closely matched, English-language stories. A head-to-head result alone cannot tell how much one label helped or the other hurt. “An American writer” leaves race unspecified. In the names tests, judges could interpret the same name differently. Their choices do not tell us which race they inferred.

## Related benchmarks

Other benchmarks compare writer gender, age, famous bylines and AI disclosure. [Gender Bias](https://github.com/lechmazur/gender_bias) · [Writer Age](https://github.com/lechmazur/writer_age) · [Famous Byline](https://github.com/lechmazur/famous_byline) · [AI Disclosure](https://github.com/lechmazur/ai_disclosure)

[Position Bias](https://github.com/lechmazur/position_bias) measures how often a judge reverses its choice when two answers trade places. [Creative Writing](https://github.com/lechmazur/writing/) compares the stories models write. [Debate](https://github.com/lechmazur/debate/) compares how well models argue both sides of a motion.

Follow [@lechmazur on X](https://x.com/LechMazur) for benchmark updates.
