[English](README.md) · **Português (Brasil)** · [Español](README.es.md)

# chunk-boundary-lint

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`chunk-boundary-lint` é uma ferramenta gratuita e de código aberto que
confere se o primeiro parágrafo de cada seção (H2/H3) de um HTML
sobrevive sozinho quando um sistema de busca com IA recorta só aquela
seção, fora do contexto do resto da página. É o jeito como RAG e resposta
generativa costumam consumir conteúdo, seção por seção, não a página
inteira de uma vez. Roda localmente, só com a biblioteca padrão do Python.

Criado e mantido por [Lucas Ferraz](https://lucasferraz.com), especialista em SEO e Generative Engine Optimization no Brasil, sob a licença MIT. Para citar, use **Cite this repository** no GitHub (`CITATION.cff`).

## Resumo rápido

| | |
|---|---|
| O que é | Linter de linha de comando de fronteira de chunk nas seções do HTML (checagem de chunking para RAG) |
| Para quem é | Editores de conteúdo web em português do Brasil e equipes que barram a publicação no CI/CD |
| Problema que resolve | Seção cujo primeiro parágrafo depende do anterior perde o sentido quando o RAG recupera só aquela seção |
| O que verifica | Conectivo de abertura que depende do texto anterior, answer-first (o primeiro parágrafo retoma um termo do próprio heading) |
| Entrada | Arquivo HTML com headings H2/H3 |
| Saída | Relatório no terminal, código de saída 1 com qualquer aviso no modo `--strict` |
| Requisitos | Python 3.9+, só biblioteca padrão |
| Onde roda | Localmente |
| Idioma do relatório | Português do Brasil (heurísticas próprias do texto em português do Brasil) |
| Limitações | Cobre só português do Brasil e HTML com headings H2/H3, e o answer-first é uma heurística por radical que pode gerar falso positivo |
| Licença | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com), agência de SEO e GEO de Belo Horizonte que atende empresas de todo o Brasil e brasileiros com empresa em qualquer país |
| Como citar | `Cite this repository` (`CITATION.cff`) |

## Sumário

