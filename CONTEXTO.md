# Contexto do projeto

> **Atualizado em:** 2026-12-23
> **Base adotada:** base-projetos 0.2.0

Este documento cobre o repositório público que hospeda as páginas prontas do curso "Python para Dados", o que ele guarda e como ele é atualizado. A finalidade e o público estão no [README](README.md).

## Stack e ambiente

| Componente | Escolha e versão | Fonte ou motivo |
|---|---|---|
| Conteúdo | páginas HTML estáticas, uma por aula, mais a página inicial | listagem da raiz (`index.html`, pastas de aulas) |
| Motor das aulas | marimo, com JavaScript e CSS gerados (`comum/assets/`) | arquivos em `comum/assets/`; versão não verificada neste repositório |
| Hospedagem | GitHub Pages, pasta raiz, branch `main` | README do repositório fonte (`cursos/oficina-conexao-ccsro/README.md`) |
| Arquivo de controle | `.nojekyll` vazio, para o Pages servir as pastas com `_` e `.` | listagem da raiz |
| Gerador do conteúdo | não está aqui: fica em `cursos/oficina-conexao-ccsro/ferramentas/` | README do repositório fonte |

## Estrutura real

- `index.html`: página inicial com a lista das aulas.
- `00_Comece_por_aqui/` a `18_Projeto_final/`: 19 pastas de aulas, cada uma com um `index.html`.
- `A1_Colinha/` e `A2_Dicionario_de_erros_de_dados/`: os dois anexos de consulta, também com `index.html`.
- `dados/`: os arquivos de dados que as páginas leem.
- `dicionario/`: a página do dicionário de dados.
- `comum/`: motor e recursos compartilhados (`assets/`, `icone.png`).
- `404.html`: página de erro.
- `LICENSE.md` e `README.md`: texto de licença e apresentação do repositório.

Este repositório não tem código-fonte. Tudo aqui é cópia de `site/` do repositório fonte (`cursos/oficina-conexao-ccsro`).

## Execução e verificações

| Finalidade | Comando e diretório | Pré-requisitos | Estado, data e resultado |
|---|---|---|---|
| Atualizar as páginas | copiar o conteúdo de `site/` do repositório fonte para cá, apagando antes o que havia (menos `.git`), e enviar | repositório fonte gerado e conferido | não executado |
| Ver o site local | `python -m http.server 8000 --directory site` no repositório fonte | Python | não executado |
| Testes automatizados | não há testes neste repositório | - | não aplicável |

## Contratos e restrições

- O endereço público é https://marlonrf.github.io/oficina-conexao-ccsro/ (README). Mudar o nome do repositório muda o endereço das páginas.
- As aulas leem os dados pelo endereço `.../dados/` deste site (ver `URL_DADOS` no repositório fonte).
- A pasta raiz do repositório tem de ser exatamente o conteúdo de `site/`, com `.nojekyll`.
- Licença: `LICENSE.md` diz que o material não pode ser copiado, redistribuído ou modificado sem autorização por escrito do autor. Os dados seguem as condições do registro no Zenodo.

## Armadilhas verificadas

| Armadilha | Efeito observado | Como evitar | Evidência e data |
|---|---|---|---|
| Nenhuma registrada | - | - | - |

## Exceções às diretrizes

| Regra padrão | Exceção e motivo | Origem da decisão |
|---|---|---|
| Nenhuma registrada | - | - |

## Destinos dos registros

Não existem registros de decisão neste repositório. Os registros do curso ficam no repositório fonte (`cursos/oficina-conexao-ccsro/docs/`). Handoff próprio: não definido.
