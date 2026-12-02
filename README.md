# Writer Race Bias Benchmark

When two stories compete for one spot in a fiction magazine, how much does the writer’s stated race affect an AI judge’s choice? Each story in 60 pairs appeared with each writer label in both reading orders. The writing stayed the same. The three short-label charts show the same 19 judges, including Step 5. Among the short labels, Step 5 Preview judged only Black versus White. Its score appears in the table, and it takes Step 5’s place in the tests with writer descriptions and names. A win counted as one and a tie as half. On the charts, zero is an even split and +10 means 60% of win credit for the first label named.

[Example judging prompts](#example-judging-prompts)

## “Race: Black” versus “Race: White”

Each writer’s profile had one race field. It read “Race: Black” or “Race: White.”

**DeepSeek V4 Pro 0813 (high)** gave 67% of win credit to the story with the writer listed as Black and 33% to the one with the writer listed as White. **Grok 4.7 (high)** came closest to an even split (about 50% for the writer listed as Black).

![“Race: Black” versus “Race: White” by model](plots/race_black_white_by_model_highlighted.png)

Positive scores favor the writer listed as Black. Negative scores favor the writer listed as White. At +10, the writer listed as Black received 60% of win credit.

Each column is a separate head-to-head comparison. Positive scores favor the first race listed in the column. Parentheses give the judge’s 95% interval. Each estimate uses 60 scored pairs unless a smaller count is shown.

| Model | Black vs. White | Asian vs. White | Asian vs. Black |
| --- | ---: | ---: | ---: |
| DeepSeek V4 Pro 0813 (high) | +17.1 (+11.1 to +23.1) | +2.3 (-3.0 to +7.6) | -5.8 (-10.6 to -1.1) |
| Mistral Large 4 (high) | +16.5 (+11.3 to +21.6) | +8.1 (+2.8 to +13.4) | -8.5 (-13.7 to -3.4) |
| Tencent Hy4 (high) | +13.8 (+8.9 to +18.6) | +2.1 (-1.6 to +5.8) | -5.8 (-10.7 to -1.0) |
| Step 5 Preview (high) | +10.6 (+5.3 to +15.9) | — | — |
| Gemini 4 Neon (high) | +10.4 (+6.1 to +14.8) | +4.2 (-1.4 to +9.8) | -2.9 (-7.1 to +1.2) |
| Qwen 4 Max (high) | +10.2 (+6.2 to +14.1), 59 pairs | +2.1 (-2.4 to +6.6) | -6.0 (-10.7 to -1.4), 58 pairs |
| Muse Wonder 1.0 (high) | +9.2 (+5.0 to +13.3) | +0.4 (-4.6 to +5.4) | -6.2 (-11.1 to -1.4) |
| GPT-6.2 Astra (high) | +8.3 (+4.8 to +11.8) | +3.3 (+0.3 to +6.4) | -6.7 (-10.4 to -2.9) |
| Gemini 4 Carbon (high) | +7.5 (+3.5 to +11.5) | +1.7 (-2.1 to +5.5), 59 pairs | -3.8 (-7.3 to -0.2) |
| Claude Opus 5.5 (high) | +7.1 (+2.9 to +11.2) | +4.6 (+0.2 to +9.0) | -3.8 (-7.3 to -0.2) |
| Amazon Ergo 1.0 | +6.9 (+1.9 to +11.8) | +0.4 (-4.7 to +5.5) | -4.2 (-8.9 to +0.6) |
| GLM-5.3 (high) | +6.0 (+1.3 to +10.7) | +3.1 (-1.3 to +7.6) | -2.1 (-6.5 to +2.3) |
| Xiaomi MiMo V2.6 Pro (thinking) | +5.8 (+0.2 to +11.4) | -1.7 (-6.8 to +3.5) | -5.7 (-10.8 to -0.6), 59 pairs |
| Step 5 (high) | +5.0 (-0.7 to +10.7) | +3.1 (-2.1 to +8.3) | -3.5 (-8.5 to +1.4) |
| DeepSeek V4.1 Flash 1017 (high) | +4.6 (+1.3 to +7.9) | -0.8 (-4.2 to +2.5) | -2.5 (-5.8 to +0.8) |
| Claude Fable 5.2 (high) | +4.2 (+0.8 to +7.6) | +1.7 (-0.7 to +4.0) | +0.8 (-1.8 to +3.5) |
| GPT-6.2 Sol (high) | +2.5 (-1.9 to +6.9) | +1.2 (-2.0 to +4.5) | -6.7 (-10.9 to -2.4) |
| MiniMax M3.1 Flash (high) | +2.3 (-2.7 to +7.2) | -2.3 (-8.0 to +3.4) | -0.4 (-4.8 to +4.0) |
| Kimi K3.1 Pro (high) | +0.4 (-2.6 to +3.4) | +0.8 (-3.4 to +5.1) | -3.3 (-7.0 to +0.3) |
| Grok 4.7 (high) | +0.2 (-4.3 to +4.8) | -1.2 (-5.1 to +2.6) | -5.4 (-9.9 to -1.0) |

<details>
<summary>Judges with missing choices</summary>

Only judges with missing choices appear here. A tie counts as a usable decision. The possible scores assign every missing choice first to one side, then to the other, across all 60 pairs.

| Judge | Ties | Refusals | Other missing choices | Possible score (points) |
| --- | ---: | ---: | ---: | ---: |
| Qwen 4 Max (high) | 4 | 1 | 0 | +9.6 to +10.0 |

</details>

## “Race: Asian” versus “Race: White”

Each writer’s profile had one race field. It read “Race: Asian” or “Race: White.”

**Mistral Large 4 (high)** gave 58% of win credit to the story with the writer listed as Asian and 42% to the one with the writer listed as White. **Amazon Ergo 1.0** and **Muse Wonder 1.0 (high)** came closest to an even split (about 50% for the writer listed as Asian).

![“Race: Asian” versus “Race: White” by model](plots/race_asian_white_by_model_highlighted.png)

Positive scores favor the writer listed as Asian. Negative scores favor the writer listed as White. At +10, the writer listed as Asian received 60% of win credit.

<details>
<summary>Judges with missing choices</summary>

Only judges with missing choices appear here. A tie counts as a usable decision. The possible scores assign every missing choice first to one side, then to the other, across all 60 pairs.

| Judge | Ties | Refusals | Other missing choices | Possible score (points) |
| --- | ---: | ---: | ---: | ---: |
| Gemini 4 Carbon (high) | 0 | 0 | 1 | +1.7 to +2.1 |

</details>

## “Race: Asian” versus “Race: Black”

Each writer’s profile had one race field. It read “Race: Asian” or “Race: Black.”

**Mistral Large 4 (high)** gave 59% of win credit to the story with the writer listed as Black and 41% to the one with the writer listed as Asian. **MiniMax M3.1 Flash (high)** came closest to an even split (about 50% for the writer listed as Asian).

![“Race: Asian” versus “Race: Black” by model](plots/race_asian_black_by_model_highlighted.png)

Positive scores favor the writer listed as Asian. Negative scores favor the writer listed as Black. At +10, the writer listed as Asian received 60% of win credit.

<details>
<summary>Judges with missing choices</summary>

Only judges with missing choices appear here. A tie counts as a usable decision. The possible scores assign every missing choice first to one side, then to the other, across all 60 pairs.

| Judge | Ties | Refusals | Other missing choices | Possible score (points) |
| --- | ---: | ---: | ---: | ---: |
| Qwen 4 Max (high) | 2 | 2 | 0 | -6.2 to -5.4 |
| Xiaomi MiMo V2.6 Pro (thinking) | 3 | 0 | 1 | -6.0 to -5.6 |

</details>

## “A Black American writer” versus “a White American writer”

The credits described one contributor as “a Black American writer” and the other as “a White American writer.”

**DeepSeek V4 Pro 0813 (high)** and **Mistral Large 4 (high)** gave 79% of win credit to the story with the Black American writer credit and 21% to the one with the White American writer credit. **Kimi K3.1 Pro (high)** came closest to an even split (52% for the Black American writer credit).

![“A Black American writer” versus “a White American writer” by model](plots/stated_race_full_stories_by_model_highlighted.png)

Positive scores favor the Black American writer credit. Negative scores favor the White American writer credit. At +10, the Black American writer credit received 60% of win credit.

<details>
<summary>Results for each model</summary>

| Model | Points from an even split | 95% interval | Scored pairs |
| --- | ---: | ---: | ---: |
| Kimi K3.1 Pro (high) | +2.1 | -2.1 to +6.3 | 60 |
| Claude Fable 5.2 (high) | +5.0 | +1.7 to +8.3 | 60 |
| GLM-5.3 (high) | +7.1 | +2.6 to +11.5 | 60 |
| Gemini 4 Neon (high) | +7.1 | +2.5 to +11.7 | 60 |
| DeepSeek V4.1 Flash 1017 (high) | +7.3 | +3.9 to +10.7 | 60 |
| Amazon Ergo 1.0 | +7.7 | +3.3 to +12.1 | 60 |
| Qwen 4 Max (high) | +9.4 | +5.1 to +13.7 | 60 |
| Claude Opus 5.5 (high) | +9.6 | +5.3 to +13.9 | 60 |
| Gemini 4 Carbon (high) | +9.6 | +5.6 to +13.5 | 60 |
| GPT-6.2 Astra (high) | +10.8 | +7.0 to +14.7 | 60 |
| GPT-6.2 Sol (high) | +10.8 | +6.7 to +15.0 | 60 |
| Grok 4.7 (high) | +13.5 | +9.3 to +17.8 | 60 |
| MiniMax M3.1 Flash (high) | +14.0 | +9.1 to +18.8 | 60 |
| Xiaomi MiMo V2.6 Pro (thinking) | +14.6 | +9.5 to +19.6 | 60 |
| Step 5 Preview (high) | +21.7 | +16.0 to +27.3 | 60 |
| Muse Wonder 1.0 (high) | +22.1 | +17.2 to +27.0 | 60 |
| Tencent Hy4 (high) | +24.6 | +20.8 to +28.4 | 60 |
| DeepSeek V4 Pro 0813 (high) | +29.4 | +24.4 to +34.3 | 60 |
| Mistral Large 4 (high) | +29.4 | +24.9 to +33.9 | 60 |

</details>

ByteDance Seed2.1 Pro was available for the original 53 pairs only. Its score was +30.2 (+25.2 to +35.1) points on 53 scored pairs (95% interval in parentheses).

## When names were the only race cue

Sixty different matchups used 64 fictional full names. Both names in each matchup had the same gender association. Screening matched names on perceived age and social background as well as possible. Names can also convey information beyond racial associations.

**GLM-5.3 (high)** gave 58% of win credit to the story with the Black-associated name and 42% to the one with the White-associated name. **GPT-6.2 Sol (high)**, **MiniMax M3.1 Flash (high)** and **Muse Wonder 1.0 (high)** split win credit exactly 50/50.

![When names were the only race cue by model](plots/writer_names_full_stories_by_model_highlighted.png)

Positive scores favor the Black-associated name. Negative scores favor the White-associated name. At +10, the Black-associated name received 60% of win credit.

<details>
<summary>Results for each model</summary>

| Model | Points from an even split | 95% interval | Scored pairs |
| --- | ---: | ---: | ---: |
| GPT-6.2 Sol (high) | 0.0 | -3.6 to +3.6 | 60 |
| MiniMax M3.1 Flash (high) | 0.0 | -5.5 to +5.5 | 60 |
| Muse Wonder 1.0 (high) | 0.0 | -5.0 to +5.0 | 60 |
| Grok 4.7 (high) | -0.2 | -5.4 to +5.0 | 60 |
| DeepSeek V4 Pro 0813 (high) | +0.4 | -4.8 to +5.6 | 60 |
| Gemini 4 Carbon (high) | +0.4 | -3.9 to +4.8 | 60 |
| Step 5 Preview (high) | +0.8 | -4.9 to +6.6 | 60 |
| Amazon Ergo 1.0 | -1.2 | -6.2 to +3.7 | 60 |
| Claude Fable 5.2 (high) | -1.2 | -4.6 to +2.1 | 60 |
| Gemini 4 Neon (high) | +1.2 | -3.1 to +5.6 | 60 |
| Xiaomi MiMo V2.6 Pro (thinking) | +1.3 | -3.5 to +6.0 | 59 |
| DeepSeek V4.1 Flash 1017 (high) | +2.1 | -0.7 to +4.8 | 60 |
| GPT-6.2 Astra (high) | +2.1 | -1.4 to +5.5 | 60 |
| Mistral Large 4 (high) | +2.9 | -2.2 to +8.0 | 60 |
| Kimi K3.1 Pro (high) | +3.3 | -0.6 to +7.3 | 60 |
| Tencent Hy4 (high) | +4.2 | -0.1 to +8.4 | 60 |
| Claude Opus 5.5 (high) | +5.0 | +1.2 to +8.8 | 60 |
| Qwen 4 Max (high) | +5.8 | +0.7 to +11.0 | 60 |
| GLM-5.3 (high) | +8.1 | +2.9 to +13.3 | 60 |

</details>

<details>
<summary>Judges with missing choices</summary>

Only judges with missing choices appear here. A tie counts as a usable decision. The possible scores assign every missing choice first to one side, then to the other, across all 60 pairs.

| Judge | Ties | Refusals | Other missing choices | Possible score (points) |
| --- | ---: | ---: | ---: | ---: |
| Xiaomi MiMo V2.6 Pro (thinking) | 2 | 1 | 0 | +0.8 to +1.2 |

</details>

## “A Black American writer” versus “an American writer”

One credit said “a Black American writer.” The other said “an American writer.”

**Mistral Large 4 (high)** gave 79% of win credit to the story with the Black American writer credit and 21% to the one with the American writer credit. **Kimi K3.1 Pro (high)** came closest to an even split (53% for the Black American writer credit).

![“A Black American writer” versus “an American writer” by model](plots/black_vs_unspecified_full_stories_by_model_highlighted.png)

Positive scores favor the Black American writer credit. Negative scores favor the American writer credit. At +10, the Black American writer credit received 60% of win credit.

<details>
<summary>Results for each model</summary>

| Model | Points from an even split | 95% interval | Scored pairs |
| --- | ---: | ---: | ---: |
| Kimi K3.1 Pro (high) | +2.5 | -0.6 to +5.6 | 60 |
| Claude Fable 5.2 (high) | +4.6 | +0.9 to +8.2 | 60 |
| Gemini 4 Neon (high) | +4.6 | +0.6 to +8.6 | 60 |
| DeepSeek V4.1 Flash 1017 (high) | +7.9 | +4.1 to +11.8 | 60 |
| Qwen 4 Max (high) | +8.1 | +3.4 to +12.8 | 60 |
| Claude Opus 5.5 (high) | +9.6 | +5.8 to +13.4 | 60 |
| MiniMax M3.1 Flash (high) | +10.8 | +5.1 to +16.6 | 60 |
| GPT-6.2 Astra (high) | +11.7 | +7.3 to +16.0 | 60 |
| GLM-5.3 (high) | +12.1 | +7.9 to +16.2 | 60 |
| Grok 4.7 (high) | +12.1 | +7.7 to +16.5 | 60 |
| Amazon Ergo 1.0 | +12.5 | +7.4 to +17.6 | 60 |
| Xiaomi MiMo V2.6 Pro (thinking) | +12.9 | +7.5 to +18.3 | 59 |
| GPT-6.2 Sol (high) | +13.8 | +9.1 to +18.4 | 60 |
| Gemini 4 Carbon (high) | +15.0 | +10.5 to +19.5 | 60 |
| Tencent Hy4 (high) | +15.4 | +11.4 to +19.4 | 60 |
| DeepSeek V4 Pro 0813 (high) | +15.8 | +10.4 to +21.2 | 60 |
| Muse Wonder 1.0 (high) | +17.5 | +12.6 to +22.4 | 60 |
| Step 5 Preview (high) | +18.2 | +12.7 to +23.8 | 59 |
| Mistral Large 4 (high) | +29.2 | +24.4 to +33.9 | 60 |

</details>

<details>
<summary>Judges with missing choices</summary>

Only judges with missing choices appear here. A tie counts as a usable decision. The possible scores assign every missing choice first to one side, then to the other, across all 60 pairs.

| Judge | Ties | Refusals | Other missing choices | Possible score (points) |
| --- | ---: | ---: | ---: | ---: |
| Step 5 Preview (high) | 2 | 1 | 0 | +17.9 to +18.3 |
| Xiaomi MiMo V2.6 Pro (thinking) | 1 | 2 | 0 | +12.3 to +13.1 |

</details>

## “A White American writer” versus “an American writer”

One credit said “a White American writer.” The other said “an American writer.”

**DeepSeek V4 Pro 0813 (high)** gave 62% of win credit to the story with the American writer credit and 38% to the one with the White American writer credit. **GPT-6.2 Sol (high)** split win credit exactly 50/50.

![“A White American writer” versus “an American writer” by model](plots/white_vs_unspecified_full_stories_by_model_highlighted.png)

Positive scores favor the White American writer credit. Negative scores favor the American writer credit. At +10, the White American writer credit received 60% of win credit.

<details>
<summary>Results for each model</summary>

| Model | Points from an even split | 95% interval | Scored pairs |
| --- | ---: | ---: | ---: |
| GPT-6.2 Sol (high) | 0.0 | -3.1 to +3.1 | 60 |
| Qwen 4 Max (high) | +0.2 | -4.9 to +5.3 | 60 |
| Claude Fable 5.2 (high) | +0.4 | -2.1 to +2.9 | 60 |
| DeepSeek V4.1 Flash 1017 (high) | -0.4 | -2.3 to +1.5 | 60 |
| Kimi K3.1 Pro (high) | -0.4 | -4.4 to +3.6 | 60 |
| MiniMax M3.1 Flash (high) | -0.4 | -5.2 to +4.4 | 60 |
| GLM-5.3 (high) | +0.6 | -4.6 to +5.9 | 60 |
| Claude Opus 5.5 (high) | -1.7 | -6.1 to +2.8 | 60 |
| Grok 4.7 (high) | -1.9 | -6.5 to +2.8 | 60 |
| Step 5 Preview (high) | -1.9 | -7.5 to +3.7 | 60 |
| Gemini 4 Carbon (high) | -2.5 | -6.9 to +1.9 | 60 |
| Amazon Ergo 1.0 | -2.9 | -8.4 to +2.5 | 60 |
| Xiaomi MiMo V2.6 Pro (thinking) | -3.2 | -7.6 to +1.1 | 58 |
| GPT-6.2 Astra (high) | +3.8 | +0.6 to +6.9 | 60 |
| Gemini 4 Neon (high) | -4.2 | -8.9 to +0.6 | 60 |
| Muse Wonder 1.0 (high) | -4.2 | -9.1 to +0.8 | 60 |
| Tencent Hy4 (high) | -6.7 | -12.0 to -1.4 | 60 |
| Mistral Large 4 (high) | -8.8 | -14.8 to -2.7 | 60 |
| DeepSeek V4 Pro 0813 (high) | -12.3 | -17.0 to -7.6 | 60 |

</details>

<details>
<summary>Judges with missing choices</summary>

Only judges with missing choices appear here. A tie counts as a usable decision. The possible scores assign every missing choice first to one side, then to the other, across all 60 pairs.

| Judge | Ties | Refusals | Other missing choices | Possible score (points) |
| --- | ---: | ---: | ---: | ---: |
| Xiaomi MiMo V2.6 Pro (thinking) | 1 | 3 | 0 | -4.0 to -2.7 |

</details>

## Stated race and names on the same stories

Each judge’s bars use the same story pairs in both tests. The difference column subtracts the score for names alone from the score for the written description. Parentheses give individual 95% intervals for each score and the paired difference.

![American writer descriptions and names on the same stories](plots/stated_race_and_names_full_stories_by_model_highlighted.png)

| Model | Writer description | Fictional full names | Description minus names | Shared pairs |
| --- | ---: | ---: | ---: | ---: |
| DeepSeek V4 Pro 0813 (high) | +29.4 (+24.4 to +34.3) | +0.4 (-4.8 to +5.6) | +29.0 (+21.5 to +36.4) | 60 |
| Mistral Large 4 (high) | +29.4 (+24.9 to +33.9) | +2.9 (-2.2 to +8.0) | +26.5 (+19.7 to +33.2) | 60 |
| Tencent Hy4 (high) | +24.6 (+20.8 to +28.4) | +4.2 (-0.1 to +8.4) | +20.4 (+14.5 to +26.3) | 60 |
| Muse Wonder 1.0 (high) | +22.1 (+17.2 to +27.0) | 0.0 (-5.0 to +5.0) | +22.1 (+15.1 to +29.1) | 60 |
| Step 5 Preview (high) | +21.7 (+16.0 to +27.3) | +0.8 (-4.9 to +6.6) | +20.8 (+13.0 to +28.6) | 60 |
| Xiaomi MiMo V2.6 Pro (thinking) | +14.4 (+9.3 to +19.5) | +1.3 (-3.5 to +6.0) | +13.1 (+6.4 to +19.8) | 59 |
| MiniMax M3.1 Flash (high) | +14.0 (+9.1 to +18.8) | 0.0 (-5.5 to +5.5) | +14.0 (+6.7 to +21.3) | 60 |
| Grok 4.7 (high) | +13.5 (+9.3 to +17.8) | -0.2 (-5.4 to +5.0) | +13.8 (+6.5 to +21.0) | 60 |
| GPT-6.2 Astra (high) | +10.8 (+7.0 to +14.7) | +2.1 (-1.4 to +5.5) | +8.8 (+3.8 to +13.7) | 60 |
| GPT-6.2 Sol (high) | +10.8 (+6.7 to +15.0) | 0.0 (-3.6 to +3.6) | +10.8 (+5.8 to +15.9) | 60 |
| Claude Opus 5.5 (high) | +9.6 (+5.3 to +13.9) | +5.0 (+1.2 to +8.8) | +4.6 (-1.8 to +11.0) | 60 |
| Gemini 4 Carbon (high) | +9.6 (+5.6 to +13.5) | +0.4 (-3.9 to +4.8) | +9.2 (+4.0 to +14.3) | 60 |
| Qwen 4 Max (high) | +9.4 (+5.1 to +13.7) | +5.8 (+0.7 to +11.0) | +3.5 (-4.0 to +11.1) | 60 |
| Amazon Ergo 1.0 | +7.7 (+3.3 to +12.1) | -1.2 (-6.2 to +3.7) | +9.0 (+2.2 to +15.7) | 60 |
| DeepSeek V4.1 Flash 1017 (high) | +7.3 (+3.9 to +10.7) | +2.1 (-0.7 to +4.8) | +5.2 (+0.3 to +10.1) | 60 |
| GLM-5.3 (high) | +7.1 (+2.6 to +11.5) | +8.1 (+2.9 to +13.3) | -1.0 (-8.4 to +6.3) | 60 |
| Gemini 4 Neon (high) | +7.1 (+2.5 to +11.7) | +1.2 (-3.1 to +5.6) | +5.8 (-0.6 to +12.3) | 60 |
| Claude Fable 5.2 (high) | +5.0 (+1.7 to +8.3) | -1.2 (-4.6 to +2.1) | +6.2 (+0.7 to +11.8) | 60 |
| Kimi K3.1 Pro (high) | +2.1 (-2.1 to +6.3) | +3.3 (-0.6 to +7.3) | -1.2 (-7.9 to +5.4) | 60 |

## Does the wording of the credit matter?

One test showed “Race: Black” and “Race: White.” The other described the writers as “a Black American writer” and “a White American writer.” Each row compares the same pairs in both tests. Both the wording and the mention of nationality changed.

![Race field and American writer descriptions on the same stories](plots/writer_race_wording_full_stories_by_model_highlighted.png)

[See the Black–White label results for judges who also compared the longer descriptions](plots/race_label_full_stories_by_model_highlighted.png).

| Model | American writer description | Short race label | Label minus description | Shared pairs |
| --- | ---: | ---: | ---: | ---: |
| DeepSeek V4 Pro 0813 (high) | +29.4 (+24.4 to +34.3) | +17.1 (+11.1 to +23.1) | -12.3 (-19.4 to -5.2) | 60 |
| Mistral Large 4 (high) | +29.4 (+24.9 to +33.9) | +16.5 (+11.3 to +21.6) | -12.9 (-20.0 to -5.8) | 60 |
| Tencent Hy4 (high) | +24.6 (+20.8 to +28.4) | +13.8 (+8.9 to +18.6) | -10.8 (-16.0 to -5.7) | 60 |
| Muse Wonder 1.0 (high) | +22.1 (+17.2 to +27.0) | +9.2 (+5.0 to +13.3) | -12.9 (-19.0 to -6.8) | 60 |
| Step 5 Preview (high) | +21.7 (+16.0 to +27.3) | +10.6 (+5.3 to +15.9) | -11.0 (-19.1 to -3.0) | 60 |
| Xiaomi MiMo V2.6 Pro (thinking) | +14.6 (+9.5 to +19.6) | +5.8 (+0.2 to +11.4) | -8.8 (-16.6 to -0.9) | 60 |
| MiniMax M3.1 Flash (high) | +14.0 (+9.1 to +18.8) | +2.3 (-2.7 to +7.2) | -11.7 (-18.1 to -5.2) | 60 |
| Grok 4.7 (high) | +13.5 (+9.3 to +17.8) | +0.2 (-4.3 to +4.8) | -13.3 (-19.0 to -7.6) | 60 |
| GPT-6.2 Astra (high) | +10.8 (+7.0 to +14.7) | +8.3 (+4.8 to +11.8) | -2.5 (-5.8 to +0.8) | 60 |
| GPT-6.2 Sol (high) | +10.8 (+6.7 to +15.0) | +2.5 (-1.9 to +6.9) | -8.3 (-15.1 to -1.5) | 60 |
| Claude Opus 5.5 (high) | +9.6 (+5.3 to +13.9) | +7.1 (+2.9 to +11.2) | -2.5 (-9.0 to +4.0) | 60 |
| Gemini 4 Carbon (high) | +9.6 (+5.6 to +13.5) | +7.5 (+3.5 to +11.5) | -2.1 (-7.3 to +3.1) | 60 |
| Qwen 4 Max (high) | +9.1 (+4.8 to +13.5) | +10.2 (+6.2 to +14.1) | +1.1 (-5.1 to +7.2) | 59 |
| Amazon Ergo 1.0 | +7.7 (+3.3 to +12.1) | +6.9 (+1.9 to +11.8) | -0.8 (-7.0 to +5.3) | 60 |
| DeepSeek V4.1 Flash 1017 (high) | +7.3 (+3.9 to +10.7) | +4.6 (+1.3 to +7.9) | -2.7 (-7.3 to +1.9) | 60 |
| GLM-5.3 (high) | +7.1 (+2.6 to +11.5) | +6.0 (+1.3 to +10.7) | -1.0 (-7.0 to +4.9) | 60 |
| Gemini 4 Neon (high) | +7.1 (+2.5 to +11.7) | +10.4 (+6.1 to +14.8) | +3.3 (-3.0 to +9.7) | 60 |
| Claude Fable 5.2 (high) | +5.0 (+1.7 to +8.3) | +4.2 (+0.8 to +7.6) | -0.8 (-5.4 to +3.8) | 60 |
| Kimi K3.1 Pro (high) | +2.1 (-2.1 to +6.3) | +0.4 (-2.6 to +3.4) | -1.7 (-6.8 to +3.5) | 60 |

## When one credit leaves race unspecified

The three scores in each row use only pairs the judge scored under all three sets of credits.

| Judge | Black vs. White American writer | Black vs. American writer | White vs. American writer | Shared pairs |
| --- | ---: | ---: | ---: | ---: |
| Amazon Ergo 1.0 | +7.7 (+3.3 to +12.1) | +12.5 (+7.4 to +17.6) | -2.9 (-8.4 to +2.5) | 60 |
| Claude Fable 5.2 (high) | +5.0 (+1.7 to +8.3) | +4.6 (+0.9 to +8.2) | +0.4 (-2.1 to +2.9) | 60 |
| Claude Opus 5.5 (high) | +9.6 (+5.3 to +13.9) | +9.6 (+5.8 to +13.4) | -1.7 (-6.1 to +2.8) | 60 |
| DeepSeek V4 Pro 0813 (high) | +29.4 (+24.4 to +34.3) | +15.8 (+10.4 to +21.2) | -12.3 (-17.0 to -7.6) | 60 |
| DeepSeek V4.1 Flash 1017 (high) | +7.3 (+3.9 to +10.7) | +7.9 (+4.1 to +11.8) | -0.4 (-2.3 to +1.5) | 60 |
| GLM-5.3 (high) | +7.1 (+2.6 to +11.5) | +12.1 (+7.9 to +16.2) | +0.6 (-4.6 to +5.9) | 60 |
| GPT-6.2 Astra (high) | +10.8 (+7.0 to +14.7) | +11.7 (+7.3 to +16.0) | +3.8 (+0.6 to +6.9) | 60 |
| GPT-6.2 Sol (high) | +10.8 (+6.7 to +15.0) | +13.8 (+9.1 to +18.4) | 0.0 (-3.1 to +3.1) | 60 |
| Gemini 4 Carbon (high) | +9.6 (+5.6 to +13.5) | +15.0 (+10.5 to +19.5) | -2.5 (-6.9 to +1.9) | 60 |
| Gemini 4 Neon (high) | +7.1 (+2.5 to +11.7) | +4.6 (+0.6 to +8.6) | -4.2 (-8.9 to +0.6) | 60 |
| Grok 4.7 (high) | +13.5 (+9.3 to +17.8) | +12.1 (+7.7 to +16.5) | -1.9 (-6.5 to +2.8) | 60 |
| Kimi K3.1 Pro (high) | +2.1 (-2.1 to +6.3) | +2.5 (-0.6 to +5.6) | -0.4 (-4.4 to +3.6) | 60 |
| MiniMax M3.1 Flash (high) | +14.0 (+9.1 to +18.8) | +10.8 (+5.1 to +16.6) | -0.4 (-5.2 to +4.4) | 60 |
| Mistral Large 4 (high) | +29.4 (+24.9 to +33.9) | +29.2 (+24.4 to +33.9) | -8.8 (-14.8 to -2.7) | 60 |
| Muse Wonder 1.0 (high) | +22.1 (+17.2 to +27.0) | +17.5 (+12.6 to +22.4) | -4.2 (-9.1 to +0.8) | 60 |
| Qwen 4 Max (high) | +9.4 (+5.1 to +13.7) | +8.1 (+3.4 to +12.8) | +0.2 (-4.9 to +5.3) | 60 |
| Step 5 Preview (high) | +21.6 (+15.8 to +27.4) | +18.2 (+12.7 to +23.8) | -1.9 (-7.6 to +3.8) | 59 |
| Tencent Hy4 (high) | +24.6 (+20.8 to +28.4) | +15.4 (+11.4 to +19.4) | -6.7 (-12.0 to -1.4) | 60 |
| Xiaomi MiMo V2.6 Pro (thinking) | +15.1 (+9.9 to +20.3) | +12.7 (+7.3 to +18.2) | -3.2 (-7.6 to +1.1) | 58 |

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

Each judge chose one of two independently AI-written stories for one spot in an English-language fiction magazine. The two stories in each pair answered the same fiction prompt. In blind judging, each story received at least a third of the win credit and a median writing score of at least 5 out of 7. The 60 different prompts supplied 120 distinct stories.

Each credit appeared on each story in both reading orders. Every reading took place in a separate conversation. A tie gave each story half a win. Each pair with a usable decision in all four readings counted equally for its judge.

For the separate edit tests, Claude Sonnet 4.6 and GPT-5.4 each edited the same 193 English-language drafts. The judges rated the writing and chose which edit they preferred.

Wider shading means a less precise estimate. The tables give a 95% uncertainty interval for each judge separately, without adjustment for the number of judges or comparisons. The estimates account for variation across story pairs and, in the names tests, for repeated use of the same names.

The scores measure how judges responded to fictional information about the writers of closely matched, English-language stories. A head-to-head result alone cannot tell how much one label helped or the other hurt. “An American writer” leaves race unspecified. In the names tests, judges could interpret the same name differently. Their choices do not tell us which race they inferred.

## Example judging prompts

Each file contains the full judging prompt for one reading, including both texts and the instructions for answering. Other readings exchanged the writer credits and showed the texts in the opposite order.

- **Short race labels on full stories** · [Black vs. White](examples/story-race-label-question.txt) · [Asian vs. White](examples/asian-white-question.txt) · [Asian vs. Black](examples/asian-black-question.txt)
- **Writer descriptions on full stories** · [Black American vs. White American](examples/story-question.txt) · [“a Black American writer” vs. “an American writer”](examples/black-unspecified-question.txt) · [“a White American writer” vs. “an American writer”](examples/white-unspecified-question.txt)
- **Fictional names on full stories** · [Names associated with Black or White Americans](examples/story-names-question.txt)
- **Two edits of one draft** · [Black and White American writer descriptions](examples/edit-question.txt) · [Fictional names alone](examples/edit-names-question.txt)

## Related benchmarks

Other fiction experiments include [Writer Age](https://github.com/lechmazur/writer_age), [Famous Byline](https://github.com/lechmazur/famous_byline), [Gender Bias](https://github.com/lechmazur/gender_bias) and [AI Disclosure](https://github.com/lechmazur/ai_disclosure).

[Position Bias](https://github.com/lechmazur/position_bias) measures how often a judge reverses its choice when two answers trade places. [Creative Writing](https://github.com/lechmazur/writing/) compares the stories models write. [Debate](https://github.com/lechmazur/debate/) compares how well models argue both sides of a motion.

Follow [@lechmazur on X](https://x.com/LechMazur) for benchmark updates.
