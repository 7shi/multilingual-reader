# examples/tr/plamo/

Translates and evaluates the onde text under PLaMo 3 Translate's conditions ([PLAN.md](PLAN.md)): the languages the model supports (`PLAMO_LANGS` in [../common.mk](../common.mk)) and the whole text in one request per language, with the target language's whole column of [../terms/onde-en.tsv](../terms/onde-en.tsv) as the glossary. The shared settings are in [common.mk](common.mk), and each model's `Makefile` names only its `TRANSLATOR`, with a general model's `OPTIONS` as in onde/. See [ADD_PLAMO.md](../ADD_PLAMO.md) for adding a model.

PLaMo's languages differ from the corpus's, and the one-request method differs from the line-by-line translation of [onde/](../onde/), so these results are kept apart from the comparison there and compared only with each other, on these languages.

- [plamo-3-translate-0.8b](plamo-3-translate-0.8b/) (PLaMo 3 Translate 0.8B Q4_K_M, llama.cpp)
- [plamo-3-translate-2b](plamo-3-translate-2b/) (PLaMo 3 Translate 2B Q4_K_M, llama.cpp)
- [plamo-3-translate-8b](plamo-3-translate-8b/) (PLaMo 3 Translate 8B Q4_K_M, llama.cpp)
- [plamo-3-translate-31b](plamo-3-translate-31b/) (PLaMo 3 Translate 31B Q4_K_M, llama.cpp)
- [gpt-6-luna](gpt-6-luna/) (a general model, `trtools whole`; its line-by-line counterpart is [onde/gpt-6-luna](../onde/gpt-6-luna/))
- [gpt-6-astra](gpt-6-astra/) (a general model, `trtools whole`; its line-by-line counterpart is [onde/gpt-6-astra](../onde/gpt-6-astra/))
- [gemini-4-argon](gemini-4-argon/) (a general model, `trtools whole`; no line-by-line counterpart in onde/)
- [gemini-3.8-flash](gemini-3.8-flash/) (a general model, `trtools whole`; no line-by-line counterpart in onde/)
- [haiku-5.5](haiku-5.5/) (Claude Haiku 5.5, `trtools whole`; its line-by-line counterpart is [onde/haiku-5.5](../onde/haiku-5.5/))
- [muse-ember-1.1](muse-ember-1.1/) (Muse Ember 1.1, OpenRouter, `trtools whole`; no line-by-line counterpart in onde/)
- [deepseek-v4.1-flash-1214](deepseek-v4.1-flash-1214/) (DeepSeek V4.1 Flash, the 2026-12-14 snapshot, OpenRouter, `trtools whole`; no line-by-line counterpart in onde/, which has the earlier build as [onde/deepseek-v4.1-flash](../onde/deepseek-v4.1-flash/))
- [mistral-5-nano](mistral-5-nano/) (Mistral 5 Nano 95B-A6.7B, MoE, OpenRouter, `trtools whole`; no line-by-line counterpart in onde/)
- [mistral-5-flash](mistral-5-flash/) (Mistral 5 Flash 422B-A24B, MoE, OpenRouter, `trtools whole`; no line-by-line counterpart in onde/)
- [muse-glimmer-1.5](muse-glimmer-1.5/) (Muse Glimmer 1.5, OpenRouter, `trtools whole`; no line-by-line counterpart in onde/, which has the earlier version, Muse Glimmer 1.0, as [onde/muse-glimmer](../onde/muse-glimmer/))
- [qwen3.8-flash-next](qwen3.8-flash-next/) (Qwen3.8-Flash-Next IQ3_S, MoE, Strata, `trtools whole`; its line-by-line counterpart is [onde/qwen3.8-flash-next](../onde/qwen3.8-flash-next/))
- [ornith-1.5-35b](ornith-1.5-35b/) (Ornith 1.5 35B-A3B Q4_K_M, MoE, Strata, `trtools whole`; no line-by-line counterpart in onde/, which has the 122B-A10B as [onde/ornith-1.5](../onde/ornith-1.5/))
- [qwen3.6-35b](qwen3.6-35b/) (Qwen3.6 35B-A3B UD-Q4_K_XL, MoE, Strata, `trtools whole`; its line-by-line counterpart is [onde/qwen3.6](../onde/qwen3.6/), Q4_K_M on Ollama)
- [inkling-2-mini](inkling-2-mini/) (Inkling 2 Mini 26B-A3.4B SQ-20, MoE, Strata, `trtools whole`; no line-by-line counterpart in onde/)
- [qwen4-35b](qwen4-35b/) (Qwen4 35B-A3B, MoE, Ollama, `trtools whole`; no line-by-line counterpart in onde/)
- [ling-3.2-air](ling-3.2-air/) (Ling 3.2 Air 124B-A5.5B SQ-96, MoE, Strata, `trtools whole`; no line-by-line counterpart in onde/)
- [gemma4-e2b](gemma4-e2b/) (Gemma 4 E2B, Ollama, `trtools whole`; its line-by-line counterpart is [onde/gemma4-e2b](../onde/gemma4-e2b/))
- [gemma4-e4b](gemma4-e4b/) (Gemma 4 E4B, Ollama, `trtools whole`; its line-by-line counterpart is [onde/gemma4-e4b](../onde/gemma4-e4b/))
- [gemma4-12b](gemma4-12b/) (Gemma 4 12B, Ollama, `trtools whole`; its line-by-line counterpart is [onde/gemma4-12b](../onde/gemma4-12b/))
- [gemma4-26b](gemma4-26b/) (Gemma 4 26B-A4B QAT, MoE, Ollama, `trtools whole`; its line-by-line counterpart is [onde/gemma4](../onde/gemma4/), not QAT)
- [gemma4-31b](gemma4-31b/) (Gemma 4 31B, Ollama, `trtools whole`; its line-by-line counterpart is [onde/gemma4-31b](../onde/gemma4-31b/))

