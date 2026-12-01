# examples/tr/plamo/qwen3.6-35b/

Translation and evaluation of the onde text under PLaMo 3 Translate's conditions ([PLAN.md](../PLAN.md)), by a general model.

Target languages: PLaMo 3 Translate's, set in [common.mk](../common.mk), the same as for [plamo-3-translate-0.8b](../plamo-3-translate-0.8b/) and the other sizes. Seven of them are outside the corpus's `CORE_LANGS` + `EXTRA_LANGS` ([common.mk](../../common.mk)): Traditional Chinese (`zh-hant`), Cebuano, Gujarati, Javanese, Kazakh, Punjabi and Uzbek. It is compared with the other models under [plamo/](../) on these languages.

## Running

`make` runs translation, evaluation, aggregation, and the trend column in one batch. Translations go to `tr/`, Jev's evaluations to `jev.jsonl`, scores to `SCORES-jev.txt`, and the trend column to `TREND-jev.jsonl`.

- Translation model: qwen36-ud-q4_k_xl (Qwen3.6 35B-A3B, MoE, Unsloth's dynamic UD-Q4_K_XL, run with Strata), its context set to 131,072 tokens, more than PLaMo's 32,768 that the whole text and its translation need in one request
- Evaluation model: jev-1.14.0
- Trend column: written by qwen3.6 from Jev's scores
- Settings: the whole text in one request per language (`trtools whole`), no CoT (`--no-think`) and the server's default temperature, as in onde/, the target language's whole column of `../../terms/onde-en.tsv` as the glossary

The trend column was first tried with the translation model's build (UD-Q4_K_XL on Strata) as its writer, in place of Ollama's `qwen3.6`, but it did not hold: summarizing Jev's comments on Croatian, it fell into a loop (`The correct word is iznajmljivost? No.`) and was stopped on repetition in all three attempts, so the column is written by Ollama's `qwen3.6`, as for the other models.

Besides the quantization (onde/qwen3.6 ran `qwen3.6` on Ollama, Q4_K_M; here Unsloth's UD-Q4_K_XL on Strata), only the method differs from [onde/qwen3.6/](../../onde/qwen3.6/), which translates line by line with summary and glossary messages (`trtools translate`). Here the model gets what PLaMo 3 Translate's template variables carry and nothing more: a system message naming the source and target languages, with the glossary, and the source text alone as the user message. It is not asked to keep the lines.

The term TSV's columns for the seven languages outside the corpus were translated by gpt-6-luna and proofread, where the other columns were translated by gemma4-31b.

As for PLaMo, the output is kept as it came, even where the lines no longer match the source's 99, and the scores include it. The one change is layout: blank lines, which a model may put between every line, are dropped where the source has none (`trtools whole`).

The model translated every language into the target language and kept the source's 99 lines, each with its speaker, in all of them.

The language check left Traditional Chinese for review, as it always does, since the detector does not tell the two scripts apart. It was settled as in the target language (`langcheck-resolved.jsonl`): it uses no simplified characters.

## Translation quality overview

The score is Jev's total, and the trend analysis is a phrase written by qwen3.6 to describe it (`trtools trend --jev`), as follows.

Guide: high quality (90+), practical range (80-89), medium quality (60-79), critical defects (below 60)

| Language | Score | Trend Analysis |
| --- | ---: | --- |
| Spanish | 90.5 | Slight stiffness and literalness |
| Indonesian | 89.0 | Slightly literal phrasing reduces naturalness |
| Serbian | 88.5 | Minor stylistic and terminology inconsistencies |
| Catalan | 87.8 | Minor idiomatic and register inconsistencies |
| Persian | 87.7 | minor stylistic stiffness |
| Chinese (Traditional) | 87.5 | Slight literalness impacts naturalness |
| Russian | 87.2 | Gender agreement errors and literal phrasing |
| Slovene | 87.0 | Structural stiffness and minor phrasing issues |
| Slovak | 86.2 | Inconsistent formality and awkward phrasing |
| Bulgarian | 85.9 | Linguistic stiffness and grammatical awkwardness |
| Polish | 85.8 | Awkward literal English syntax |
| Italian | 85.6 | Noticeable translationese and lack of native polish |
| Dutch | 85.5 | Severe literal translation errors |
| Malay | 84.2 | Awkward syntax from literal translation |
| Thai | 83.9 | Unnatural phrasing and stiff syntax |
| Hungarian | 83.8 | Stiff and unnatural due to translationese |
| Croatian | 82.9 | Mechanical fluency and lexical errors |
| Latvian | 82.8 | Fluency and naturalness issues |
| Japanese | 82.2 | Heavy literalism harms naturalness |
| Vietnamese | 82.1 | Occasional stiffness and literal fillers |
| German | 81.4 | Significant fluency and naturalness issues |
| Estonian | 81.2 | Fluency and terminology issues |
| Kazakh | 81.0 | Awkward phrasing and literal translations |
| Belarusian | 80.0 | Mistranslation of "Super-resolution" |
| French | 79.8 | Contains untranslated English word "ripple" |
| Khmer | 78.8 | Inconsistent scientific terminology |
| Chinese | 78.8 | untranslated English word remains |
| Uzbek | 78.3 | Unnatural syntax and stiff phrasing |
| Azerbaijani | 76.2 | Untranslated English words and non-standard terminology |
| Arabic | 75.8 | Literalist style lacking fluency |
| Basque | 75.6 | Significant translation errors distorting meaning |
| Lithuanian | 75.5 | Critical terminology error ("Vaikai") |
| Armenian | 74.6 | Severe character glitch and awkward phrasing |
| Korean | 74.4 | Language contamination with Chinese characters |
| Gujarati | 74.2 | Unnatural and robotic phrasing |
| Hindi | 74.2 | Poor fluency and untranslated technical terms |
| Urdu | 74.2 | Noticeable code-switching issues undermining fluency |
| Hebrew | 74.0 | Severe scientific mistranslations |
| Tamil | 73.2 | Poor fluency due to script mixing and literal translation |
| Marathi | 72.8 | Critical meaning-changing semantic errors |
| Javanese | 71.3 | Heavy Indonesian intrusion |
| Nepali | 71.3 | Weak fluency and unnatural phrasing |
| Georgian | 71.2 | Major grammatical errors and awkward phrasing |
| Bengali | 70.8 | Awkward phrasing disrupts naturalness |
| Tagalog | 70.1 | Severe linguistic inaccuracies hinder fluency |
| Swahili | 70.0 | Numerous grammatical errors and awkward phrasing |
| Punjabi | 68.5 | Pervasive literalism and unnatural phrasing |
| Malayalam | 65.8 | Severe literalness and unnatural syntax |
| Sinhala | 64.6 | Random Korean Hangul interspersed in text |
| Telugu | 63.2 | Critical physics errors and poor fluency |
| Burmese | 61.9 | Severe linguistic and grammatical flaws |
| Cebuano | 58.8 | Severe grammatical errors and terminology misuse |
