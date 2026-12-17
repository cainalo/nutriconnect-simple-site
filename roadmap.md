# Roadmap

## Em andamento

- [x] Criar o webhook no painel do Stripe e salvar `STRIPE_WEBHOOK_SECRET` (passos em docs/painel-clinico.md)
- [x] Testar o fluxo de pagamento com cartão de teste e, depois, trocar para as chaves reais
- [x] Remover do Supabase as funções antigas `mp-*` (`npx supabase functions delete <nome>`) e a tabela `professional_mp_accounts`
- [ ] Preencher os dados da empresa em `src/lib/legal.ts` (ver docs/conformidade-legal.md)

## App Android (aprovado em 11/10/2026, antes da N9)

App nativo com Capacitor (pasta `mobile/`), ID `br.com.nutriconnect.app`, APK gerado no GitHub Actions.

1. [x] A1 — App base: ícone, abertura, barra de status, voltar, tela sem conexão, APK de teste
2. [ ] A2 — Notificações nativas (Firebase Cloud Messaging)
3. [x] A3 — Câmera e código de barras nativos (ML Kit)
4. [x] A4 — Compartilhar do Android, links que abrem o app, vibração
5. [ ] A5 — Publicação no Google Play (assinatura, ficha da loja, segurança dos dados, teste fechado)

## Próximas funções (aprovadas em 09/10/2026, nesta ordem)

Cada item ganha o próprio commit depois de testado.

1. [x] N1 — App instalável (PWA) + notificações (lembretes de refeição, água, consulta, desafio)
2. [x] N2 — Água do dia (registro em um toque, com lembretes)
3. [x] M5 — Metas com sequência gentil (sem culpa) e gráficos de progresso
4. [x] M1 — Leitor de rótulos completo: código de barras (Open Food Facts), lupa "ALTO EM" da Anvisa, grupo NOVA, histórico e comparação
5. [x] M7 — Diário com foto comentada pela Nina (educativo, sem calorias)
6. [x] N7 — Modo sem números (fome, saciedade e emoção; sinais de alerta → ajuda profissional)
7. [x] M2 — Nina que conhece o acompanhamento (plano e metas, com permissão do paciente)
8. [x] N4 — "O que tem na geladeira?" (receitas com o que há em casa, aproveitamento integral)
9. [x] N3 — Cardápio semanal com orçamento e lista de compras única
10. [x] N5 — Calendário da feira (frutas e verduras da estação por região)
11. [x] N8 — Lancheira da semana (lanche escolar, ligada aos perfis infantis)
12. [x] M3 — Painel do profissional: relatório de adesão, paciente sem registrar há 7 dias, modelos de plano
13. [x] N9 — Relatório "Minha evolução" (PDF mensal)
14. [x] M4 — Verificação com e-Nutricionista para teleconsulta (Resolução CFN 760/23)
15. [x] N12 — Descobrir a nutri ideal (questionário de compatibilidade)
16. [x] M6 — Trilhas com certificado e revisão espaçada
17. [x] N6 — Parceiro de jornada (dupla de apoio com check-in diário)
18. [x] M8 — Eventos ao vivo nas comunidades ("Pergunte à nutri": perguntas antes, votação, respostas fixadas)
19. [x] N11 — Nina por voz (falar e ouvir as respostas)
20. [x] N10 — Loja de programas dos profissionais (Stripe; taxa igual à das assinaturas de membros, de 20% a 10% pelo nível)

## Grupo familiar — "Minha casa" (aprovado em 13/10/2026, depois do N6 e antes do M8)

Pessoas que moram juntas compartilham, em tempo real, o que é da casa. Nada clínico é compartilhado
(diário, metas, peso, plano do nutricionista, check-ins). Uma casa por pessoa, até 8 adultos;
papéis responsável e membro; convite por link/código ou entre amigos.

1. [x] F1 — Casa, convites e membros + lista de compras única em tempo real (quem adicionou, quem comprou)
2. [x] F2 — Geladeira da casa (sai do navegador para o banco) + cardápio da semana da casa (porções = nº de pessoas)
3. [x] F3 — Lancheiras das crianças editáveis pelos adultos da casa + mural de recados

## Compras nos mercados (sugestão de voluntário na apresentação, aprovada em 13/10/2026)

Integração com mercados/lojas para comprar os produtos das receitas, da lista de compras e do plano
alimentar escrito pelo profissional, gerando receita para a plataforma (links de afiliado).

1. [x] R1 — Mercados parceiros: botão "Comprar" na receita, na lista de compras e no plano alimentar; parceiros e códigos de afiliado no painel do admin; cliques medidos