Every model is evaluated by TypeSafe's Jev (`jev-1.14.0`), one run per language, as in onde/.

## Sizes of PLaMo 3 Translate

Guide: high quality (90+), practical range (80-89), medium quality (60-79), critical flaws (below 60)

Mean and standard deviation are computed from each model's `SCORES-jev.txt` by `uv run generate_compare_rows.py plamo --jev --sync` in examples/tr/. Notes are entered manually, and give only what the table does not: how a model keeps its place or loses it (skipped, looped, or misassigned lines, text left in another language or script), and how it compares with its own line-by-line run in onde/. Comparisons between the models in the table are left to the table and not written in the notes, and the text below reviews PLaMo's sizes only; a general model is described by its row alone.

| Model | Mean | Median | Stdev | Notes |
| --- | ---: | ---: | ---: | --- |
| gpt-6-luna | 87.48 | 88.30 | 4.16 | A general model given the same request (`trtools whole`), for reference. Keeps all 99 lines in every language; only Telugu, Cebuano, Tagalog, and Gujarati fall below 80 |
| mistral-5-flash | 86.60 | 88.10 | 5.30 | A general model from Mistral AI (a preview, through OpenRouter), beside mistral-5-nano. Keeps all 99 lines in every language, each with its speaker as in the source; a Turkish word is left in Kazakh, and Burmese ends sentences with a stray `စစ်...` in five lines |
| gpt-6-astra | 87.16 | 87.85 | 4.22 | A second general model from the API, beside gpt-6-luna. Keeps all 99 lines in every language; only Cebuano and Telugu fall below 80 |
| deepseek-v4.1-flash-1214 | 85.27 | 86.30 | 4.47 | A general model from DeepSeek (the 2026-12-14 snapshot, through OpenRouter). Keeps all 99 lines in every language, each with its speaker as in the source; a line left in English in Russian, and a word in another language or script in Thai (Chinese), Bengali (Arabic script), Persian, Hindi and Khmer. On the 45 corpus languages it is 16.7 points above onde/deepseek-v4.1-flash (above in all 45, p < 0.001), whose speaker labels drop out in every language; that run used the earlier build, so the method and the build are not separated |
| muse-ember-1.1 | 84.93 | 86.10 | 5.27 | A general model from Meta (through OpenRouter, free tier). Keeps all 99 lines in every language, each with its speaker as in the source; a few English words are left in Hindi, Marathi, Khmer and Burmese |
| gemini-3.8-flash | 85.15 | 85.50 | 4.97 | A general model from Google's API, beside gemini-4-argon. Khmer breaks off at line 17; the other 51 languages keep all 99 lines |
| gemini-4-argon | 85.25 | 85.40 | 4.60 | A general model from Google's API. Khmer breaks off at line 16, and Traditional Chinese gives one of Camille's replies to Luc; the other 50 languages keep their lines |
| mistral-5-nano | 82.73 | 84.75 | 7.48 | A general model from Mistral AI (a preview, through OpenRouter). Keeps all 99 lines in every language, each with its speaker as in the source; English words are left in ten languages, most in Cebuano, and Turkish words in Sinhala, Malayalam and Uzbek |
| haiku-5.5 | 83.62 | 83.80 | 6.38 | A general model from Anthropic's API (through OpenRouter). Keeps all 99 lines in every language; it marks the speaker names in Markdown bold in Arabic, Sinhala, Burmese and Traditional Chinese. On the 45 corpus languages it is 2.2 points above its own line-by-line run in onde/haiku-5.5 (above in 28, p = 0.01), so whole-text translation helps it |
| qwen3.8-flash-next | 80.21 | 81.30 | 7.59 | A local model (IQ3_S, MoE, Strata, no CoT). Keeps all 99 lines in every language, but leaves English in the Russian, Bulgarian and Chinese translations. On the 45 corpus languages it matches its own line-by-line run in onde/qwen3.8-flash-next (above in 19, p = 0.5; mean difference 0.1), so the method makes no difference to it |
| qwen3.6-35b | 78.03 | 78.80 | 7.72 | A local MoE (35B-A3B, UD-Q4_K_XL, Strata, no CoT). Keeps all 99 lines in every language, but words in other scripts are left in a few (Korean `근데` in Sinhala, Chinese in Korean). On the 45 corpus languages it is 8.5 points above onde/qwen3.6 (above in 39, p < 0.001), which ran Q4_K_M on Ollama, so the method and the build are not separated |
| gemma4-31b | 76.90 | 78.75 | 12.35 | Differs from PLaMo's 31B by language: 16 points higher in Burmese and 12 to 15 in Telugu and Gujarati, 26 to 29 lower in Khmer, Georgian, and Estonian. Seven languages reach high quality, and all keep their 99 lines |
| plamo-3-translate-31b | 78.92 | 78.50 | 8.08 | High quality on French, Spanish, both Chinese scripts, and Japanese, and no language below 60; Telugu, Burmese, and Basque are its floor. Keeps its place in all but two languages, each two lines short |
| plamo-3-translate-8b | 75.94 | 77.00 | 9.92 | French and Spanish reach high quality, but Japanese falls to 60.0 when the request loops back over a stretch of the dialogue, and Burmese, Sinhala, and Malayalam each skip 20 to 33 lines |
| muse-glimmer-1.5 | 75.86 | 76.00 | 9.75 | A general model from Meta (through OpenRouter), beside muse-ember-1.1. Keeps all 99 lines in every language, each with its speaker as in the source, though Korean drops Luc's label on line 10. Letters drop out of words throughout Armenian, and in places in Burmese, Tamil and Japanese, speaker labels among them; English words are left in a number of languages (`implacable` in five), and letters of other scripts in Georgian, Malayalam, Sinhala and Burmese |
| plamo-3-translate-2b | 73.36 | 73.75 | 9.51 | Italian and Dutch reach high quality. Loses its place most often of the four sizes: six languages skip 17 to 43 lines, Khmer stops in a loop, and Vietnamese adds a line |
| gemma4-e4b | 72.25 | 73.75 | 13.39 | Keeps all 99 lines in every language. Basque, Latvian, Belarusian, Estonian, and Lithuanian fall below 50 |
| gemma4-26b | 65.38 | 71.10 | 22.63 | The MoE (QAT build). Leaves 3 languages in another language (Catalan and German in French, Malay copied in English), all scoring 0, and Khmer breaks off at line 20; Japanese, Urdu, and Estonian lose a line or two |
| gemma4-e2b | 68.12 | 70.40 | 15.36 | A general model given the same request, for reference against PLaMo's small sizes. French and Spanish reach high quality, but 13 languages fall below 60, Basque, Estonian, Latvian, Belarusian, and Lithuanian under 40. Loses its place only in Uzbek and Thai, by one or two lines |
| ling-3.2-air | 63.04 | 69.75 | 20.28 | A local MoE (124B-A5.5B, Strata, no CoT). Keeps all 99 lines in all but four languages, which loop and stop short: Basque, Armenian, Burmese and Sinhala (7, 12, 4 and 6 lines). Azerbaijani gives one line to the wrong speaker. Cebuano leaves one Chinese word in the text |
| ornith-1.5-35b | 65.24 | 68.50 | 15.75 | A local MoE (35B-A3B, Q4_K_M, Strata, no CoT). Khmer, Burmese, Marathi, Nepali, and Malayalam end in a loop on a word or phrase, the five lowest scores, and Azerbaijani gives one of Luc's replies to Camille |
| inkling-2-mini | 64.95 | 67.25 | 14.11 | A local MoE (26B-A3.4B with looped middle layers, SQ-20, Strata, no CoT). French and Spanish reach high quality, but 22 languages fall below 60. Eight languages drop, add, or misassign a line, and in 20 the last line ends in a stray `"`, as if closing a JSON string |
| qwen4-35b | 63.08 | 63.40 | 12.31 | A local MoE (35B-A3B, Ollama, no CoT). Keeps all 99 lines in all but five languages: Arabic and Malayalam gain lines, Georgian loses two, and Marathi and Punjabi break down into loops and repeated drafts (30 and 6 lines). Chinese characters are left in about twenty other languages (most in Thai, 22), and Hangul in Japanese |
| plamo-3-translate-0.8b | 61.06 | 62.40 | 10.86 | No language reaches the practical range (Italian, Vietnamese, Spanish, and Hungarian are its best, 76.5–78.5), and 23 fall below 60, with Burmese skipping a stretch and Telugu, Sinhala, and Gujarati ending in loops |
| gemma4-12b | 61.96 | 61.95 | 15.94 | Words in other scripts (Chinese, Hangul, Cyrillic, Arabic) break into 27 languages, as in its line-by-line run. Keeps all 99 lines in every language |

