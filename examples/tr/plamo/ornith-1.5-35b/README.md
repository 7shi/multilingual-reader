# examples/tr/plamo/ornith-1.5-35b/

Translation and evaluation of the onde text under PLaMo 3 Translate's conditions ([PLAN.md](../PLAN.md)), by a general model.

Target languages: PLaMo 3 Translate's, set in [common.mk](../common.mk), the same as for [plamo-3-translate-0.8b](../plamo-3-translate-0.8b/) and the other sizes. Seven of them are outside the corpus's `CORE_LANGS` + `EXTRA_LANGS` ([common.mk](../../common.mk)): Traditional Chinese (`zh-hant`), Cebuano, Gujarati, Javanese, Kazakh, Punjabi and Uzbek. It is compared with the other models under [plamo/](../) on these languages.

## Running

`make` runs translation, evaluation, aggregation, and the trend column in one batch. Translations go to `tr/`, Jev's evaluations to `jev.jsonl`, scores to `SCORES-jev.txt`, and the trend column to `TREND-jev.jsonl`.

- Translation model: ornith-1.5-35b-a3b-q4_k_m (Ornith AI's Ornith 1.5 35B-A3B, about 35B total and 3B active per token, MoE on Qwen's `qwen3_5_moe` architecture, Q4_K_M, run with Strata), its context set to 131,072 tokens, more than PLaMo's 32,768 that the whole text and its translation need in one request
- Evaluation model: jev-1.14.0
- Trend column: written by qwen3.6 from Jev's scores
- Settings: the whole text in one request per language (`trtools whole`), no CoT (`--no-think`) and the server's default temperature, as in onde/, the target language's whole column of `../../terms/onde-en.tsv` as the glossary

