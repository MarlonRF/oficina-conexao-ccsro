# Python para Dados — site publicado

Site do curso, no ar em <https://marlonrf.github.io/oficina-conexao-ccsro/>.

**Este repositório guarda só o site pronto.** As aulas não se escrevem aqui:
elas nascem em notebooks marimo, no projeto
`oficina-conexao-ccsro`, que gera estas páginas. Editar o HTML daqui é trabalho
perdido — na próxima geração ele é sobrescrito.

## Para quem é

Alunos do curso. É material didático público, aberto no navegador, sem instalar
nada: cada aula roda Python dentro da própria página.

## O curso

Dezenove aulas, da primeira tabela até avaliar um modelo, mais dois anexos:

| | |
|---|---|
| 00 | Comece por aqui |
| 01–04 | Da lista de dicionários à tabela · tipos e dicionário de dados · escolher colunas e linhas · contar frequências e proporções |
| 05–08 | O centro (média, mediana e moda) · a forma dos dados (histograma) · espalhamento (desvio padrão e quartis) · boxplot passo a passo |
| 09–11 | Comparar grupos · o tempo nos dados · relações (dispersão e correlação) |
| 12–14 | Dados que faltam e dados estranhos · preencher lacunas (imputação) · criar novas colunas |
| 15–17 | O que é um modelo (a reta) · mais entradas (o plano) · avaliar um modelo (treino e teste) |
| 18 | Projeto final |
| A1, A2 | Colinha · dicionário de erros de dados |
| `dicionario/` | Glossário dos termos usados no curso |

## O que tem aqui

Cada aula é uma pasta com um `index.html` e os arquivos que ele carrega: ao
todo 761 arquivos, a maior parte JavaScript e fontes do marimo. Há também um
`index.html` na raiz, que é a capa, e um `.nojekyll`, que impede o GitHub Pages
de tentar processar as pastas.

## Como ver

- **Publicado:** o endereço acima.
- **No seu computador:** sirva a pasta com `python -m http.server` e acesse
  `http://localhost:8000`. Abrir o `index.html` direto no navegador não
  funciona bem, porque as aulas carregam arquivos por rede.

## Como mudar uma aula

1. Edite o notebook correspondente no projeto `oficina-conexao-ccsro`.
2. Gere o HTML por lá.
3. Copie o resultado para a pasta da aula aqui e empurre.

© 2026 Marlon Faria. Todos os direitos reservados.

O contexto técnico está no [CONTEXTO](CONTEXTO.md) e as diretrizes de trabalho
no [AGENTS](AGENTS.md).
