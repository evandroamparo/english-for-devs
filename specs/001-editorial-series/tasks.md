# Tasks: Série Editorial English for Devs

**Input**: Design documents from `/specs/001-editorial-series/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/

**Tests**: Nenhum teste automatizado foi solicitado. O fluxo será validado por revisões editoriais e pelo quickstart.

**Organization**: Tasks agrupadas por user story para manter independência entre planejamento, redação, SEO e imagens.

## Formato: `[ID] [P?] [Story] Description`

- **[P]**: Pode ser executada em paralelo com outra tarefa sem compartilhar arquivo incompleto.
- **[Story]**: Identifica a user story; setup, fundação e polish não usam esse marcador.
- Toda tarefa inclui um caminho ou artefato editorial explícito.

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Preparar a estrutura editorial compartilhada.

- [X] T001 Create the articles directory at `articles/` per `specs/001-editorial-series/plan.md`
- [X] T002 Register `Tema da série.Sequência` as the fixed 01–09 article-number mapping from `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/research.md`
- [X] T003 Prepare the planning record template from `specs/001-editorial-series/contracts/editorial-plan.md`
- [X] T004 Prepare the article delivery template from `specs/001-editorial-series/contracts/article-frontmatter.md`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Definir os gates que bloqueiam toda a redação automática.

**CRITICAL**: Nenhum arquivo em `articles/` pode ser criado até o planejamento correspondente estar aprovado.

- [X] T005 Encode the `Planejamento editorial.estado` transitions `rascunho -> aprovado -> concluído` from `specs/001-editorial-series/data-model.md`
- [X] T006 Encode `Arquivo do artigo.número` as a fixed two-digit prefix 01–09 and `Arquivo do artigo.nome` as unique per `specs/001-editorial-series/data-model.md`
- [X] T007 Encode the `Arquivo do artigo.normalização` rules from `specs/001-editorial-series/data-model.md` in the filename workflow
- [X] T008 [P] Define a shared overlap review for `Tema da série.Limites` that documents included and excluded boundaries for adjacent themes in `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/spec.md`
- [X] T009 [P] Preserve `Decisão de imagem.Prompt` and its required exact instruction in image-capable planning packages per `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/contracts/editorial-plan.md`

**Checkpoint**: Foundation ready - planning packages can be prepared without writing any article.

---

## Phase 3: User Story 1 - Aprovar o planejamento de um artigo (Priority: P1) MVP

**Goal**: Preparar um planejamento completo por tema, aguardar ajustes e obter aprovação antes da redação.

**Independent Test**: Solicitar o planejamento de qualquer artigo e confirmar que nenhum texto final ou arquivo em `articles/` é produzido antes da aprovação.

- [X] T010 [US1] Present a complete planning package for Artigo 1 using `specs/001-editorial-series/contracts/editorial-plan.md`
- [X] T011 [US1] Present a complete planning package for Artigo 2 using `specs/001-editorial-series/contracts/editorial-plan.md`
- [X] T012 [US1] Present a complete planning package for Artigo 3 using `specs/001-editorial-series/contracts/editorial-plan.md`
- [X] T013 [US1] Present a complete planning package for Artigo 4 using `specs/001-editorial-series/contracts/editorial-plan.md`
- [X] T014 [US1] Present a complete planning package for Artigo 5 using `specs/001-editorial-series/contracts/editorial-plan.md`
- [X] T015 [US1] Present a complete planning package for Artigo 6 using `specs/001-editorial-series/contracts/editorial-plan.md`
- [X] T016 [US1] Present a complete planning package for Artigo 7 using `specs/001-editorial-series/contracts/editorial-plan.md`
- [X] T017 [US1] Present a complete planning package for Artigo 8 using `specs/001-editorial-series/contracts/editorial-plan.md`
- [X] T018 [US1] Present a complete planning package for Artigo 9 using `specs/001-editorial-series/contracts/editorial-plan.md`
- [X] T019 [US1] Record planning adjustments in the review record while preserving `Planejamento editorial.estado` until renewed approval, per `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/spec.md`
- [X] T020 [US1] Validate `Planejamento editorial.Itens incluídos e omitidos da pauta` and omission rationales against each detailed topic in `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/spec.md`
- [X] T021 [P] [US1] Validate `Planejamento editorial.Restrições específicas por artigo` for Articles 1–4, including Article 2 pair limits, wonder/wondering use in Article 3, and Article 4 interchangeability guidance, against `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/spec.md`
- [X] T022 [P] [US1] Validate `Planejamento editorial.Restrições específicas por artigo` for Article 5: select approximately 10–12 primary idioms, use optional items only if appropriate, and record grouping and omission rationale per `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/spec.md`
- [X] T023 [P] [US1] Validate `Planejamento editorial.Restrições específicas por artigo` for Articles 6–9, including concise practical coverage, written-versus-phonetic distinctions, and Brazilian-Portuguese-specific boundaries and exclusions, against `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/spec.md`
- [X] T024 [US1] Require renewed user approval for substantial editorial-title changes and update the title-derived suffix while preserving `Arquivo do artigo.número` and uniqueness of `Arquivo do artigo.nome` per `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/spec.md`

**Checkpoint**: Every requested planning package is approvable independently and none starts article writing.

---

## Phase 4: User Story 2 - Produzir um artigo aprovado por vez (Priority: P1)

**Goal**: Escrever somente um artigo aprovado por vez em português brasileiro e com inglês americano.

**Independent Test**: Concluir um artigo aprovado e confirmar que nenhum dos outros oito artigos é iniciado sem novo comando explícito.

- [X] T025 [US2] After separate explicit writing authorization and approval, write Article 1 to `articles/01-<approved-editorial-title-normalized>.md`, following `Artigo.conteúdo`, `Artigo.exemplos`, `Artigo.extensão`, `Artigo.metadados aprovados`, `Artigo.arquivo` and `Artigo.condição de criação` in `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/contracts/article-frontmatter.md`
- [X] T026 [US2] After separate explicit writing authorization and approval, write Article 2 to `articles/02-qual-palavra-usar-em-ingles-no-dia-a-dia.md`, following `Artigo.conteúdo`, `Artigo.exemplos`, `Artigo.extensão`, `Artigo.metadados aprovados`, `Artigo.arquivo` and `Artigo.condição de criação` in `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/contracts/article-frontmatter.md`
- [X] T027 [US2] After separate explicit writing authorization and approval, write Article 3 to `articles/03-expressoes-em-ingles-que-deixam-conversas-mais-naturais.md`, following `Artigo.conteúdo`, `Artigo.exemplos`, `Artigo.extensão`, `Artigo.metadados aprovados`, `Artigo.arquivo` and `Artigo.condição de criação` in `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/contracts/article-frontmatter.md`
- [X] T028 [US2] After separate explicit writing authorization and approval, write Article 4 to `articles/04-<approved-editorial-title-normalized>.md`, following `Artigo.conteúdo`, `Artigo.exemplos`, `Artigo.extensão`, `Artigo.metadados aprovados`, `Artigo.arquivo` and `Artigo.condição de criação` in `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/contracts/article-frontmatter.md`
- [X] T029 [US2] After separate explicit writing authorization and approval, write Article 5 to `articles/05-idioms-em-ingles-expressoes-uteis-no-trabalho-e-no-dia-a-dia.md`, following `Artigo.conteúdo`, `Artigo.exemplos`, `Artigo.extensão`, `Artigo.metadados aprovados`, `Artigo.arquivo` and `Artigo.condição de criação` in `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/contracts/article-frontmatter.md`
- [X] T030 [US2] After separate explicit writing authorization and approval, write Article 6 to `articles/06-pequenas-palavras-como-nuances-em-ingles-mudam-o-sentido.md`, following `Artigo.conteúdo`, `Artigo.exemplos`, `Artigo.extensão`, `Artigo.metadados aprovados`, `Artigo.arquivo` and `Artigo.condição de criação` in `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/contracts/article-frontmatter.md`
- [X] T031 [US2] After separate explicit writing authorization and approval, write Article 7 to `articles/07-<approved-editorial-title-normalized>.md`, following `Artigo.conteúdo`, `Artigo.exemplos`, `Artigo.extensão`, `Artigo.metadados aprovados`, `Artigo.arquivo` and `Artigo.condição de criação` in `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/contracts/article-frontmatter.md`
- [X] T032 [US2] After separate explicit writing authorization and approval, write Article 8 to `articles/08-o-ingles-que-voce-ouve-mas-nem-sempre-ve-escrito.md`, following `Artigo.conteúdo`, `Artigo.exemplos`, `Artigo.extensão`, `Artigo.metadados aprovados`, `Artigo.arquivo` and `Artigo.condição de criação` in `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/contracts/article-frontmatter.md`
- [X] T033 [US2] After separate explicit writing authorization and approval, write Article 9 to `articles/09-erros-comuns-de-brasileiros-ao-falar-ingles-como-evitar-interferencias.md`, following `Artigo.conteúdo`, `Artigo.exemplos`, `Artigo.extensão`, `Artigo.metadados aprovados`, `Artigo.arquivo` and `Artigo.condição de criação` in `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/contracts/article-frontmatter.md`
- [X] T034 [P] [US2] Apply final review requirements from `specs/001-editorial-series/contracts/article-frontmatter.md` to each completed article in `articles/`

**Checkpoint**: At most one article is produced in each independently authorized execution.

---

## Phase 5: User Story 3 - Otimizar o conteúdo sem prejudicar a leitura (Priority: P2)

**Goal**: Separar metadados SEO da leitura natural e validar a estrutura H2.

**Independent Test**: Revisar um planejamento ou artigo concluído e confirmar que título editorial, título SEO, slug, meta description e palavras-chave estão separados e coerentes.

- [X] T035 [P] [US3] Validate `Conjunto de metadados SEO.Título editorial`, `.Título SEO`, `.Slug`, `.Palavra-chave principal` and `.Palavras-chave secundárias` as separate and coherent fields in all nine plans using `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/contracts/editorial-plan.md`
- [X] T036 [P] [US3] Validate `Planejamento editorial.Lista de H2` and secondary-keyword coherence against `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/contracts/editorial-plan.md`
- [X] T037 [US3] Keep `Planejamento editorial.Meta description` at approximately 160 characters or fewer, citing `specs/001-editorial-series/data-model.md`
- [X] T038 [P] [US3] Reject artificial keyword-list formatting during review of completed articles in `specs/001-editorial-series/contracts/article-frontmatter.md`
- [X] T039 [P] [US3] Validate `Planejamento editorial.Lista de H2` aligns with each approved article in `articles/` without altering `Arquivo do artigo.número` per `specs/001-editorial-series/data-model.md`

**Checkpoint**: SEO fields remain coherent and do not override readability.

---

## Phase 6: User Story 4 - Avaliar e preparar a imagem principal (Priority: P3)

**Goal**: Validar as decisões fundamentadas de imagem registradas nos planejamentos.

**Independent Test**: Revisar os nove planejamentos concluídos e confirmar que cada um registra uma decisão explícita de usar ou não usar imagem principal, com justificativa.

- [X] T040 [P] [US4] Review `Decisão de imagem.Resultado` and `Decisão de imagem.Justificativa` for Articles 1–3 in completed planning packages using `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/contracts/editorial-plan.md`
- [X] T041 [P] [US4] Review `Decisão de imagem.Resultado` and `Decisão de imagem.Justificativa` for Articles 4–6 in completed planning packages using `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/contracts/editorial-plan.md`
- [X] T042 [P] [US4] Review `Decisão de imagem.Resultado` and `Decisão de imagem.Justificativa` for Articles 7–9 in completed planning packages using `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/contracts/editorial-plan.md`
- [X] T043 [US4] Validate `Decisão de imagem.Método`, `Decisão de imagem.Fonte/licença`, `Decisão de imagem.Descrição`, `Decisão de imagem.Posicionamento` and `Decisão de imagem.Legenda` in each applicable planning package using `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/contracts/editorial-plan.md`
- [X] T044 [US4] Validate `Decisão de imagem.Prompt` records for description, position, caption and the exact required instruction from `specs/001-editorial-series/data-model.md` and `specs/001-editorial-series/contracts/editorial-plan.md`

**Checkpoint**: Every article has an approved image decision, or an explicit documented decision not to use one.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Validar consistência da série e fechar o fluxo sem iniciar artigos não autorizados.

- [X] T045 [P] Validate `Arquivo do artigo.número`, `Arquivo do artigo.nome` and `Arquivo do artigo.normalização` produce unique Markdown names with fixed prefixes 01–09 in `articles/` per `specs/001-editorial-series/data-model.md`
- [X] T046 [P] Validate `Tema da série.Limites` prevent unnecessary repeated explanations or essential examples across completed articles in `articles/` per `specs/001-editorial-series/data-model.md`
- [X] T047 [P] Validate `Artigo.conteúdo` remains natural in Brazilian Portuguese and `Artigo.exemplos` use American English in each approved article under `articles/` per `specs/001-editorial-series/data-model.md`
- [X] T048 Run the scenarios in `specs/001-editorial-series/quickstart.md` after at least one planning and approval cycle, then count every completed article and document any exception to `Artigo.extensão` in `specs/001-editorial-series/data-model.md`
- [X] T049 Review `specs/001-editorial-series/checklists/editorial-series.md` and preserve unchecked reviewer-owned items
- [X] T050 Confirm the workflow stops after every article unless the user gives a new explicit article command, as required by `specs/001-editorial-series/spec.md`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies.
- **Foundational (Phase 2)**: Depends on Setup and blocks every user story.
- **User Stories**: US1 can begin after Foundational. US2 depends on the individual planning package being approved. US3 and US4 validate the planning and article outputs.
- **Polish**: Depends on the desired articles and validations being complete.

### User Story Dependencies

- **US1**: Independent after Foundation; produces approval-ready plans.
- **US2**: Depends on US1 approval for each article and requires a separate writing authorization.
- **US3**: Depends on planning or article fields created in US1/US2.
- **US4**: Depends on planning packages in US1 and does not authorize any article automatically.

### Within Each User Story

- Planning packages must be presented before article tasks.
- Adjustments must be incorporated before renewed approval.
- Article tasks must stop after the approved article and wait for a separate command.
- SEO and image validation happen after or alongside the relevant planning record.

## Parallel Opportunities

- Foundational tasks T005–T007 update the shared data model and should be handled sequentially; T008 and T009 can run in parallel because they update separate planning artifacts.
- Planning tasks T010–T018 must be prepared one at a time in response to explicit article requests.
- After the relevant plans exist, the independent scope validations T021–T023 can run in parallel.
- SEO validations T035–T036 and T038–T039 can run in parallel after planning fields exist.
- Image-decision reviews T040–T042 can run in parallel for separate article groups after their plans exist.
- Cross-article reviews T045–T047 can run in parallel across distinct completed articles.

## Parallel Example: User Story 1 Scope Validation

```text
T021 Validate Article 1–4 planning boundaries
T022 Validate Article 5 idiom selection
T023 Validate Article 6–9 topic-specific constraints
```

Planning packages T010–T018 are not a parallel batch: each is prepared only for an explicitly
requested article and awaits its own approval.

## Parallel Example: User Story 3

```text
T035 Validate SEO title and slug coherence
T036 Validate keywords and H2
T038 Review artificial keyword formatting
T039 Validate H2-to-content alignment
```

## Parallel Example: User Story 4

```text
T040 Review image decisions for Articles 1–3
T041 Review image decisions for Articles 4–6
T042 Review image decisions for Articles 7–9
```

Article-writing tasks T025–T033 are never parallelized: the workflow waits for separate approval
and authorization for each article.

## Implementation Strategy

### MVP First (User Story 1)

1. Complete Setup and Foundational phases.
2. Prepare the planning package for one selected article.
3. Present and adjust the package until explicit approval.
4. STOP. Do not write the article without separate authorization.
5. Only then produce the approved article as US2.

### Sequential Article Strategy

1. Complete planning and approval for Article 1.
2. Write only Article 1 after explicit writing authorization.
3. Stop and await the next explicit article command.
4. Repeat independently for Articles 2–9.

### Polish

1. Review each article independently.
2. Run the cross-series name, overlap and style validations.
3. Preserve any unchecked reviewer-owned checklist items.

## Notes

- [P] tasks = different files or independent editorial records.
- [Story] labels map tasks to the four user stories in `spec.md`.
- Every Article 1–9 task is independent of the remaining article-writing tasks.
- Article-writing tasks must not execute without approval and separate explicit authorization.
- Article titles and final filenames remain pending until the individual planning packages are approved.

## Phase 8: Convergence

- [X] T051 [US1] [US2] Complete and validate the Artigo 4 planning and writing flow, after explicit planning approval and separate writing authorization, per FR-001 and FR-012 (missing)
- [X] T052 [US2] [SC-003] Either reduce Articles 3, 8 and 9 to 500–800 words or document a specific justified exception for each exceptional article in `specs/001-editorial-series/data-model.md`, preserving concise coverage per FR-019 (partial)

## Phase 9: Convergence

- [X] T053 [US1] [US2] Restore the Artigo 4 workflow by presenting and obtaining approval for its complete planning package, then obtain separate writing authorization and create its single Markdown article, per FR-001, FR-012, SC-001 and SC-011 (contradicts)
