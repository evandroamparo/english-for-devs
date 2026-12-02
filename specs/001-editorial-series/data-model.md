# Data Model: Artefatos Editoriais

## Tema da série

- **Tema**: um dos nove assuntos fixos da pauta.
- **Objetivo**: resultado prático esperado pelo leitor.
- **Público**: desenvolvedores intermediários em contextos nacionais e internacionais.
- **Limites**: assuntos inclusos e explicitamente excluídos.
- **Sequência**: posição de 1 a 9.

**Regra de unicidade:** cada tema possui uma identidade editorial distinta.

## Planejamento editorial

- Tema escolhido.
- Objetivo e público.
- Razão de existência na série.
- Limites do assunto.
- Título editorial.
- Título SEO.
- Slug de URL.
- Meta description de até aproximadamente 160 caracteres.
- Palavra-chave principal.
- Palavras-chave secundárias.
- Lista de H2.
- Exemplos prioritários.
- Itens incluídos e omitidos da pauta, com justificativa para omissões.
- Restrições específicas por artigo, aplicáveis conforme o tema escolhido.
- Decisão de imagem e justificativa.
- Dados da imagem, quando aplicável.
- Estado: rascunho, aprovado ou produção concluída.

**Transição válida:** `rascunho -> aprovado -> concluído`

Mudanças substanciais retornam o planejamento a `rascunho` e exigem nova aprovação.

### Restrições editoriais por artigo

- **Artigo 2**: priorizar os pares listados; pares adicionais dependem de aprovação explícita do
  planejamento.
- **Artigo 3**: incluir `I wonder...`, `I was wondering if...` e `I wonder whether...` para dúvida
  e perguntas indiretas.
- **Artigo 4**: não atribuir formalidade categórica a `someone/somebody` ou `anyone/anybody`;
  explicar a intercambialidade geral e diferenças sutis de preferência e ritmo.
- **Artigo 5**: selecionar aproximadamente 10 a 12 idioms da lista principal; itens opcionais só
  entram se houver espaço e sem prejudicar relevância e concisão.
- **Artigo 7**: usar explicações curtas e exemplos práticos; tópicos extensos podem ser reservados
  para pauta futura, sem ampliar a série atual.
- **Artigo 8**: comparar `I have to`, `I've got to` e `I gotta`; distinguir escrita informal de
  redução fonética; omitir `gon'` por sua baixa frequência prática. Manter `tell her` como grafia
  padrão e permitir `tell'er` apenas como representação estilizada e não padronizada em diálogo
  muito informal ou para reproduzir uma voz em ficção/letras; explicar a redução envolvendo `her`
  como fenômeno de pronúncia.
- **Artigo 9**: manter dificuldades verificáveis para falantes de português brasileiro e excluir
  `make × do` e `in × on × at`, já atribuídos aos Artigos 2 e 7.

## Artigo

- **Conteúdo**: português brasileiro natural.
- **Exemplos**: inglês americano.
- **Extensão**: 500–800 palavras como preferência.
- **Metadados aprovados**: referência ao conjunto definido no planejamento.
- **Padronização editorial**: exemplos em blocos destacados separados, com paráfrase em português e pronúncia IPA ou descrição aproximada sempre que possível.
- **Arquivo**: um único arquivo Markdown.
- **Condição de criação**: o artigo só pode existir após aprovação do planejamento correspondente.

**Regra:** mudanças substanciais ao planejamento aprovado exigem nova aprovação antes da redação.

**Exceções documentadas de extensão:**

- **Artigo 3:** excepcionalmente acima de 800 palavras por precisar distinguir e exemplificar
  várias expressões conversacionais e profissionais sem simplificações enganosas. A cobertura
  permanece concisa, contextualizada e limitada às formas prioritárias da pauta.
- **Artigo 8:** excepcionalmente acima de 800 palavras por precisar separar contrações,
  escrita informal e reduções fonéticas sem apresentar formas fonéticas como ortografia formal.
  Exemplos e explicações são mantidos específicos e não redundantes.
- **Artigo 9:** excepcionalmente acima de 800 palavras por exigir contrastes fonéticos,
  grafia versus pronúncia, falsos familiares e os pares obrigatórios sem generalizar sobre todos
  os brasileiros. A cobertura continua limitada às dificuldades verificáveis da pauta.

## Arquivo do artigo

- Diretório: `articles/`.
- Nome: `<número>-<título editorial normalizado>.md`.
- Número: prefixo fixo de dois dígitos, de `01` a `09`.
- Normalização: minúsculas, espaços por hífens, acentos removidos e caracteres especiais removidos.
- Unicidade: nenhum nome pode ser reutilizado.

**Exemplo:** o título aprovado “Palavras falsas: como evitar confusões” gera
`articles/01-palavras-falsas-como-evitar-confusoes.md`.

**Regra de estabilidade:** uma mudança de título atualiza a parte após o hífen, mas preserva o
prefixo numérico fixo do tema.

## Decisão de imagem

- Resultado: usar ou não usar.
- Justificativa obrigatória.
- Método: pesquisa livre ou geração por IA.
- Descrição.
- Posicionamento no texto.
- Legenda.
- Fonte/licença da imagem pesquisada ou prompt completo da imagem gerada.

**Prompt**: campo obrigatório quando a imagem for gerada por IA. Deve conter exatamente:
`Adicione @EvandroAmparo no canto inferior direito`.

## Metadados SEO

- Título editorial.
- Título SEO.
- Slug.
- Meta description.
- Palavra-chave principal.
- Palavras-chave secundárias.

**Relacionamento:** um planejamento aprovado produz um conjunto de metadados, e esse conjunto
identifica o único artigo produzido a partir dele.
