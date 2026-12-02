# Contract: Entrega do Artigo

Cada artigo aprovado DEVE existir em um único arquivo Markdown localizado em `articles/`.

## Corpo

- Escrito em português brasileiro natural.
- Inglês americano usado como referência.
- Tom informal, direto, profissional e baseado em situações reais.
- Preferência de 500–800 palavras.
- Metadados coerentes com o planejamento aprovado.
- Nenhuma explicação ou exemplo duplicado desnecessariamente dentro da série.
- Exemplos claros, contextualizados e em blocos destacados separados; incluir tradução ou paráfrase natural em português sempre que isso ajudar a compreensão.
- Idioms devem vir acompanhados de significado explicado em português; incluir links para artigos relacionados quando forem relevantes.
- Sempre que possível, registrar a pronúncia de palavras ou expressões por IPA ou descrição aproximada acessível ao leitor.
- Apresentar cada exemplo inglês em bloco Markdown separado, seguido de tradução ou paráfrase em português em uma linha própria.
- Em artigos concluídos, adicionar links internos relevantes para aprofundamento em temas complementares da série.

## Convenção de nome

O nome deriva do título editorial aprovado:

1. Converter para letras minúsculas.
2. Remover acentos.
3. Remover caracteres especiais.
4. Converter espaços em hífens.
5. Antepor o prefixo numérico fixo do tema.
6. Garantir unicidade dentro de `articles/`.
7. Adicionar a extensão `.md`.

O formato final é:

```text
<número-de-dois-dígitos>-<titulo-editorial-normalizado>.md
```

## Front matter recomendado

```yaml
---
title: "[Título editorial aprovado]"
article_number: "[Número de dois dígitos do artigo]"
seo_title: "[Título SEO aprovado]"
slug: "[Slug aprovado]"
meta_description: "[Meta description aprovada]"
primary_keyword: "[Palavra-chave principal]"
secondary_keywords:
  - "[Palavra-chave secundária]"
---
```

O front matter não substitui os metadados já aprovados no planejamento.

## Finalização

Antes da entrega, o responsável DEVE verificar:

- Aprovação explícita registrada.
- Um único arquivo `.md`.
- Nome normalizado e único.
- Estrutura H2 aprovada.
- Decisão de imagem representada ou omitida conforme o plano.
- Precisão linguística e naturalidade.
- Cada exemplo deixa claro o contexto e o uso correto da expressão ou estrutura.
- Traduções e paráfrases comunicam o sentido pretendido sem depender de equivalências literais.
- Links para artigos relacionados, quando disponíveis e pertinentes.
- Limites do tema respeitados.
- Restrições específicas do artigo conforme `spec.md` respeitadas.
