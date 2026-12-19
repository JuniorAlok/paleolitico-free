# Paleolítico — Design System (trava de fidelidade v1.5.1)

*Referência: painel original do criador, conferido tela a tela em
19/12/2026. Não interpretar, não "melhorar", não simplificar: reproduzir.
Se a sua instalação divergir de qualquer item deste arquivo, ela está
errada — corrija antes de entregar.*

## Tema: adaptativo claro/escuro (NÃO é dark fixo, NÃO é claro fixo)

O painel segue `prefers-color-scheme` do aparelho, sem alternador próprio.
Os dois modos têm tokens próprios e obrigatórios:

- **Claro:** fundo agrupado `#F2F2F7`; cartões `#FFFFFF`; surface-alt
  `#F2F2F7`; texto `#1C1C1E`; secundário `#6E6E73`; borda
  `rgba(60,60,67,0.10)`; accent laranja queimado `#C2410C`;
  accent-strong `#9A3412`; accent-soft `#FDF0E6`; âmbar `#B45309`;
  perigo `#D70015`; sucesso `#248A3D`.
- **Escuro:** fundo `#000000`; cartões `#1C1C1E`; surface-alt `#2C2C2E`;
  texto `#F5F5F7`; secundário `#98989F`; accent âmbar `#FF9F0A`
  (on-accent `#241300`); accent-strong `#FFB340`; accent-soft `#2E1D08`;
  âmbar `#FFD60A`; perigo `#FF453A`; sucesso `#30D158`.
- Raio padrão de cartão **20px**, sombra difusa discreta, fonte do sistema
  estilo SF (`-apple-system, "SF Pro Text", sans-serif`), sem webfont,
  letter-spacing −0.01em (títulos −0.02em), números tabulares.
- **Proibido:** inventar paleta "parecida", usar brasa `#E85D2A` como accent
  geral da interface (ela é só do herói de jejum e dos anéis), gradiente
  genérico, roxo/marrom decorativo, emoji como ícone.

## Herói de jejum (sempre escuro, nos dois modos)

- Gradiente pedra `#241708 → #171009` (claro) / `#1A1108` (escuro), brasa
  radial `rgba(232,93,42)` respirando na base, raio **28px**, texto creme
  `#FAF3E7`, secundário `#B8A58C`, ember `#E85D2A`, ember-strong `#FF8A5C`.
- Com jejum em curso: linha "● JEJUM EM ANDAMENTO · AO VIVO" (caixa alta,
  ponto pulsante) + chama ember; relógio gigante light tabular HH:MM:SS
  contando a cada segundo (56px mobile / 84px desktop); barra fina ember
  até a meta; etapa atual 28px bold ember-strong + chip "etapa N de 6 ·
  faixa"; descrição da etapa; "Faltam X para [próxima etapa] (Nh) · Meta
  de 16 h fecha às HH:MM" (ou "Meta de 16 h batida ✓"); trilha segmentada
  de 6 marcos; rodapé "Desde a última refeição · “título” · data às HH:MM…"
  + botão contornado "Histórico de jejuns".
- **Relógio automático é derivação de tela, não registro (trava v1.5.1):**
  o contador NÃO depende de jejum aberto no banco nem de botão iniciar.
  Ele deriva, a cada segundo, da refeição com hora mais recente (hora
  informada vale; sem informar, hora do envio da foto/mensagem) até agora
  — qualquer refeição com hora zera e reinicia a contagem, inclusive a
  primeira do dia; `isLast` só acrescenta "marcada como última do dia"
  ao rodapé. Se houver jejum aberto manual sem refeição posterior, conta
  dele (meta do protocolo; derivado de refeição, meta fixa de 16 h).
  Refeição sem hora é ignorada. Sem refeição com hora, ou última há mais
  de 72 h: estado vazio honesto e curto com botão "Abrir a aba Jejum",
  sem inventar início. **Proibido** herói permanente "Nenhum jejum em
  curso" quando há refeição com hora nas últimas 72 h. O mesmo estado
  derivado aparece no topo da tela Jejum (relógio + etapa + meta), com
  iniciar manual como ação secundária — nunca Hoje dizendo "ao vivo" e
  Jejum pedindo para iniciar. Aceite: registrar refeição com hora faz o
  contador nascer/zerar nela e avançar entre dois prints com 1 min de
  diferença.
