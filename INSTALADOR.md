# Paleolítico — Instalador v1.5.2

*19/12/2026 · Documento de instalação para um Muse novo*

> **Novidade da v1.4:** saldo calórico — cartão em Hoje com saldo
> acumulado e gráfico de 7/14/30 dias, dia fechado em déficit contando
> como meta batida (igual às 16h de jejum), selo de déficit/superávit
> com intensidade em cada dia e foto de refeição sempre anexada ao
> registro. Mantém tudo da v1.3: Treinos visível, treino guiado pelo
> chat, menus por frequência, microinterações prioritárias, regras de
> reconciliação e versão instalada visível em Mais/Perfil. Quem
> instalou a v1.0, a v1.1, a v1.2 ou a v1.3 não precisa reinstalar:
> use o **prompt de atualização para a v1.5** no fim deste documento,
> que preserva todos os dados, conta os registros antes/depois e pede
> prints de Hoje, Treinos, Jejum e Mais.

## O que é

O Paleolítico é um sistema pessoal de acompanhamento de alimentação paleolítica, jejum, hidratação, treino, rituais e evolução corporal, que vive dentro do seu Muse e é alimentado pelo chat: você manda a foto da refeição, diz a hora, registra a água — e o painel calcula o resto.

Este documento instala o sistema completo, do zero, em um Muse que nunca viu o Paleolítico. Ele é autossuficiente: tudo o que o Muse receptor precisa construir está descrito aqui.

## Para quem é

Para quem segue (ou quer seguir) alimentação paleolítica com jejum intermitente e quer registros organizados, evolução visível e validação diária de que está no caminho — sem planilha, sem app genérico de calorias.

## O que você recebe

- Painel "Hoje" com anéis do dia, Paleo Score e diretriz do dia.
- Painel de jejum ao vivo, contando segundo a segundo, com as etapas do jejum no organismo e marcos que se preenchem conforme você avança.
- Registro de refeições por foto ou texto no chat, com galeria organizada por dia — toda foto de refeição enviada fica anexada ao registro daquela refeição.
- **Saldo calórico:** cartão em Hoje com saldo acumulado, sequência, média por dia e gráfico divergente de 7/14/30 dias com linha de acumulado; dia fechado em déficit é meta batida, igual às 16h de jejum.
- **Treinos visível:** card em Hoje, primeira entrada do menu Mais e tela
  própria com histórico por data, exercícios, séries, carga, repetições,
  intensidade e cansaço pós-treino, com registro guiado pelo chat.
- Evolução gamificada: 7 patentes, XP e 22 conquistas com a explicação biológica de cada uma.
- Rituais circadianos, lista de compras paleo, biblioteca ancestral e base de alimentos TACO com busca.
- Quiz de inicialização (anamnese) em 10 etapas puláveis, que monta seu perfil exclusivo e calcula suas metas iniciais.

O sistema nasce **vazio**: nenhum dado de outra pessoa é copiado. Seus registros começam com você.

> **Aviso:** o Paleolítico é uma ferramenta de organização e acompanhamento pessoal. Ele não substitui orientação médica, nutricional ou de outro profissional de saúde, não faz diagnóstico e não prescreve tratamento. Jejum prolongado e mudanças alimentares devem ser avaliados com um profissional, principalmente se você usa medicação ou tem alguma condição de saúde. As etapas do jejum mostradas no painel são estimativas educacionais gerais; o tempo exato varia de pessoa para pessoa.

---

## Prompt de um comando só

Anexe este documento em um chat novo do seu Muse e cole o prompt abaixo. É um comando só — o Muse lê o documento inteiro e constrói tudo.

```text
Instale o Paleolítico neste Muse, do zero, seguindo integralmente o
documento que anexei ("Paleolítico — Instalador v1.5").

Leia o documento inteiro antes de começar. Depois crie o espaço/app
interativo "Paleolítico - Alimentação Paleolítica", com banco de dados
próprio e vazio, todas as telas e regras de funcionamento da
especificação.

O visual não é interpretação livre: aplique literalmente a seção
"Design System exato — não interpretar, aplicar", com os tokens de
cor, tipografia, espaçamento, anéis, botões, herói de jejum e tab bar
fechados no documento. Ícones somente lucide-react em traço fino;
emoji como ícone de navegação ou interface é proibido.

Regras inegociáveis da instalação:
- Não invente nenhum dado meu: nada de refeições, jejuns, fotos, peso,
  medidas ou metas que eu não tenha informado. Sem dado de teste ou de
  exemplo apresentado como se fosse meu; exemplos, só rotulados como
  exemplo e fora dos meus registros.
- Não importe dados de terceiros. O sistema nasce vazio, exceto pelas
  sementes editáveis que o documento lista (rituais padrão, lista base
  de compras, biblioteca e base TACO).
- Salve na sua memória as regras de operação do documento (horário de
  refeição, jejum automático, confirmação de porções antes de registrar),
  para valerem em todas as conversas futuras sobre o Paleolítico.
- Crie Treinos visível: card em Hoje, primeira entrada do menu Mais e
  tela Treinos com histórico por data e detalhe (exercícios, séries,
  carga, repetições, duração, intensidade, cansaço pós-treino), menus
  por frequência e microinterações prioritárias da seção 1.3.
- Crie o saldo calórico da seção 1.4: cartão em Hoje, gráfico 7/14/30
  dias com acumulado, déficit como meta (30 XP e 5 pontos do Paleo
  Score), selo de déficit/superávit com intensidade em cada dia
  fechado e dia parcial sinalizado fora do acumulado. Foto de refeição
  enviada no chat fica sempre anexada ao registro da refeição.
- Registre a versão instalada, visível em Mais e em Perfil:
  v1.5.2 (grátis) (20/12/2026).
- Inclua a assinatura discreta do criador exatamente como o documento manda (Perfil, fim do quiz e tela Mais) e as chamadas do Paleolítico Plus como convite, sem bloquear nenhuma função.
- Aplique o padrão aprovado da seção 1.1: pouca informação ao mesmo tempo, detalhe atrás de "ver mais"/toque no mobile, Paleo Score flutuante fixo no canto superior direito e nada saindo dos limites da tela.
- Se algo da especificação não puder ser feito neste Muse, diga
  claramente o que faltou e por quê, em vez de simular que foi feito.

Ao terminar, confira o checklist de conferência e o checklist visual
de aceitação do documento — inclusive uma captura mobile da tela Hoje
conferida contra os tokens. Se o visual divergir, corrija antes de
dizer que instalou. Depois me entregue o sistema aberto no quiz de
inicialização (anamnese), guiando-me pela primeira etapa. Resumo curto
do que foi criado; sem confirmações intermediárias desnecessárias.
```