## Estúdio de redes sociais no admin (pedido em 13/10/2026)

Ferramenta de social media com IA no painel do admin: análise dos perfis (Instagram e outras redes, a
partir do link e de prints/legendas/números enviados), ideias de posts e de engajamento, modelos de
postagem, calendário e tendências do momento. Hoje só para o admin; no futuro pode ser vendida aos
profissionais (não agora).

1. [x] S1 — Estúdio de redes sociais: perfis, análise por IA, ideias, modelos, calendário e tendências

## Feito

- [x] Trilha como história de RPG: capítulos, inimigos por parada, batalha durante a lição e cenas de filme (cutscenes) com música
- [x] Página Funções em tela cheia, com cards animados e cores próprias
- [x] Todas as migrations foram aplicadas no banco remoto com sucesso.
- [x] Checkout, webhook e estorno do Stripe como Edge Functions (`stripe-checkout`, `stripe-webhook`, `stripe-refund`), já publicadas
- [x] Mercado Pago removido do app
- [x] Chave secreta do Stripe salva (integração BYOK habilitada)
- [x] Gerar nova LOVABLE_API_KEY e salvar no Supabase (rotacionada + sincronizada; gateway respondeu 200)
- [x] IA (Nina, resumo clínico e moderação) via Edge Functions `ai-chat` e `moderate-content`
- [x] Adequação à LGPD, Marco Civil e ECA Digital (docs/conformidade-legal.md)

## Rumo definido em 15/10/2026 (conversa de planejamento)

Decisões do dono: visual primeiro; **mínimo de IA possível** em novas ideias (preferir recursos
determinísticos); um commit por item, autônomo.

### Designs do site (reformulado em 15/10; designs alternativos removidos em 17/12/2026 a pedido do dono — fica só o clássico Natural)

Os designs **não** são só cores: cada um é um "site recriado por outro designer", com as mesmas
funcionalidades, mas navegação, menus, posição das coisas e estilo de página próprios. O seletor
do admin (Design do site) escolhe qual está no ar.

1. [x] D1 — Seletor no admin + tema visual (cores, cantos, fontes) dos 4 designs (base técnica)
2. [x] D2 — Casca por design: Vibrante (barra lateral + dock), Editorial (capa de revista, sem barra inferior), Aurora (cápsula flutuante + dock de vidro + paleta Ctrl+K); falta conferir em prints
3. [x] D3 — Página inicial (landing) e abertura do Espaço com composição própria por design (feed e posts intactos); colunas laterais redesenhadas em cada design (cards coloridos, colunas de jornal, vidro)
4. [x] D4 — Estilo de post por design; cabeçalho de página por design (Comunidades, Desafios, Explorar, Notificações, Profissionais, Acompanhamento, Painel clínico, Programas, Receitas, Cardápio, Geladeira, Feira, Casa, Convites, Verificação); Funções e abas por design. O Perfil de cada pessoa segue livre (montado por ela)
       5a. [x] Colunas laterais removidas do site; cards delas ficaram em Funções ("Meus cards", removido em 17/10 a pedido do dono) e o card de nível em Desafios; páginas usam a largura toda
5. [ ] D5 — Revisão final em prints no site logado (celular, escuro), mantendo modelos de post e regras de rolagem

### Funções e expansão