- Etapas: Digestão 0–4h, Uso do glicogênio 4–8h, Mobilização de gordura
  8–12h, Cetose 12–16h, Autofagia 16–24h, Renovação e autoperformance 24h+.
- Sem refeição com hora recente: estado vazio honesto e curto com botão
  ember "Abrir a aba Jejum". **Nunca** um bloco genérico "Nenhum jejum em
  curso" ocupando o herói sem o contador/etapas quando há jejum calculável
  pelas refeições.

## Cabeçalho comum (todas as telas)

Data por extenso capitalizada ("Sábado, 19 de dezembro", secundária, com
respiro à direita para o Score), título 4xl bold da tela + "PALEOLÍTICO"
em maiúsculas tracking-widest na cor accent ao lado, subtítulo secundário:
Hoje "Seu dia em um olhar." · Treinos "Musculação, jiu-jitsu e o resto:
cargas, reps e evolução em um lugar só." · Evolução "Patente, conquistas e
recordes: a prova de que você está no caminho." · Jejum "Constância de
16 h no dia a dia, 24 h uma vez por semana." · demais "Alimentação
paleolítica, registrada pelo chat e calculada pelo sistema."
Desktop: pílulas de navegação sob o subtítulo nesta ordem: Painel,
Treinos, Evolução, Rituais, Galeria, Biblioteca, TACO, Jejum, Compras,
Planos, Perfil. Mobile: só tab bar.

## Paleo Score flutuante e tab bar

- Pílula glass fixa no canto superior direito em **todas** as telas
  (blur 20px + saturate 1.6; fundo `rgba(249,249,251,.78)` claro /
  `rgba(22,22,24,.78)` escuro): conteúdo "NN/100 | N.NNN XP" (score 15px
  bold tabular, "/100" 11px secundário, divisor, XP 11px). O texto "Paleo
  Score" não aparece visível. Toque abre Evolução.
- Tab bar mobile fixa inferior, glass, borda superior, safe-area, 5 itens
  ícone lucide 24px + rótulo 11px semibold, ativo em accent (traço 2.4):
  **Hoje (House), Jejum (Flame), Evolução (Trophy), Galeria (Images),
  Mais (Ellipsis)**. "Mais" fica em accent quando a tela é secundária.
- **Mais é folha modal, não tela:** overlay preto 30%, cartão glass raio
  28px acima da tab bar, título "Mais seções" + X circular; grade de
  3 colunas ícone+rótulo nesta ordem exata: **Treinos (Dumbbell), Perfil
  (Sparkles), Rituais (Sunrise), Biblioteca (BookOpen), TACO (Salad),
  Compras (ShoppingBasket), Planos (BellRing)**. Ativo = fundo accent.

## Hoje — ordem exata dos 13 blocos (não reordenar, não omitir)

1. Cabeçalho. 2. Herói Jejum ao vivo. 3. Cartão Diretriz + anéis.
4. Cartão perfil/anamnese (condicional; completo mostra "100% / Perfil
inicial completo / Objetivo: … · toque para rever o Veredito ou refazer a
anamnese."). 5. Ações rápidas. 6. Cartão anel de calorias + métricas.
7. Cartão Saldo calórico. 8. Botão "Corpo e gráficos · Ver mais" (fechado
por padrão; aberto: Corpo atual → Evolução corporal → Calorias · últimos
14 dias). 9. Cartão-resumo Treinos tocável. 10. Seção Refeições.
11. Histórico diário. 12. Avaliações físicas. 13. Suas referências.
Trocar de aba volta ao topo.

- **Diretriz + anéis:** "Diretriz do dia · " em negrito + texto calculado,
  fio vertical ember à esquerda; grade de **4 anéis compactos** (68px
  mobile / 80px desktop, traço 6.5, valor no centro, rótulo e detalhe
  abaixo): Jejum ember `#E85D2A`, Água `#0A84FF`, Atividade `#30D158`,
  Hábitos `#FFD60A`. **Não** é um anel gigante com o score no centro.
  Abaixo: "Concluir os rituais de hoje →" (se faltarem) e "Ver mais ·
  pontos do score" (patente + score grande, barra XP ember, grade de
  partes do score, recordes, aviso de estimativa).