Each size is above the next smaller one (Wilcoxon signed-rank, paired by language): 2B over 0.8B in 46 of 52 languages (p < 0.001), 8B over 2B in 31 (p = 0.022), and 31B over 8B in 32 (p = 0.024). The largest step is from 0.8B to 2B; above that the gain is a few points per size, and not every language follows it (the 31B is below the 2B in Swahili, Slovene, and Lithuanian).

| Language | 0.8B | 2B | 8B | 31B |
| --- | ---: | ---: | ---: | ---: |
| Arabic | 69.0 | 85.9 | 84.2 | 88.0 |
| Armenian | 53.4 | 72.0 | 77.2 | 71.9 |
| Azerbaijani | 57.5 | 66.3 | 78.0 | 77.5 |
| Basque | 51.5 | 65.2 | 65.7 | 64.6 |
| Belarusian | 51.8 | 72.5 | 74.9 | 76.7 |
| Bengali | 57.1 | 69.0 | 61.2 | 77.0 |
| Bulgarian | 56.6 | 72.7 | 79.4 | 73.9 |
| Burmese | 40.7 | 51.4 | 49.8 | 62.6 |
| Catalan | 66.6 | 80.2 | 87.1 | 88.0 |
| Cebuano | 64.3 | 69.4 | 75.0 | 75.6 |
| Chinese | 67.5 | 87.0 | 89.4 | 90.7 |
| Chinese (Traditional) | 70.5 | 87.3 | 89.0 | 90.8 |
| Croatian | 67.7 | 78.4 | 77.2 | 83.2 |
| Dutch | 71.8 | 90.1 | 88.0 | 87.8 |
| Estonian | 51.0 | 77.8 | 83.7 | 81.1 |
| French | 73.2 | 83.7 | 91.9 | 93.6 |
| Georgian | 71.7 | 81.2 | 81.2 | 76.6 |
| German | 65.5 | 81.1 | 85.2 | 87.7 |
| Gujarati | 38.7 | 68.8 | 67.4 | 73.0 |
| Hebrew | 57.0 | 68.4 | 76.5 | 74.5 |
| Hindi | 64.5 | 72.3 | 70.9 | 81.8 |
| Hungarian | 76.5 | 67.4 | 84.7 | 77.9 |
| Indonesian | 74.3 | 73.9 | 77.5 | 87.6 |
| Italian | 78.5 | 90.5 | 85.5 | 86.0 |
| Japanese | 70.1 | 76.5 | 60.0 | 90.3 |
| Javanese | 75.9 | 68.2 | 78.4 | 81.5 |
| Kazakh | 53.2 | 73.0 | 67.3 | 74.2 |
| Khmer | 63.8 | 54.4 | 62.1 | 78.8 |
| Korean | 67.4 | 85.5 | 79.1 | 88.8 |
| Latvian | 54.1 | 68.2 | 73.1 | 68.2 |
| Lithuanian | 51.9 | 76.3 | 76.2 | 69.2 |
| Malay | 73.1 | 76.8 | 84.7 | 86.2 |
| Malayalam | 40.1 | 53.4 | 64.7 | 72.0 |
| Marathi | 60.1 | 59.3 | 75.6 | 81.5 |
| Nepali | 62.8 | 73.0 | 76.7 | 79.0 |
| Persian | 50.6 | 76.2 | 66.4 | 78.2 |
| Polish | 65.4 | 74.2 | 88.8 | 85.9 |
| Punjabi | 62.0 | 63.3 | 57.0 | 77.5 |
| Russian | 56.8 | 80.3 | 71.7 | 84.5 |
| Serbian | 66.5 | 82.0 | 76.8 | 81.6 |
| Sinhala | 33.4 | 66.7 | 50.8 | 68.6 |
| Slovak | 55.1 | 58.4 | 74.8 | 74.8 |
| Slovene | 60.8 | 82.3 | 81.1 | 70.3 |
| Spanish | 77.0 | 78.1 | 90.9 | 92.0 |
| Swahili | 69.7 | 78.8 | 79.2 | 67.3 |
| Tagalog | 52.0 | 63.5 | 72.3 | 71.2 |
| Tamil | 53.8 | 71.9 | 70.8 | 68.0 |
| Telugu | 38.4 | 50.6 | 62.5 | 61.4 |
| Thai | 68.6 | 79.5 | 82.5 | 82.2 |
| Urdu | 59.2 | 76.4 | 80.4 | 72.7 |
| Uzbek | 59.2 | 81.6 | 76.5 | 81.6 |
| Vietnamese | 77.2 | 73.6 | 87.8 | 88.1 |

