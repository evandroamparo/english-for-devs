# Implementation Plan: Padrões de legibilidade e aprendizagem para artigos

**Branch**: `002-article-reading-guidelines` | **Date**: 2026-12-03 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/002-article-reading-guidelines/spec.md`

## Summary

Estabelecer e aplicar um padrão editorial verificável para artigos: cada exemplo em inglês
aparece em citação em bloco separada da explicação; expressões idiomáticas recebem explicação
de sentido em português e exemplo contextualizado; links internos apontam apenas para artigos
publicados e pertinentes; e pronúncia é indicada somente para palavras individuais não
intuitivas para falantes de português. A validação é editorial e baseada nos arquivos Markdown
do projeto, sem alterações de software ou dependências.

## Technical Context

**Language/Version**: Markdown; português brasileiro no conteúdo editorial

**Primary Dependencies**: Nenhuma; edição e revisão de texto

**Storage**: Arquivos Markdown existentes em `articles/`; especificação e artefatos de projeto
em `specs/`

**Testing**: Revisão editorial contra os requisitos e cenários em `spec.md`, com os passos de
validação descritos em `quickstart.md`; SC-005 é uma métrica posterior e não integra a
validação editorial desta feature.

**Target Platform**: Repositório de conteúdo Markdown

**Project Type**: Projeto editorial documental

**Performance Goals**: Não aplicável; a qualidade é verificada por revisão do conteúdo

**Constraints**: Preservar voz editorial e significado dos artigos; exemplos em blocos
separados; links somente para conteúdo existente e relacionado; nenhuma pronúncia de frases
inteiras ou expressões completas; sem reescrita retroativa obrigatória em lote

**Scale/Scope**: Padrões para artigos da série; aplicar na produção e na revisão editorial
normal, sem iniciar artigos automaticamente nem alterar artigos fora de revisão autorizada

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

1. **Língua e tom**: PASS — manter português brasileiro claro, informal e profissional.
2. **Inglês e contexto**: PASS — preservar exemplos naturais, preferencialmente americanos,
   contextualizados no cotidiano e no trabalho.
3. **Qualidade linguística**: PASS — explicar sentidos sem tradução literal enganosa e
   orientar pronúncia somente quando agregar clareza.
4. **Concisão**: PASS — a formatação não exige ampliar o conteúdo além do necessário para
   esclarecer o exemplo.
5. **SEO e estrutura**: PASS — não altera os metadados SEO ou a estrutura editorial existentes.
6. **Identidade da série**: PASS — links relacionados devem complementar o tema sem duplicar
   conteúdo ou borrar limites entre artigos.
7. **Imagens e aprovação**: PASS — não altera o fluxo de planejamento, aprovação ou decisão
   individual sobre imagens.
8. **Produção sequencial**: PASS — os padrões não autorizam produção automática ou em lote.
9. **Consistência da série**: PASS — aplica os mesmos critérios de leitura e aprendizagem a
   todos os artigos quando produzidos ou revisados.

**Gate inicial**: PASS — não há conflito com a constituição ou esclarecimentos pendentes.

## Project Structure

### Documentation (this feature)

```text
specs/002-article-reading-guidelines/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── checklists/
│   └── requirements.md
└── tasks.md              # Fase posterior (/speckit-tasks)
```

### Source Content (repository root)

```text
articles/
├── 01-*.md
├── 02-*.md
├── ...
└── 09-*.md
```

**Structure Decision**: O projeto é composto por conteúdo editorial, não por aplicação ou
serviço. Os artigos existentes permanecem em `articles/`; a especificação e os guias de
planejamento e validação ficam no diretório da feature em `specs/`. A implementação não cria
contratos de API nem exige alteração de dependências.

## Phase 0: Research

As decisões e referências de formato estão registradas em [research.md](./research.md).
Nenhum desconhecido técnico ou dependência externa foi identificado.

## Phase 1: Design

- Entidades editoriais e suas validações: [data-model.md](./data-model.md).
- Procedimento de validação editorial: [quickstart.md](./quickstart.md).
- Contratos: não aplicável; o projeto não expõe interfaces para sistemas externos, e o formato
  dos artigos é conteúdo Markdown validado por revisão editorial.

**Gate pós-design**: PASS — o modelo e a validação seguem a especificação e a constituição;
nenhuma exceção ou dependência adicional foi introduzida.

## Complexity Tracking

Nenhuma violação da constituição exige justificativa adicional.
