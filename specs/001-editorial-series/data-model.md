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
- Decisão de imagem e justificativa.
- Dados da imagem, quando aplicável.
- Estado: rascunho, aprovado ou produção concluída.

**Transição válida:** `rascunho -> aprovado -> concluído`

Mudanças substanciais retornam o planejamento a `rascunho` e exigem nova aprovação.

## Artigo

- Conteúdo em português brasileiro.
- Exemplos em inglês americano.
- 500–800 palavras como preferência.
- Referência aos metadados aprovados.
- Arquivo Markdown único.

**Regra:** artigo só pode existir após aprovação do planejamento correspondente.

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
- Fonte/licença ou prompt completo.

Para geração por IA, o prompt deve conter exatamente:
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
