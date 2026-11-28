# Research: Decisões do Plano Editorial

## Decisão: Estrutura de armazenamento

- **Decision**: os artigos aprovados serão armazenados como arquivos Markdown separados em
  `articles/`, na raiz do repositório.
- **Rationale**: a pasta oferece uma localização pública e previsível sem criar hierarquia técnica
  desnecessária ou acoplar o projeto a uma plataforma de publicação.
- **Alternatives considered**: guardar dentro de `specs/001-editorial-series/` foi descartado porque
  confunde artefatos operacionais da especificação com conteúdo publicado.

## Decisão: Convenção de nome do arquivo

- **Decision**: normalizar o título editorial aprovado para letras minúsculas, substituir espaços
  por hífens e remover acentos e caracteres especiais. Antepor o número fixo de dois dígitos
  correspondente à posição na pauta: `01` a `09`.
- **Rationale**: cria nomes legíveis, estáveis e repetíveis; mantém uma ordem física clara na
  pasta; o slug da URL continua sendo definido separadamente.
- **Alternatives considered**: usar diretamente o slug SEO ou somente o título normalizado foi
  descartado porque perderia a numeração própria e permitiria alterações independentes.

## Decisão: Mapeamento numérico

| Número | Tema |
|---|---|
| 01 | Palavras em inglês que parecem iguais, mas têm significados diferentes |
| 02 | Qual palavra usar em inglês? Diferenças que fazem parte do dia a dia |
| 03 | Expressões em inglês para falar de forma mais natural no dia a dia e no trabalho |
| 04 | Como responder em inglês: expressões naturais para conversas do dia a dia |
| 05 | Idioms em inglês: expressões idiomáticas que vale a pena conhecer |
| 06 | Diferenças entre palavras em inglês: como pequenas mudanças alteram o significado |
| 07 | Gramática inglesa na prática: estruturas que fazem diferença na comunicação |
| 08 | Inglês falado: reduções e expressões que você ouve, mas nem sempre reconhece |
| 09 | Erros comuns de brasileiros ao falar inglês — e como evitá-los |

## Decisão: Limites de cada tema

- **Decision**: planejar os nove temas em sequência, documentando o que pertence e não pertence a
  cada artigo.
- **Rationale**: reduz sobreposição e permite criar a série com exemplos distintos.
- **Alternatives considered**: definir apenas uma lista de tópicos seria insuficiente para resolver
  coincidências entre falsos cognatos, diferenças de palavras e erros comuns.

## Decisão: Ordem editorial recomendada

1. Palavras que parecem iguais, mas têm significados diferentes.
2. Qual palavra usar em inglês: diferenças do dia a dia.
3. Expressões naturais para o dia a dia e o trabalho.
4. Como responder em inglês naturalmente.
5. Idioms úteis em contextos reais.
6. Pequenas diferenças entre palavras.
7. Gramática inglesa aplicada à comunicação.
8. Inglês falado: reduções e expressões reconhecíveis.
9. Erros comuns de brasileiros e formas naturais de evitá-los.

Essa ordem começa por ambiguidades comuns de vocabulário, avança para uso conversacional e
gramática e termina com identificação e correção de padrões brasileiros.

## Decisão: Registro editorial

- **Decision**: o plano de cada artigo será uma mensagem aprovada pelo usuário e não um arquivo
  obrigatório de planejamento separado.
- **Rationale**: preserva o fluxo human-in-the-loop sem introduzir uma etapa técnica.
- **Alternatives considered**: criar um arquivo de plano por artigo foi considerado, mas não é
  necessário para a entrega funcional e poderia duplicar o registro da aprovação.

## Decisão: Conteúdo das imagens

- **Decision**: a imagem é opcional e deve ser decidida em cada planejamento.
- **Rationale**: nem todo tema ganha benefício com uma imagem; os dados de uso devem existir antes
  da publicação.
- **Alternatives considered**: definir uma imagem padrão para toda a série reduziria relevância e
  poderia introduzir repetição visual desnecessária.
