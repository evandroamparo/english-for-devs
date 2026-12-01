# Implementation Plan: Série Editorial English for Devs

**Branch**: `001-editorial-series` | **Date**: 2026-11-28 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/001-editorial-series/spec.md`

## Summary

Entregar nove artigos editoriais curtos para desenvolvedores brasileiros por meio de um fluxo
manual, sequencial e aprovado pelo usuário. A execução será documental: cada solicitação gera
primeiro um planejamento completo alinhado à pauta revisada, registrando itens incluídos,
omitidos e limites específicos do artigo. Após aprovação e autorização de redação, cria
exatamente um arquivo Markdown aprovado em `articles/`.

## Technical Context

**Language/Version**: Markdown; português brasileiro no conteúdo

**Primary Dependencies**: Nenhuma; revisão humana e ferramentas de edição de texto

**Storage**: Arquivos Markdown locais em `articles/`

**Testing**: Revisão editorial do planejamento e artigo contra a pauta revisada, limites entre
artigos, nomes de arquivo, contagem de palavras, SEO e consistência da série

**Target Platform**: Repositório de conteúdo; publicação em plataforma posterior fora do escopo

**Project Type**: Projeto editorial documental

**Performance Goals**: Um planejamento aprovado por artigo; um artigo final produzido por vez

**Constraints**: Aprovação obrigatória antes da redação; inglês americano; preferência de 500 a
800 palavras; limites e regras específicas por artigo conforme `spec.md`; nenhuma execução
automática entre artigos

**Scale/Scope**: Exatamente nove artigos independentes, com sequência editorial controlada

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

1. **Língua e tom**: PASSAR — planejar e redigir em português brasileiro, informal e profissional.
2. **Uso do inglês**: PASSAR — exemplos em inglês americano e contexto de tecnologia/cotidiano.
3. **Qualidade linguística**: PASSAR — precisão real, sem simplificações enganosas.
4. **Concisão**: PASSAR — validar preferência de 500–800 palavras por artigo.
5. **SEO e estrutura**: PASSAR — campos separados e subtítulos coerentes.
6. **Identidade da série**: PASSAR — limites explícitos para evitar sobreposição.
7. **Imagens**: PASSAR — decisão individual e dados completos quando houver imagem.
8. **Produção sequencial**: PASSAR — apenas um planejamento por comando e redação após aprovação.
9. **Arquivo Markdown**: PASSAR — um arquivo por artigo com prefixo fixo de dois dígitos
   derivado da ordem da pauta e restante derivado do título aprovado.
10. **Pauta revisada**: PASSAR — seleção, omissões e restrições específicas por artigo são
    verificadas sem ampliar a série além dos nove temas.

## Project Structure

### Documentation (this feature)

```text
specs/001-editorial-series/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── pauta-revisada.md
├── contracts/
│   ├── editorial-plan.md
│   └── article-frontmatter.md
└── checklists/
    ├── editorial-series.md
    └── requirements.md
```

### Source Code (repository root)

```text
articles/
├── 01-<titulo-editorial-aprovado-normalizado>.md
├── 02-<titulo-editorial-aprovado-normalizado>.md
├── ...
└── 09-<titulo-editorial-aprovado-normalizado>.md
```

**Structure Decision**: Usar `articles/` na raiz do repositório para os nove arquivos finais.
Os artefatos operacionais permanecem em `specs/001-editorial-series/`; `pauta-revisada.md`
registra a fonte editorial fornecida e `spec.md` é a referência normativa consolidada.

## Complexity Tracking

Nenhuma violação da constituição exige justificativa adicional.
