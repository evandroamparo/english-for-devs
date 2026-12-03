<!--
Sync Impact Report:
- Version change: 1.0.0 -> 1.1.0
- Modified principles: none
- Added standards: examples in separate highlighted paragraphs; idiom meaning and contextualized examples; relevant links to published articles; selective pronunciation guidance for individual non-intuitive words only
- Added sections: none
- Removed sections: none
- Follow-up TODOs: none
-->

# English for Devs Constitution

## Core Principles

### I. Língua e Naturalidade

Todo o conteúdo da série DEVE ser escrito em português brasileiro, com linguagem natural,
direta, clara e acessível ao público brasileiro de tecnologia. Frases devem priorizar fluidez
e compreensão, evitando academicismo, jargão desnecessário e traduções literais.

### II. Tom Editorial

Os artigos DEVEM adotar um tom informal e profissional, construído a partir de situações reais
de trabalho e comunicação internacional. A exposição deve parecer útil e prática, nunca uma
aula tradicional de inglês.

### III. Inglês e Contexto

Os exemplos DEVEM privilegiar inglês americano e situações do cotidiano e do ambiente
internacional de tecnologia. Vocabulário, expressões e construções devem refletir uso real,
com contexto suficiente para que o leitor entenda significado, registro e aplicação.

### IV. Qualidade Linguística

Cada artigo DEVE equilibrar correção gramatical, naturalidade, vocabulário e comunicação
prática. Explicações excessivamente acadêmicas, traduções literais e regras simplificadas
incompatíveis com o uso real do idioma DEVEM ser evitadas.

### V. Concisão e Precisão

Os artigos DEVEM ser concisos e, preferencialmente, conter entre 500 e 800 palavras.
Comprimento adicional só é aceitável quando necessário à clareza ou ao objetivo específico do
tema; qualidade, compreensão e economia textual não podem ser sacrificadas.

### VI. SEO e Estrutura

Cada artigo DEVE ser preparado com título editorial, título SEO, slug, meta description,
palavra-chave principal e subtítulos H2 definidos separadamente. Os elementos de SEO devem
representar claramente o tema, manter leitura natural e não introduzir repetição artificial.

### VII. Identidade da Série

Os temas DEVEM possuir identidade própria e evitar sobreposição desnecessária. Antes da
produção, o planejamento deve confirmar a abrangência do artigo, seus limites e sua diferença
em relação aos demais temas da série.

### VIII. Imagens e Aprovação

A necessidade de imagem principal DEVE ser avaliada individualmente para cada artigo. Quando
recomendada, o planejamento deve informar descrição, posição no texto, legenda e prompt para
IA ou termos de pesquisa para imagens livres de uso.

### IX. Produção Sequencial

Os artigos NÃO DEVEM ser escritos automaticamente ou em lote. Um artigo DEVE ser produzido por
vez e somente após comando explícito do solicitante para aquele artigo específico.

### X. Consistência da Série

O estilo, a linguagem, o grau de formalidade e os princípios desta constituição DEVEM permanecer
consistentes ao longo de toda a série de nove artigos.

## Padrões Editoriais

- Cada artigo deve apresentar exemplos contextualizados e aplicáveis a situações reais.
- Cada exemplo em inglês DEVE aparecer em um parágrafo próprio e destacado, separado da
  explicação, com contexto suficiente para esclarecer o uso.
- Quando um artigo apresentar uma expressão idiomática, seu sentido DEVE ser explicado em
  português por tradução natural ou explicação equivalente, acompanhado de exemplo
  contextualizado e destacado.
- Quando houver artigos publicados e pertinentes, o artigo DEVE incluir links relacionados
  que apontem para destinos existentes e aprovados. Links irrelevantes, inventados ou para
  pautas não aprovadas NÃO DEVEM ser incluídos.
- Orientações de pronúncia DEVEM ser seletivas: somente para palavras individuais citadas em
  exemplos cuja pronúncia não seja intuitiva para falantes de português. Podem usar IPA ou
  aproximação compreensível; frases inteiras e expressões completas NÃO DEVEM ser transcritas.
- O texto deve explicar o uso relevante sem confundir precisão técnica com formalismo acadêmico.
- Títulos, subtítulos e metadados devem ser coerentes entre si e com o tema aprovado.
- Decisões sobre extensão, imagens e prioridade de assuntos devem respeitar o objetivo editorial.
- O mesmo termo ou tema não deve ser repetido em artigos subsequentes sem necessidade funcional.

## Fluxo de Produção

Antes de redigir qualquer artigo, o responsável editorial DEVE apresentar um planejamento
editorial contendo tema, objetivo, público, estrutura, palavra-chave principal, limites do
assunto e decisão fundamentada sobre imagem principal. O planejamento deve ser submetido à
aprovação antes da redação.

Depois da aprovação, o artigo deve seguir integralmente os princípios desta constituição.
Mudanças substanciais de tema, público ou abordagem exigem novo planejamento e nova aprovação.

## Governance

Esta constituição prevalece sobre práticas editoriais incidentais da série. Qualquer alteração
de princípios, escopo de produção ou critérios de aprovação exige revisão explícita,
documentação da mudança e atualização da versão.

- Alterações de redação sem mudança de regra usam bump PATCH.
- Inclusão ou expansão material de princípios usa bump MINOR.
- Remoção ou redefinição incompatível de princípios usa bump MAJOR.
- Toda revisão deve atualizar `Version`, `Last Amended` e o relatório de impacto da alteração.
- A conformidade deve ser revisada em cada planejamento e antes da publicação de cada artigo.

**Version**: 1.1.0 | **Ratified**: 2026-11-28 | **Last Amended**: 2026-12-03
