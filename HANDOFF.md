# Handoff — Dashboards Lidera (Comercial + Marketing)

Contexto completo para continuar este projeto em outra conta/sessão.

## O que é
Dashboard único em HTML para TV/monitor (tema escuro navy + dourado, fontes Fraunces/Figtree).
Um link só, com um **dropdown** no cabeçalho que alterna entre **Comercial** e **Marketing**. Tela de login.

## Onde vive / como publica
- **Repo (público, Git→Vercel auto-deploy):** github.com/somoslidera/dashboard-comercial-lidera — `index.html` na raiz.
- **No ar:** https://dashboard-comercial-lidera.vercel.app (Vercel, time Lidera Soluções, plano Hobby/Free).
- **Deploy:** editar → `git commit` → **`git push`** de `~/Downloads/dashboard-deploy` → Vercel redeploya em ~30s. (O Claude não dá push do ambiente dele; o usuário roda o push.)
- **Não pode virar Artifact do claude.ai** (CSP bloqueia fetch das APIs/planilha/fontes). Tem que ser servido pelo Vercel.
- Após mudar código do cliente, **recarregar a página** (o JS velho fica em cache na aba aberta).

## Arquivos
- `index.html` — página única. `#viewVendas` (comercial) + `#viewMarketing`, alternados pelo dropdown `.view-select`. Tema/tudo inline.
- `login.html` — tela de login.
- `/api/dados.js` — lê contadores do Redis → `{porMes, idxAuto, series, rastreioDiarioInicio, porFaixa}`. Params: `?since=&until=` (por dia), `?faixasMes=YYYY-MM` (funil por faixa).
- `/api/facebook.js` — Graph API insights das campanhas `[PLL]`. Params: `?preset=` ou `?since=&until=`; `?level=campaign|adset|ad`. Devolve `{totais, campanhas, nivel}`.
- `/api/lf-webhook.js` — recebe webhooks do LeadForge, incrementa contadores no Redis.
- `/api/login.js`, `/api/logout.js`, `/api/_auth.js` — login por senha única (cookie HMAC).

## Arquitetura de dados
- **CRM LeadForge → webhooks → `/api/lf-webhook` → Upstash Redis** (contadores por mês E por dia, fuso BR/UTC-3). A API do LeadForge NÃO lista em massa (`/leads/search` cap 20, `/deals/search` só por lead), por isso é tudo event-driven.
- **Facebook (Meta Ads) → Graph API** (env `FB_ACCESS_TOKEN`).
- **Mapa de clientes** = planilha Google Sheets (CSV client-side) no painel comercial.

## Variáveis de ambiente no Vercel (valores só lá, NUNCA no chat)
- `KV_REST_API_URL`, `KV_REST_API_TOKEN` — Upstash Redis.
- `LF_WEBHOOK_SECRET` — valida o webhook (header `x-api-key`).
- `LEADFORGE_API_KEY` — chave da API do LeadForge (usada p/ buscar a faixa via `/deals/search`).
- `FB_ACCESS_TOKEN` — token do Facebook (Usuário do Sistema, ads_read, não expira). `FB_AD_ACCOUNT` (default 1353636702742936), `FB_API_VERSION` (default v21.0).
- `DASHBOARD_SENHA` + `AUTH_SECRET` — login (usuário padrão `lidera`, ou `DASHBOARD_USUARIO`). Login só é exigido quando `DASHBOARD_SENHA` existe.

## IDs do LeadForge (org 120cd5c5-08d0-4803-b6e4-3c5412cdf6bf)
- Funil **Pré Vendas**: `e72026a9-756b-4db0-ad9f-2aacc2a5a113`; Funil **Vendas**: `b765f6c0-49da-4ad1-9c78-447606006901`.
- Etapas Pré Vendas: N2 Agendamento `f5cc8371…`, N3 No-Show `f9e915a1…`, REUNIÃO REALIZADA `64af2954…`, **PERDA SDR `7184bfe4-539f-4f9c-b3a4-b59f6a277ee8`**, **LEAD DESQUALIFICADO `0ca30456-0b96-4452-a014-3a71db256270`**, LEADS POSTO `a970d601…`.
- GANHO (Vendas) `8cb7b698…`.
- Funis de rastreio (automação duplica o card p/ cá): Rastreio-Agendamentos `eba4042d-db40-436b-8efb-3c5d6602d756`, Rastreio-No-Show `a8bda2e1-e970-41bc-ab62-3158ead4ffc2`.
- Instância WhatsApp "posto" (lixo, NÃO conta): `8f8cb4b9-25fd-4f5d-93a1-e7dcf03fa338`.
- **Eventos ativos no webhook:** Negociação criada, ganha, finalizada (qualquer), Tag adicionada, Tag removida.

