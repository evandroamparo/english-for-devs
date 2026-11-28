# Feature Specification: Série Editorial English for Devs

**Feature Branch**: `001-editorial-series`

**Created**: 2026-11-28

**Status**: Draft

**Input**: User description: "Criar a especificação de um projeto editorial para planejar e produzir uma série de 9 artigos sobre inglês prático para desenvolvedores brasileiros. Os artigos devem ser escritos em arquivos Markdown nomeados de acordo com o título correspondente. A pauta detalhada de cada artigo foi fornecida pelo usuário."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Aprovar o planejamento de um artigo (Priority: P1)

Como responsável pelo projeto editorial, desejo receber um planejamento completo antes da
redação para decidir o tema, a estrutura, o SEO e o uso de imagens de um artigo específico.

**Why this priority**: A aprovação antecipada evita retrabalho e garante que cada artigo
pertença à série sem começar prematuramente a redação.

**Independent Test**: Pode ser testado ao solicitar o planejamento do primeiro artigo e
confirmar que nenhum texto final foi produzido antes da aprovação.

**Acceptance Scenarios**:

1. **Given** um dos nove temas foi explicitamente escolhido pelo usuário,
   **When** o planejamento é apresentado, **Then** ele contém objetivo, público, limites,
   título editorial, título SEO, slug, meta description, palavras-chave, H2 e decisão sobre
   imagem.
2. **Given** o planejamento foi apresentado, **When** o usuário solicita ajustes,
   **Then** o responsável altera o planejamento e aguarda nova aprovação sem redigir o artigo.
3. **Given** o planejamento está aprovado, **When** o usuário dá autorização explícita para
   redação, **Then** o artigo completo pode ser iniciado.
4. **Given** o título editorial foi aprovado, **When** o artigo é criado,
   **Then** ele é escrito em um único arquivo Markdown cujo nome começa com sua numeração
   própria de dois dígitos e deriva do título correspondente.

---

### User Story 2 - Produzir um artigo aprovado por vez (Priority: P1)

Como responsável pelo projeto, desejo redigir somente um artigo aprovado em cada execução,
preservando qualidade, consistência e separação entre os temas da série.

**Why this priority**: A produção sequencial evita sobreposição e mantém o controle editorial
do usuário em todas as etapas.

**Independent Test**: Pode ser testado concluindo o artigo aprovado e verificando que os
outros oito não foram iniciados automaticamente.

**Acceptance Scenarios**:

1. **Given** o planejamento de um artigo foi aprovado, **When** a redação começa,
   **Then** o texto final é produzido em português brasileiro, com exemplos em inglês americano
   e extensão preferencial de 500 a 800 palavras.
2. **Given** o artigo aborda um assunto compartilhado por outro tema, **When** o texto é
   revisado, **Then** os exemplos e explicações não se repetem desnecessariamente.
3. **Given** um artigo foi concluído, **When** nenhuma nova autorização foi fornecida,
   **Then** o processo para e aguarda o comando explícito do próximo artigo.

---

### User Story 3 - Otimizar o conteúdo sem prejudicar a leitura (Priority: P2)

Como leitor interessado em inglês prático, desejo encontrar rapidamente assuntos úteis em
busca e compreender exemplos reais sem sentir que estou lendo uma aula tradicional ou uma
lista artificial de palavras-chave.

**Why this priority**: SEO e qualidade editorial devem trabalhar juntos para gerar conteúdo
útil e descobrível.

**Independent Test**: Pode ser testado revisando os metadados, títulos, subtítulos e texto
contra os critérios desta especificação.

**Acceptance Scenarios**:

1. **Given** um plano ou artigo concluído, **When** o responsável revisa os elementos de busca,
   **Then** título editorial, título SEO, slug, meta description e palavra-chave principal são
   apresentados como campos separados e coerentes.
2. **Given** um subtítulo foi definido, **When** o artigo é revisado, **Then** o conteúdo abaixo
   dele corresponde claramente ao subtítulo sem títulos artificiais ou redundantes.
3. **Given** uma meta description foi criada, **When** seu tamanho e clareza são avaliados,
   **Then** ela resume o benefício do artigo em até aproximadamente 160 caracteres.

---

### User Story 4 - Avaliar e preparar a imagem principal (Priority: P3)

Como responsável editorial, desejo decidir se cada artigo ganha uma imagem principal e
preparar os dados necessários para sua aquisição ou geração.

