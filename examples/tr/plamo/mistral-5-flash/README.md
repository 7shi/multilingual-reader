# examples/tr/plamo/mistral-5-flash/

Translation and evaluation of the onde text under PLaMo 3 Translate's conditions ([PLAN.md](../PLAN.md)), by a general model.

Target languages: PLaMo 3 Translate's, set in [common.mk](../common.mk), the same as for [plamo-3-translate-0.8b](../plamo-3-translate-0.8b/) and the other sizes. Seven of them are outside the corpus's `CORE_LANGS` + `EXTRA_LANGS` ([common.mk](../../common.mk)): Traditional Chinese (`zh-hant`), Cebuano, Gujarati, Javanese, Kazakh, Punjabi and Uzbek. It is compared with the other models under [plamo/](../) on these languages.

## Running

`make` runs translation, evaluation, aggregation, and the trend column in one batch. Translations go to `tr/`, Jev's evaluations to `jev.jsonl`, scores to `SCORES-jev.txt`, and the trend column to `TREND-jev.jsonl`.

- Translation model: Mistral AI's Mistral 5 Flash (422B-A24B, MoE; a preview released on 2026-12-17), through OpenRouter (`mistralai/mistral-5-flash`)
- Evaluation model: jev-1.14.0
- Trend column: written by qwen3.6 from Jev's scores
- Settings: the whole text in one request per language (`trtools whole`), thinking not turned off (no `--no-think`) and the API's default temperature, as for the other API models, the target language's whole column of `../../terms/onde-en.tsv` as the glossary

It has no line-by-line counterpart in onde/. Unlike the line-by-line translation in [onde/](../../onde/) (`trtools translate`, with summary and glossary messages), the model gets what PLaMo 3 Translate's template variables carry and nothing more: a system message naming the source and target languages, with the glossary, and the source text alone as the user message. It is not asked to keep the lines.

The term TSV's columns for the seven languages outside the corpus were translated by gpt-6-luna and proofread, where the other columns were translated by gemma4-31b.

As for PLaMo, the output is kept as it came, even where the lines no longer match the source's 99, and the scores include it. The one change is layout: blank lines, which a model may put between every line, are dropped where the source has none (`trtools whole`).

The model translated every language into the target language and kept the source's 99 lines in all of them, with each line's speaker as in the source and no line skipped, repeated, split or joined. In nine languages (Azerbaijani, Bengali, Gujarati, Hebrew, Japanese, Nepali, Punjabi, Thai and Vietnamese), every line but the last ends in two spaces, Markdown's line break. They are kept as they came.

Text in another language is left in a few lines:

- **Kazakh**: the Turkish `bizi` ("us"), in Latin script, on lines 25 and 43.
- **Nepali**: the English filler `uh` on line 29, as in the source.

Burmese ends a sentence with a stray `စစ်...` six times, in lines 1, 3, 4 (twice), 6 and 99, as in `ဖြစ်ပါတယ်စစ်...`.

Khmer and Burmese also leave the names Born, Heisenberg and Abbe in Latin script, and Bulgarian keeps the speaker names Camille and Luc in Latin script, in the labels and in the text.

The language check left Traditional Chinese for review, as it always does, since the detector does not tell the two scripts apart. It was settled as in the target language (`langcheck-resolved.jsonl`): it uses no simplified characters.

## Translation quality overview

The score is Jev's total, and the trend analysis is a phrase written by qwen3.6 to describe it (`trtools trend --jev`), as follows.

Guide: high quality (90+), practical range (80-89), medium quality (60-79), critical defects (below 60)

| Language | Score | Trend Analysis |
| --- | ---: | --- |
| Italian | 94.1 | Highly accurate scientific terminology |
| Catalan | 93.7 | Flawless and top-tier quality |
| French | 93.2 | No shortcomings found |
| Serbian | 92.7 | Minor idiomatic phrasing variations |
| Chinese | 92.5 | Fluency slightly behind the other criteria |
| Polish | 91.9 | Minor flaws in roughly one to three lines |
| Spanish | 91.7 | mostly met with minor issues |
| Lithuanian | 91.3 | Slight stylistic rigidities prevent flawless naturalness |
| German | 91.2 | Fluency slightly behind the other criteria |
| Russian | 91.2 | Slightly stiff phrasing |
| Japanese | 91.0 | Minor filler overuse slightly impacts fluency |
| Slovak | 90.9 | Minor fluency and terminology inconsistencies |
| Malay | 90.7 | Minor stylistic quirks and unnatural interjections |
| Vietnamese | 90.7 | Minor fluency issues with idioms and transitions |
| Dutch | 90.6 | Minor phrasing issues with mathematical terms |
| Chinese (Traditional) | 90.6 | Slightly rigid or literal phrasing |
| Hungarian | 90.2 | Some phrasing feels stiff |
| Slovene | 90.2 | Awkward phrasing and stiff transitions |
| Arabic | 90.0 | Mostly meets criteria with minor scattered issues |
| Latvian | 89.4 | Slightly stiff and mechanical phrasing |
| Estonian | 89.2 | Slightly stiff phrasing |
| Bulgarian | 88.7 | Minor translationese and stylistic hesitations |
| Basque | 88.5 | Slightly stiff sentence structures |
| Korean | 88.5 | Slightly loose nuance and awkward phrasing |
| Persian | 88.4 | Phrasing feels slightly stiff |
| Belarusian | 88.2 | Slightly formal or translated rhythm |
| Indonesian | 88.0 | Minor stiffness and literal phrasing |
| Thai | 87.4 | Overuse of conversational fillers |
| Georgian | 87.2 | Occasional awkward phrasing and translationese |
| Hindi | 86.8 | Phrasing slightly stiff and overly literal |
| Croatian | 86.3 | Slightly rigid phrasing |
| Hebrew | 86.2 | Overuse of unnatural filler words |
| Javanese | 85.6 | occasional translationese and rigid syntax |
| Urdu | 85.1 | Translationese and stiff phrasing |
| Malayalam | 84.8 | Occasional stiff sentence structure |
| Armenian | 84.7 | Literal calques from English |
| Kazakh | 83.9 | Latin-script "bizi" left in lines 25 and 43; weaker fluency |
| Bengali | 83.5 | Weaker fluency than the other criteria |
| Sinhala | 83.2 | Mechanical syntax and unnatural flow |
| Nepali | 82.8 | Stiff and unnatural fluency |
| Marathi | 82.5 | Overly literal phrasing lacks fluency |
| Uzbek | 81.6 | Fluency and naturalness issues due to literal translation |
| Swahili | 81.0 | Translationese phrasing |
| Tamil | 80.9 | Awkward phrasing and technical terminology issues |
| Punjabi | 80.8 | awkward phrasing |
| Azerbaijani | 80.7 | Minor calques and register shifts prevent native-level perfection |
| Khmer | 80.7 | Awkward literal syntax |
| Gujarati | 80.5 | Stiff translationese tone |
| Tagalog | 80.4 | Unnatural code-switching between Tagalog and English |
| Cebuano | 78.7 | Tagalog lexical influence |
| Burmese | 71.6 | Severe insertion of erroneous "စစ်..." particle |
| Telugu | 68.8 | Stiff literal phrasing hurts fluency |