6. [x] S2 — Terminar abas Ideias, Calendário, Tendências e Perfis do estúdio no novo estilo
7. [ ] T1 — Turbinar as funções existentes, uma por commit, já no visual novo
   - [x] T1a Hábitos do dia: catálogo de 12 hábitos, cada pessoa escolhe de 3 a 8 (fica na conta), mapa das últimas 5 semanas; relatório em PDF conta todos
   - [x] T1b Timer de cozinha: até 6 timers com nome ao mesmo tempo, atalhos por alimento, +1 min, continuam ao recarregar, tela acesa, aviso ao terminar
   - [x] T1c Medidas da cozinha: 19 ingredientes, copo americano, colher de sobremesa e ml, conversão nos dois sentidos, multiplicador de receita
   - [x] T1d Quiz relâmpago: 33 perguntas (eram 8; Guia Alimentar, OMS, Anvisa), alternativas embaralhadas, perguntas não vistas primeiro
   - [x] T1e Roleta de receitas: filtros Com o que tenho (Geladeira), Rápidas (até 30 min) e Fáceis; foto, tempo e dificuldade; não repete as últimas
   - [x] T1f Monte seu prato: prato em fatias com a proporção do Guia (½ verduras, ¼ proteína, ¼ energia) tracejada, percentuais por grupo, 18 alimentos em fileiras por grupo
   - [x] T1g Como me sinto: mapa das últimas 5 semanas, distribuição dos humores e padrões gentis (dia da semana mais pesado, hábitos nos dias bons e difíceis)
   - [x] T1h Refeição com calma: 1 minuto de respiração guiada, anel dos 20 minutos, fome antes e saciedade depois com retorno, continua ao recarregar, tela acesa
   - [x] T1i Dica do dia: 42 dicas (eram 12) com tema e ícone (cozinha, compras, rótulos, hábitos, hidratação), salvar as preferidas
   - [x] T1j Água de hoje: sequência de dias na meta, mapa das últimas 5 semanas, litros no período, sugestão de meta pelo peso (~35 ml/kg); semana visível também em Funções
   - [x] T1k Compromisso da semana: histórico das 4 semanas anteriores em barras e a melhor semana
   - [x] T1l Lista de compras: vários itens de uma vez (vírgula), agrupada por seção do mercado (classificador por palavras, sem IA, src/lib/aisles.ts), progresso das compras
   - [x] T1m Calendário da feira: busca "quando é época de…" (mostra os meses mesmo fora de época) e "pôr os do auge na lista"
   - [x] T1n Geladeira: "Ideias de sempre" (14 receitas caseiras comparadas com o que a pessoa tem, sem IA), com o que falta e "pôr o que falta na lista"
   - [x] T1o Cardápio da semana: "Completar sem a Nina" (receitas guardadas e pratos de sempre, priorizando o que está na Geladeira, sem repetir prato no mesmo dia; src/lib/menu-fill.ts), "Repetir a semana anterior" e "a sobra do jantar vira o almoço de amanhã" (sem duplicar na lista de compras)
   - [x] T1p Minha casa: lista da casa agrupada por seção do mercado com progresso, "Hoje na casa" (almoço e jantar de hoje do cardápio da casa) e recados rápidos no mural (Janta pronta, Sobrou comida, Cheguei…)
   - [x] T1q Lancheira: "Completar com ideias prontas" (seguras para idade e alergias, primeiro as que a criança gostou, sem as que não gostou nem o que ela não come), "Repetir a semana anterior" e o quadro "o que a criança achou dos lanches"
8. [x] A3 — App: câmera e código de barras nativos; A4 — compartilhar, links que abrem o app, vibração (src/lib/native.ts; falta conferir no celular com o APK de teste)
9. [ ] A2 / A5 — dependem de Firebase e da conta do Google Play
10. [x] P1 — Marketplace de consultas (busca por especialidade, avaliações verificadas, agenda, pagamento) — avaliações e ordenação feitas em 17/10
11. [x] X1 — Diário de sintomas e alimentação com correlações (para levar à consulta) — feito em 17/10 (aba Sintomas do Diário)
12. [x] X2 — Lembretes de consulta e de exames (e-mail e push, confirmação de presença) — feito em 17/10 no site e por push; e-mail espera um provedor (Resend ou similar)
13. [x] X3 — Desafios entre amigos e ligas semanais (ranking gentil, sem culpa) — feito em 18/10 (Desafios → Com amigos)
14. [x] X4 — Pontos e recompensas (desconto na Loja de programas, brindes de parceiros) — feito em 18/10 (/recompensas e Admin → Recompensas)
15. [ ] X5 — Receitas da comunidade (coleções salvas; tabela nutricional de base fixa, TACO)
16. [ ] X6 — Modo família e cuidador (acompanha hábitos de criança/idoso sem ver dados clínicos)
17. [ ] X7 — Acessibilidade: leitura em voz alta das trilhas, contraste máximo, Libras
18. [ ] E1 — Modo escola: turmas e professores, cardápio e lancheira da cantina, painel da coordenação (PNAE/BNCC), licença anual por nº de alunos
19. [ ] C1 — Monetização com recursos reais (decidido em 15/10; painéis de preço e métricas no admin):
    - C1a Anúncios pagos: marcas compram espaço nas colunas laterais, no feed (post patrocinado) e em
      comunidades; painel de campanha, relatório de cliques, aviso "Anúncio" (CONAR/CDC)
    - C1b Personagem personalizado: o usuário paga para criar e customizar o próprio personagem
    - C1c Plano premium do usuário: assinatura com relatórios avançados, designs exclusivos, sem anúncios
    - C1d Ferramentas pagas para profissionais: estúdio de redes sociais, destaque no marketplace,
      agenda avançada, modelos de plano
    - C1e Licença anual do Modo escola, por faixa de nº de alunos
