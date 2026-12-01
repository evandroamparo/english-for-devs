# Editorial Series Checklist: Série Editorial English for Devs

**Purpose**: Avaliar se os requisitos da série estão completos, claros, consistentes e mensuráveis.
**Created**: 2026-12-01
**Feature**: [Spec: specs/001-editorial-series/spec.md](../spec.md)

**Note**: Esta checklist foi gerada pelo comando `/speckit-checklist` a partir da especificação e do plano da feature.
**Review Ownership**: Esta checklist pertence ao revisor. Marque um item `[x]` somente após determinar que o requisito foi satisfatoriamente definido.
**Marker Semantics**: `[x]` significa que o revisor aprovou a qualidade do requisito; não significa que o artigo ou implementação foi concluído.

## Completude dos requisitos

- [x] CHK001 - Os requisitos documentam todos os campos obrigatórios de um planejamento editorial, incluindo objetivos, público, limites, SEO, estrutura e imagem? [Completeness, Spec §FR-002–FR-011]
- [x] CHK002 - Os nove temas da pauta possuem objetivos e limites editoriais explicitamente diferenciados? [Completeness, Spec §Pauta detalhada da série]
- [x] CHK003 - Cada artigo possui critério definido para seleção ou exclusão dos assuntos fornecidos pela pauta? [Completeness, Spec §FR-027]
- [x] CHK004 - Os requisitos cobrem a decisão de não usar imagem principal em vez de apenas o caminho de uso ou geração de imagem? [Coverage, Spec §FR-009]
- [x] CHK005 - O comportamento esperado para um planejamento ajustado está definido até a nova aprovação? [Coverage, Spec §FR-015]
- [x] CHK006 - Os requisitos especificam o que ocorre quando o título editorial aprovado muda durante a revisão? [Completeness, Spec §FR-026]
- [x] CHK007 - A lista de campos de metadados SEO está completa e distinguida dos elementos editoriais visíveis no artigo? [Completeness, Spec §FR-003–FR-006]

## Clareza e mensurabilidade

- [x] CHK008 - O significado de "aprovação explícita" está definido de forma objetiva para planejamento e redação? [Clarity, Spec §FR-012]
- [x] CHK009 - O limite aproximado de até 160 caracteres para meta description está claramente associado à medida observável de validação? [Clarity, Spec §FR-005]
- [x] CHK010 - O intervalo preferencial de 500–800 palavras é distinguido de uma exceção permitida e justificável? [Clarity, Spec §FR-019]
- [x] CHK011 - Os critérios de "concisão" possuem indicadores objetivos além da faixa de palavras? [Ambiguity, Spec §FR-019]
- [x] CHK012 - O formato esperado do prefixo numérico está definido como exatamente dois dígitos sem alternativa ambígua? [Clarity, Spec §FR-024–FR-025]
- [x] CHK013 - As regras de normalização do nome Markdown estão completas para acentos, espaços e caracteres especiais? [Completeness, Spec §FR-024]
- [x] CHK014 - A expressão "caracteres especiais" possui exemplos ou categorias suficientes para impedir interpretações divergentes? [Ambiguity, Spec §FR-024]
- [x] CHK015 - Os critérios que tornam uma expressão ou exemplo "relevante" estão suficientemente definidos para seleção editorial? [Ambiguity, Spec §Pauta detalhada da série]

## Consistência entre requisitos

- [x] CHK016 - Os requisitos de nome Markdown são consistentes entre a especificação, o plano e os contratos derivados? [Consistency, Spec §FR-024–FR-025]
- [x] CHK017 - A numeração fixa de 01–09 é consistente entre pauta, nome de arquivo e critérios de sucesso? [Consistency, Spec §FR-035–FR-036]
- [x] CHK018 - As regras de título editorial e título SEO estão alinhadas sem exigir que sejam idênticos ou artificialmente semelhantes? [Consistency, Spec §FR-003, FR-020]
- [x] CHK019 - A preferência de 500–800 palavras está alinhada à permissão de uma extensão maior quando necessária? [Consistency, Spec §FR-019]
- [x] CHK020 - A exceção de cobertura mais ampla do Artigo 5 é coerente com a exigência de leitura agradável e concisa? [Consistency, Spec §FR-028]
- [x] CHK021 - Os limites entre os artigos 1, 2, 6 e 7 são definidos de maneira coerente com o mapa de sobreposição da série? [Consistency, Spec §FR-029–FR-030]
- [x] CHK022 - Os requisitos de escrita informal do Artigo 8 não contradizem o requisito de separar grafia padrão de redução fonética? [Consistency, Spec §FR-031–FR-032]