It is a smaller size of the model in [onde/ornith-1.5/](../../onde/ornith-1.5/) (122B-A10B), so it has no line-by-line counterpart there. Its model card ([ornith-ai/Ornith-1.5-35B-A3B](https://huggingface.co/ornith-ai/Ornith-1.5-35B-A3B)) presents it as a model for tool calling and agentic coding, with no list of human languages; it opens each answer with a `<think>` block by default, which `--no-think` turns off here. The card does not name its base model, saying only that Ornith 1.0 was built on Qwen3.5 and Gemma 4 and comparing it with Qwen3.6-35B-A3B, which has the same size and is run under the same conditions in [qwen3.6-35b](../qwen3.6-35b/). Unlike the line-by-line translation in [onde/](../../onde/) (`trtools translate`, with summary and glossary messages), the model gets what PLaMo 3 Translate's template variables carry and nothing more: a system message naming the source and target languages, with the glossary, and the source text alone as the user message. It is not asked to keep the lines.

The term TSV's columns for the seven languages outside the corpus were translated by gpt-6-luna and proofread, where the other columns were translated by gemma4-31b.

As for PLaMo, the output is kept as it came, even where the lines no longer match the source's 99, and the scores include it. The one change is layout: blank lines, which a model may put between every line, are dropped where the source has none (`trtools whole`).

The model translated every language into the target language, and kept the source's 99 lines in all but five, each of which loops on a word or phrase until the output stops:

- **Khmer**: on line 27, repeats line 25's closing question, `Why the square?`, in place of Camille's line (27 lines).
- **Burmese**: on line 27, translates the start of Camille's line, then loops on the particle `မှာ` (27 lines).
- **Marathi**: on line 9, loops on `लहरीचा` ("of the wave") in Camille's answer (9 lines).
- **Nepali**: on line 77, loops on `प्रत्यक्ष रूपमा` ("directly") in Camille's line on the near-field microscope (77 lines).
- **Malayalam**: on line 88, Luc's closing remark, loops on `ഒരു വിധത്തിൽ` ("in a way"), which the lines before it had already overused (88 lines).

Of the others, **Azerbaijani** keeps the 99 lines but gives Luc's `Exactly!` on line 28 to Camille, so Camille speaks three lines in a row.

The language check left two languages for review, and both were settled as in the target language (`langcheck-resolved.jsonl`):

- **Traditional Chinese**, as it always is, since the detector does not tell the two scripts apart: it is in traditional characters, but for a simplified `学` twice on line 93 (`力学`), where the rest of the text writes `學`.
- **Croatian**, which the detector found nearer Serbian: it is ijekavian Croatian (`svijet`, `vjerojatnost`, `stoljeće`, `točno`, `što`), with one ekavian `voleo` on line 4.

## Translation quality overview

The score is Jev's total, and the trend analysis is a phrase written by qwen3.6 to describe it (`trtools trend --jev`), as follows.

Guide: high quality (90+), practical range (80-89), medium quality (60-79), critical defects (below 60)

| Language | Score | Trend Analysis |
| --- | ---: | --- |
| Chinese (Traditional) | 90.7 | Occasional formal stiffness and over-dramatic phrasing |
| Spanish | 88.7 | Inconsistent grammatical register |
| Indonesian | 87.8 | Minor lexical and typographical errors reduce fluency |
| Japanese | 87.8 | Repetitive interjections |
| French | 86.2 | Inconsistent register between tu and vous |
| Russian | 81.5 | Translationese phrasing and stiff dialogue flow |
| Croatian | 79.4 | Inconsistent linguistic standards and grammatical slips |
| Polish | 79.2 | Severe gender and case agreement errors |
| Vietnamese | 78.5 | Awkward phrasing and literal translations |
| Chinese | 78.5 | Untranslated word "constantly" in Chinese text |
| Catalan | 77.7 | Inclusion of English words |
| Persian | 77.6 | Significant linguistic inconsistencies lowering naturalness |
| Italian | 77.5 | Grammatical errors and semantic mistranslation |
| Korean | 77.2 | Unexplained English insertion and math error |
| Slovak | 76.6 | Severe grammatical and syntax errors |
| Arabic | 76.4 | Foreign character contamination |
| Dutch | 75.0 | Systematic misuse of "is" instead of "ben" |
| Bulgarian | 73.8 | Grammatical errors and awkward phrasing |
| German | 73.3 | Severe grammatical errors and terminology mistranslations |
| Lithuanian | 72.6 | Pervasive grammatical and lexical errors |
| Malay | 72.6 | Severe scientific terminology errors |
| Kazakh | 72.5 | awkward phrasing |
| Estonian | 72.0 | Severe grammatical errors and lexical inaccuracies |
| Uzbek | 70.1 | Poor fluency and unnatural phrasing |
| Hungarian | 69.1 | Severe linguistic and terminology errors |
| Urdu | 68.8 | Systematic substitution of affirmations with "we" |
| Basque | 68.2 | Frequent mistranslations and grammatical errors |
| Latvian | 65.7 | Severe grammatical errors and incorrect terminology |
| Hebrew | 64.8 | Pervasive gender agreement failures |
| Armenian | 64.8 | Severe filler word mistranslation and literal phrasing |
| Serbian | 64.7 | Pervasive typos and incorrect terminology |
| Thai | 64.5 | Untranslated Chinese text fragments |
| Azerbaijani | 62.7 | Frequent lexical glitches and grammatical errors |
| Tagalog | 62.4 | Severe grammatical errors and misuse of vocabulary |
| Belarusian | 61.2 | Severe scientific terminology errors |
| Slovene | 61.2 | Severe syntax and morphology errors |
| Swahili | 61.2 | Severe linguistic errors rendering it incomprehensible |
| Bengali | 60.5 | Catastrophic terminology errors |
| Georgian | 54.8 | Severe Russian intrusion and broken grammar |
| Javanese | 54.5 | severe syntactic hybridization |
| Punjabi | 54.3 | Severe terminology and critical meaning errors |
| Gujarati | 52.5 | Severe lexical errors and grammatical incoherence |
| Hindi | 50.1 | Severe vocabulary errors and scientific inaccuracies |
| Cebuano | 48.4 | Heavy Tagalog interference |
| Tamil | 47.6 | Extremely poor quality, severe structural defects |
| Sinhala | 43.8 | Severe grammatical and lexical collapse |
| Telugu | 41.0 | Severe machine translation artifacts and nonsense |
| Khmer | 36.2 | Severe truncation and unintelligible Khmer |
| Nepali | 35.6 | Incomplete with severe language mixing and errors |
| Marathi | 32.1 | Incomplete with repetitive gibberish |
| Malayalam | 30.2 | Complete linguistic breakdown and gibberish |
| Burmese | 28.4 | Incomplete, garbled, and scientifically inaccurate |
