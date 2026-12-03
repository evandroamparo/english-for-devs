# Tasks: Padrões de legibilidade e aprendizagem para artigos

**Input**: Design documents from `specs/002-article-reading-guidelines/`

**Prerequisites**: `plan.md`, `spec.md`, `research.md`, `data-model.md`, `quickstart.md`

**Tests**: No automated test tasks are needed; the feature is editorial and validated with
the manual scenarios in `quickstart.md`.

**Organization**: Tasks are grouped by user story. This feature codifies a repeatable editorial
review process; it does not authorize rewriting the existing article series in a batch.

## Phase 1: Setup (Shared Editorial Guidance)

**Purpose**: Prepare reusable editorial guidance and review tools.

- [X] T001 [P] Create a reusable article review checklist scaffold with sections for examples, idioms, related links, and pronunciation in `specs/002-article-reading-guidelines/checklists/article-review.md`, using `specs/002-article-reading-guidelines/quickstart.md` as the source.
- [X] T002 [P] Add the four new article standards to the Editorial Standards section of `.specify/memory/constitution.md`; update the sync impact report, `Version` to the next MINOR version, and `Last Amended` per its governance rules.

---

## Phase 2: Foundational

**Purpose**: No software foundation, runtime, or external interface is needed; complete Phase 1 before the story-specific checklist sections.

**Checkpoint**: Shared guidance is ready for story-specific editorial checks.

---

## Phase 3: User Story 1 - Entender exemplos com facilidade (Priority: P1) 🎯 MVP

**Goal**: Give reviewers a consistent way to check that examples are visually distinct and
clear in context.

**Independent Test**: Apply the checklist to one article under review and verify each English
example is in its own highlighted paragraph and its usage is understandable from context.

- [X] T003 [US1] Complete the examples section of `specs/002-article-reading-guidelines/checklists/article-review.md`; define checks for `Artigo.conteudo`, `Exemplo.texto`, and `Exemplo.contexto` as specified in `specs/002-article-reading-guidelines/data-model.md`.

---

## Phase 4: User Story 2 - Aprender o sentido de expressões idiomáticas (Priority: P1)

**Goal**: Ensure reviewers check Portuguese meaning and contextualized use for each idiom.

**Independent Test**: For an idiom in an article under review, confirm the checklist requires a
Portuguese meaning or equivalent explanation and a separate contextualized example.

- [X] T004 [US2] Complete the idioms section of `specs/002-article-reading-guidelines/checklists/article-review.md`; define checks for `Exemplo.traducao` and `Exemplo.contexto` as specified in `specs/002-article-reading-guidelines/data-model.md`.

---

## Phase 5: User Story 3 - Aprofundar um tema relacionado (Priority: P2)

**Goal**: Help reviewers verify that related-article links are available when appropriate and
that each destination is real and relevant.

**Independent Test**: Check an article with a published related article and one with no
relevant published destination; confirm the checklist accepts a relevant link in the first
case and does not require an invented link in the second.

- [X] T005 [US3] Complete the related-links section of `specs/002-article-reading-guidelines/checklists/article-review.md`; define checks for `Artigo.linksRelacionados`, `ArtigoRelacionado.destino`, and `ArtigoRelacionado.textoLink` as specified in `specs/002-article-reading-guidelines/data-model.md`.

---

## Phase 6: User Story 4 - Consultar pronúncias sem sobrecarga (Priority: P2)

**Goal**: Ensure pronunciation notes help with individual non-intuitive words without
transcribing complete sentences or expressions.

**Independent Test**: Review an article containing a non-intuitive individual word and a
complete English sentence; confirm the checklist permits guidance for the word and rejects
transcription of the sentence or full expression.

- [X] T006 [US4] Complete the pronunciation section of `specs/002-article-reading-guidelines/checklists/article-review.md`; define checks for `OrientacaoPronuncia.palavra`, `OrientacaoPronuncia.transcricao`, and `OrientacaoPronuncia.justificativa` as specified in `specs/002-article-reading-guidelines/data-model.md`.

---

## Phase 7: Polish & Cross-Cutting Validation

**Purpose**: Verify the editorial checklist works as a complete review aid.

- [X] T007 Run the scenarios in `specs/002-article-reading-guidelines/quickstart.md` against `specs/002-article-reading-guidelines/checklists/article-review.md`; correct any missing or conflicting review criteria without rewriting articles that are not in an explicitly authorized review.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies; T001 and T002 can run in parallel because they edit different files.
- **Foundational (Phase 2)**: No software prerequisites; both setup tasks must be complete before story tasks begin.
- **User Stories (Phases 3–6)**: Depend on Phase 1 completion. Their checklist sections share one file and should be completed in listed order to avoid edit conflicts.
- **Polish (Phase 7)**: T007 depends on all four user-story checklist sections.

### User Story Dependencies

- **US1 (P1)**: No dependency on another story; first checklist section.
- **US2 (P1)**: No semantic dependency on US1; follow US1 to avoid simultaneous edits to the shared checklist.
- **US3 (P2)**: No semantic dependency on US1 or US2; follow US2 for the same shared-file reason.
- **US4 (P2)**: No semantic dependency on the earlier stories; follow US3 for the same shared-file reason.

### Parallel Opportunities

- T001 and T002 can run in parallel.
- Story checklist tasks T003–T006 edit the same file and are therefore intentionally sequential.
- T007 runs only after every story section is complete.
- Article content changes are not parallelized or included as a batch; the project constitution requires one article at a time with explicit user authorization.

## Parallel Example: Setup

```text
Task: T001 Create the article review checklist scaffold in specs/002-article-reading-guidelines/checklists/article-review.md
Task: T002 Add the new standards and governance update in .specify/memory/constitution.md
```

## Implementation Strategy

### MVP First (User Story 1)

1. Complete T001 and T002.
2. Complete T003 and validate example readability against the US1 independent test.
3. Stop for review; do not revise article content unless a specific article has been authorized.

### Incremental Delivery

1. Complete the shared guidance and US1 checklist section.
2. Add US2 idiom criteria, then US3 related-link criteria, then US4 pronunciation criteria.
3. Run the full editorial quickstart after all story sections are complete.
4. Apply the checklist during future article production or separately authorized article reviews; assess SC-005 separately as a future outcome metric.

## Notes

- [P] indicates tasks that can run in parallel without editing the same file.
- [US#] maps a task to the corresponding user story in `spec.md`.
- The field references in story tasks resolve their criteria to the canonical definitions in `data-model.md`.
- The repeatable checklist remains reviewer-operated; the task list does not grant blanket approval to revise published article content.