**Why this priority**: A imagem deve reforçar o tema sem ser adicionada automaticamente ou
sem critérios claros.

**Independent Test**: Pode ser testado revisando o plano de cada artigo e confirmando uma
decisão explícita de uso ou não uso de imagem.

**Acceptance Scenarios**:

1. **Given** a necessidade de imagem está sendo avaliada, **When** o planejamento é produzido,
   **Then** a decisão inclui justificativa para usar ou não uma imagem principal.
2. **Given** uma imagem será pesquisada, **When** o plano é aprovado, **Then** ele informa
   banco de imagem adequado, termos de pesquisa, descrição, posição e legenda.
3. **Given** uma imagem será gerada por IA, **When** o plano é aprovado, **Then** ele contém
   descrição, posição, legenda e um prompt completo incluindo exatamente a instrução
   "Adicione @EvandroAmparo no canto inferior direito".

---

## Pauta detalhada da série

### Artigo 1 — Palavras em inglês que parecem iguais, mas têm significados diferentes

Priorizar: `actually × currently × nowadays`, `eventually × finally × possibly`,
`realize × notice`, `assume × presume`, `attend × assist` e `advice × advise`.

### Artigo 2 — Qual palavra usar em inglês? Diferenças que fazem parte do dia a dia

Priorizar: `borrow × lend`, `remember × remind`, `miss × lose`, `job × work`, `fun × funny`,
`challenge × problem`, `happy × glad × cheerful` e `make × do`.

### Artigo 3 — Expressões em inglês para falar de forma mais natural no dia a dia e no trabalho

Priorizar um conjunto representativo entre: `nothing against`, `feel free`,
`cut someone some slack`, `great minds think alike`, `it's the thought that counts`,
`I wish I could`, `my treat`, `get a lay of the land`, `keep an eye on × keep an eye out for`,
`up to × down to`, `fresh out of the oven` e `wonder × wondering`.

### Artigo 4 — Como responder em inglês: expressões naturais para conversas do dia a dia

Priorizar: `you're welcome × no problem × happy to help × my pleasure × any time`,
`fine × good × well`, `too bad × that's too bad × what a shame × what a pity`,
`hey × hi × hello`, `someone × somebody × anyone × anybody × everyone × everybody` e
`I'm home × I'm at home`.

### Artigo 5 — Idioms em inglês: expressões idiomáticas que vale a pena conhecer

Selecionar os idioms mais relevantes para manter leitura agradável e não utilizar todos
obrigatoriamente. A pauta inclui `low-hanging fruit`, `call it a day`, `keep the ball rolling`,
`out of the blue`, `in the first place`, `when push comes to shove`, `one of a kind`,
`make up your mind`, `all along`, `big deal`, `piece of cake`, `take it easy`, `by heart`,
`cup of tea`, `rule out`, `in your dreams`, `over my dead body`, `easy-peasy`, `super-duper`,
`have an easy ride / give someone an easy ride` e `follow the money`.

### Artigo 6 — Diferenças entre palavras em inglês: como pequenas mudanças alteram o significado

Priorizar: `rather than × instead of`, `over time × overtime`, `since × as × because`,
`due to × because of`, `further × more`, `quick × fast`, `what × which`, `if × whether`,
`nor × neither` e `already × yet × still`.

### Artigo 7 — Gramática inglesa na prática: estruturas que fazem diferença na comunicação

Priorizar: `a × an`, `a × one`, `so × so that`, `this × that`, `in × on × at`,
`take note × take notes × make a note of`, variações de `there is / there are`,
`can × may × might`, `should × would` e `shall × will`.

### Artigo 8 — Inglês falado: reduções e expressões que você ouve, mas nem sempre reconhece

Cobrir contrações como `don't`, `isn't`, `aren't` e `can't`; `gotta`; `going to × gonna`;
`gon'`; redução de `-ing` para `-in'` na fala; reduções envolvendo `them ('em)` e reduções de
pronúncia envolvendo `her`. A redação DEVE diferenciar escrita informal de reduções fonéticas e
NÃO DEVE apresentar grafias fonéticas como regras ortográficas padronizadas.

### Artigo 9 — Erros comuns de brasileiros ao falar inglês — e como evitá-los

Cobrir fonemas ausentes ou diferentes em português, palavras semelhantes na grafia mas
diferentes na pronúncia, palavras de origem latina que causam confusão, `expire × expiration`,
`bother × hinder × get in the way × be in the way` e outros erros relevantes encontrados durante
a pesquisa editorial.