- **Ações rápidas:** botão largo invertido "Registrar refeição" (Camera,
  pílula 52px); barra pílula Água com +250 ml / +500 ml / +1 L; dois
  botões lado a lado "Rituais de hoje" e "Meus treinos".
- **Anel de calorias:** anel 160px traço accent 8px, centro "NNN / kcal
  hoje / de N.NNN kcal"; mini-cartões: RESTAM, PROTEÍNA HOJE (meta),
  REFEIÇÕES HOJE, GASTO ESTIMADO DO DIA (base + treinos, explicado),
  ÁGUA HOJE com botões rápidos, campo ml e lista de registros removíveis.
- **Saldo calórico:** título "Saldo calórico" + seletor pílula 7d/14d/30d
  (padrão 14d); texto "Dia fechado em déficit é meta batida, igual às 16h
  de jejum. Saldo = consumo − gasto estimado: −700 é déficit, +300 é
  superávit."; grade: SALDO ACUMULADO, META DO DÉFICIT (N/N dias),
  SEQUÊNCIA, MÉDIA / DIA FECHADO; faixa "Hoje · [status]" com chip e
  intensidade; grade TMB · BASAL / GASTO BASE / DIA / TREINOS DE HOJE /
  GASTO ESTIMADO HOJE; parágrafo da conta; gráfico divergente com linha
  tracejada do acumulado; sequência em chips; legenda completa.
  Cores por intensidade (leve ≤249, moderada 250–499, forte 500–999,
  muito forte 1.000+; manutenção ±50): claro déficit
  `#0F766E→#248A3D→#4D7C0F→#7E22CE`, superávit
  `#B45309→#C2410C→#C81E1E→#9F1239`, manutenção `#0A64C8`; escuro déficit
  `#2DD4BF→#30D158→#A3E635→#BF5AF2`, superávit
  `#FFD60A→#FF9F0A→#FF6B35→#FF375F`, manutenção `#64D2FF`. Parcial =
  mesmo tom, fundo claro, borda tracejada. Só dia fechado (última refeição
  marcada) entra em meta/sequência/acumulado.
- **Base calórica nasce calculada, nunca pedida no cartão:** ao aplicar as
  metas do quiz, a base de dia leve = TMB estimada (Mifflin-St Jeor dos
  dados informados) × 1,2, gravada nas configurações e editável em "Suas
  referências". O cartão Saldo **nunca** abre pedindo base/TMB em campos
  vazios; sem dados do quiz, mostra estado vazio curto convidando a
  completar o perfil. Gasto do dia = base + gasto informado dos treinos;
  gasto de avaliação que já inclui atividade nunca vira base (contaria o
  treino duas vezes).
- **Refeições:** dias recentes com cabeçalho "Hoje · data", kcal/proteína,
  chip de saldo do dia, cartões com faixa de fotos no topo (1 foto maior;
  2–3 lado a lado; >3 rola lateral com selo "N fotos · deslize →"; toque
  amplia em lightbox), tipo·hora em accent caixa alta + selos
  ESTIMADO/1ª DO DIA/ÚLTIMA DO DIA, título, itens, macros, kcal grande,
  Ver mais/menos, Editar/Excluir.
- **Histórico diário** expansível com chip de saldo e botão "Fechar este
  dia" quando sem fechamento. **Avaliações físicas** com cartões por
  avaliação e método. **Suas referências** por último (base, proteína,
  água editáveis).

## Jejum — ordem exata

Cabeçalho; (1) cartão iniciar/ativo (botões Protocolo 16:8 / 24h / livre;
ativo com relógio, etapa, meta, barra, "Encerrar jejum agora");
(2) Calculadora de janela; (3) Jejum automático pelas refeições (regra da
hora, contagem com/sem hora, botão recalcular); (4) Constância da semana
(7 círculos); (5) Indicadores por semana (4 semanas); (6) Seus jejuns em
números + Etapas alcançadas; (7) Horas de jejum · últimos 14 dias
(gráfico); (8) Histórico de jejuns com selos AUTOMÁTICO/IMPORTADO/MANUAL,
duração, etapa alcançada, chips das 6 etapas, Encerrar/Excluir.
**Não** resumir a tela a "Sua semana" + histórico curto.

