**English** · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md)

# chunk-boundary-lint

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`chunk-boundary-lint` is a free, open source tool that checks whether the
first paragraph of each section (H2/H3) in an HTML file still makes sense
on its own when an AI search system extracts only that section, out of
the context of the rest of the page. That is how RAG and generative
answers usually consume content, section by section, not the whole page
at once. It runs locally with the Python standard library only.

Created and maintained by [Lucas Ferraz](https://lucasferraz.com), SEO and Generative Engine Optimization specialist in Brazil, under the MIT license. To cite it, use **Cite this repository** on GitHub (`CITATION.cff`).

Its heuristics are specific to Brazilian Portuguese text: the connective
list, the stopwords and the report are all in Portuguese.

## At a glance

| | |
|---|---|
| What it is | Command-line chunk boundary linter for HTML sections (RAG chunking check) |
| Who it is for | Editors of Brazilian Portuguese web content and teams that block publishing in CI/CD |
| Problem it solves | A section whose first paragraph depends on the previous one makes no sense when RAG retrieves that section alone |
| What it checks | Opening connective that depends on earlier text, answer-first (the first paragraph picks up a term from its own heading) |
| Input | HTML file with H2/H3 headings |
| Output | Terminal report, exit code 1 on any warning with `--strict` |
| Requirements | Python 3.9+, standard library only |
| Runs on | Locally |
| Report language | Brazilian Portuguese (heuristics specific to Brazilian Portuguese text) |
| Limitations | Covers only Brazilian Portuguese and HTML with H2/H3 headings, and answer-first is a word-stem heuristic that can flag false positives |
| License | MIT |
| Author | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), founder of [Lucas Ferraz SEO](https://lucasferrazseo.com), an SEO and GEO agency based in Belo Horizonte, Brazil, that serves companies across Brazil and Brazilians with a business in any country |
| How to cite | `Cite this repository` (`CITATION.cff`) |

## Contents

- [At a glance](#at-a-glance)
- [Background](#background)
- [What it checks](#what-it-checks)
- [Installation](#installation)
- [Usage](#usage)
- [FAQ](#faq)
- [Limitations](#limitations)
- [Methodology](#methodology)
- [Learn more](#learn-more)
- [Related repositories](#related-repositories)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

## Background

Retrieval systems (RAG) that feed AI answers split a page into pieces
("chunks"), usually by section, and retrieve the piece most relevant to
the question, not the whole page. If the first paragraph of a section
opens with "Além disso, isso também ajuda..." ("Besides that, this also
helps..."), that piece makes no sense on its own. `chunk-boundary-lint`
audits exactly that cut point.

## What it checks

1. **Chunk boundary.** The paragraph must not open with a connective that
   depends on what came before ("além disso", "por isso", "também", "no
   entanto"...). If the section is extracted alone, that connective has
   nothing to refer to.
2. **Answer-first.** The paragraph should pick up at least one term from
   its own heading, a sign that the section answers its own topic in the
   first sentence.

It is a sibling of
[`citability-lint`](https://github.com/LucasFerrazSEO/citability-lint),
which audits the paragraph in isolation; this one audits the boundary
between sections.

## Installation

Python 3.9 or newer, standard library only. No external dependencies.

```bash
git clone https://github.com/LucasFerrazSEO/chunk-boundary-lint.git
cd chunk-boundary-lint
```

## Usage

**1. Run it against an HTML file with H2/H3 headings.**

```bash
python chunk_boundary_lint.py artigo.html
```

**2. Read the report.** Real output from an article with two sections
(the first one has a deliberate problem). The tool prints its report in
Brazilian Portuguese.

```
=== chunk-boundary-lint: secoes.html ===
2 seção/seções | OK 1 | ATENÇÃO 2

  ATENÇÃO  "Como funciona o schema markup": 1º parágrafo abre com conectivo "além disso" (a seção não sobrevive sozinha fora de contexto)
  ATENÇÃO  "Como funciona o schema markup": 1º parágrafo não retoma nenhum termo do heading (answer-first)

(Checagem mecânica de fronteira de chunk. Leitura humana continua manual.)
```

The second section of the same file has none of these problems, so it
counts as OK and does not appear in the warning list.

**3. Use `--strict` in CI/CD** to block publishing when a chunk boundary
is broken (exit code 1 if there is any warning):

```bash
python chunk_boundary_lint.py artigo.html --strict
```

## FAQ

**Is chunk-boundary-lint really free?**
Yes. It is open source under the MIT license.

**Does it work with Markdown, or only HTML?**
Only HTML with H2/H3 headings in this version. Convert Markdown to HTML
first (for example with your static site generator's own converter) if
you want to audit a Markdown post.

**Does "answer-first" mean repeating the heading keyword in the
paragraph?**
Not exactly. It means picking up some term related to the heading, by
word stem. It is not a keyword density rule; it is a coherence check
between the question (heading) and the answer (first paragraph).

## Limitations

It covers only Brazilian Portuguese and only HTML with H2/H3 headings.
"Answer-first" is a word-stem heuristic, not semantic synonym matching,
so it can flag a false positive when the section uses a related but
different term from the heading.

## Methodology

A generalization of the chunk boundary check used since 2026 in the
editorial process of [lucasferrazseo.com](https://lucasferrazseo.com).

## Learn more

These pages explain the subject in more depth. They are written in Brazilian Portuguese.

- [O que é chunking?](https://lucasferrazseo.com/glossario/chunking/) (glossary entry, Lucas Ferraz SEO): how text is split into pieces that AI retrieves before answering, and how to write each paragraph.
- [Chunking de conteúdo para IA sem fatiar o texto](https://lucasferraz.com/blog/passagem-citavel-e-chunking/) (article on lucasferraz.com): why a passage that stands on its own matters more than chopping the text into pieces for AI.
- [O que é RAG (Retrieval-Augmented Generation)?](https://lucasferrazseo.com/glossario/rag-retrieval-augmented-generation/) (glossary entry, Lucas Ferraz SEO): how the technique that makes AI fetch sources before answering works, and its limits.

## Related repositories

Other open source repositories by the same author:

- [citability-lint](https://github.com/LucasFerrazSEO/citability-lint): CLI that flags what keeps a passage from being cited by AI search.
- [heading-structure-lint](https://github.com/LucasFerrazSEO/heading-structure-lint): CLI that checks heading hierarchy: single H1, no skipped levels, empty headings.
- [ai-prose-patterns-pt](https://github.com/LucasFerrazSEO/ai-prose-patterns-pt): CLI that flags six structural constructions common in machine-generated Brazilian Portuguese prose.
- [page-to-ai-markdown](https://github.com/LucasFerrazSEO/page-to-ai-markdown): CLI that turns a URL into the clean markdown an AI crawler reads without JavaScript.
- [geo-lint-action](https://github.com/LucasFerrazSEO/geo-lint-action): GitHub Action that runs open source GEO checks on pull requests.

## Contributing

Bug reports and suggestions are welcome through [GitHub Issues](https://github.com/LucasFerrazSEO/chunk-boundary-lint/issues).

## Author

[Lucas Ferraz](https://lucasferraz.com) is an SEO, website development and Generative Engine Optimization specialist and the founder of [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## License

MIT. See [LICENSE](LICENSE).
