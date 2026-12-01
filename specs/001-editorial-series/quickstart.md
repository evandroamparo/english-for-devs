# Quickstart: Validar o Fluxo Editorial

## Pré-requisitos

- Ler a constituição em `.specify/memory/constitution.md`.
- Ler a especificação em `specs/001-editorial-series/spec.md`.
- Identificar um dos nove temas da pauta.

## Cenário 1: Planejar um artigo

1. Solicitar explicitamente o planejamento de um tema específico.
2. Verificar que o planejamento contém todos os campos do contrato editorial.
3. Confirmar os limites do tema e a distinção em relação aos demais artigos.
4. Revisar a decisão de imagem e os dados associados.

**Resultado esperado:** nenhum artigo é criado nesta etapa.

## Cenário 2: Ajustar o planejamento

1. Solicitar uma ou mais alterações.
2. Verificar que uma nova versão foi apresentada.
3. Confirmar que nenhum arquivo de artigo foi produzido.

**Resultado esperado:** o plano revisado aguarda nova aprovação.

## Cenário 3: Aprovar e produzir

1. Aprovar explicitamente o planejamento final.
2. Autorizar a redação do artigo específico.
3. Verificar a criação de um único arquivo em `articles/`.

**Resultado esperado:** o arquivo usa o prefixo `01`–`09` correspondente ao tema, continua
derivado do título editorial aprovado e contém o artigo completo.

## Cenário 4: Finalizar sem iniciar o próximo

1. Revisar o artigo concluído.
2. Confirmar contagem aproximada, naturalidade, SEO e limites do tema.
3. Encerrar o fluxo sem solicitar ou iniciar outro artigo.

**Resultado esperado:** nenhuma segunda redação começa automaticamente.

## Cenário 5: Validar os recortes da pauta revisada

1. Para cada planejamento, comparar os itens selecionados e omitidos com a pauta correspondente
   em `specs/001-editorial-series/spec.md`.
2. No Artigo 5, confirmar a seleção aproximada de 10 a 12 idioms principais e a justificativa
   para omissões ou inclusões da lista opcional.
3. Nos Artigos 2, 3 e 4, confirmar respectivamente o limite de pares adicionais, a inclusão dos
   usos `I wonder...` / `I was wondering if...` / `I wonder whether...` e a ausência de uma
   hierarquia categórica de formalidade para `someone/somebody` e `anyone/anybody`.
4. Nos Artigos 7, 8 e 9, confirmar respectivamente explicações curtas com exemplos práticos,
   distinção entre escrita informal e redução fonética, e foco em dificuldades verificáveis para
   falantes de português brasileiro sem `make × do` ou `in × on × at`.

**Resultado esperado:** cada plano reflete a pauta revisada, explicita as omissões e respeita as
restrições específicas sem ampliar os nove temas.

## Validações rápidas

```bash
find articles -maxdepth 1 -type f -name '*.md' | sort
find articles -maxdepth 1 -type f -name '*.md' | while read f; do wc -w "$f"; done
```

Revise os nomes encontrados: todos devem começar com `01` a `09`, estar em minúsculas, sem
acentos, espaços, caracteres especiais ou duplicidades.
