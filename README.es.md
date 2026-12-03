[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# chunk-boundary-lint

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`chunk-boundary-lint` es una herramienta gratuita y de código abierto que
verifica si el primer párrafo de cada sección (H2/H3) de un archivo HTML
sigue teniendo sentido por sí solo cuando un sistema de búsqueda con IA
extrae solo esa sección, fuera del contexto del resto de la página. Así es
como RAG y las respuestas generativas suelen consumir el contenido, sección
por sección, no la página entera de una vez. Se ejecuta localmente solo con
la biblioteca estándar de Python.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia MIT. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

Sus heurísticas son específicas para textos en portugués de Brasil: la
lista de conectores, las stopwords y el informe están todos en portugués.

## De un vistazo

| | |
|---|---|
| Qué es | Linter en línea de comandos de fronteras de chunk en las secciones del HTML (revisión de chunking para RAG) |
| Para quién es | Editores de contenido web en portugués de Brasil y equipos que bloquean la publicación en CI/CD |
| Problema que resuelve | Una sección cuyo primer párrafo depende del anterior pierde el sentido cuando el RAG recupera solo esa sección |
| Qué verifica | Conector inicial que depende del texto anterior, answer-first (el primer párrafo retoma un término de su propio encabezado) |
| Entrada | Archivo HTML con encabezados H2/H3 |
| Salida | Informe en la terminal, código de salida 1 ante cualquier advertencia con `--strict` |
| Requisitos | Python 3.9+, solo biblioteca estándar |
| Dónde se ejecuta | Localmente |
| Idioma del informe | Portugués de Brasil (heurísticas propias del texto en portugués de Brasil) |
| Limitaciones | Solo cubre portugués de Brasil y HTML con encabezados H2/H3, y el answer-first es una heurística por raíz de palabra que puede dar falsos positivos |
| Licencia | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Cómo citar | `Cite this repository` (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Antecedentes](#antecedentes)
- [Qué verifica](#qué-verifica)
- [Instalación](#instalación)
- [Uso](#uso)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Metodología](#metodología)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Antecedentes

Los sistemas de recuperación (RAG) que alimentan las respuestas de IA
dividen una página en fragmentos ("chunks"), normalmente por sección, y
recuperan el fragmento más relevante para la pregunta, no la página entera.
Si el primer párrafo de una sección empieza con "Além disso, isso também
ajuda..." ("Además, esto también ayuda..."), ese fragmento no tiene sentido
por sí solo. `chunk-boundary-lint` audita exactamente ese punto de corte.

## Qué verifica

1. **Frontera del chunk.** El párrafo no debe empezar con un conector que
   dependa de lo anterior ("além disso", "por isso", "também", "no
   entanto"...). Si la sección se extrae sola, ese conector no tiene a qué
   referirse.
2. **Answer-first.** El párrafo debe retomar al menos un término de su
   propio heading, señal de que la sección responde a su propio tema en la
   primera frase.

Es hermana de
[`citability-lint`](https://github.com/LucasFerrazSEO/citability-lint),
que audita el párrafo de forma aislada; esta audita la frontera entre
secciones.

## Instalación

Python 3.9 o superior, solo biblioteca estándar. Sin dependencias externas.

```bash
git clone https://github.com/LucasFerrazSEO/chunk-boundary-lint.git
cd chunk-boundary-lint
```

## Uso

**1. Ejecútala sobre un archivo HTML con headings H2/H3.**

```bash
python chunk_boundary_lint.py artigo.html
```

**2. Lee el informe.** Salida real de un artículo con dos secciones (la
primera tiene un problema intencional). La herramienta imprime su informe
en portugués de Brasil.

```
=== chunk-boundary-lint: secoes.html ===
2 seção/seções | OK 1 | ATENÇÃO 2

  ATENÇÃO  "Como funciona o schema markup": 1º parágrafo abre com conectivo "além disso" (a seção não sobrevive sozinha fora de contexto)
  ATENÇÃO  "Como funciona o schema markup": 1º parágrafo não retoma nenhum termo do heading (answer-first)

(Checagem mecânica de fronteira de chunk. Leitura humana continua manual.)
```

La segunda sección del mismo archivo no tiene ninguno de estos problemas,
así que cuenta como OK y no aparece en la lista de advertencias.

**3. Usa `--strict` en CI/CD** para bloquear la publicación cuando una
frontera de chunk está rota (código de salida 1 si hay alguna advertencia):

```bash
python chunk_boundary_lint.py artigo.html --strict
```

## Preguntas frecuentes

**¿chunk-boundary-lint es realmente gratuito?**
Sí. Es de código abierto con licencia MIT.

**¿Funciona con Markdown o solo con HTML?**
Solo con HTML con headings H2/H3 en esta versión. Convierte antes el
Markdown a HTML (por ejemplo, con el conversor de tu propio generador de
sitios estáticos) si quieres auditar una entrada en Markdown.

**¿"Answer-first" significa repetir la palabra clave del heading en el
párrafo?**
No exactamente. Significa retomar algún término relacionado con el
heading, por raíz de palabra. No es una regla de densidad de palabras
clave; es una verificación de coherencia entre la pregunta (heading) y la
respuesta (primer párrafo).

## Limitaciones

Cubre solo el portugués de Brasil y solo HTML con headings H2/H3.
"Answer-first" es una heurística por raíz de palabra, no una coincidencia
semántica de sinónimos, por lo que puede señalar un falso positivo cuando
la sección usa un término relacionado pero distinto del heading.

## Metodología

Una generalización de la verificación de frontera de chunk usada desde 2026
en el proceso editorial de [lucasferrazseo.com](https://lucasferrazseo.com).

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [O que é chunking?](https://lucasferrazseo.com/glossario/chunking/) (entrada del glosario de Lucas Ferraz SEO): cómo se divide el texto en fragmentos que la IA recupera antes de responder y cómo escribir cada párrafo.
- [Chunking de conteúdo para IA sem fatiar o texto](https://lucasferraz.com/blog/passagem-citavel-e-chunking/) (artículo en lucasferraz.com): por qué un pasaje que se sostiene por sí solo importa más que trocear el texto para la IA.
- [O que é RAG (Retrieval-Augmented Generation)?](https://lucasferrazseo.com/glossario/rag-retrieval-augmented-generation/) (entrada del glosario de Lucas Ferraz SEO): cómo funciona la técnica que hace que la IA busque fuentes antes de responder, y sus límites.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [citability-lint](https://github.com/LucasFerrazSEO/citability-lint): CLI que señala lo que impide que un fragmento sea citado por la búsqueda con IA.
- [heading-structure-lint](https://github.com/LucasFerrazSEO/heading-structure-lint): CLI que revisa la jerarquía de encabezados: H1 único, sin niveles saltados, sin encabezados vacíos.
- [ai-prose-patterns-pt](https://github.com/LucasFerrazSEO/ai-prose-patterns-pt): CLI que señala seis construcciones estructurales comunes en textos en portugués generados por máquina.
- [page-to-ai-markdown](https://github.com/LucasFerrazSEO/page-to-ai-markdown): CLI que convierte una URL en el markdown limpio que un crawler de IA lee sin JavaScript.
- [geo-lint-action](https://github.com/LucasFerrazSEO/geo-lint-action): GitHub Action que ejecuta verificaciones de GEO de código abierto en los pull requests.

## Cómo contribuir

Los reportes de errores y las sugerencias son bienvenidos a través de [GitHub Issues](https://github.com/LucasFerrazSEO/chunk-boundary-lint/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Consulta [LICENSE](LICENSE).