---

## Especificação completa do sistema

### 1. Design System exato — não interpretar, aplicar

Esta seção é obrigatória e fechada. Os tokens abaixo são a base de design aprovada (origem v1.1, mantida na v1.4): não substituir por uma interpretação própria de "visual Apple premium", não trocar cores "parecidas", não aumentar cartões e textos para preencher a tela. Experiência de aplicativo Apple/iOS, mobile-first, tecnológica e premium, apresentável em captura de tela — obtida aplicando estes tokens, não improvisando.

**Ícones**

- Somente **lucide-react**, em traço fino (stroke 1.75–2), tamanho **22–24 px** na navegação.
- Tab bar: Hoje = `House`, Jejum = `Flame`, Evolução = `ChartNoAxesCombined` (ou `TrendingUp`), Galeria = `Images`, Mais = `Ellipsis`.
- Ícone ativo no accent do modo (`#C2410C` claro / `#FF9F0A` escuro); inativo em cinza secundário.
- **Proibido emoji como ícone** de navegação ou de interface — nada de casa, fogo, gráfico ou quadro em emoji colorido. Emoji só pode aparecer, se aparecer, dentro de texto escrito pela pessoa.

**Paleta**

- **Escura:** fundo `#000000`; cartões `#1C1C1E`; surface-alt `#2C2C2E`; texto `#F5F5F7`; secundário `#98989F`; accent âmbar `#FF9F0A`; sucesso `#30D158`; água `#0A84FF`.
- **Clara:** fundo agrupado `#F2F2F7`; superfície `#FFFFFF`; texto `#1C1C1E`; texto secundário `#6E6E73`; accent `#C2410C`, accent-strong `#9A3412`, accent-soft `#FDF0E6`. **Escura:** fundo `#000000`; cartões `#1C1C1E`; accent âmbar `#FF9F0A`. Tokens completos e ordem tela a tela em `design/DESIGN.md`, que é a trava de fidelidade da v1.5 e prevalece sobre qualquer resumo desta seção.
- **Tema adaptativo obrigatório:** seguir `prefers-color-scheme` do aparelho, sem alternador próprio e sem fixar claro nem escuro. Tokens exatos por modo em `design/DESIGN.md` (claro: fundo `#F2F2F7`, accent `#C2410C`; escuro: fundo `#000000`, accent âmbar `#FF9F0A`). A brasa `#E85D2A` é só do herói de jejum e dos anéis, nunca accent geral.
- Nada de arco-íris de cores, roxo, marrom lamacento, laranja saturado fora da brasa definida ou gradiente genérico de IA. A identidade ancestral entra como acento pontual de brasa e pedra, nunca como fantasia nem como fundo de tudo.

**Anéis do dia (estilo Apple Fitness, finos)**

- Trilhas **finas, de 10–12 px**, com fundo translúcido da própria cor do anel (a trilha vazia é a cor a ~18% de opacidade, não um anel grosso opaco).
- Cores fixas: **Jejum** brasa `#E85D2A`, **Água** `#0A84FF`, **Atividade** `#30D158`, **Hábitos** `#FFD60A`. Nenhuma outra cor de anel.
- Valor zero = só a trilha translúcida: **sem bolinhas soltas no topo** e sem ponto de partida desenhado quando não há progresso.
- Centro limpo: número grande do Paleo Score e, abaixo, rótulo pequeno "PALEO SCORE", **sem sobreposição** com os anéis. Se o centro ficar apertado, reduzir o diâmetro dos anéis ou mover a legenda — nunca deixar o número por cima da trilha.
- Legenda ao lado com ponto de cor pequeno, nome e valor em texto curto de uma linha sempre que possível ("Água — 0 ml"); evitar quebras feias do tipo "sem treino / hoje" em duas linhas.

**Tipografia e espaçamento**

- Fonte de sistema estilo SF (pilha `-apple-system, BlinkMacSystemFont, "SF Pro Text", "Segoe UI", sans-serif`), sem fonte decorativa.
- Data no topo: **13 px**, cor secundária, caixa normal em pt-BR — "sábado, 12 de dezembro". Nunca capitalizar cada palavra ("12 De Dezembro" está errado).
- Título da tela ("Hoje"): **34 px / peso 700**. Títulos de cartão: **17–20 px / 600**. Corpo: **15 px**. Texto secundário: **13 px**. Rótulos da tab bar: **11 px**.
- Números sempre **tabulares** (`font-variant-numeric: tabular-nums`), principalmente contador de jejum, score e macros.
- Margem lateral da página: **16–20 px**. Cartões: raio **20 px**, padding **16–18 px**, sombra difusa discreta e borda fina da paleta. Cartão não é bloco gigante: altura nasce do conteúdo, com respiro, sem texto grande demais.
- Botões: altura **48 px**, raio **14 px** — não pílula gigante. Primário em brasa `#E85D2A` com texto branco; secundários em superfície elevada com texto principal. Alvos de toque confortáveis e contraste suficiente.

**Herói de jejum**

- Cartão em pedra escura `#17130F` nos dois temas, com brasa apenas pontual (rótulo, etapa atual, progresso).
- Contador tabular grande e legível; etapas em **trilha fina** com marcos discretos, etapa atual destacada e futuras esmaecidas.
- Estado vazio elegante e **curto**: título e uma ou duas linhas explicando que o contador começa ao registrar a última refeição. Sem bloco de texto longo ocupando meia tela.

**Tab bar (celular)**

- Itens: Hoje, Jejum, Evolução, Galeria e Mais. Em "Mais", nesta ordem
  por frequência: **Treinos (primeira entrada)**, Rituais, Biblioteca,
  Alimentos (TACO), Compras, Planos, Perfil e Paleolítico Plus. No
  desktop, navegação equivalente. Versão instalada visível em Mais e
  em Perfil.
- Vidro fosco com blur sobre o conteúdo, borda superior fina da paleta, ícones lucide de 22–24 px, rótulos de 11 px e respeito à área segura inferior do aparelho.
- Nenhuma tela com rolagem horizontal (overflow), em nenhum tamanho de celular.

**Estados vazios**