### Edge Cases

- O usuário solicita um tema fora da pauta inicial de nove artigos: o tema só deve avançar
  após confirmação explícita de inclusão ou alteração da série.
- Dois temas apresentam exemplos semelhantes: o planejamento deve reduzir a coincidência,
  atribuir exemplos distintos e declarar os limites de cada tema.
- Um assunto exige mais de 800 palavras para ser coberto com precisão: a extensão pode ser
  maior, desde que justificada no planejamento e mantida a redação concisa.
- A referência editorial online não está disponível: o conteúdo deve seguir esta constituição
  e os padrões fornecidos, sem inventar detalhes sobre o estilo do blog.
- Um item da pauta pode estar relacionado a outro artigo: o planejamento deve declarar
  explicitamente o limite do assunto e selecionar exemplos que não repitam o conteúdo da série.
- No Artigo 5, o editor pode omitir itens da pauta: a omissão é válida quando melhora a leitura
  e todos os exemplos selecionados cumprem o tema central de idioms.
- No Artigo 8, uma forma fonética pode ser usada apenas como exemplo de fala: ela não pode ser
  apresentada como grafia formal ou como substituição automática da escrita padrão.
- Uma imagem livre não apresenta licença suficientemente clara: ela deve ser substituída por
  outra opção ou por geração controlada.
- O usuário aprova o planejamento, mas depois solicita mudanças substanciais: a redação deve
  pausar até que um planejamento revisado seja aprovado.
- O título editorial muda após o início da revisão: o arquivo deve manter consistência com o
  título final aprovado e não deixar cópias desnecessárias.
- Cada artigo mantém uma numeração fixa de 01 a 09 conforme sua posição na pauta definida,
  independentemente de ajustes no título editorial.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: O processo DEVE planejar cada artigo separadamente antes de iniciar sua redação.
- **FR-002**: O planejamento DEVE identificar tema, objetivo, público-alvo, limites do assunto e
  razão de existência dentro da série.
- **FR-003**: Para cada artigo, o planejamento DEVE definir título editorial e título SEO como
  campos separados.
- **FR-004**: Para cada artigo, o planejamento DEVE definir um slug curto, legível e coerente
  com a palavra-chave principal.
- **FR-005**: Para cada artigo, o planejamento DEVE definir uma meta description otimizada,
  clara e de aproximadamente até 160 caracteres.
- **FR-006**: Para cada artigo, o planejamento DEVE identificar uma palavra-chave principal e
  palavras-chave secundárias relevantes.
- **FR-007**: Para cada artigo, o planejamento DEVE apresentar uma estrutura com subtítulos H2
  específicos e não redundantes.
- **FR-008**: Para cada artigo, o planejamento DEVE selecionar assuntos e exemplos prioritários
  em inglês americano contextualizados no cotidiano ou no ambiente profissional de tecnologia.
- **FR-009**: Para cada artigo, o responsável DEVE avaliar explicitamente a necessidade de uma
  imagem principal.
- **FR-010**: Quando houver imagem pesquisada, o plano DEVE informar banco ou categoria de
  pesquisa, termos de busca, licença ou condição de uso, descrição, posição e legenda.
- **FR-011**: Quando houver imagem gerada por IA, o plano DEVE informar descrição, posição,
  legenda e um prompt completo contendo exatamente
  "Adicione @EvandroAmparo no canto inferior direito".
- **FR-012**: Nenhum artigo completo pode ser iniciado ou produzido antes da aprovação explícita
  do seu planejamento.
- **FR-013**: A redação DEVE ocorrer um artigo por vez e não deve iniciar os demais artigos da
  série automaticamente.
- **FR-014**: A produção de um novo artigo DEVE aguardar um comando explícito do usuário,
  mesmo após a conclusão do artigo anterior.
- **FR-015**: O usuário DEVE poder solicitar ajustes no planejamento antes da aprovação final.
- **FR-016**: Os nove temas planejados na pauta DEVEM ter limites editoriais distintos e evitar
  repetição desnecessária de explicações e exemplos.
- **FR-017**: Os artigos DEVEM usar português brasileiro natural, com tom informal,
  profissional, direto e acessível.
- **FR-018**: Os artigos DEVEM preferir inglês americano e explicar uso real sem simplificações
  enganosas ou tradução literal.
