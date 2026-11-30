# *Cantos dos animais primordiais* (mi_cantos_atanasio) — revisão de fechamento

**Estado em 5 ago. 2026:** seis emendas aplicadas e **staged** (só os `.tex`; o
commit é do Luan). Compila igual ao `HEAD` — 144 pp, zero `Missing character`,
os mesmos 13 overfull/underfull.

É o livro mais bem cuidado da coleção: a varredura mecânica não achou **nenhum**
espaço comido, travessão quebrado, chave de itálico aberta nem grafia
pré-Acordo. O que apareceu foi um defeito na ficha catalográfica que **saía
impresso**, e quatro coisas de detalhe.

---

## 1. Emendas aplicadas (staged)

| # | Onde | Antes → depois | Por quê |
|---|------|----------------|---------|
| 1.1 | `2-creditos.tex:36` | "\\textsc{ii}.**\\.**Izaque João" → "\\textsc{ii}.**\\,**Izaque João" | **saía impresso como "ii.İzaque"**. O `\.` é o comando de **ponto sobreposto** do LaTeX, então `\.I` compunha um İ (I com pingo). Era para ser `\,`, o espaço fino. Conferido no PDF antes e depois |
| 1.2 | `2-creditos.tex:36, 45` | `\textsc{i.}` → `\textsc{i}.` | ponto fora do versalete, como nos outros nove |
| 1.3 | `TEXTO.tex:159` | "como afastar, atrair**\_**extirpar, proteger" → "atrair**,** extirpar" | vírgula comida na enumeração da nota sobre o *jehovasa* |
| 1.4 | `TEXTO.tex:1127` | "**implica na** retirada de quatro peles" → "**implica a** retirada" | *implicar* é transitivo direto na norma; e a frase é da nota editorial, não do autor |
| 1.5 | `TEXTO.tex:815` | `\emph{hu'í,}` → `\emph{hu'í},` | vírgula em itálico |
| 1.6 | `TEXTO.tex:1516` | `\emph{guahu,}` → `\emph{guahu},` | idem |

**Não mexi no `Conto : Literatura brasileira`** da ficha, apesar de três livros da
coleção trazerem "Conto: Literatura" sem o espaço. O espaço antes dos dois-pontos
é a pontuação **correta** de catalogação (ISBD); quem está fora do padrão são os
outros três, e isso é assunto da catalogadora.

---

## 2. Decisões pendentes

### 2a. A nota do gambá lista "mbyku" duas vezes (`TEXTO.tex:1262-1263`)

> "Os Kaiowá conhecem diferentes tipos de gambá --- *aguara*, *kure'i*,
> **mbyku**, *mykure*, **mbyku** --- e cada um deles tem características
> específicas."

Cinco itens, quatro distintos. Ou sobra um "mbyku" ou o quinto tipo perdeu o
nome. Não apaguei porque as duas saídas mudam o conteúdo da nota, e só quem
escreveu sabe qual é. É o item mais visível do livro depois do İ.

### 2b. Grafia guarani — divergências internas

Não mexi em nenhuma, pela regra da casa sobre línguas indígenas.

| onde | uma forma | a outra |
|---|---|---|
| `TEXTO.tex:578` | "Hoh**oõ**" (1×) | "Hoh**õo**" (l. 585, 625, 629, 632, 664) — o til trocou de vogal |
| `TEXTO.tex:649` | "Amondo **inambu ju**" | "Amondo **Inambuju**" (l. 637, 639, 647, 658, 660) |
| `TEXTO.tex:1732` | "**jagarete**" | "**jaguarete**" (dezenas de vezes no mesmo capítulo) |
| `TEXTO.tex:1745` | "**Upeicha**" | "**Upéicha**" (sempre com acento) |
| `TEXTO.tex:852` | "Pete**ỹ** ára" | "Pete**ĩ**" (l. 284, 853, 1357, 1363, 1762) |
| `TEXTO.tex:283` | "yvy**v**ra" | "yvyra" |
| `TEXTO.tex:815, 824, 860` | "hu'**í**" | "hu'i" |
| `TEXTO.tex:814` | "Ñamo**ῖ**" | "Ñam**õ**i" (l. 852, 853, 1084) |

### 2c. O iota grego e o `ĩ` latino, misturados

O livro usa **duas letras diferentes** para o mesmo som: `ῖ` (U+1FD6, iota grego
com perispômeno, **56×**) e `ĩ` (U+0129, i latino com til, **40×**). Em três
lugares elas aparecem **na mesma linha, na mesma palavra**:

- l. 103 e 132: `Gué**ῖ** gué**ĩ}`
- l. 877-878: `ereguapy re**ĩ** guyra` / `ereguapy re**ῖ** guyra`

**Renderizei a p. 37: as duas saem idênticas nesta fonte.** É o mesmo caso já
julgado no yvyrupa ("não mexer para a reimpressão; importa só para o EPUB").
Registro aqui com a contagem porque, na hora da conversão, é preciso normalizar
tudo para `ĩ` partindo dos `.tex`.

### 2d. Menores

- `TEXTO.tex:742` — `ha'e i\emph{guahu}rã he'i` põe o itálico **no meio da
  palavra**; nas outras ocorrências ("iguahu", l. 701, 795) a palavra inteira fica
  no redondo.
- `TEXTO.tex:231-245` — a Tartaruga é "**a** Tartaruga macho" na l. 232 e "**o**
  Tartaruga" na l. 237, com os adjetivos no masculino daí em diante.
- `TEXTO.tex:1209` × `:1238` — o "hóĩ, hóĩ…" do Caburé vai em itálico no capítulo
  em português e no redondo no capítulo em guarani.
- `TEXTO.tex:171` — "deixando **ela** pronta para capturar" (registro oral).
- `PRETAS.tex:1` — "26 histórias de aves e outros animais da mata,
  **acompanhados** pelos cantos": concorda com "animais", não com "histórias".
  Defensável por proximidade; fica o registro.

---

## 3. Falsos alarmes — não "corrija"

- **`PRETAS.tex:1` — "apresenta 26 histórias".** **Contei os capítulos em
  português: são exatamente 26.** Fecha. E "26" em algarismo está dentro da
  norma da casa (por extenso só até dezenove).
- **`\emph{}` dentro de `\itshape`** nos blocos de verso — as palavras guarani
  saem no **redondo** dentro do verso italicizado. É o comportamento correto do
  `\emph` aninhado, e é o que a página mostra. Não trocar por `\textit`.
- **`\letra{A}{}Jararaca`, `\letra{O}{}pássaro`** etc. — a capitular sem espaço;
  renderizada, sai com o respiro certo. Ver a medição no `DUVIDAS-CANTOS.md` (em `mi_trans_cantos`).
- **Bloco comentado em `TEXTO.tex:527-530`** — é a versão anterior do parágrafo
  de abertura do Tamanduá, deixada de propósito, como os versos comentados do
  tatu.
- **`\qb{}` e `\EP[n]`** — comandos de diagramação para quebra de verso longo e
  espaçamento. Não são resíduo.
