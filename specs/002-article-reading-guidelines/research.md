# Research: Padrões de legibilidade e aprendizagem para artigos

## Decisões

### Formato dos exemplos

- **Decision**: Apresentar cada exemplo em inglês em um bloco de citação Markdown próprio,
  separado do texto explicativo. Explicação e tradução podem vir em prosa próxima, sem reunir
  exemplos distintos no mesmo bloco.
- **Rationale**: O formato é legível em Markdown, separa visualmente exemplo e explicação e
  está alinhado ao formato já usado nos artigos de expressões e idioms.
- **Alternatives considered**: Manter exemplos no meio dos parágrafos explicativos; usar
  listas para agrupar exemplos. A primeira opção dificulta a leitura escaneável e a segunda
  pode misturar exemplos que precisam ser entendidos individualmente.

### Sentido de expressões idiomáticas

- **Decision**: Explicar em português o sentido pretendido, usando tradução direta quando
  natural ou uma explicação equivalente quando a tradução literal for enganosa; acompanhar
  cada expressão apresentada com exemplo contextualizado.
- **Rationale**: O leitor precisa entender tanto o que a expressão comunica quanto como ela
  aparece em uma situação real.
- **Alternatives considered**: Fornecer apenas uma tradução literal ou apenas exemplos. A
  tradução literal pode induzir ao sentido errado e o exemplo sem explicação pode não tornar
  clara a intenção.

### Links relacionados

- **Decision**: Usar links internos para artigos existentes, publicados e semanticamente
  relacionados; não criar destinos provisórios ou ligações por mera coincidência de palavras.
- **Rationale**: O repositório armazena os artigos como arquivos Markdown e já há exemplos de
  links relativos no final dos artigos 03 e 05.
- **Alternatives considered**: Linkar pautas ainda não publicadas ou exigir links em todo
  artigo independentemente de conteúdo disponível. Isso produziria destinos inválidos ou
  recomendações artificiais.

### Orientação de pronúncia

- **Decision**: Indicar pronúncia, por IPA ou aproximação em português, somente para uma
  palavra individual cuja pronúncia não seja intuitiva para falantes de português; omitir
  transcrições de frases e expressões completas.
- **Rationale**: Orientação seletiva pode esclarecer dificuldades concretas sem sobrecarregar
  iniciantes.
- **Alternatives considered**: Transcrever todas as frases de exemplo ou todas as expressões.
  Essa abordagem adiciona informação difícil de interpretar e não corresponde ao escopo da
  especificação.

## Evidências do repositório

- [Artigo 03](../../articles/03-expressoes-em-ingles-que-deixam-conversas-mais-naturais.md)
  contém exemplos contextualizados, explicações em português e links relativos para outros
  artigos. Também contém exemplos em linha e transcrições de frases inteiras, pontos que
  ilustram a necessidade dos critérios mais específicos desta feature.
- [Artigo 05](../../articles/05-idioms-em-ingles-expressoes-uteis-no-trabalho-e-no-dia-a-dia.md)
  explica o sentido de idioms e inclui links pertinentes, mas também contém transcrições
  fonéticas de frases inteiras. A feature não exige reescrita retroativa em lote; esses casos
  devem ser corrigidos quando os artigos correspondentes entrarem em revisão.
- [Constituição editorial](../../.specify/memory/constitution.md) exige exemplos
  contextualizados, precisão linguística, consistência e produção sequencial aprovada.

## Pesquisa externa e dependências

Nenhuma pesquisa externa é necessária: a feature especifica padrões editoriais e a evidência
relevante está no próprio repositório. Não há bibliotecas, serviços, ferramentas ou integrações
novas a selecionar.
