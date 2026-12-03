# Feature Specification: Padrões de legibilidade e aprendizagem para artigos

**Feature Branch**: `specs-002-revisar-artigos`

**Created**: 2026-12-02

**Status**: Draft

**Input**: User description: "Definir padrões editoriais para que exemplos em artigos apareçam em parágrafos separados e destacados; incluir links para artigos relacionados; explicar expressões idiomáticas com exemplos contextualizados e tradução ou explicação equivalente; e incluir pronúncia apenas de palavras individuais quando ela não for intuitiva para falantes de português, nunca de frases inteiras."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Entender exemplos com facilidade (Priority: P1)

Como leitor de um artigo, quero encontrar cada exemplo em inglês destacado em seu próprio
parágrafo, para distingui-lo da explicação e entender melhor como a expressão é usada.

**Why this priority**: Exemplos são essenciais para a aprendizagem e sua apresentação afeta
diretamente a legibilidade de todos os artigos.

**Independent Test**: Revisar um artigo e confirmar que cada exemplo em inglês está separado
do texto explicativo, destacado visualmente e acompanhado de contexto suficiente.

**Acceptance Scenarios**:

1. **Given** uma explicação contém um ou mais exemplos em inglês, **When** o leitor percorre
   o artigo, **Then** cada exemplo aparece em um parágrafo separado e destacado, não embutido
   na mesma linha do texto explicativo.
2. **Given** um exemplo é apresentado, **When** o leitor o interpreta, **Then** o contexto
   permite compreender seu uso correto e sua relação com a explicação.

---

### User Story 2 - Aprender o sentido de expressões idiomáticas (Priority: P1)

Como leitor que encontra uma expressão idiomática, quero ver seu sentido explicado em
português e um exemplo contextualizado, para compreender o que ela comunica sem depender de
uma tradução literal.

**Why this priority**: Sem uma explicação de sentido e uso, exemplos de expressões idiomáticas
podem continuar opacos mesmo quando estão visualmente destacados.

**Independent Test**: Revisar cada expressão idiomática de um artigo e verificar se há uma
explicação de significado em português e pelo menos um exemplo contextualizado no formato
destacado.

**Acceptance Scenarios**:

1. **Given** um artigo apresenta uma expressão idiomática, **When** o leitor consulta sua
   explicação, **Then** encontra uma tradução direta ou uma explicação equivalente em
   português que esclarece o sentido pretendido.
2. **Given** o artigo exemplifica uma expressão idiomática, **When** o leitor lê o exemplo,
   **Then** o contexto deixa claro como e em que situação a expressão é usada.
---

### User Story 3 - Aprofundar um tema relacionado (Priority: P2)

Como leitor interessado em continuar aprendendo sobre um tema, quero encontrar links para
artigos relacionados, para seguir explorando conteúdos complementares da série.

**Why this priority**: A navegação entre conteúdos relacionados ajuda o leitor a aprofundar
o tema sem interromper a leitura com sugestões irrelevantes.

**Independent Test**: Revisar um artigo que tenha conteúdos relacionados já publicados e
confirmar que ele oferece links pertinentes para esses conteúdos.

**Acceptance Scenarios**:

1. **Given** existe pelo menos um artigo publicado e pertinente ao mesmo tema, **When** o
   artigo é concluído, **Then** ele inclui links que permitem ao leitor abrir os conteúdos
   relacionados.
2. **Given** não existe artigo publicado que seja relevante, **When** o artigo é concluído,
   **Then** ele não apresenta links inventados ou direcionados a conteúdos sem relação clara.

---

### User Story 4 - Consultar pronúncias sem sobrecarga (Priority: P2)

Como leitor brasileiro aprendendo inglês, quero receber ajuda de pronúncia apenas em palavras
cuja pronúncia não seja intuitiva para falantes de português, para aprender sons importantes
sem ser confundido por transcrições de frases inteiras.

**Why this priority**: Uma orientação seletiva pode esclarecer dificuldades específicas sem
sobrecarregar leitores iniciantes.

**Independent Test**: Revisar as indicações de pronúncia e confirmar que se limitam a palavras
individuais de pronúncia não intuitiva, sem transcrição de frases ou expressões completas.

**Acceptance Scenarios**:

1. **Given** um exemplo cita uma palavra cuja pronúncia é não intuitiva para falantes de
   português, **When** o artigo inclui uma orientação de pronúncia, **Then** ela se refere
   somente à palavra individual e usa IPA ou uma aproximação compreensível.
2. **Given** uma palavra tem pronúncia intuitiva para falantes de português ou o trecho é uma
   frase inteira, **When** o artigo é revisado, **Then** nenhuma transcrição fonética é
   acrescentada para esse item.

