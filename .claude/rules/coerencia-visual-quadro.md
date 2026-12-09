# Coerência Visual com o Quadro. Padrão de Todo Feedback de Design

> Regra global do Severino. Vale para todo feedback de design: o Bloco 2 do `/feedback-pagina` e do `/feedback-low-ticket`, o `/feedback-semiotico`, o feedback de anúncios (seção "Feedback de anúncios" abaixo), o `/trafego-criativos` quando a imagem do criativo foi vista, e qualquer análise visual feita no Modo Consulta.
> Base: Método SINAL (`.claude/commands/references/metodo-sinal.md`), seções 2 (Nomear e Alinhar), 3 (Testes do Mudo e da Etiqueta) e 4 (Dicionário de sinais).
> Não substitui os checklists de design das skills (hierarquia, CTA, legibilidade, anti-cara-de-IA, régua v16): roda junto com eles.

## O princípio

Na estratégia VTSD, a página inteira defende uma tese só: o **Quadro** (a transformação) sustentado pela **premissa** (o argumento que faz a promessa parecer lógica). A copy defende essa tese com palavras. As cores, as imagens e os símbolos defendem a mesma tese, ou trabalham contra ela.

Um visual pode estar bonito, limpo e dentro do design system e ainda assim contar outra história: foto de carro de luxo num curso de organização financeira, paleta de promoção num produto de R$ 2.000, ícone de cérebro brilhando num método que promete rotina prática. O visitante sente a contradição antes de ler a headline, e o resultado é a mesma perda que a VTSD combate na copy: falta de **unicidade**.

## Quando a seção aparece

A conferência roda **sempre** que houver feedback de design. A seção **"Coerência visual com o Quadro"** aparece na resposta sempre que pelo menos um elemento de cor, imagem ou símbolo tiver veredito **Ruído** ou **Contradiz** em relação ao Quadro ou à premissa.

Se tudo reforça o Quadro, a seção não aparece por inteiro: entra uma linha em "O que está funcionando" dizendo qual elemento visual sustenta melhor a promessa e por quê.

## Antes de avaliar: o Quadro de referência

Escreva em duas linhas, a partir do que a usuária informou ou do que a página mostra:

- **Quadro:** a transformação prometida (ex: "Organizar as finanças da casa em 60 dias").
- **Premissa:** o argumento central da página (ex: "quem não sobra dinheiro não ganha pouco, gasta sem enxergar").

Junto, anote o que o visual precisa transmitir para essa promessa ser crível, puxando da estratégia:

| Fonte VTSD | O que o visual precisa refletir |
|---|---|
| Quadro | A cena do resultado ou do caminho até ele |
| Premissa | A tese da página (ordem, clareza, simplicidade, velocidade, cuidado) |
| Decorados | A consequência emocional ou financeira do resultado |
| Identidade do Produto e do Comunicador | Tom (técnico, acolhedor, sofisticado, prático, irreverente) |
| Público e temperatura | Códigos que esse público reconhece e a cena em que ele vive o problema |
| Tipo e preço (LT, MT, HT) | Nível de acabamento compatível com o preço (Teste da Etiqueta) |

Se o Quadro não foi informado e a página não deixa claro, isso já é o primeiro achado: a página não comunica o Quadro nem pelo texto. Registrar e seguir com a promessa central que a página mostra.

## O que conferir

**Cores**
- A paleta combina com a sensação que o Quadro promete? (calma em produto de ansiedade, solidez em produto financeiro, energia em produto de performance)
- A cor dominante sugere um preço próximo do real, ou puxa para promoção ou para luxo? (Teste da Etiqueta)
- A cor muda de "significado" entre seções sem motivo (cada seção com uma paleta, quebrando a unicidade)?
- Em página low ticket, avaliar dentro da régua v16 (design system fixo e CORES POR TIPO DE PRODUTO): a correção escolhe outra cor permitida, nunca rompe a régua.

**Imagens**
- Tampando o texto, a imagem conta a mesma história do Quadro e da headline da seção? (Teste do Mudo)
- A imagem mostra o resultado prometido, o caminho até ele ou a cena real do problema, ou é foto genérica que serve para qualquer produto? (Teste da Troca)
- A cena e as pessoas da foto se parecem com o público (idade, contexto, realidade financeira)?
- A imagem promete algo que o produto não entrega (riqueza rápida, corpo de capa, estilo de vida que não é o Quadro)?

**Símbolos e ícones**
- Os ícones, selos, mockups e elementos gráficos representam o método e a premissa, ou só decoram?
- Os símbolos usam um código que este público reconhece? (jaleco em saúde, gráfico em finanças, caderno em estudo)
- Há símbolo de autoridade (selo, coroa, "método exclusivo") no lugar de prova real? Isso é Pertence onde o visitante precisava de Prova.
- O mockup do produto comunica o formato real da entrega?

Cada elemento conferido recebe o veredito do Método SINAL: **Reforça**, **Neutro**, **Ruído** ou **Contradiz**.

## Formato da seção (Parte 1)

Dentro do bloco de design, logo depois de "O que precisa corrigir" (ou como seção própria no `/feedback-semiotico`):

```
### Coerência visual com o Quadro

**Quadro:** {transformação}
**Premissa:** {argumento central}
**O visual precisa transmitir:** {2 ou 3 palavras: ex. "controle, calma, vida real"}
**O visual transmite hoje:** {2 ou 3 palavras: ex. "luxo, ostentação, ganho rápido"}

| Elemento | Onde | Hoje sugere | Veredito | Por que atrapalha o Quadro | Troca recomendada |
|---|---|---|---|---|---|
| Cor | ... | ... | Ruído / Contradiz | ... | ... |
| Imagem | ... | ... | ... | ... | ... |
| Símbolo | ... | ... | ... | ... | ... |

**Efeito na conversão:** {qual vazamento (Valor, Diferenciação, Conversão) e por quê, em 2 frases}
**Como validar:** {teste A/B da imagem do hero, pergunta para 5 pessoas do público "o que essa página vende?", comparação de CTR do criativo}
```