## Mapeamento das métricas (chaves Redis por mês `AAAA-MM` e por dia `AAAA-MM-DD`)
- **Leads** (`l:`) = `deal.created` no Pré Vendas (exclui instância do posto).
- **Oportunidades / SQL** (`o:`) = `deal.created` no Rastreio-Agendamentos.
- **No-show** (`n:`) = `deal.created` no Rastreio-No-Show.
- **Reuniões** (`r:`) = `deal.won` no Pré Vendas.
- **Vendas + faturamento** (`v:count:` / `v:valor:`) = `deal.won` no funil Vendas (valor = `deal.value`).
- **Desqualificados** (`d:`) = `deal.closed` no Pré Vendas com etapa LEAD DESQUALIFICADO ou PERDA SDR. **MQL = Leads − Desqualificados.**
- Idempotência: `proc:AAAA-MM` (SADD por deal.id).

## Facebook / Marketing
- Conta "Conta 01 - Mentoria": `1353636702742936`. Campanhas que começam com `[PLL]`.
- "Leads" = campo `results` do insight. Ranking por nível (campanha/conjunto/anúncio), com o nome do "pai" (conjunto/campanha) como subtítulo p/ desambiguar nomes repetidos.

## Funil por FAIXA de valor (Ideia 2)
- 6 faixas (etiqueta do formulário do Facebook → vira **tag na NEGOCIAÇÃO**, não no lead): `Até 50k`(f1) / `50k - 80k`(f2) / `80k - 100k`(f3) / `100k - 150k`(f4) / `150k - 300k`(f5) / `Acima 300k`(f6).
- **A faixa NÃO vem no evento de webhook** (`lead.tag_added` não diz qual tag; `/leads/search` não traz tags). Vem via **`GET /deals/search?lead_id={id}` → `deals[].tags[].name`**. O webhook (`faixaDoLead`/`obterFaixa`) consulta isso e cacheia `banda:{lead_id}`.
- **Modelo "resolve na leitura" + timing-proof (CONFIRMADO FUNCIONANDO):** conta NEGOCIAÇÕES (deal.id), não a pessoa. Webhook guarda só QUEM passou em cada etapa: `fxs:l:{mes}` `fxs:sql:{mes}` `fxs:r:{mes}` `fxs:d:{mes}` (SETs de **deal.id**) + `fxs:v:{mes}` (HASH deal.id→valor) + `dl:{deal.id}`=lead_id (mapa) + `banda:{deal.id}`=faixa. `porFaixaDoMes` agrupa pela `banda:{deal.id}` ATUAL; e para negociações ainda SEM faixa, **resolve ao vivo** na API (`faixaViaAPI` via `dl`→lead_id) e cacheia — isso resolve o TIMING (no `deal.created` a tag ainda não está na negociação; o Facebook a adiciona depois). Só calculado sob demanda (`?faixasMes=`).
- **Captura:** `marcarFaixaDeal(deal)` guarda `dl` e seta `banda` de TODAS as negociações do lead (recupera antigas quando o lead avança). `ressincronizarFaixa` (em `lead.tag_added`/`removed`) reconsulta e atualiza. Como agrupa na leitura, trocar a tag corrige tudo (contagens E faturamento).
- **RESSALVA:** negociações capturadas ANTES de existir o mapa `dl` ficam órfãs (não classificam até o lead ter atividade). Foi só um punhado de teste; toda negociação nova classifica sozinha.
- **UI:** a faixa é um **FILTRO do funil de Marketing** (dropdown `#mktFaixa`: Todas + 6 faixas). O funil tem 5 etapas: **Leads → MQL → SQL → Reuniões → Vendas**. NÃO é um painel separado.
- FORWARD-ONLY: só coleta a partir de 22/07/2026 (sem backfill — API não lista em massa, testado exaustivamente).

## Estado atual (tudo FEITO e no ar, exceto onde indicado)
- ✅ Comercial + Marketing num link, dropdown, login, Facebook ao vivo.
- ✅ Custos nos KPIs do comercial (CPL, custo/op, custo/reunião, CAC) = investido FB / etapa, mesmo período.
- ✅ Registro por dia (a partir de 22/07); filtro Personalizado do comercial usa dia p/ datas recentes, mês p/ histórico.
- ✅ Ranking do marketing por nível (campanha/conjunto/anúncio) com subtítulo do pai.
- ⚠️ **Funil de marketing com filtro de faixa + Reuniões/Vendas (Ideia 2 redesenhada):** COMMITADO, **falta push + teste ao vivo** (último commit). Painel "Faixas" separado foi removido.