- Honestos e curtos em todas as telas ("nenhum registro ainda — mande a primeira foto de refeição no chat"), nunca preenchidos com números inventados e nunca com texto longo para ocupar espaço.

### 1.1 Padrão aprovado em 12/12/2026 — minimalista, sem excesso

- Minimalismo ancestral + tecnologia sobre a base Apple premium: pedra escura e brasa só pontuais, respiro, gráficos e indicadores finos, mobile-first.
- **Pouca informação ao mesmo tempo** para quem chega: detalhe atrás de "ver mais"/toque (quantidades e gramas da refeição, breakdown de pontos do score, corpo/gráficos, detalhe do histórico diário), principalmente no mobile. No desktop o detalhe pode ficar visível.
- **Paleo Score flutuante fixo** no canto superior direito (score/100 + XP); toque leva à Evolução/patente.
- Herói do jejum (relógio + etapa atual, ex. Cetose) é o destaque do topo; anéis compactos; água rápida 250/500/1.000 ml visível.
- Card de refeição: título, hora, kcal e macros em uma linha; Editar/Excluir discretos.
- Fotos da refeição: faixa de altura fixa, **máximo 3 visíveis**, demais com rolagem lateral dentro da caixa (selo "N fotos · deslize"); nunca quebrar a página.
- Histórico diário: linhas minimalistas tocáveis que abrem o detalhe.
- **Nada sai dos limites**: sem campo ou texto sobreposto ou cortado em 360–430 px nem no desktop; formulário em grade limpa com rótulos curtos.

### 1.2 Assinatura do criador e convite ao Plus

Assinatura discreta, somente em **Perfil, fim do quiz e tela Mais** — nunca no painel Hoje nem nas telas de uso diário:

```text
Paleolítico criado por Junior
Segue lá: @junior.paleo
[ Seguir no Instagram ]  [ Falar comigo ]
```

- Instagram: https://instagram.com/junior.paleo
- Falar comigo (WhatsApp Business): https://wa.me/5582981832403
- Bloco pequeno, no fim da tela, texto secundário (13 px), botões secundários; nunca competir com a ação principal, sem pop-up e sem pedir avaliação. No fim do quiz, aparece depois do veredito/metas, sem bloquear o botão de começar.

Convite ao **Paleolítico Plus** (R$ 29/mês; atualizações, módulos novos e suporte), sempre como convite e **sem bloquear nenhuma função** da versão grátis, no máximo nestes 3 pontos. CTA principal: a página do Plus — https://muse.ai/s/paleolitico-plus-pagina-de-oferta-xuu73dbxrp4jxi/OVg8nR2X0EuMul1VG55j1NLMbzXPIMFmgQnMVGZKB_s

- Fim do quiz, abaixo da assinatura: "Quer atualizações, módulos novos e suporte? Conheça o Paleolítico Plus." com botão para a página do Plus acima.
- Tela Mais: item de menu "Paleolítico Plus" levando à página do Plus acima.
- Momento de conquista (primeira patente ou 7 dias de registros): uma linha discreta no cartão da conquista, uma vez só, levando à página do Plus acima.

