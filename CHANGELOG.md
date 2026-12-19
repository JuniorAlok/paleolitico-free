# Paleolítico — Changelog

## v1.4 (grátis) — 19/12/2026

Saldo calórico e fechamento do dia, sem bloquear nenhuma função e sem
apagar dados de quem já instalou:

- **Saldo calórico:** cartão na tela Hoje com saldo acumulado, sequência
  de dias em déficit, média por dia e gráfico divergente de 7/14/30 dias
  com linha de acumulado. Cada dia fechado mostra déficit ou superávit
  com valor assinado e intensidade, ao lado do jejum, em Refeições,
  Histórico diário e Galeria.
- **Déficit é meta:** dia fechado em déficit conta como meta batida, igual
  às 16h de jejum — vale 30 XP, 5 pontos do Paleo Score e conquistas
  próprias. Déficit é "saldo comigo mesmo", não punição.
- **Dia fechado x parcial:** só entra no acumulado o dia com a última
  refeição marcada. Dia parcial fica sinalizado e fora do saldo até ser
  fechado; fechar o dia marca a última refeição registrada.
- **Gasto transparente:** TMB basal separada do gasto estimado do dia
  (base calórica editável + gasto dos treinos registrados), tudo
  rotulado como estimado e corrigível nas configurações.
- **Foto da refeição sempre anexada:** toda foto de refeição enviada no
  chat fica anexada ao registro daquela refeição e aparece na galeria —
  uma refeição pode ter várias fotos, sem duplicar ao reenviar.
- **Atualização com conferência:** prompt delta v1.3 → v1.4 e caminho
  v1.0/v1.1/v1.2 → v1.4, com contagem de registros antes/depois e prints
  de Hoje, Treinos, Jejum e Mais. Instalação nova nasce vazia, sem
  nenhum dado de outra pessoa.

## v1.3 (grátis) — 16/12/2026

Otimização da base grátis, sem bloquear nenhuma função e sem apagar
dados de quem já instalou:

- **Treinos visível:** card em Hoje, primeira entrada do menu Mais e
  tela Treinos própria, com histórico por data e detalhe da sessão.
- **Modelo de treino completo:** exercícios, séries, carga,
  repetições, duração, intensidade/esforço, cansaço pós-treino e
  observações. Treinos antigos simples são migrados preservando
  data, tipo, duração, esforço e observações.
- **Treino guiado pelo chat:** registrar carga/reps durante a
  sessão, sugestão de próximo exercício, fechamento com avaliação
  pós-treino — sem nunca substituir o que a pessoa realmente fez e
  respeitando dores e limitações informadas.
- **Menus por frequência:** tab bar Hoje, Jejum, Evolução, Galeria e
  Mais; menu Mais nesta ordem: Treinos, Rituais, Biblioteca,
  Alimentos (TACO), Compras, Planos, Perfil, Paleolítico Plus.
- **Microinterações prioritárias:** pulsar ao confirmar, modal com
  fundo escurecido/desfocado, alvo de toque de pelo menos 44 px com
  a ação principal perto do polegar, resposta visual em menos de
  400 ms, uso frequente sem animação, menos opções por tela e
  respeito a `prefers-reduced-motion`.
- **Regras de reconciliação:** refeição relatada tarde entra antes
  de fechar jejum e total do dia; porção ambígua pergunta antes de
  registrar; estimativas de treino e macros rotuladas e corrigíveis;
  horário informado vale, senão vale a hora do envio; jejum
  automático da última refeição até a primeira do dia seguinte.
- **Versão instalada visível** em Mais e em Perfil.
- **Atualização com conferência:** prompt delta v1.2 → v1.3 e
  caminho v1.0/v1.1 → v1.3, com contagem de registros antes/depois
  e prints de Hoje, Treinos, Jejum e Mais.

## v1.2 (grátis) — 12/12/2026

- Padrão visual aprovado: minimalista, pouca informação ao mesmo
  tempo, Paleo Score flutuante, detalhe atrás de "ver mais".
- Assinatura discreta do criador (Perfil, fim do quiz e Mais) e
  convite ao Paleolítico Plus sem bloquear nenhuma função.
- Repositório público: instalação e atualização pelo link, sem
  conta no GitHub, com termos de uso.

## v1.1 e v1.0 — 12/12/2026

- Design System com tokens fechados (v1.1) e primeira versão do
  instalador completo (v1.0).