- **FR-019**: Os artigos DEVEM ter extensão preferencial de 500 a 800 palavras, podendo ultrapassar
  esse intervalo somente quando necessário à cobertura de qualidade do tema.
- **FR-020**: Os elementos de SEO NÃO DEVEM prejudicar a legibilidade nem transformar títulos em
  listas artificiais de palavras-chave.
- **FR-021**: Todo plano revisado DEVE preservar o registro das alterações solicitadas pelo
  usuário até sua aprovação.
- **FR-022**: Antes da publicação, o artigo DEVE ser revisado contra linguagem, naturalidade,
  precisão linguística, estrutura, SEO, identidade do tema e decisão de imagem.
- **FR-023**: Cada artigo aprovado DEVE ser escrito em um único arquivo Markdown separado.
- **FR-024**: O nome de cada arquivo Markdown DEVE começar com sua numeração própria de dois
  dígitos (01 a 09) e derivar do título editorial aprovado, usando letras minúsculas,
  hífenes em vez de espaços e remoção de acentos e caracteres especiais.
- **FR-025**: O nome do arquivo DEVE terminar com a extensão `.md`, não DEVE reutilizar o
  nome de outro arquivo da série e DEVE preservar a numeração fixa definida pela ordem da pauta.
- **FR-026**: A alteração do título editorial após a aprovação DEVE exigir confirmação do usuário
  e atualização correspondente do nome do arquivo antes da conclusão do artigo.
- **FR-027**: Cada planejamento DEVE usar a pauta detalhada do respectivo artigo como fonte
  prioritária e registrar quais itens foram incluídos ou deliberadamente omitidos.
- **FR-028**: O planejamento do Artigo 5 DEVE permitir seleção e ordem dos idioms mais relevantes,
  sem exigir cobertura de todos os itens fornecidos na pauta.
- **FR-029**: O planejamento dos Artigos 1 e 2 DEVE distinguir diferenças de significado,
  registros e contextos de uso, sem reduzir cada par a uma tradução isolada.
- **FR-030**: O planejamento dos Artigos 6 e 7 DEVE separar contraste de vocabulário de estrutura
  gramatical prática, evitando confundir pequenas mudanças entre palavras com construção
  sintática.
- **FR-031**: O planejamento do Artigo 8 DEVE separar escrita padrão, escrita informal percebida em
  diálogo e reduções fonéticas realmente pronunciadas.
- **FR-032**: O planejamento do Artigo 8 NÃO DEVE apresentar `gon'`, `gonna`, `-in'` ou outras
  formas fonéticas como ortografia formal recomendada.
- **FR-033**: O planejamento do Artigo 9 DEVE basear pronúncia e erros em contrastes verificáveis
  entre inglês e português brasileiro, sem generalizações sobre todos os falantes.
- **FR-034**: Antes da aprovação de cada planejamento, o responsável DEVE declarar os limites do
  tema e como ele difere dos assuntos adjacentes da série.
- **FR-035**: A numeração própria dos artigos DEVE seguir exatamente a ordem fixa da pauta:
  01 para o Artigo 1, 02 para o Artigo 2, 03 para o Artigo 3, 04 para o Artigo 4,
  05 para o Artigo 5, 06 para o Artigo 6, 07 para o Artigo 7, 08 para o Artigo 8 e
  09 para o Artigo 9.
- **FR-036**: Cada mudança de título editorial DEVE preservar o prefixo numérico fixo do artigo
  correspondente e atualizar apenas a parte derivada do título.

### Key Entities

- **Tema da série**: Um dos nove assuntos editoriais definidos na pauta, com objetivo próprio,
  público, limites e posição na sequência.
- **Planejamento editorial**: Documento operacional que autoriza ou impede a redação de um
  artigo e registra SEO, estrutura, exemplos e decisão de imagem.
- **Artigo**: Conteúdo aprovado e finalizado em português brasileiro, produzido a partir de um
  planejamento específico.
- **Arquivo do artigo**: Arquivo Markdown separado que contém o artigo aprovado e usa nome
  derivado do título editorial correspondente.
- **Conjunto de metadados SEO**: Título editorial, título SEO, slug, meta description,
  palavra-chave principal e palavras-chave secundárias.
- **Decisão de imagem**: Avaliação de usar ou não uma imagem principal e, em caso positivo,
  definição do método, descrição, posição, legenda e fontes ou prompt.
- **Registro de revisão**: Relação das alterações solicitadas pelo usuário e da aprovação final
  que autoriza a redação.
