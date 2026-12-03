# Validação editorial rápida

Este guia verifica um artigo Markdown contra os critérios da feature, sem ferramentas ou
dependências adicionais.

## Pré-requisitos

- Um artigo em produção ou revisão.
- A lista dos artigos já publicados, para verificar links relacionados.
- A [especificação](./spec.md) e o [modelo editorial](./data-model.md).

## Procedimento

1. **Percorra os exemplos em inglês.**
   - Confirme que cada exemplo está em um bloco destacado próprio, separado da prosa.
   - Confirme que a explicação ou o contexto permite entender o uso.
   - Para conferir o estilo recomendado, compare com o exemplo abaixo:

   ```markdown
   A expressão comunica que a decisão pertence à outra pessoa.

   > `It's up to you to choose the final format.`

   Em outras palavras, a escolha do formato final é sua.
   ```

2. **Revise cada idiom apresentado.**
   - Confirme que o sentido está explicado em português; use uma explicação equivalente
     quando uma tradução literal não representar o uso.
   - Confirme que há pelo menos um exemplo contextualizado no formato destacado.

3. **Confira os links relacionados.**
   - Abra cada destino e confirme que ele existe e complementa o assunto.
   - Se houver artigo relacionado publicado e pertinente, confira se está recomendado.
   - Se não houver destino adequado, não invente um link.

4. **Confira as orientações de pronúncia.**
   - Cada orientação deve cobrir apenas uma palavra individual cuja pronúncia não seja
     intuitiva para falantes de português.
   - Remova IPA ou aproximações para frases inteiras e expressões completas.
   - Omita pronúncias intuitivas ou sem benefício claro para o leitor.

5. **Faça a revisão final contra a constituição.**
   - Preserve clareza, naturalidade, precisão, contexto e tom da série.
   - Não amplie o artigo apenas para cumprir um critério que não se aplica.

## Resultado esperado

O artigo passa quando todos os exemplos estão destacados e contextualizados, idioms têm
significado e uso explicados, links apontam para conteúdos existentes e pertinentes, e toda
orientação de pronúncia respeita os limites de palavra individual e dificuldade definidos na
especificação. Registre itens não aplicáveis (por exemplo, nenhum idiom ou nenhum link
pertinente disponível) como tal, sem criar conteúdo artificial. SC-005 é uma métrica de
resultado posterior e não faz parte deste procedimento de revisão.