## Evolução — ordem exata

(1) Cartão patente (atual, XP, barra, escada de 7 patentes Novato 0 →
Caçador 300 → Rastreador 800 → Guerreiro 1.600 → Guardião 3.000 → Ancião
5.000 → Ápice 8.000 XP, "DE ONDE VEM O XP"); (2) Estatísticas (8 métricas)
+ HALL DA FAMA (6 itens) + INSIGHTS DO CAÇADOR; (3) Conquistas agrupadas
por módulo com medalha, lore biológica e progresso; (4) Biometria
separada por método de avaliação, nunca misturando métodos.

## Galeria — ordem exata

Cartão "Sua galeria, dia a dia" com 4 totais (Dias registrados,
Refeições, Fotos na galeria, Jejuns no histórico), busca por prato/data e
botão "Só dias com foto"; cartões por dia (recente primeiro) com chips de
jejum quebrado/iniciado e saldo do dia, faixa de fotos (regra 1/2/3+) e
lista de refeições com selos de primeira/última.

## Treinos — ordem exata

(1) Cartão "Últimos 7 dias": grade de 4 (treinos, minutos, musculação,
jiu-jitsu) + outros tipos se houver; (2) "Treinos" + botão "+ Registrar
treino" com formulário completo (Data, Tipo, Treino, Duração, Intensidade,
Gasto com nota de estimativa, Observações); (3) histórico agrupado por
dia com gasto do dia, cartões com tipo em accent caixa alta, chip de
intensidade com ponto colorido (leve `#38BDF8`, moderada `#F5B544`,
intensa `#F87171`), título, notas, duração, kcal, Editar/Excluir.
Resumo pobre de 3 linhas **não** é a tela Treinos.

## Paridade funcional obrigatória (inventário)

A instalação só está pronta com TODAS estas funções operantes, não só
desenhadas: herói de jejum ao vivo; diretriz do dia; 4 anéis; breakdown do
score; ações rápidas; anel de calorias; saldo calórico completo
(acumulado, meta, sequência, média, gráfico 7/14/30, intensidade, parcial
tracejado, fechar dia); corpo e gráficos recolhível; resumo de treinos em
Hoje; refeições com fotos/lightbox/edição; histórico diário; avaliações
por método; referências editáveis; iniciar/encerrar jejum; calculadora de
janela; jejum automático + recalcular; constância semanal; indicadores
por semana; jejuns em números; etapas alcançadas; gráfico 14 dias;
histórico de jejuns; patentes/XP; estatísticas; Hall da Fama; insights;
conquistas com lore; biometria por método; galeria por dia com busca e
filtro; treinos com formulário e histórico por dia; rituais; biblioteca;
TACO com calculadora de porção; compras CRUD; planos; perfil/quiz 10
etapas com rascunho e veredito; ações declaradas para o agente operar pelo
chat (refeições/fotos idempotentes, jejuns, água, treinos, avaliações,
rituais, compras, planos, perfil, configurações, progresso, galeria,
fechar dia); regras de operação na memória (hora informada prevalece,
confirmação de porções, foto sempre anexada, jejum automático).

## Checklist de aceite visual (obrigatório, print a print)

Antes de entregar, capture mobile de **Hoje, Jejum, Evolução, Galeria,
Mais (folha aberta) e Treinos** nos dois modos (claro e escuro) e confira
item a item contra este arquivo: tokens exatos, ordem dos blocos, tab bar,
Score flutuante, herói escuro, anéis compactos, saldo sem pedir base,
Mais como folha na ordem exata, sem rolagem horizontal, sem emoji-ícone,
relógio automático do jejum contando ao vivo no herói da Hoje e no topo
da Jejum (dois prints com 1 min de diferença mostrando o contador
avançar; refeição com hora registrada zera/reinicia a contagem).
Divergiu em qualquer item: corrija e capture de novo. Só entregue com o
checklist inteiro verde, mostrando os prints à pessoa.
