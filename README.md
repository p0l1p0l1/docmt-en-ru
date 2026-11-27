# Document-Level English–Russian Machine Translation

Supplementary material for the master's thesis *Document-Level English–Russian
Machine Translation: Comparing Neural Machine Translation Models and Large
Language Models*.

The repository contains the test dataset used in the thesis, an English–Russian
parallel dataset of UNESCO Courier articles at the document, paragraph and
sentence level, and a human evaluation scheme for discourse phenomena.

## Contents

```
courier-en-ru_datasets/
├── courier_en-ru_documents.csv
├── courier_en-ru_paragraphs.csv
└── courier_en-ru_sentences.csv
courier_en-ru_discourse_phenomena.xlsx
LICENSE
```

## Test Dataset: UNESCO Courier

The dataset consists of 30 English–Russian article pairs on the topic of
artificial intelligence, collected by hand from three issues of the
[UNESCO Courier](https://courier.unesco.org):

- *Artificial intelligence: the promises and the threats*
- *Education in the age of artificial intelligence*
- *Artificial intelligence: Do we still need to think?*

Since UNESCO publishes the magazine in both languages, each English article
comes with a professional Russian translation. Nine of the articles are
interviews. The English articles are 374 to 1,915 words long, with 30,479 words
in total, and their Russian translations are on average 7.9% shorter, with
27,889 words in total.

The articles were stripped of all metadata and split at three granularities:

| File | Rows | Unit |
|---|---|---|
| `courier_en-ru_documents.csv` | 30 | whole articles |
| `courier_en-ru_paragraphs.csv` | 430 | paragraphs, each with its preceding heading or interview question attached |
| `courier_en-ru_sentences.csv` | 1,464 | aligned sentence pairs |

The sentence pairs were aligned with
[Bertalign](https://github.com/bfsujason/bertalign), which aligns source and
target sentences by the similarity of their multilingual embeddings. Since a
translator may split one sentence into two or merge two into one, a pair can
hold more than one sentence on either side. Rarely, a translator omitted a
whole sentence or swapped the places of two sentences, so three English
sentences and one Russian sentence have no counterpart: their rows have an
empty `ru_text` or `en_text`.

### Columns

| Column | Files | Description |
|---|---|---|
| `article_id` | all | article identifier, taken from the English URL |
| `paragraph_id` | paragraphs, sentences | position of the paragraph in the article, from 0 |
| `sentence_id` | sentences | position of the sentence pair in the paragraph, from 0 |
| `issue` | documents | title of the Courier issue |
| `url_en`, `url_ru` | documents | links to the English and Russian article |
| `en_text`, `ru_text` | all | English source and Russian translation |

The files join on `article_id` and `paragraph_id`. Within a paragraph, the
sentence pairs in `sentence_id` order make up the paragraph text. Paragraph
text keeps the original line breaks between merged headings and paragraphs.

All files are UTF-8 CSV. Fields that contain commas, quotation marks or line
breaks are quoted, so the files should be read with a CSV parser rather than
split on commas.

## Discourse Phenomena

`courier_en-ru_discourse_phenomena.xlsx` lists 229 instances of five discourse
phenomena, annotated in the English source across the whole test dataset. Only
instances whose resolution depends on context outside their own sentence are
included. Each sheet holds one phenomenon:

| Sheet | Instances |
|---|---|
| Speaker gender | 47 |
| T-V distinction | 37 |
| Third-person pronouns | 62 |
| Ellipsis | 4 |
| Lexical cohesion | 79 |

Each row gives the English source, the corresponding Russian reference and the
label of the reference. The annotated word or phrase is highlighted in bold red.
`article id` and `paragraph id` locate the instance in the dataset. The
evaluated model outputs are not included.

Every phenomenon except lexical cohesion carries one of four correctness labels:

- **correct**: the translation matches the context;
- **incorrect**: the translation contradicts the context;
- **avoided**: the translation is rephrased so that the phenomenon does not
  arise, e.g., a construction without gender marking;
- **N/A**: the instance is missing from the translation.

Some phenomena carry additional labels:

- **Speaker gender**: the gender that the context establishes and the location
  of the context (same paragraph, earlier paragraph or outside the article).
- **T-V distinction**: the speaker and addressee, e.g., interviewer and
  interviewee, and the form of address in the reference (formal, informal or
  impersonal).
- **Third-person pronouns** and **ellipsis**: the location of the context and
  the context sentence in both languages.
- **Lexical cohesion**: the type of the name or term (person, organization,
  acronym, product, place, concept, program, title or language). Source and
  reference list every form used in the article with its number of mentions,
  and `reference outliers` counts the mentions that deviate from the most
  frequent form.

## License

The texts are taken from the UNESCO Courier, © UNESCO, published under
[CC BY-SA 3.0 IGO](https://creativecommons.org/licenses/by-sa/3.0/igo/). The
texts were segmented, aligned and annotated for this dataset. The dataset and
the annotation are released under the
[Creative Commons Attribution-ShareAlike 4.0 International License](LICENSE).
The articles express the opinions of their authors and do not necessarily
represent the opinions of UNESCO.

## Citation

If you use this dataset, please cite the thesis:

```
not published yet
```