- **Pauta detalhada do artigo**: Lista de assuntos, contrastes e formas específicas fornecidas
  para orientar a seleção editorial de um dos nove temas.
- **Número do artigo**: Prefixo de dois dígitos que identifica a posição fixa do tema na série,
  de 01 a 09.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% dos nove artigos passam por um planejamento aprovado antes do início da
  redação.
- **SC-002**: 100% dos planejamentos contêm todos os campos editoriais e SEO definidos em
  FR-002 a FR-011.
- **SC-003**: Pelo menos 8 dos 9 artigos têm extensão entre 500 e 800 palavras, salvo justificativa
  editorial registrada para artigos com cobertura excepcionalmente necessária.
- **SC-004**: Em uma revisão amostral de 100 pares de exemplos entre artigos, não existe
  repetição integral ou explicação essencial repetida em mais de um artigo.
- **SC-005**: Em uma revisão de todos os títulos SEO e meta descriptions, 100% são legíveis,
  coerentes com o tema e não usam listas artificiais de palavras-chave.
- **SC-006**: Em uma revisão dos nove planejamentos, 100% registram uma decisão explícita de
  imagem, com justificativa.
- **SC-007**: Nenhum artigo é iniciado automaticamente depois da conclusão do anterior em
  pelo menos cinco execuções consecutivas do fluxo editorial.
- **SC-008**: O usuário consegue solicitar ajustes e receber uma versão revisada do planejamento
  sem que a redação seja iniciada.
- **SC-009**: A revisão final identifica zero problemas bloqueadores de correção linguística,
  naturalidade ou uso enganoso do inglês americano.
- **SC-010**: Ao término da série, os leitores conseguem distinguir claramente os nove temas
  por objetivo e exemplos, conforme validação editorial.
- **SC-011**: 100% dos nove artigos aprovados possuem um único arquivo `.md` cujo nome deriva
  do título editorial correspondente.
- **SC-012**: Em uma revisão dos nomes dos nove arquivos, não existem espaços, acentos,
  caracteres especiais ou nomes duplicados.
- **SC-013**: Todos os nove planejamentos correspondem à pauta detalhada do artigo
  correspondente e registram seleção ou omissão justificável dos itens fornecidos.
- **SC-014**: No Artigo 5, pelo menos 50% dos exemplos selecionados são suficientemente
  relevantes para conversa cotidiana ou ambiente profissional e os demais podem ser omitidos
  sem comprometer o tema.
- **SC-015**: Na revisão dos Artigos 8 e 9, zero exemplos apresentam uma redução fonética como
  grafia formal ou regra ortográfica padronizada.
- **SC-016**: Em uma revisão cruzada dos Artigos 1, 2, 6 e 7, não existem explicações essenciais
  ou exemplos centrais repetidos sem justificativa editorial registrada.
- **SC-017**: 100% dos nomes dos nove arquivos começam pelo prefixo correto de 01 a 09,
  correspondente à posição fixada na pauta.

## Assumptions

- O projeto editorial será realizado em nove artigos sequenciais, sem publicação automática.
- A aprovação do usuário é necessária no nível do planejamento de cada artigo.
- O português brasileiro é o idioma do texto editorial e o inglês americano é a referência
  linguística dos exemplos.
- A faixa de 500 a 800 palavras é uma preferência, não um limite rígido.
- Plataformas e ferramentas de publicação não estão no escopo desta especificação.
- A referência de estilo é o blog indicado pelo usuário, mas nenhum detalhe não fornecido será
  presumido.
- Bancos de imagens livres devem ter licença verificável antes do uso.
- Quando uma imagem de IA não puder ser criada diretamente no fluxo, o prompt aprovado será
  considerado o artefato necessário no planejamento.
- Os arquivos Markdown serão armazenados no diretório da série definido durante o planejamento
  de implementação, ainda fora do escopo desta especificação.
- A pauta detalhada fornece assuntos candidatos, não uma exigência de listar todos os itens em
  todos os artigos; o Artigo 5 é explicitamente permitido a selecionar apenas exemplos relevantes.
- O planejamento deve resolver qualquer proximidade entre os nove temas antes da aprovação,
  atribuindo limites e exemplos distintos a cada artigo.
- Cada artigo possui numeração própria fixa de dois dígitos, usada no início do nome Markdown,
  independentemente de futuras alterações no título editorial.
