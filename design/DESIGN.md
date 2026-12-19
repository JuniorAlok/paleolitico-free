# Paleolítico — Design System (tokens fechados)

*Tokens do Instalador v1.4 (19/12/2026), sobre a base aprovada em
12/12/2026. Não interpretar: aplicar literalmente.
Este arquivo viaja no repositório porque as skills de design do Muse do Junior
não existem no Muse do cliente.*

## Ícones
- Somente lucide-react, traço fino (stroke 1.75–2), 22–24 px na navegação.
- Tab bar: Hoje = `House`, Jejum = `Flame`, Evolução = `ChartNoAxesCombined`
  (ou `TrendingUp`), Galeria = `Images`, Mais = `Ellipsis`.
- Ativo em brasa `#E85D2A`; inativo em cinza secundário.
- **Proibido emoji como ícone** de navegação ou interface.

## Paleta
- **Escura:** fundo `#0B0B0C`; superfície agrupada `#1C1C1E`; elevada `#242426`;
  texto `#F5F5F7`; secundário `#98989F`; borda `rgba(255,255,255,0.08)`;
  brasa `#E85D2A`; brasa suave `#FF8A5C`; sucesso `#30D158`; água `#0A84FF`.
- **Clara:** fundo agrupado `#F2F2F7`; superfície `#FFFFFF`; texto `#1C1C1E`;
  secundário `#6E6E73`; mesma brasa.
- Temas claro e escuro completos e conferidos.
- Proibido: arco-íris de cores, roxo, marrom lamacento, laranja saturado fora
  da brasa, gradiente genérico de IA.

## Anéis do dia (finos, estilo Apple Fitness)
- Trilhas de 10–12 px, fundo translúcido da própria cor (~18% de opacidade).
- Cores fixas: Jejum `#E85D2A`, Água `#0A84FF`, Atividade `#30D158`,
  Hábitos `#FFD60A`. Nenhuma outra.
- Zero = só a trilha translúcida, sem bolinha solta no topo.
- Centro limpo: Paleo Score grande + rótulo "PALEO SCORE", sem sobreposição.

## Tipografia e espaçamento
- Fonte de sistema estilo SF; sem fonte decorativa.
- Data: 13 px, secundária, caixa normal pt-BR ("sábado, 12 de dezembro").
- Título da tela 34 px/700; cartão 17–20 px/600; corpo 15 px; secundário 13 px;
  rótulos da tab bar 11 px. Números tabulares.
- Margem lateral 16–20 px; cartões raio 20 px, padding 16–18 px.
- Botões 48 px de altura, raio 14 px; primário brasa com texto branco.

## Herói de jejum
- Pedra escura `#17130F` nos dois temas; brasa só pontual.
- Contador tabular grande; etapas em trilha fina; estado vazio curto.

## Tab bar e menu Mais (ordem por frequência)
- Tab bar: Hoje, Jejum, Evolução, Galeria, Mais. Vidro fosco com blur, borda
  superior fina, área segura inferior respeitada. Sem rolagem horizontal.
- Menu **Mais**, nesta ordem exata: **Treinos** (primeira entrada), Rituais,
  Biblioteca, Alimentos (TACO), Compras, Planos, Perfil, Paleolítico Plus.
- Card de Treinos também na tela Hoje, tocável, levando à tela Treinos.
- Versão instalada visível em Mais e em Perfil (ex.: "v1.4 (grátis)").

## Estados vazios
- Honestos e curtos; nunca números inventados nem texto longo para ocupar espaço.

## Microinterações prioritárias (v1.3)
- **Pulsar ao confirmar:** salvar/confirmar pulsa o botão ou elemento
  (scale 1 → 1.06 → 1 em ~250 ms), além do texto de confirmação.
- **Modal com foco:** abrir modal/janela escurece e/ou desfoca o fundo;
  um foco por vez.
- **Alvo e polegar:** alvo de toque mínimo de 44 px; ação principal grande
  e perto do ponto de uso (polegar no mobile).
- **Resposta <400 ms:** toda interação responde visualmente em menos de
  400 ms (feedback ideal <100 ms); operação demorada mostra carregamento
  dentro desse limite.
- **Uso frequente sem animação:** o que é rotina abre na hora; animação é
  para descoberta e confirmação, não para uso diário.
- **Menos opções por tela:** agrupar o resto no menu Mais; detalhe atrás de
  "ver mais"/toque.
- **Acessibilidade:** respeitar `prefers-reduced-motion` desligando
  animações decorativas, sem depender só da animação para comunicar estado.

## Checklist visual de aceitação (obrigatório antes de entregar)
- [ ] Capturas mobile de Hoje, Treinos, Jejum e Mais conferidas contra
      estes tokens (menu Mais na ordem por frequência, Treinos primeiro).
- [ ] Nenhum emoji como ícone; tab bar só lucide.
- [ ] Anéis finos nas 4 cores fixas; zero sem bolinha; score sem sobreposição.
- [ ] Data em caixa normal pt-BR; números tabulares.
- [ ] Temas claro e escuro conferidos; sem rolagem horizontal.
- [ ] Assinatura discreta presente só em Perfil, fim do quiz e Mais
      (ver `ASSINATURA.md`).
- [ ] Divergiu? Corrigir antes de dizer que instalou.

## Padrão aprovado em 12/12/2026 (painel do Junior, tela Hoje)

- Minimalismo ancestral + tecnologia sobre a base Apple premium: pedra escura
  e brasa só pontuais, respiro, gráficos/indicadores finos, mobile-first.
- **Pouca informação ao mesmo tempo** para quem chega: detalhe atrás de
  "ver mais"/toque (quantidades e gramas da refeição, breakdown de pontos do
  score, corpo/gráficos, detalhe do histórico diário), principalmente mobile.
- **Paleo Score flutuante fixo** no canto superior direito (score/100 + XP);
  toque leva à Evolução/patente.
- Herói do jejum (relógio + etapa, ex. Cetose) é o destaque do topo; anéis
  compactos; água rápida 250/500/1.000 ml visível.
- Card de refeição: título, hora, kcal e macros em uma linha; Editar/Excluir
  discretos.
- Fotos da refeição: faixa de altura fixa, **máximo 3 visíveis**, demais com
  rolagem lateral dentro da caixa (selo "N fotos · deslize"); nunca quebrar
  a página.
- Histórico diário: linhas minimalistas tocáveis que abrem o detalhe.
- **Nada sai dos limites**: sem campo/texto sobreposto em 360–430 px nem
  desktop; formulário em grade limpa com rótulos curtos.
- Este padrão vale para painel, página de convite e clones (instalador v1.4).

## Saldo calórico (v1.4)

- Cartão "Saldo calórico" na tela Hoje, abaixo dos anéis: saldo
  acumulado em número tabular grande, sequência e média por dia em
  texto secundário, gráfico divergente fino de 7/14/30 dias com linha
  de acumulado — déficit abaixo do zero em verde de sucesso, superávit
  acima em brasa suave, sem arco-íris.
- Selo do dia (Refeições, Histórico diário e Galeria): valor assinado
  ("−916 kcal" / "+414 kcal" são exemplos ilustrativos) + intensidade,
  ao lado do jejum, em uma linha. Dia parcial aparece sinalizado como
  parcial, fora do acumulado.
- TMB basal e gasto estimado do dia aparecem separados e rotulados
  como estimativa; base calórica editável nas configurações.
