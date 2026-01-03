# Mari NLP

<a name="data"></a>

## Datasets

#### Corpora

- [Meadow Mari monoligual corpus](https://huggingface.co/datasets/mari-lab/mari-monolingual-corpus) 1.4M texts, over 20M word occurrences, 19 genres.

- [Meadow Mari corpora (web-corpora.net)](https://meadow-mari.web-corpora.net/index.html) web corpora with 5.53M word occurrences in the main monolingual corpus and 3.59M Mari and 15.11 Russian word occurrences in social media corpus (commentaries in VK).

- [Mari-language Korp (Vienna)](https://mari-language.univie.ac.at) web corpora with 57.38M tokens in Meadow Mari corpus and 6.25M tokens in Hill Mari corpus.

- [Hill Mari Corpus (tilda)](https://hillmari-exp.tilda.ws/corpus) Hill Mari corpus with 63522 word occurences in latin transcription.

- [Tatoeba](https://tatoeba.org/en/downloads) corpus of parallel sentences, 3869 pairs for Meadow Mari and Russian, 72 sentences for Hill Mari and Russian.

- Сommon voice: hours of [Meadow](https://datacollective.mozillafoundation.org/datasets/cmj8u3pg200gtnxxbojmd9bcu) and [Hill](https://datacollective.mozillafoundation.org/datasets/cmj8u3ph200hhnxxbhlv7engo) Mari audio with transcriptions.

#### Dictionaries

- Transcription web tool. [Meadow Mari](https://mari-language.univie.ac.at/transcription-specific.php?int=0&lang=mhr). [Hill Mari](https://mari-language.univie.ac.at/transcription-specific.php?int=0&lang=mrj).

- [Mari-English Dictionary](https://mari-language.univie.ac.at/dict.php) web dictionary for Meadow Mari and English.

- [Meadow-Hill Mari Dictionary](https://github.com/giellalt/dict-mhr-mrj) GiellaLT machine readable dictionary in xml format.

- [Meadow Mari-Russian Dictionary](https://github.com/giellalt/dict-mhr-rus) GiellaLT machine readable dictionary in xml format.

- [Hill Mari-Russian Dictionary](https://github.com/giellalt/dict-mrj-rus) GiellaLT machine readable dictionary in xml format.

<a name="pretrained-models"></a>

## Pretrained models

- [UralicNLP](https://github.com/mikahama/uralicNLP) pretrained morphological analysators/generators and lemmatisation for uralic languages. Includes Meadow Mari and Hill Mari.

- [TartuNLP “Smugri”](https://huggingface.co/tartuNLP/smugri3_14-finno-ugric-nmt) Multilingual Neural Machine Translation model for low-resource Finno-Ugric languages. Includes Meadow Mari (average to-lang scores: 8.51 bleau, 43.42 chrf, 38.76 chrf++), Hill Mari (average to-lang scores: 7.30 bleau, 40.81 chrf, 36.40 chrf++).

- Trained adapters on wikipedia corpus for Meadow Mari. [BERT](https://huggingface.co/AdapterHub/bert-base-multilingual-cased-mhr-wiki_houlsby). [XLM-R](https://huggingface.co/AdapterHub/xlm-roberta-base-mhr-wiki_pfeiffer).

#### Word Similarity

- [Fasttext Mari Word Embeddings](https://fasttext.cc/docs/en/crawl-vectors.html). [Meadow Mari](https://huggingface.co/facebook/fasttext-mhr-vectors). [Hill Mari](https://huggingface.co/facebook/fasttext-mrj-vectors).

#### Speach models

- [Facebook MMS-TTS (mhr)](https://huggingface.co/facebook/mms-tts-mhr) pretrained text-to-speach model for Meadow Mari.

- [mHuBERT-147](https://huggingface.co/utter-project/mHuBERT-147-base-1st-iter) self-supervised speach representation model. Includes Meadow and Hill Mari.

<a name="software"></a>

## Methods/Software

- GiellaLT tools for building morphological analysers, proofing tools and dictionaries. [Meadow Mari repository](https://github.com/giellalt/lang-mhr). [Hill Mari repository](https://github.com/giellalt/lang-mjr).

- [Uniparser-grammar-meadow-mari](https://github.com/timarkh/uniparser-grammar-meadow-mari) rule-based morphological analyzer for Meadow Mari (also includes meadow mari-russian dictionary in txt format).

- [Apertium](https://github.com/apertium/apertium-mrj-mhr) morphological analysis and generation, PoS-tagging.

<a name="articles"></a>

## Articles

- [An Open Online Dictionary for Endangered Uralic Languages](https://elex.link/elex2019/wp-content/uploads/2019/09/eLex_2019_46.pdf) Mika Hämäläinen, Jack Rueter, Department of Digital Humanities, University of Helsinki.

- [Transcribe.mari-language.com](https://real.mtak.hu/65043/1/2062.2017.64.3.3.pdf) Jeremy Bradley, Ludwig Maximilian University of Munich Institute for Finno-Ugric and Uralic Studies & Koneen Säätiö.

- [Corpora of social media in minority Uralic languages](https://volgakama.web-corpora.net/Social_media_corpora_IWCLUL2019_final.pdf) Timofey Arkhangelskiy, Universität Hamburg / Alexander von Humboldt Foundation.

- [Web Corpora of Volga-Kama Uralic Languages](https://lidivoka.univie.ac.at/fileadmin/user_upload/p_lidivoka/Arkhangelskiy_corpora_FULL_proof_final.pdf) Timofey Arkhangelskiy.

- [Data-Driven Morphological Analysis for Uralic
Languages](https://aclanthology.org/W19-0301.pdf) Miikka Silfverberg, Francis M. Tyers, University of Helsinki Department of Digital Humanities, Indiana University Department of Linguistics.

- [Effort versus performance tradeoff in Uralic lemmatisers](https://aclanthology.org/2020.iwclul-1.2.pdf) Nicholas Howell, Maria Bibaeva, Francis M. Tyers, National Research University Higher School of Economics, Indiana University.

- [Neural Morphology Dataset and Models for Multiple Languages, from the Large to the Endangered](https://arxiv.org/pdf/2105.12428) Mika Hämäläinen, Niko Partanen, Jack Rueter, Khalid Alnajjar, Faculty of Arts University of Helsinki.

- [Automatic Generation of Wiktionary Entries for Finno-Ugric Minority Languages](https://aclanthology.org/W18-0204.pdf) Zsanett Ferenczi, Iván Mittelholcz, Eszter Simon, Research Institute for Linguistics Hungarian Academy of Sciences.

<a name="misc"></a>

## Miscellaneous

- [Mari-lab](https://mari-lab.ru/index.php/Mari-Lab) community