## Cuidados / aprendizados
- CRM guarda por mês (dia só a partir de 22/07); LeadForge não deixa backfill.
- Faixa mora na tag da NEGOCIAÇÃO, obtida via `/deals/search?lead_id=`.
- Áudio (sino de venda) precisa de 1 gesto na TV (overlay "Ativar som").
- Nunca colar segredos no chat.
- Depois de mudar o JS, recarregar a aba (cache).
- Ícones: nada de emoji (em navegador de TV muda de cara ou vira quadrado). Há uma biblioteca de ícones de traço no topo do `<body>` (`<symbol id="i-nome">`); no HTML usar `<svg class="ic"><use href="#i-nome"/></svg>` e no JS `IC('nome')`.
- Toda resposta de `/api/*` com `s-maxage` leva também `Vary: Cookie`. Sem isso o cache da Vercel devolve a resposta guardada a quem não fez login (aconteceu com `/api/sdr` e `/api/clientes`). Ao criar rota nova com cache, repetir. Conferir com `curl -i` sem cookie: tem que dar 401.
- Celebração de venda ("Venda fechada", `#vendaFx` + `dispararCelebracao(info)`): dura 6,6 s e cobre qualquer tela. Só usa `transform` e `opacity` (CSS e `element.animate`), sem canvas, blur ou sombra animada: o confete antigo em canvas travava na TV. Os números do painel só são trocados quando a cena termina. Para ver sem fechar venda: dois cliques no cartão "Vendas Fechadas" ou abrir com `?teste=venda`.
- Celular: o painel é feito para TV (tudo em `vh`, sem rolagem). O layout de telefone mora em três blocos `@media` no FIM do `<style>` e não muda nada na TV: entra com largura até 900px (telefone e tablet em pé) ou telefone deitado (altura até 500px e largura até 960px). Ali a página rola, tudo fica em uma coluna e as linhas das tabelas viram cartões, com o nome da coluna vindo de `::before` por `nth-child` (sem mexer no HTML). Se mudar a ORDEM das colunas de `.mkt-rrow`, `.sd-row` ou `.if-row`, ajustar esses rótulos. Estilo novo de TV vai fora desses blocos; depois de mexer, conferir em 375px e em 1920x1080 (na TV a página não pode rolar).
- Gráfico Vendas por Mês (`desenharBarras`): só a consultoria vira barra, na escala dela. O Gerente é outro produto e outro tamanho de venda (35 inscrições em um mês achatavam as barras da consultoria), então aparece como etiqueta azul embaixo do mês. Embaixo de cada mês vai o faturamento da consultoria (`porMes[i].valorVendas`) e a linha tracejada é a média dos meses mostrados. Janela de 6 meses mantida. As barras sobem só quando os números mudam. Ele é desenhado no tamanho real da caixa: com a tela Comercial escondida não desenha, e um `ResizeObserver` redesenha quando a caixa aparece ou muda de tamanho (antes, quem trocava de tela via o gráfico encolhido no meio do cartão até a atualização seguinte). Tudo que é número leva a classe `bar-val`, que o botão do olho esconde.
- Marketing, troca de período: cada troca dispara várias consultas que voltam fora de ordem (a do Facebook por anúncio às vezes leva 8 s). Regras no código: `mktSeq` e `rankSeq` descartam resposta de período ou nível que já foi trocado; o investimento do ranking é pintado assim que o Facebook responde e as colunas do CRM entram depois (reticências enquanto isso); com `carregarMarketing(true)` os números antigos ficam apagados (`.mkt-car` na tela, `.carregando` no ranking) até o período novo chegar. `porAnuncioDoPeriodo` e `mapaAnuncios` guardam a PROMESSA por período, para não pedir duas vezes. `/api/facebook?campos=ids` devolve só ids e gasto (mapa anúncio → conjunto → campanha); se não vier, o painel cai na consulta completa.
- Ranking do Marketing: o CRM só grava o anúncio de cada lead desde 22/07/2026. Em período sem esse rastreio (leads do CRM abaixo de 20% dos do Facebook) a coluna Leads mostra os leads do Facebook, agendamentos e vendas viram traço e aparece um aviso. Com rastreio, a ordem é vendas, depois agendamentos, depois leads do CRM (antes era pelos leads do Facebook, e só os 8 primeiros aparecem).
- Ranking do Marketing, quem entra: além de quem gastou no período, entra campanha, conjunto ou anúncio que gerou lead, agendamento ou venda no período sem ter gasto nele (lead antigo que fechou agora), com "sem gasto" na coluna Investido. Para dar nome a esses, `mapaAnuncios` pede os anúncios dos ÚLTIMOS 12 MESES (`campos=ids`, que devolve ids, nomes e gasto), e não só os do período. Anúncio que o mapa não conhece (outra conta, campanha sem [PLL]) soma na linha "Outros anúncios".
- Ranking do Marketing, quantas linhas: cabem 8 (7 quando há o aviso de período sem rastreio). Passou disso, a última linha vira "Mais N campanhas/conjuntos/anúncios" com a soma do que ficou de fora, para a coluna Investido fechar com o indicador do topo (maio/2026 teve 17 campanhas e só 7 apareciam).
- Investido do Marketing: soma só campanhas com [PLL] no nome, da conta FB_AD_ACCOUNT. Campanhas [SS] e [FG] da mesma conta ficam de fora de propósito; por isso o valor é menor que o total da conta no Gerenciador em vários meses. Conferido com o Meta em 27/12/2026, de maio a dezembro.
- Tela do iFood: se o Toqan parar de enviar, aparece o aviso "sem atualização há N dias" ao lado do título (passa de 36 h). O histórico de envios fica em `/api/ifood` (`envios`).

**Próximo passo / o que eu quero:** [ESCREVA AQUI].