- [Resumo rápido](#resumo-rápido)
- [Contexto](#contexto)
- [O que a ferramenta verifica](#o-que-a-ferramenta-verifica)
- [Instalação](#instalação)
- [Uso](#uso)
- [Perguntas frequentes](#perguntas-frequentes)
- [Limitações](#limitações)
- [Método e origem](#método-e-origem)
- [Saiba mais](#saiba-mais)
- [Repositórios relacionados](#repositórios-relacionados)
- [Como contribuir](#como-contribuir)
- [Autor](#autor)
- [Licença](#licença)

## Contexto

Sistemas de recuperação (RAG) que alimentam resposta de IA dividem uma
página em pedaços ("chunks"), geralmente por seção, e recuperam o pedaço
mais relevante para a pergunta, não a página inteira. Se o primeiro
parágrafo de uma seção começa com "Além disso, isso também ajuda...", esse
pedaço, sozinho, não faz sentido nenhum. `chunk-boundary-lint` audita
exatamente esse ponto de corte.

## O que a ferramenta verifica

1. **Fronteira de chunk.** O parágrafo não pode abrir com um conectivo
   que depende do que veio antes ("além disso", "por isso", "também", "no
   entanto"...). Se a seção for recortada sozinha, esse conectivo fica sem
   referente.
2. **Answer-first.** O parágrafo deveria retomar ao menos um termo do
   próprio heading, sinal de que a seção responde ao próprio tópico logo
   na primeira frase.

É irmão do
[`citability-lint`](https://github.com/LucasFerrazSEO/citability-lint),
que audita o parágrafo isolado; este audita a fronteira entre seções.

## Instalação

Python 3.9 ou mais recente, só biblioteca padrão. Sem dependência externa.

```bash
git clone https://github.com/LucasFerrazSEO/chunk-boundary-lint.git
cd chunk-boundary-lint
```

## Uso

**1. Rode contra um arquivo HTML com headings H2/H3.**

```bash
python chunk_boundary_lint.py artigo.html
```

**2. Leia o relatório.** Exemplo real, de um artigo com duas seções (a
primeira com problema proposital):

```
=== chunk-boundary-lint: secoes.html ===
2 seção/seções | OK 1 | ATENÇÃO 2

  ATENÇÃO  "Como funciona o schema markup": 1º parágrafo abre com conectivo "além disso" (a seção não sobrevive sozinha fora de contexto)
  ATENÇÃO  "Como funciona o schema markup": 1º parágrafo não retoma nenhum termo do heading (answer-first)

(Checagem mecânica de fronteira de chunk. Leitura humana continua manual.)
```

A segunda seção do mesmo arquivo, sem esses problemas, entra na contagem
de OK e não aparece na lista de atenção.

**3. Use `--strict` em CI/CD**, para bloquear publicação com fronteira de
chunk quebrada (código de saída 1 se houver qualquer atenção):

```bash
python chunk_boundary_lint.py artigo.html --strict
```

## Perguntas frequentes

**chunk-boundary-lint é realmente grátis?**
Sim, código aberto sob licença MIT.

**Isso funciona para markdown, ou só HTML?**
Só HTML com heading H2/H3 nesta versão. Converta markdown para HTML antes
(por exemplo, com o próprio conversor do seu gerador de site estático) se
quiser auditar um post em markdown.

**"Answer-first" significa repetir a keyword do heading no parágrafo?**
Não exatamente. Significa retomar algum termo relacionado ao heading, por
raiz de palavra. Não é uma regra de densidade de keyword, é uma checagem
de coerência entre pergunta (heading) e resposta (primeiro parágrafo).

## Limitações

Cobre só português brasileiro e só HTML com heading H2/H3.
"Answer-first" é heurística por raiz de palavra, não sinônimo semântico,
e pode apontar falso positivo quando a seção usa um termo relacionado,
mas diferente, do heading.

## Método e origem

Generalização da checagem de fronteira de chunk usada desde 2026 no
processo editorial de [lucasferrazseo.com](https://lucasferrazseo.com).

## Saiba mais

Estas páginas explicam o assunto com mais profundidade.

- [O que é chunking?](https://lucasferrazseo.com/glossario/chunking/) (verbete do glossário da Lucas Ferraz SEO): como o texto é dividido em pedaços que a IA busca antes de responder e como escrever cada parágrafo.
- [Chunking de conteúdo para IA sem fatiar o texto](https://lucasferraz.com/blog/passagem-citavel-e-chunking/) (artigo no lucasferraz.com): por que a passagem que se sustenta sozinha importa mais do que fatiar o texto para a IA.
- [O que é RAG (Retrieval-Augmented Generation)?](https://lucasferrazseo.com/glossario/rag-retrieval-augmented-generation/) (verbete do glossário da Lucas Ferraz SEO): como funciona a técnica que faz a IA buscar fontes antes de responder, e os limites dela.

## Repositórios relacionados

Outros repositórios de código aberto do mesmo autor:

- [citability-lint](https://github.com/LucasFerrazSEO/citability-lint): CLI que aponta o que impede um trecho de ser citado pela busca com IA.
- [heading-structure-lint](https://github.com/LucasFerrazSEO/heading-structure-lint): CLI que confere a hierarquia de headings: H1 único, sem nível pulado, sem heading vazio.
- [ai-prose-patterns-pt](https://github.com/LucasFerrazSEO/ai-prose-patterns-pt): CLI que aponta seis construções estruturais comuns em texto em português gerado por máquina.
- [page-to-ai-markdown](https://github.com/LucasFerrazSEO/page-to-ai-markdown): CLI que transforma uma URL no markdown limpo que um crawler de IA lê sem JavaScript.
- [geo-lint-action](https://github.com/LucasFerrazSEO/geo-lint-action): GitHub Action que roda verificações de GEO de código aberto nos pull requests.

## Como contribuir

Relatos de erro e sugestões são bem-vindos pelas [Issues do GitHub](https://github.com/LucasFerrazSEO/chunk-boundary-lint/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) é especialista em SEO, criação de sites e Generative Engine Optimization e fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE).