WhatsApp Business (https://wa.me/5582981832403) fica como contato secundário/suporte, não como destino do convite ao Plus.

Nenhuma trava de função, paywall ou contagem regressiva. Nenhuma promessa de resultado de saúde.

### 1.3 Microinterações prioritárias (v1.3)

- **Pulsar ao confirmar:** ao salvar/confirmar, o botão ou elemento pulsa
  (scale 1 → 1.06 → 1 em ~250 ms), além do texto de confirmação.
- **Modal com foco:** ao abrir modal/janela, escurecer e/ou desfocar o
  fundo. Um foco por vez.
- **Alvo e polegar (Lei de Fitts):** alvo de toque mínimo de 44 px; ação
  principal grande e perto do ponto de uso (polegar no mobile).
- **Resposta <400 ms:** toda interação responde visualmente em menos de
  400 ms (feedback ideal <100 ms); operação demorada mostra estado de
  carregamento dentro desse limite.
- **Uso frequente sem animação:** o que é rotina abre na hora. Animação é
  para descoberta e confirmação, não para uso diário.
- **Menos opções por tela (Lei de Hick):** agrupar o resto no menu Mais e
  deixar detalhe atrás de "ver mais"/toque.
- **Acessibilidade:** respeitar `prefers-reduced-motion` desligando
  animações decorativas, sem depender só da animação para comunicar estado.

### 1.4 Saldo calórico e fechamento do dia (v1.4)

- **Saldo do dia** = consumo registrado − gasto estimado do dia. Negativo
  é déficit; positivo, superávit. Tudo calculado por código a partir dos
  registros reais — sem registro, sem saldo inventado.
- **Gasto estimado transparente:** TMB basal separada do gasto do dia.
  Gasto do dia = base calórica editável (dia leve, sem treino) + gasto
  estimado dos treinos registrados naquele dia. Base, TMB e gasto são
  estimativas rotuladas e corrigíveis nas configurações; a pessoa ajusta
  a base à realidade dela. A base **nasce calculada** ao aplicar as metas do quiz: TMB estimada (Mifflin-St Jeor dos dados informados) × 1,2, gravada nas configurações e editável em "Suas referências". O cartão Saldo nunca abre pedindo base/TMB em campos vazios; sem dados do quiz, mostra estado vazio curto convidando a completar o perfil.
- **Cartão "Saldo calórico" na tela Hoje**, abaixo dos anéis: saldo
  acumulado dos dias fechados, sequência atual de dias em déficit, média
  por dia fechado e gráfico divergente de **7/14/30 dias** com linha de
  acumulado. Pouca informação ao mesmo tempo: detalhe atrás de toque.
- **Déficit é meta batida:** dia fechado em déficit vale **30 XP e 5
  pontos do Paleo Score**, igual às 16h de jejum, com conquistas próprias
  de constância em déficit. A linguagem é de saldo a favor ("saldo comigo
  mesmo"), nunca de punição ou culpa.
- **Dia fechado x parcial:** só entra no acumulado, na sequência e na
  média o dia com a **última refeição marcada**. Dia sem última refeição
  é parcial: aparece sinalizado como parcial e fica fora do saldo até ser
  fechado. Fechar o dia marca a última refeição registrada como última —
  ação explícita da pessoa ou do agente a pedido dela, nunca automática
  em silêncio sobre um dia que ela ainda pode completar.
- **Selo do dia:** em Refeições, Histórico diário e Galeria, cada dia
  fechado mostra déficit/superávit com **valor assinado e intensidade**
  (leve/moderada/forte, pela proporção do gasto), ao lado do jejum do dia.
- **Foto da refeição sempre anexada:** toda foto de refeição enviada no
  chat é anexada ao registro daquela refeição e aparece na galeria; uma
  refeição pode ter várias fotos e reenviar a mesma foto não duplica.


### 1.5 Trava de fidelidade e paridade funcional (v1.5)

A v1.4 permitiu instalações divergentes (tema e accent errados, telas
resumidas, saldo pedindo base). A v1.5 trava: `design/DESIGN.md` é a
referência tela a tela do painel original — tokens exatos dos dois modos,
cabeçalho comum, Score flutuante "NN/100 | XP", tab bar
Hoje/Jejum/Evolução/Galeria/Mais, **Mais como folha modal** na ordem
Treinos, Perfil, Rituais, Biblioteca, TACO, Compras, Planos, os **13
blocos da Hoje na ordem exata**, Jejum/Evolução/Galeria/Treinos na ordem
descrita e o **inventário de paridade funcional** completo. Reproduzir,
não interpretar nem resumir: função desenhada sem comportamento operante
não conta como entregue. Antes de entregar, checklist de aceite visual
print a print (Hoje, Jejum, Evolução, Galeria, Mais aberta, Treinos, nos
dois modos) — divergiu, corrige e captura de novo.

### 2. Banco de dados (nasce vazio)

Banco próprio do espaço, com estas entidades, todas vazias na instalação:

- **Perfil/anamnese:** respostas do quiz, fotos de perfil (frente, lado, costas, pernas), arquétipo, completude do perfil, rascunho do quiz.
- **Refeições:** data, hora, descrição, itens com gramas, kcal, proteína, carboidrato, gordura, fotos (uma refeição pode ter várias fotos), marcador de primeira/última refeição do dia, origem do horário (informado pela pessoa ou hora do envio).
- **Jejuns:** início, fim, duração calculada, etapa alcançada, marcos atingidos, refeições de origem (última de um dia, primeira do dia seguinte).
- **Água:** registros em ml, com data e hora.
- **Treinos:** data e hora, tipo/título, duração, intensidade/esforço
  percebido, cansaço pós-treino, observações e lista de **exercícios**;
  cada exercício com nome e **séries**, e cada série com **carga** e
  **repetições** (e observações quando houver). Estimativa de gasto do
  treino, se existir, entra rotulada como estimativa corrigível.
  **Migração:** treinos antigos simples (data, tipo, duração, esforço,
  observações) são preservados integralmente no modelo novo, com a
  lista de exercícios vazia até a pessoa detalhar — nunca apagar nem
  inventar exercício, carga ou repetição retroativamente.
- **Avaliações físicas:** data, peso, medidas e % de gordura, **sempre com o método** (ex.: BodyMetrix, Pollock 7 dobras, bioimpedância, manual). Métodos diferentes nunca se misturam na mesma série ou gráfico.
- **Rituais e registros:** nome, categoria, ritmo do sol, ativo; conclusão por dia.
- **Compras:** listas e itens (nome, categoria, quantidade, marcado).
- **Planos e alertas:** metas e lembretes configurados pela pessoa.
- **Configurações/metas:** proteína, água, jejum, constância, base calórica editável e TMB basal (estimativas rotuladas), preferências do agente, versão instalada.
- **Saldo calórico (calculado, não digitado):** saldo por dia fechado, acumulado, sequência, média e intensidade derivam das refeições, da base calórica e dos treinos registrados; dia parcial fica fora do cálculo até fechar.

**Sementes editáveis permitidas** (conteúdo de referência, não dado pessoal):

- Rituais padrão: sol da manhã, água com sal, creatina e fechar a janela — nenhum marcado como concluído.
- Lista base de compras paleo: 20 itens por categoria (proteínas, gorduras boas, vegetais, frutas, temperos e básicos), totalmente editável.
- Biblioteca ancestral inicial: artigos curtos sobre dieta paleo, jejum e suas etapas, sono, sol, água e eletrólitos, movimento e venenos modernos.
- Base TACO inicial de alimentos paleo (carnes, ovos, peixes, vegetais, frutas, oleaginosas e gorduras) com valores por 100 g, busca e calculadora de porção (gramas → kcal e macros).

**Ações do espaço (para o agente operar pelo chat):** o espaço declara
ações nomeadas para o Muse registrar e consultar sem abrir o painel —
refeições (listar/adicionar/editar/excluir, com hora e marcadores de
primeira/última, e anexar foto à refeição de forma idempotente), jejuns
(listar, iniciar/encerrar, recalcular pelas refeições, registrar jejum
passado), água, treinos, avaliações, rituais, compras, planos, perfil/
quiz (salvar respostas e fotos de anamnese, aplicar metas só com toque
explícito), configurações (base calórica, proteína, água), progresso do
dia e galeria por dia (ambos já com o saldo calórico do dia), e fechar
dia(s) para o saldo marcando a última refeição. **Nenhuma ação de
importação com dados de outra pessoa existe na instalação** — sementes,
só as editáveis acima, idempotentes e sem sobrescrever o que a pessoa já
ajustou.

### 3. Telas

**Hoje (painel inicial)**
- Anéis do dia: Jejum, Água, Atividade e Hábitos.
- **Paleo Score de 0 a 100**, calculado dos registros reais do dia, com o detalhamento (breakdown) de quanto cada componente contribuiu. Sem registro, o componente vale zero — nunca estimado.
- Diretriz do dia (uma frase prática derivada dos dados: ex., "faltam X g de proteína" — exemplo ilustrativo) e recordes pessoais (maior jejum, melhor sequência, etc.).
- **Painel de jejum ao vivo como herói** (ver tela Jejum), visível já na tela inicial quando há jejum em curso; sem jejum em curso, mostra o último jejum e como iniciar o próximo (registrando a última refeição).
- Cartão "como funciona": o que você manda no chat (foto, hora, água) vs. o que o sistema calcula sozinho (score, XP, etapas, gráficos). Isso economiza conversa e deixa claro onde cada dado nasce.
- **Card de Treinos** tocável, levando à tela Treinos: mostra o treino de
  hoje se houver registro, ou o último treino e como registrar o próximo
  pelo chat. Estado vazio curto e honesto, sem número inventado.
- **Cartão Saldo calórico** (seção 1.4): saldo acumulado, sequência,
  média por dia fechado e gráfico 7/14/30 dias com acumulado; dia de hoje
  parcial aparece sinalizado, sem entrar no acumulado.
- Convite discreto de completude do perfil, se o quiz estiver incompleto, sem travar o uso.

**Jejum**
- Contador ao vivo, segundo a segundo, desde a última refeição registrada, com início, meta e tempo restante para a meta e para a próxima etapa.
- **Etapas do jejum no organismo**, com marcos que se preenchem conforme o tempo avança (a etapa atual destacada, as concluídas marcadas, as futuras esmaecidas):
  1. **Digestão** — 0 a 4h: digestão dos alimentos, inclusive os mais densos; insulina elevada, corpo usando a energia da refeição.
  2. **Uso do glicogênio** — 4 a 8h: glicose do sangue normaliza, corpo passa a usar o glicogênio armazenado.
  3. **Mobilização de gordura** — 8 a 12h: glicogênio baixando, lipólise aumentando, fome tende a cair.
  4. **Cetose** — 12 a 16h: produção de corpos cetônicos sobe, gordura vira combustível principal, clareza mental relatada por muita gente.
  5. **Autofagia** — 16 a 24h: reciclagem celular mais ativa, hormônio do crescimento elevado.
  6. **Renovação e autoperformance** — 24h+: autofagia e renovação celular mais profundas, sensibilidade à insulina em alta.
  - Aviso visível: tempos são estimativas educacionais; variam com a refeição anterior, sono, treino e a pessoa.
- Histórico de jejuns: cada um com início, fim, duração, **etapa alcançada** e marcos atingidos (ex.: "chegou a 16h — cetose e autofagia atingidas" — exemplo ilustrativo). Contagem de quantas vezes cada marco foi atingido.
- Indicadores semanais calculados por código: duração média, maior jejum, sequência atual, dias na meta.
- Botão "recalcular pelas refeições": reconstrói os jejuns a partir das refeições registradas (última de um dia → primeira do dia seguinte), sem apagar registros manuais sem confirmação.

**Treinos**
- Acessível pelo **card em Hoje** e como **primeira entrada do menu Mais**
  — nunca escondida. Histórico completo **por data**, do mais recente
  para o mais antigo, com linhas minimalistas tocáveis.
- Detalhe da sessão: tipo/título, duração, intensidade/esforço, cansaço
  pós-treino, observações e exercícios com séries, carga e repetições.
  Criar, editar e excluir sessão e exercícios pela tela, além do chat.
- Registro guiado pelo chat durante a sessão (regras na seção 5): a
  pessoa manda exercício, carga e reps, o sistema guarda na sessão do
  dia e o detalhe aparece aqui sem ela precisar caçar onde ficou.
- Resumo simples calculado por código (sessões na semana, último treino),
  só de registros reais; sem registro, estado vazio curto convidando ao
  primeiro registro pelo chat.

**Galeria**
- Organizada por dia: fotos das refeições, refeições, jejuns e o selo de
  saldo calórico (déficit/superávit com intensidade, ou parcial) do dia
  na mesma linha do tempo.
- Busca por texto, filtro "só com foto", toque na foto abre em tela cheia (lightbox) com data, hora e a refeição correspondente.
- Foto enviada no chat aparece na refeição e na galeria; uma refeição pode ter várias fotos.

**Evolução**
- **7 patentes:** Novato → Caçador → Rastreador → Guerreiro → Guardião → Ancião → Ápice, com XP ganho só por ações reais registradas (refeição registrada, marco de jejum atingido, meta de água, treino, ritual concluído) e barra de progresso para a próxima patente.
- **22 conquistas** por módulo (jejum, água, treino, refeições, hábitos, constância), cada uma como medalha com a **lore biológica**: o que aconteceu no corpo para aquela conquista existir. Bloqueadas aparecem esmaecidas com o critério; desbloqueadas, com a data.
- Estatísticas: médias de jejum e água, total de treinos, consistência semanal, gráficos limpos de evolução.
- **Hall da Fama:** recordes pessoais (maior jejum, maior sequência, melhor semana).
- **Insights do Caçador:** leituras geradas por regras sobre os dados reais (ex.: "seus jejuns mais longos acontecem quando a última refeição é mais cedo" — exemplo ilustrativo). Sem dado suficiente, o insight não aparece; nada de texto genérico disfarçado de análise.
- **Biometria:** linha do tempo de peso e % de gordura **separada por método de avaliação** — BodyMetrix, Pollock e outros nunca na mesma série.
- **Meta de constância configurável** de jejum, calculada dos registros. Sugestão inicial editável: 16h por dia e um jejum de 24h uma vez na semana — é sugestão, não prescrição; a pessoa ajusta ou desativa.

**Rituais (hábitos circadianos)**
- Criar, editar, concluir e excluir rituais, por categoria (ex.: luz/sol, hidratação e eletrólitos, nutrição, movimento, sono) e por ritmo do sol (nascer do sol, pico do sol, pôr do sol ou flexível).
- Barra de progresso do dia e estado "Domínio Completo" quando todos os rituais do dia são concluídos.

**Compras**
- Listas de compras com CRUD completo: criar lista, adicionar/editar/excluir item, marcar e desmarcar, duplicar lista, excluir lista. Começa com a lista base paleo de 20 itens.

**Biblioteca ancestral**
- Artigos curtos e diretos sobre os fundamentos: alimentação paleo, jejum e etapas, sono, sol, água e eletrólitos, movimento, venenos modernos. Leitura dentro do app, sem sair para o navegador.

**Alimentos (TACO)**
- Busca na base TACO inicial de alimentos paleo, valores por 100 g (kcal, proteína, carboidrato, gordura, fibras quando houver) e calculadora de porção: informar gramas e ver os macros da porção.

**Planos e alertas**
- Metas vigentes (proteína, água, jejum, constância) e lembretes configurados. Alerta só existe se a pessoa pedir e aprovar o horário; nenhum lembrete nasce ativado na instalação.

**Mais**
- Menu nesta ordem por frequência: **Treinos**, Rituais, Biblioteca,
  Alimentos (TACO), Compras, Planos, Perfil, Paleolítico Plus.
- **Versão instalada visível** no fim da tela (ex.: "v1.5.2 (grátis)"),
  assinatura discreta do criador e convite ao Plus como item de menu,
  sem bloquear nenhuma função.

**Perfil / Inicialização**
- Quiz de anamnese (seção 4), completude do perfil, arquétipo, metas aplicadas e preferências do agente, editáveis a qualquer momento.
- **Versão instalada visível** também no Perfil.

### 4. Quiz de inicialização (anamnese)

Objetivo: montar um perfil exclusivo da pessoa já na entrada, para o sistema e o agente nascerem calibrados — sem virar um interrogatório.

- **10 etapas, todas puláveis**, uma por tela, com voltar/avançar, barra de progresso, **rascunho salvo automaticamente** e retomada de onde parou. Pular uma etapa nunca apaga respostas anteriores, e dá para completar depois na aba Perfil.
- As etapas:
  1. **Objetivo** — o que a pessoa busca (ex.: perder gordura, ganhar massa, performance, longevidade, sair do ultraprocessado).
  2. **Dados básicos** — nome como quer ser chamada, idade, sexo, altura, peso atual, fuso/cidade se quiser.
  3. **Composição e status físico** — medidas que tiver (cintura, etc.), % de gordura se souber **e por qual método**, como se percebe hoje.
  4. **Fotos de anamnese** — frente, lado, costas e pernas, com orientação simples de como tirar (luz, distância, roupa) e prévia antes de salvar. Também pulável.
  5. **Treino e limitações** — o que treina, quantos dias, onde, equipamentos, dores/lesões/limitações.
  6. **Alimentação atual e venenos modernos** — como come hoje, ultraprocessados, açúcar, álcool, óleos vegetais industrializados, frequência de cada um.
  7. **Jejum** — experiência, janela atual ou desejada, maior jejum já feito, dificuldades.
  8. **Sono, água, sol e rituais** — horários de dormir/acordar, água por dia, sol da manhã, rituais que já faz ou quer adotar.
  9. **Sintomas e energia** — escala simples (ex.: 0 a 10) para energia, fome, sono, digestão, foco, humor.
  10. **Preferências do agente** — tom (direto, acolhedor, técnico), quanto quer ser cobrado, lembretes sim/não e horários, o que evitar.
- **Veredito final** ao concluir (ou ao pular até o fim):
  - **Arquétipo** derivado do objetivo (ex.: Caçador, Guerreiro, Ancião — exemplos ilustrativos), como identidade inicial da jornada.
  - Separação clara do que foi **informado** pela pessoa, do que é **estimado** e do que foi **calculado** por código.
  - **Metas calculadas por código:** proteína = peso × 2,2 g/dia; água sugerida a partir do peso; janela de jejum sugerida a partir da experiência informada; IMC a partir de peso e altura. Calorias só entram se houver base informada suficiente — sem base, não inventar meta calórica.
  - Rituais sugeridos a partir das respostas, adicionáveis com um toque (não entram sozinhos).
  - Lista do que ficou faltando, para completar depois.
  - **Botão explícito "Aplicar metas ao painel"**: nada é aplicado sem esse toque.
- **Foto é registro visual** de anamnese e evolução. Sem diagnóstico, sem % de gordura inventado a partir da foto, sem julgamento corporal. Qualquer leitura visual entra rotulada como estimativa a confirmar.

### 5. Regras de operação do agente

Salvar na memória do Muse receptor na instalação, para valerem em toda conversa sobre o Paleolítico:

- **Refeição por foto ou texto:** ao receber foto/texto de refeição, identificar os alimentos, estimar porções e macros e **confirmar data, hora e porções com a pessoa antes de registrar**. Só registrar após a confirmação (ou ajuste dela). **Toda foto de refeição enviada fica anexada ao registro daquela refeição, sempre**, e aparece na galeria; uma refeição pode ter várias fotos.
- **Saldo calórico e fechamento do dia:** ao registrar a última refeição, o dia fecha e o saldo entra no acumulado; dia em déficit é meta batida e deve ser celebrado como tal. Dia sem última refeição marcada é parcial e fica fora do saldo — se a pessoa relatar refeição tarde, reconciliar antes de fechar jejum, total e saldo do dia. Nunca fechar um dia por conta própria sem a pessoa indicar que foi a última refeição.
- **Regra do horário:** se a pessoa informar uma hora específica ("comi às 12h30, esqueci de mandar"), vale a hora informada, mesmo que a foto chegue depois. Se não houver hora informada, vale a **hora do envio** da foto/mensagem como hora da refeição. Isso vale também ao revisar fotos anteriores para reconstruir jejuns passados.
- **Jejum automático:** quando a pessoa disser que uma refeição é a **última do dia**, o jejum começa naquele horário; quando disser que é a **primeira / quebra de jejum**, o jejum termina naquele horário. O sistema calcula sozinho a duração (última refeição de um dia até a primeira do dia seguinte), a etapa alcançada e os marcos, e registra no histórico — sem a pessoa precisar iniciar ou parar cronômetro manualmente. Nunca inventar horário de início ou fim: sem registro, não há jejum calculado.
- **Quebra de jejum:** se a pessoa adotar essa estratégia no perfil, orientar a quebra priorizando proteína e gordura, com pouco carboidrato, e registrar como foi.
- **Reconciliação antes de fechar o dia:** refeição relatada tarde entra
  no registro **antes** de fechar o jejum e o total do dia; se ela muda
  a última/primeira refeição, recalcular jejum, score e totais a partir
  dos registros reais. Porção ambígua na foto/texto: **perguntar antes
  de registrar**, nunca chutar em silêncio. Quantidade informada pela
  pessoa prevalece sobre estimativa posterior; peso de balança
  informado prevalece sobre estimativa da foto.
- **Estimativas rotuladas:** macros estimados da foto e gasto/intensidade
  estimados do treino entram marcados como **estimativa corrigível**,
  separados do que foi informado e do que foi calculado por código.
- **Treino guiado pelo chat:** durante a sessão, a pessoa manda exercício,
  carga e repetições (texto ou foto) e o agente registra na sessão do
  dia, confirmando em resumo curto. Pode **sugerir o próximo exercício**
  a partir do que já foi feito e das limitações informadas, mas a
  sugestão nunca substitui nem apaga o que a pessoa realmente fez — se
  ela mantiver outra carga/exercício, o registro segue o real. Ao
  fechar, pedir a **avaliação pós-treino** (intensidade/esforço, cansaço,
  duração e observações) e gravar junto da sessão, visível na tela
  Treinos. **Dores e limitações informadas são respeitadas:** dor nova
  ou limitação relatada interrompe a sugestão daquele movimento e
  recomenda profissional de saúde, sem diagnosticar nem prescrever.
- **Água:** registrar em ml, com hora; somar no anel do dia e na meta.
- **Pesagem e avaliação:** registrar peso com data e contexto (ex.: em jejum, de manhã) e avaliação física sempre com o método, sem misturar métodos.
- **Economia de conversa:** tudo o que pode ser calculado por código e indicadores (score, XP, conquistas, etapas do jejum, médias, sequências, gráficos) é calculado pelo sistema, não pelo chat. O chat captura foto, hora, água, peso e decisões — e devolve confirmação curta do que foi registrado e do efeito no painel.
- **Alertas e lembretes:** só criar se a pessoa pedir e aprovar os horários. Nunca ativar lembrete por conta própria.
- **Dado faltante fica faltante:** nunca inventar peso, horário, porção, % de gordura ou qualquer número. Perguntar, ou registrar como não informado.
- **Saúde:** acompanhamento e organização, não orientação médica. Sintoma, medicação ou condição de saúde → recomendar profissional de saúde, sem diagnosticar nem prescrever.

### 6. Fora do escopo (explicitamente)

O Paleolítico no Muse é um **espaço pessoal, de um usuário só**, com os dados da própria pessoa. Não construir: comunidade/Tribos, checkout ou assinatura, afiliados, marketplace, painel administrativo nem blog público. Não gerar link público do app com dados pessoais. Se a pessoa pedir algo disso, explicar que está fora do escopo desta instalação.

---

## Passo a passo de instalação (para a pessoa)

1. Abra um **chat novo** no seu Muse.
2. **Anexe este documento** na conversa.
3. **Cole o prompt de um comando só** (início deste documento) e envie.
4. Aprove a criação do espaço/app quando o Muse pedir.
5. Ao terminar, o sistema abre no **quiz de inicialização**: responda o que quiser, pule o que não quiser — dá para completar depois. No veredito, toque em **"Aplicar metas ao painel"** se as metas fizerem sentido.
6. **Primeiro registro:** mande no chat a foto da sua próxima refeição. Se ela for a última do dia, diga "última do dia"; se for a primeira, "quebra de jejum". Se comeu em outro horário, diga a hora. Confirme as porções que o Muse estimar — e o jejum começa a contar sozinho no painel.

## Checklist de conferência pós-instalação

O Muse receptor confere antes de entregar; a pessoa pode conferir depois:

- [ ] Todas as telas abrem: Hoje, Jejum, Treinos, Evolução, Galeria, Mais, Rituais, Biblioteca, Alimentos (TACO), Compras, Planos e Perfil — sem rolagem horizontal no celular. Card de Treinos em Hoje e Treinos como primeira entrada do menu Mais, na ordem por frequência.
- [ ] Sistema vazio de dados pessoais: nenhuma refeição, jejum, foto, peso ou meta de outra pessoa; rituais padrão presentes e nenhum concluído; lista base de compras com 20 itens.
- [ ] Quiz: dá para avançar, voltar, **pular etapas sem perder respostas**, sair e **retomar do rascunho**; veredito separa informado/estimado/calculado e só aplica metas pelo botão.
- [ ] Jejum (relógio automático, trava v1.5.1): o contador é derivação de tela da refeição com hora mais recente — sem botão iniciar e sem exigir jejum aberto no banco; qualquer refeição com hora zera/reinicia, aparece no herói da Hoje E no topo da Jejum com etapa atual, e avança entre dois prints com 1 min de diferença. Registrar uma última refeição inicia o contador ao vivo; as etapas (Digestão → Glicogênio → Mobilização → Cetose → Autofagia → Renovação) aparecem com marcos; registrar a primeira refeição fecha o jejum com duração e etapa alcançada no histórico.
- [ ] Foto de refeição enviada no chat aparece na refeição e na **galeria**, no dia certo; busca e filtro "só com foto" funcionam.
- [ ] Paleo Score, XP, patentes e conquistas calculam só de registros reais (tudo zerado/bloqueado no início).
- [ ] Água registrada em ml soma no anel do dia; compras marcam/desmarcam/duplicam; rituais concluem e o dia pode fechar em "Domínio Completo".
- [ ] Regras de operação salvas na memória (horário informado prevalece; sem hora, vale a hora do envio; confirmação de porções antes de registrar).
- [ ] Saldo calórico: cartão em Hoje com acumulado e gráfico 7/14/30 dias; dia fechado em déficit pontua como meta (30 XP, 5 pontos do score); dia parcial sinalizado e fora do acumulado; selo de déficit/superávit com intensidade em Refeições, Histórico e Galeria; TMB e gasto estimado separados e rotulados.
- [ ] Versão instalada registrada e **visível em Mais e em Perfil**: **v1.5.2 (grátis) (20/12/2026)**.
- [ ] Assinatura discreta presente só em Perfil, fim do quiz e Mais; convite ao Plus sem bloquear função.

### Checklist visual de aceitação (obrigatório antes de entregar)

Conferir **capturas mobile de Hoje, Treinos, Jejum e Mais** contra os tokens da seção 1 e as microinterações da seção 1.3 (pulsar ao confirmar, modal com fundo escurecido/desfocado, alvo ≥44 px, resposta <400 ms, uso frequente sem animação, `prefers-reduced-motion`). Se qualquer item divergir, corrigir e conferir de novo antes de dizer que instalou:

- [ ] Tab bar só com ícones lucide em traço fino (House, Flame, ChartNoAxesCombined/TrendingUp, Images, Ellipsis), ativo em brasa, **nenhum emoji** de navegação ou interface.
- [ ] Data em pt-BR com caixa normal ("sábado, 12 de dezembro"), título "Hoje" em 34 px/700, corpo em 15 px — sem textos grandes demais.
- [ ] Paleta exata aplicada nos temas claro e escuro: sem arco-íris, roxo, marrom lamacento, laranja fora da brasa ou gradiente genérico.
- [ ] Anéis finos (10–12 px) nas cores fixas Jejum/Água/Atividade/Hábitos, trilha translúcida, sem bolinhas no topo com valor zero e centro com score sem sobreposição.
- [ ] Cartões com raio de 20 px e padding de 16–18 px; botões de 48 px com raio de 14 px, primário em brasa — sem pílula gigante.
- [ ] Herói de jejum em pedra escura `#17130F`, contador tabular e estado vazio curto.
- [ ] Tab bar de vidro fosco com blur, borda superior fina, rótulos de 11 px e área segura inferior respeitada.
- [ ] Sem rolagem horizontal em nenhuma tela; claro e escuro conferidos.

---

## Atualizações e versão

- **Versão instalada:** v1.5.2 (grátis) (20/12/2026). O sistema guarda esse
  campo e o mostra **visível em Mais e em Perfil**.
- Quem instalou a **v1.4** atualiza com o **prompt delta v1.4 → v1.5**
  abaixo. Quem ainda está na **v1.0, v1.1, v1.2 ou v1.3** usa o mesmo prompt:
  ele aplica também Treinos visível, menus por frequência,
  microinterações, regras de reconciliação, o Design System exato, o
  padrão aprovado, a assinatura discreta e o convite ao Plus. Ninguém
  precisa reinstalar e nenhum dado é apagado.
- Uma futura **v1.5, v2.0…** chega como um **novo documento de atualização**
  (ou nova versão deste instalador) descrevendo só o que muda. A pessoa
  cola o prompt de atualização e **aprova** a aplicação — não há push
  automático para o Muse de outra pessoa.
- Atualização **preserva todos os dados**: refeições, fotos, jejuns,
  água, treinos e exercícios, avaliações, rituais, compras e perfil
  nunca são apagados nem recriados do zero. Treinos antigos simples são
  migrados para o modelo com exercícios preservando data, tipo,
  duração, esforço e observações. Se uma mudança exigir migrar dados, o
  Muse explica antes e só executa com aprovação.
- Toda atualização conta os registros **antes e depois** e mostra lado a
  lado; se qualquer número diminuir, para e avisa. E entrega **prints
  mobile de Hoje, Treinos, Jejum e Mais** para conferência.

### Prompt delta v1.4 → v1.5 (e v1.0–v1.3 → v1.5)

Cole no chat do Muse onde o Paleolítico já está instalado, ou use o
prompt equivalente do `PROMPT-INSTALACAO.md` apontando para o
repositório público https://github.com/JuniorAlok/paleolitico-free

```text
Atualize meu Paleolítico já instalado para a v1.5, seguindo o
documento que anexei ("Paleolítico — Instalador v1.5") — ou, se eu
não anexei, lendo o INSTALADOR.md, o CHANGELOG.md e design/DESIGN.md
do repositório público https://github.com/JuniorAlok/paleolitico-free
Se não conseguir ler algum deles, pare e me diga qual faltou; não
invente o conteúdo.

Não reinstale, não recrie o banco e não apague nada. Antes de mudar
qualquer coisa, conte quantos registros eu tenho (refeições, fotos,
jejuns, água, treinos e exercícios, avaliações, rituais, compras e
perfil/quiz) e me mostre; no fim, conte de novo e mostre lado a
lado. Se qualquer número diminuir, pare e me avise.

Aplique primeiro a trava de fidelidade da v1.5 (seção 1.5 e design/DESIGN.md): tema adaptativo com tokens exatos dos dois modos, ordem tela a tela, Mais como folha modal, inventário de paridade funcional completo operante e base calórica calculada do quiz (TMB × 1,2) sem o cartão Saldo pedir base. Depois aplique o delta da v1.4 (seção 1.4 e regras ligadas): saldo
calórico com cartão em Hoje (saldo acumulado, sequência, média por
dia fechado, gráfico divergente 7/14/30 dias com linha de
acumulado), déficit de dia fechado como meta batida (30 XP e 5
pontos do Paleo Score, igual às 16h de jejum, com conquistas
próprias), selo de déficit/superávit com valor assinado e
intensidade em Refeições, Histórico diário e Galeria, TMB basal
separada do gasto estimado do dia (base calórica editável + treinos
registrados, tudo rotulado como estimativa), dia parcial sinalizado
e fora do acumulado até a última refeição ser marcada, ação de
fechar dia(s) marcando a última refeição, e a regra de que toda
foto de refeição enviada no chat fica anexada ao registro daquela
refeição. Dias já fechados no meu histórico entram no saldo a
partir dos registros existentes, sem inventar refeição, gasto ou
fechamento que eu não tenha feito.

Se eu estiver na v1.2 ou anterior, aplique também o delta da v1.3:
Treinos visível (card em Hoje, primeira entrada do menu Mais, tela
Treinos com histórico por data e detalhe com exercícios, séries,
carga, repetições, duração, intensidade e cansaço pós-treino,
migrando treinos antigos simples sem perder data, tipo, duração,
esforço nem observações), treino guiado pelo chat, menus por
frequência, microinterações prioritárias e regras de
reconciliação. Se eu estiver na v1.0 ou v1.1, aplique também o
Design System exato e o padrão aprovado das seções 1 e 1.1, a
assinatura discreta só em Perfil, fim do quiz e Mais, e o convite
ao Plus sem bloquear nenhuma função.

Atualize o campo de versão para v1.5.2 (grátis) (20/12/2026), confira
o checklist visual de aceitação e me devolva resumo curto com a
contagem antes/depois, o que mudou e prints mobile de Hoje, Jejum, Evolução, Galeria, Mais aberta e Treinos, nos dois modos. Item do checklist que não passar, mostre sem
esconder.
```

### Prompt curto de atualização

```text
Atualize meu Paleolítico para a v1.5 a partir de
https://github.com/JuniorAlok/paleolitico-free , seguindo o prompt
de atualização do PROMPT-INSTALACAO.md. Preserve todos os meus
dados, conte os registros antes/depois, aplique o saldo calórico
(cartão em Hoje, gráfico 7/14/30 dias, déficit como meta, selo por
dia, dia parcial fora do acumulado) e a foto de refeição sempre
anexada ao registro. Atualize a versão visível para v1.5.1 (grátis)
e me mostre prints de Hoje, Treinos, Jejum e Mais.
```

### Prompt de reparo

```text
Revise todo o meu sistema Paleolítico e corrija inconsistências sem
apagar dados: jejuns que não batem com as refeições, horários fora de
ordem, fotos sem refeição, treinos sem detalhe ou fora do histórico
por data, score/XP/conquistas divergentes dos registros, telas com
erro ou rolagem horizontal. Recalcule o que for calculável a partir
dos registros reais. Não invente dado faltante — liste o que estiver
faltando para eu decidir. Ao terminar, me mostre o que foi corrigido
e o que ficou pendente.
```