## Cobertura de cenários e exceções

- [x] CHK023 - Os requisitos definem como lidar com temas semelhantes entre dois artigos? [Coverage, Edge Cases]
- [x] CHK024 - O tratamento de um tema solicitado fora da pauta inicial está explicitamente limitado por aprovação antes da inclusão? [Coverage, Edge Cases]
- [x] CHK025 - Os requisitos cobrem o caso de uma licença de imagem livre não ser suficientemente clara? [Coverage, Edge Cases]
- [x] CHK026 - O fluxo de mudança substancial após aprovação define um novo ciclo de planejamento antes da continuidade da redação? [Recovery Flow, Spec §FR-015]
- [x] CHK027 - A existência de um arquivo duplicado ou com número incorreto possui comportamento ou critério de rejeição definido? [Gap, Edge Case]
- [x] CHK028 - Os requisitos estabelecem como manter o artigo associado ao prefixo correto após mudança de título? [Coverage, Spec §FR-036]

## Qualidade dos critérios de aceite

- [x] CHK029 - Os critérios de sucesso fornecem uma forma objetiva de contabilizar planejamento aprovado antes da redação? [Acceptance Criteria, Spec §SC-001]
- [x] CHK030 - Os critérios de extensão permitem distinguir artigos dentro da faixa preferencial de exceções justificadas? [Measurability, Spec §SC-003]
- [x] CHK031 - O método de amostragem para detectar repetição entre exemplos está suficientemente especificado? [Measurability, Spec §SC-004]
- [x] CHK032 - O critério de identificação clara dos nove temas possui indicadores editoriais verificáveis além da opinião geral do leitor? [Measurability, Spec §SC-010]
- [x] CHK033 - Os critérios de nomes Markdown podem ser avaliados automaticamente sem interpretação subjetiva? [Measurability, Spec §SC-012, SC-017]

## Dependências e premissas

- [x] CHK034 - A dependência da aprovação humana está documentada em todos os pontos críticos do fluxo editorial? [Dependency, Spec §FR-012–FR-015]
- [x] CHK035 - A premissa de que a referência editorial externa pode ficar indisponível possui regra de fallback suficiente? [Assumption, Edge Cases]
- [x] CHK036 - Os requisitos deixam claro que ferramentas e plataformas de publicação não fazem parte desta especificação? [Assumption, Spec §Assumptions]
- [x] CHK037 - A premissa de licença verificável para imagens livres está refletida em critérios de planejamento e uso? [Dependency, Spec §FR-010]
- [x] CHK038 - Os requisitos distinguem o slug da URL da convenção de nome do arquivo Markdown sem criar conflito entre ambos? [Dependency, Spec §FR-004, FR-024]

## Ambiguidades e lacunas

- [x] CHK039 - Existe regra para escolher quais itens da pauta priorizar quando todos não podem caber no intervalo preferencial? [Gap, Spec §Pauta detalhada da série]
- [x] CHK040 - Os requisitos definem quais conteúdos devem ser considerados parte do Artigo 9 além dos exemplos já fornecidos? [Gap, Artigo 9]
- [x] CHK041 - Há critério para reconhecer um erro relevante identificado durante a pesquisa editorial sem ampliar indevidamente o tema? [Ambiguity, Artigo 9]
- [x] CHK042 - Os requisitos deixam claro como o Artigo 8 diferencia escrita informal controlada de transcrição fonética não padronizada? [Clarity, Spec §FR-031–FR-032]

## Notes

- Itens marcados `[x]` representam aprovação humana da qualidade dos requisitos, não conclusão da implementação.
- Deixe itens pendentes `[ ]` quando ainda houver ambiguidade, lacuna ou divergência.
- `/speckit-implement` deve respeitar o estado das caixas sem alterar os marcadores.
- `checklists/requirements.md` continua sendo o checklist integrado de especificação e não substitui esta checklist.
