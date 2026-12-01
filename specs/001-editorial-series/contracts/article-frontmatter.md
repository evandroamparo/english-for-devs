# Contract: Entrega do Artigo

Cada artigo aprovado DEVE existir em um único arquivo Markdown localizado em `articles/`.

## Corpo

- Escrito em português brasileiro natural.
- Inglês americano usado como referência.
- Tom informal, direto, profissional e baseado em situações reais.
- Preferência de 500–800 palavras.
- Metadados coerentes com o planejamento aprovado.
- Nenhuma explicação ou exemplo duplicado desnecessariamente dentro da série.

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
- Limites do tema respeitados.
- Restrições específicas do artigo conforme `spec.md` respeitadas.