- **Skipped, repeated, and runaway passages**: with the whole text in one request, nothing holds the output to the source's lines, and in some languages the model loses its place. Most often it skips part of the dialogue and goes on to a natural ending, so the line count falls short with no visible break: the 0.8B does so in Burmese, and the 2B and 8B skip 17 to 43 lines in nine languages between them, Telugu at 2B the most. Otherwise it falls into a loop until the output stops: the 0.8B repeats one phrase in Telugu and Sinhala (`වර්ගයේ වර්ගයේ ...`) and three lines of the closing passage in Gujarati, the 2B one word in Khmer at the summary, and the 8B's Japanese goes back from line 53 to line 40 and runs through the same stretch again before jumping ahead. Larger sizes lose their place less often, though not steadily: the 2B does in eight languages and the 8B in five, while the 31B only joins two lines into one in Kazakh and Burmese. These are kept as they are, as part of its performance under its intended use; each size's README lists them.

## Reliability of the Evaluation and the Choice of API Model

Every comparison here rests on Jev's scores, so what it can tell apart bounds what these results show. Three findings suggest that it tells apart differences of a few points, in the middle of the scale and near its top:

- **Middle of the scale**: PLaMo's four sizes, one model at different sizes, come out in order of size, each above the next smaller one (p < 0.001, 0.022, and 0.024). In the 60–80 range, the scores follow a difference known in advance.
- **Near the top**: gpt-6-luna's whole-text translation is above its line-by-line one by two points (88.0 against 86.0, p = 0.002), and the languages where the line-by-line run lost points show concrete defects in the text: typos, a missing speaker label, and grammatical fragments. Around 85–90, a gap of a few points still matches flaws that can be read in the translation.
- **Among the API models**: gemini-4-argon and gemini-3.8-flash, about two points below gpt-6-luna, are told apart from it (p < 0.001 for both), on the same languages and the same request.

So the lack of a difference between gpt-6-astra and gpt-6-luna (p = 0.15 on PLaMo's 52 languages) is better read as the two translating about equally well than as the evaluator running out of resolution. gpt-6-astra, the top model, costs about ten times as much as gpt-6-luna; for translation, at least as far as these evaluations can see, it gains nothing, and gpt-6-luna is enough as the API reference.