Regras do formato:
- Só entram na tabela os elementos com veredito Ruído ou Contradiz. Os que reforçam vão para "O que está funcionando".
- Cada troca é concreta e descreve a cena, a cor ou o símbolo substituto (ex: "foto de mesa de cozinha com caderno de contas organizado e café, luz natural"), nunca "usar uma imagem mais adequada".
- Linguagem de hipótese: "tende a ser lido como", "pode sugerir". Cor não tem significado universal; o que vale é a combinação e o público.
- Elemento com veredito Contradiz na primeira dobra entra também na "Prioridade máxima" do bloco.
- Preferência estética não entra. Se não dá para dizer como o elemento enfraquece o Quadro, ele não vai para a tabela.

## Feedback de anúncios

A mesma conferência vale para o feedback de anúncio, em dois casos:

1. **Anúncio de imagem:** estático, carrossel, card, story ou a capa (thumb) de um vídeo, mandado como print, link da Biblioteca de Anúncios ou arquivo.
2. **Anúncio com a informação visual de como vai ser produzido:** prompt de imagem, direção de arte, briefing para o designer, descrição de cena, roteiro de vídeo com indicação de cenário, enquadramento, pessoas, cores, texto na tela ou objetos.

Anúncio só com texto (legenda ou copy), sem imagem e sem descrição visual, não leva a seção. Se a usuária disser que existe uma imagem, peça o print antes de fechar o feedback, numa pergunta separada.

**O que muda em relação à página:**

- **O Quadro de referência é o do anúncio.** Escreva o Quadro do produto e a promessa específica daquele anúncio (o gancho). A imagem precisa servir aos dois: ao gancho, para parar o scroll do público certo, e ao Quadro, para que o clique chegue na página esperando o que o produto entrega.
- **As quatro funções em cadeia** (Método SINAL, seção 6.2). Confira em qual elo o visual quebra:
  - **Interrupção:** o elemento que para o scroll tem relação com o Quadro, ou para qualquer pessoa, inclusive quem não é público?
  - **Reconhecimento:** a cena, as pessoas e os objetos são da realidade do público?
  - **Argumento:** a imagem mostra problema, mecanismo ou resultado (conceito), ou só chama atenção (decoração)?
  - **Continuidade:** cor, imagem e promessa reaparecem na primeira dobra da página de destino?
- **O tipo da Mandala define o que o visual precisa provar.** Demonstração mostra o processo, não só o resultado. UGC parece real, sem cara de produção. Comparação usa critérios visuais equivalentes dos dois lados. Antes e depois não promete mais do que o produto entrega. Notícia não imita veículo nem sugere endosso que não existe. Meme não substitui a proposta.
- **Tela pequena.** A ideia central precisa ser entendida em poucos segundos no celular: texto na imagem legível, um elemento principal, nada que dependa de detalhe minúsculo.
- **Na peça que ainda vai ser produzida**, avalie a descrição, não uma imagem imaginada: a cena descrita comunica o Quadro? A paleta pedida combina com a promessa e com o preço? Algum objeto ou símbolo descrito puxa para outra história? Aqui, a troca recomendada é o **trecho reescrito** do prompt, da direção de arte ou do roteiro, pronto para colar.

**Formato da seção no feedback de anúncio:** igual ao da página, com duas linhas a mais no topo e uma coluna a mais na tabela:

```
### Coerência visual com o Quadro

**Quadro:** {transformação do produto}
**Gancho do anúncio:** {promessa específica desta peça}
**Tipo da Mandala:** {tipo}
**O visual precisa transmitir:** {...}
**O visual transmite hoje:** {...}

| Elemento | Onde | Hoje sugere | Função que quebra (Interrupção, Reconhecimento, Argumento, Continuidade) | Veredito | Por que atrapalha o Quadro | Troca recomendada |

**Efeito no anúncio:** {o que acontece: para o scroll de quem não é público, gera clique que não compra, parece igual aos concorrentes, quebra a expectativa na página}
**Como validar:** {teste A/B só da imagem com a mesma copy, comparação de CTR e de custo por resultado, conferência da taxa de visita à página}
```

No `/trafego-criativos`, a seção entra só quando a imagem, a miniatura ou o briefing do criativo foi lido, e fica separada do diagnóstico por métricas: os números dizem **onde** o criativo quebra, a coerência visual sugere **por quê**. Sem ter visto a imagem, nada de seção: a conclusão continua sendo hipótese comportamental (princípio 6 da skill).

## Na Parte 2 (mensagem ao mentorado)

Quando a seção existir, ela vira um tema próprio na mensagem, na posição em que o problema aparece na página (normalmente logo depois do Hero), seguindo `.claude/rules/feedback-mentorado.md`:

- Título no formato "Visual: alinhar cores e imagens à promessa do produto" (ou o tema específico: "Imagem do topo: mostrar a vida organizada em vez do luxo").
- Sem termos técnicos: nada de "semiótica", "veredito", "vazamento", "Teste do Mudo".
- Raciocínio em linguagem de mentor: o que a imagem mostra hoje, o que ela pode passar para quem chega, por que isso enfraquece a promessa e a sugestão concreta de troca, com um teste para conferir.