### Edge Cases

- Se um artigo não tiver expressão idiomática, não é necessário acrescentar uma apenas para
  cumprir o padrão de explicação de idioms.
- Se não houver conteúdo relacionado publicado e pertinente, o artigo não deve inventar links
  nem apontar para pautas ainda não aprovadas.
- Se a pronúncia de uma palavra for discutível ou intuitiva para falantes de português, a
  orientação deve ser omitida em vez de adicionar IPA sem benefício claro.
- Uma expressão citada para discussão não deve receber IPA como unidade; quando aplicável, a
  orientação fica restrita à palavra individual que apresenta dificuldade.
- O percentual de compreensão de idioms é uma métrica posterior; sua avaliação não faz parte
  da revisão editorial definida nesta feature.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Cada exemplo em inglês MUST aparecer em parágrafo próprio e destacado do texto
  explicativo, usando um tratamento visual consistente no artigo.
- **FR-002**: Cada exemplo MUST ter contexto suficiente para que o leitor compreenda o uso
  apresentado; exemplos não podem ser apenas frases soltas sem relação com a explicação.
- **FR-003**: Quando um artigo apresentar uma expressão idiomática, MUST explicar seu sentido
  em português por tradução direta ou explicação equivalente, sem depender de uma tradução
  literal enganosa.
- **FR-004**: Exemplos de expressões idiomáticas MUST tornar claro o uso pretendido e seguir
  o padrão de parágrafo separado e destaque.
- **FR-005**: Cada artigo MUST incluir links para artigos publicados que sejam relevantes e
  relacionados ao seu tema, quando esses artigos existirem.
- **FR-006**: Links relacionados MUST apontar para conteúdo existente e pertinente; quando
  não houver conteúdo adequado, o artigo MUST NOT incluir links fabricados ou irrelevantes.
- **FR-007**: A pronúncia MUST ser indicada somente para palavras individuais citadas em
  exemplos cuja pronúncia não seja intuitiva para falantes de português; a indicação pode
  usar IPA ou uma aproximação de pronúncia compreensível.
- **FR-008**: O artigo MUST NOT apresentar IPA ou outra transcrição de pronúncia para frases
  inteiras ou expressões completas; palavras cuja pronúncia seja intuitiva não devem receber
  indicação desnecessária.
### Key Entities

- **Artigo**: Conteúdo editorial da série, com explicações, exemplos e referências a outros
  conteúdos pertinentes.
- **Exemplo**: Trecho individual em inglês que demonstra o significado ou uso de uma palavra
  ou expressão no contexto.
- **Artigo relacionado**: Conteúdo publicado que aprofunda ou complementa o tema de outro
  artigo.
- **Orientação de pronúncia**: Ajuda opcional para uma palavra individual cuja pronúncia não
  seja intuitiva para falantes de português.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Em uma revisão editorial, 100% dos exemplos em inglês aparecem em parágrafos
  separados e destacados, sem exemplos incorporados à linha da explicação.
- **SC-002**: 100% das expressões idiomáticas apresentadas têm uma explicação de sentido em
  português e pelo menos um exemplo contextualizado.
- **SC-003**: 100% dos artigos com ao menos um artigo relacionado já publicado incluem um ou
  mais links pertinentes; artigos sem conteúdo relacionado não contêm links fabricados.
- **SC-004**: 100% das orientações de pronúncia cobrem somente palavras individuais não
  intuitivas para falantes de português, e nenhuma cobre uma frase inteira ou expressão
  completa.
- **SC-005 (métrica posterior)**: Em avaliações futuras de artigos com idioms, pelo menos 90%
  dos leitores iniciantes participantes devem conseguir explicar o sentido e identificar o
  contexto de uso das expressões. A definição da amostra e do método de avaliação fica para o
  planejamento dessa métrica e não é requisito de implementação desta feature.

## Assumptions

- O público continua sendo composto principalmente por brasileiros que aprendem inglês
  aplicado a situações cotidianas e profissionais, conforme os princípios editoriais da
  série.
- O destaque dos exemplos deve separá-los claramente da prosa; um formato de citação em bloco
  é a convenção editorial recomendada, sem exigir alterações no conteúdo dos exemplos.
- Links relacionados apontam apenas para artigos existentes e aprovados; não é necessário
  criar links provisórios para pautas futuras.
- Os padrões são aplicados aos novos artigos e aos artigos existentes quando forem revisados;
  esta especificação não exige uma revisão retroativa em lote.
- O percentual de compreensão por leitores é uma métrica de resultado posterior, separada do
  procedimento editorial e sem efeito automático sobre a autorização para alterar artigos.
