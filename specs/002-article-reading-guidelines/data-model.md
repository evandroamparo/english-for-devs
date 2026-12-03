# Modelo Editorial: Padrões de legibilidade e aprendizagem

Este feature não introduz armazenamento nem entidades persistidas novas. O modelo abaixo
descreve os elementos editoriais que devem ser verificados nos artigos Markdown.

## Entidades

### Artigo

- **Representa**: Um artigo da série publicado ou em preparação.
- **Campos editoriais relevantes**:
  - `Artigo.conteudo`: conteúdo em português brasileiro com exemplos em inglês incorporados
    ao tema do artigo.
  - `Artigo.linksRelacionados`: links internos relacionados, quando existirem destinos
    publicados e pertinentes.
- **Validações**:
  - Manter linguagem clara, tom e contexto da série.
  - Cada link relacionado deve apontar para um artigo existente e complementar.
  - Não exigir links quando não houver conteúdo relacionado adequado.

### Exemplo

- **Representa**: Uma ocorrência de inglês usada para demonstrar significado ou uso.
- **Campos editoriais relevantes**:
  - `Exemplo.texto`: palavra, expressão ou frase em inglês.
  - `Exemplo.contexto`: contexto e explicação em português.
  - `Exemplo.traducao`: tradução ou equivalente em português quando necessário para entender
    o significado.
- **Validações**:
  - Cada exemplo aparece em um parágrafo visualmente destacado e separado da prosa.
  - O contexto demonstra o uso que a explicação descreve.
  - Exemplos de uma expressão idiomática incluem explicação de sentido e uso contextualizado.

### Artigo relacionado

- **Representa**: Um artigo publicado que aprofunda ou complementa o tema de outro artigo.
- **Relacionamento**: Um artigo pode recomendar zero ou mais artigos relacionados; a relação
  deve ser relevante ao leitor, não apenas lexical.
- **Campos editoriais relevantes**:
  - `ArtigoRelacionado.destino`: caminho para artigo publicado e aprovado.
  - `ArtigoRelacionado.textoLink`: texto que identifica o assunto de destino.
- **Validações**:
  - O destino existe no repositório e está publicado/aprovado.
  - O texto do link identifica o assunto de destino de forma clara.

### Orientação de pronúncia

- **Representa**: Uma ajuda opcional para pronunciar uma palavra individual citada.
- **Campos editoriais relevantes**:
  - `OrientacaoPronuncia.palavra`: palavra individual coberta.
  - `OrientacaoPronuncia.transcricao`: IPA ou aproximação de pronúncia compreensível.
  - `OrientacaoPronuncia.justificativa`: motivo de aprendizagem; a pronúncia não é intuitiva
    para falantes de português.
- **Relacionamento**: Pode estar associada a um exemplo, mas não cobre a frase ou expressão
  completa.
- **Validações**:
  - Usar somente quando a pronúncia da palavra não for intuitiva.
  - Não transcrever frases inteiras nem expressões completas.
  - Omitir quando houver dúvida relevante sobre a utilidade da orientação.

## Ciclo editorial

Os exemplos e links pertencem ao conteúdo de cada artigo; não precisam de um cadastro
independente. A validação ocorre durante a revisão editorial do artigo, respeitando o fluxo de
aprovação e produção sequencial estabelecido pela constituição.
