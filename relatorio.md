---
layout: default
title: ObservaUPA — Relatório técnico
---

# ObservaUPA — Gestão à Vista oficial, RBAC e pacote de atualização

## Resumo

Esta versão reconstrói o módulo **Gestão à Vista** para reproduzir o quadro oficial da **UPA Modelo (Rede Pública)**, consolida a identidade visual clínica em tema claro, usa cores vivas e sólidas em risco/status/alertas e nos 8 KPIs do Painel de Observação, corrige o acesso do perfil **GESTOR** às áreas de operação/dados e entrega persistência mensal dos indicadores lançados manualmente. Nesta rodada, `Risco` foi substituído por **Perfil** (`UTI`/`ENFERMARIA`) na tabela e no filtro de Pacientes, com legenda no rodapé do card, e os cabeçalhos **ADULTO**/**PEDIÁTRICO** da Gestão à Vista passaram a ser simétricos em duas linhas. Todas as exportações em PDF, a impressão do navegador e as planilhas `.xlsx` agora seguem um mesmo padrão institucional (cabeçalho Rede Pública · ObservaUPA, marca d'água diagonal, metadados de autenticidade e rodapé de auditoria), gerado apenas com a biblioteca padrão do Python.

Nesta rodada foi acrescentado o módulo **Inteligência Clínica (BI)**, com filtros globais reativos, cinco KPIs com comparativo de período e quatro painéis analíticos. Todos os cálculos vêm exclusivamente das tabelas reais (`censo_atendimentos`, `censo_hospitais`, `censo_diagnosticos`, `obs_pacientes`, `obs_leitos`); nenhuma base paralela é criada e divisões por zero retornam `0`, nunca `NaN`. A evolução mais recente acrescenta **cross-filter** com pílulas removíveis, **drill-down** de pacientes em drawer rolável, **Insights Automáticos** e exportação executiva em **PDF A4** e **XLSX de duas abas** — sempre com os mesmos filtros da tela e sem tocar nos módulos já existentes.

Nesta rodada foi entregue o módulo **Integração com Prontuário**: API REST versionada (`/api/v1/integracao/...`) protegida por `X-API-Key`/`Bearer`, aceitação de **FHIR R4** e **HL7 v2 ADT (A01/A02/A03)**, motor **De-Para** com perfis de conexão e traduções, webhooks assinados com **HMAC SHA-256**, conectores **REST Pull**, importação `.xlsx`/`.csv`/`.json`, documentação interativa com botão **Testar Conexão / Simular Recebimento** e tela em quatro abas com logs, filtros, payload e reprocessamento. Tudo permanece **stdlib-only** e isolado por unidade.

Nesta rodada também foi entregue a camada **Operacional**: **Linha do Tempo da Regulação/Acionamento SAMU** com marcos cronológicos, esperas intermediárias e sincronização da saída com o Censo; **Cronômetro de Protocolos Gerenciados** para SEPSE, DOR TORÁCICA/IAM e AVC na janela, com checklist carimbado e contagem regressiva em tempo real; e **Fila de Pendências de Qualidade de Cadastro**, com badge vermelho no Censo/Gestão e botão **Corrigir Agora** que abre o campo faltante. A Gestão à Vista passou a usar os marcos reais para USB/USA e a contagem mensal de protocolos, e o BI passou a enriquecer o ranking de gargalos com a espera média regulada. As tabelas são próprias (`operacional_*`), criadas com `CREATE TABLE IF NOT EXISTS`; nenhuma coluna clínica existente foi migrada e nenhum dado foi apagado.

Nesta rodada o cabeçalho das telas foi unificado no componente **`pageHeader(title, subtitle, actions, options)`** (`static/js/app.js`). Censo Hospitalar, Gestão à Vista, Pacientes em Observação, Inteligência Clínica (BI) e Integração com Prontuário passaram a usar a mesma estrutura (`ph-*`, com aliases legados para não quebrar handlers): ícone quadrado **44 × 44 px** em `#10B981` com SVG branco, título **24 px/bold** em uma linha, subtítulo **14 px** também em uma linha e ações alinhadas à direita em **36 px de altura**. A camada final `static/css/page-header.css` é carregada depois de `pro.css`, `bi.css`, `integracao.css` e `operacional.css`, dentro de `@media screen`, sem alterar dados, permissões ou comportamento dos botões.

O pacote contém **somente arquivos de código** (`static/` e módulos Python). **Não contém** `data/`, `ssl/`, `data/gestao_ti.db`, `.db`, `.pem`, `.key`, `.pyc`, `__pycache__` nem chaves TLS.

---

## Arquivos incluídos

| Arquivo | Finalidade |
|---|---|
| `static/css/pro.css` | Camada final de tema claro, grid 2/3/3, cards, barras, tipografia `tabular-nums`, Modo TV, modal de lançamento e impressão (A4 paisagem apenas quando necessário), cores dos badges `UTI`/`ENFERMARIA`, legenda do rodapé e simetria dos cabeçalhos ADULTO/PEDIÁTRICO. |
| `static/index.html` | Sidebar/topbar sem duplicidade; **Histórico de Importações** e **Integração com Prontuário** para o GESTOR; DOM do cabeçalho, da marca d'água e do rodapé de impressão; carrega `page-header.css` como última camada visual. |
| `static/login.html` | Login com `autocomplete="off"`, ícone deslocado (`padding-left: 38px`) e sem popover de credenciais. |
| `static/js/app.js` | Ícones SVG, permissões de view, aviso centralizado de permissão e rotina `imprimir(opcoes)` com metadados de autenticidade e orientação dinâmica; preserva o `·` da legenda ao aplicar ícones. |
| `static/js/obs.js` | Pacientes com coluna/filtro `Perfil`, badges e legenda; Gestão à Vista com 8 indicadores em 3 faixas, cabeçalhos ADULTO/PEDIÁTRICO em duas linhas, seletor Mês/Ano, modal de 4 abas, Modo TV, atualização a cada 60 s e botões **Imprimir Quadro (A4) / Exportar PDF / Exportar XLSX**; `obsRenderSeq`/`obsSetContent(html, view)` impedem que uma renderização assíncrona antiga sobrescreva a tela atual. |
| `static/js/censo.js` | Censo Hospitalar com 5 KPIs, filtros escuros, tabela, ações em linha e importação/exportação; hosts da regulação/protocolos no modal e na tabela, badge de pendências, preview do stepper e guard contra renderização assíncrona obsoleta. |
| `static/js/bi.js` | Inteligência Clínica: ponte isolada de rota, filtros reativos, KPIs, gráficos em SVG/CSS, pílulas de cross-filter, drawer de pacientes, insights e botões de exportação. |
| `static/css/bi.css` | Camada visual do BI carregada por último: tema claro `#FFFFFF`/`#F4F8F7`, acento `#10B981`, cards/painéis/heatmap, card de insights, pílulas, botões e drawer `max-height:90vh; overflow-y:auto`. |
| `static/css/integracao.css` | Tema claro clínico escopado da Integração com Prontuário: fundo `#F4F8F7`, superfícies `#FFFFFF`, acento `#10B981`; reforça `.nav-item[hidden]` para o RBAC do menu. |
| `static/css/operacional.css` | Camada visual clínica do Operacional: stepper verde/âmbar, badges sólidos, modais com `max-height: 90vh; overflow-y: auto`, checklist, cronômetros, fila de pendências e animações discretas. |
| `static/css/page-header.css` | Camada final do PageHeader: ícone 44 px `#10B981`, título 24 px `nowrap`, subtítulo 14 px, ações em 36 px, seletor de competência com calendário interno, pílula branca sobre `rgba(153,27,27,.6)` no contador de pendências e densidade responsiva em 1600/1180/700 px. |
| `static/js/login.js` | Identidade/slogan do login. |
| `static/js/integracao.js` | Tela da Integração em 4 abas, documentação interativa, exemplos copiáveis, simulador, formulários de chaves/perfis/traduções/webhooks/conectores, filtros de log, payload e reprocessamento. |
| `static/js/operacional.js` | Renderiza o stepper da regulação, badges por linha e no topo, cronômetros em tempo real (verde/azul/âmbar/vermelho), checklist de protocolos, fila de pendências, "Corrigir Agora" e integração com os modais do Censo/Observação; reaplica badges em telas assíncronas. |
| `app.py` | Rotas `GET/POST /api/gestao`, exportações `/api/pdf/gestao` e `/api/xlsx/gestao`, filtro `Perfil` em Pacientes, `PDF_COLS` com `Perfil`, autenticidade de relatórios, registro da permissão `gerenciar_gestao`, auditoria, rotas do BI (`/api/bi/resumo`, `/api/bi/pacientes`, `/api/pdf/bi`, `/api/xlsx/bi`), rotas `/api/v1/integracao/...` e `/api/integracao/config/...`, despacho e auditoria de `/api/operacional/config|painel|pendencias|tempos|regulacao|protocolo`. |
| `db.py` | Inicialização do schema de gestão e backfill aditivo das permissões `gerenciar_gestao`, `ver_bi` e `integrar_prontuario`; registra `integracao.aplicar_schema(conn)` e `operacional.aplicar_schema(conn)`. |
| `integracao.py` | Núcleo de interoperabilidade: `int_*`, chaves `oui_` com hash SHA-256, De-Para, FHIR R4, HL7 ADT A01/A02/A03, idempotência, censo/indicadores, webhooks HMAC, importação, Pull e agendador. |
| `operacional.py` | Núcleo stdlib-only do Operacional: schema `operacional_*`, normalização e validação cronológica dos marcos de regulação, stepper/esperas derivadas, sincronização de `data_saida`, cronômetros/checklist dos 3 protocolos gerenciados, justificativa de estouro, contagem mensal, fila de pendências reais e helpers para Gestão/BI. |
| `censo.py` | Espelhamento assistencial usado pelas rotas de integração e pela consolidação de indicadores; sincroniza `data_saida` com a regulação e expõe normalizadores de data/hora reutilizados pelo Operacional. |
| `observacao.py` | Reaproveitamento de `upsert_paciente_api()` com unidade isolada por credencial/mapeamento. |
| `security.py`, `emailer.py`, `backup.py` | Dependências do `app.py` incluídas para que o pacote seja auto-contido. |
| `bi.py` | Agregação stdlib-only das tabelas reais: período/filtros (incluindo dia/turno/hospital por rótulo), base compartilhada `carregar_registros()`, KPIs com comparativo, insights automáticos, série temporal, gargalos enriquecidos com espera média real da regulação (`fonte_espera = "regulacao"`), Curva ABC, mapa de calor, drill-down de pacientes e backfill de `ver_bi`. |
| `gestao.py` | Schema, validação, consolidação mensal e persistência do lançamento manual; usa marcos reais de USB/USA e a contagem automática de protocolos, respeitando a sobrescrita manual. |
| `observacao.py` | Persistência do `perfil` assistencial em `obs_pacientes`: migração com backfill, domínio fechado `UTI`/`ENFERMARIA`, índice, seed e coluna no modelo de importação. |
| `pdf.py` | Gerador PDF stdlib-only: identidade institucional, marca d'água, paginação, Resumo Executivo, grade da Gestão e relatório executivo do BI com opacidade 0,07 e composição sem sobreposição (`tabela(..., y=...)`). |
| `xlsx.py` | Gerador OOXML stdlib-only: duas abas do Censo, fórmulas dinâmicas, cabeçalho/rodapé, filtros, painéis congelados, formatação condicional e cubo do BI (`Resumo_BI` + `Base_Analitica`) com `COUNTIFS`/`AVERAGEIFS`/`IFERROR`. |

`aplicar.sh` faz backup dos arquivos substituídos em `${TMPDIR:-/tmp}` antes de copiá-los e reinicia o Compose quando disponível.

---

## Gestão à Vista — quadro oficial

### Barra superior
- Badge **REDE PÚBLICA · UPA MODELO**, título **Gestão à Vista** e resumo `Competência: MÊS/ANO · Total de Atendimentos: N`.
- Seletor **Mês/Ano** em tema escuro (`#0F1E24`).
- Botões **+ Lançar / Editar Indicadores** (GESTOR), **Imprimir Quadro (A4)**, **Exportar PDF**, **Exportar XLSX**, **Atualizar** e **Modo TV**.

### Faixa 1 — `grid-template-columns: 1.1fr 1fr`
1. **Perfil de Atendimento por Classificação de Risco** — totais de classificados, ADULTO e PEDIÁTRICO; barras verde `#16A34A`, amarelo `#FACC15`, vermelho `#DC2626`, azul `#2563EB` e eletivo `#94A3B8`, com quantidade e percentual ao lado.
2. **Perfil Epidemiológico & Clínico** — duas colunas com listas ranqueadas, barra fina e percentual à direita.

### Faixa 2 — `repeat(3, 1fr)`
3. **Protocolos Clínicos e Procedimentos** — listas compactas com alinhamento numérico.
4. **Farmácia Clínica** — evolução dos últimos 3 meses para intervenções aceitas e conciliação medicamentosa.
5. **Taxa de Saída da Observação** — desfechos `ALTA MÉDICA`, `TRANSFERIDO`, `VAGA ZERO`, `ÓBITO` e `EVASÃO / ALTA A PEDIDO`, ordenados do maior para o menor, com badge do total de observação.

### Faixa 3 — `repeat(3, 1fr)`
6. **Tempo Médio de Transferência** — USB e USA em `tabular-nums`, meta `03:00:00`, selo verde/vermelho e badge de transferências.
7. **Taxa de Mortalidade** — grid 2×2 com institucional `<24h`/`>24h` e observação `<24h`/`>24h`, sempre com percentual grande e legenda `N óbitos / total`.
8. **Pesquisa de Satisfação** — badge de volume, índice geral em `#4FD1A5`, barra larga e detalhamento Ótimo/Bom/Regular/Ruim.

### Regras de dados
- Saídas, óbitos em observação e tempo médio de transferência são derivados do **Censo Hospitalar** da competência selecionada (coluna `Destino` e datas de entrada/saída).
- Classificação, perfis, protocolos, procedimentos, farmácia, satisfação e mortalidade institucional são persistidos por competência via `POST /api/gestao`.
- Campos de sobrescrita em branco mantêm o cálculo automático; nunca aparecem `NaN`, `—` vazio nem alerta falso de desconexão.
- Competência sem dados exibe `0` / `0,00%` e o atalho **Preencher indicadores deste mês**.

### Modal de lançamento
**Editar Indicadores do Mês**, com quatro abas:
1. Classificação & Perfis
2. Protocolos & Procedimentos
3. Farmácia & Satisfação
4. Transferência & Mortalidade

O salvamento valida e higieniza todos os números, grava auditoria e recalcula totais e percentuais.

### Modo TV e impressão
- Oculta sidebar e topbar, usa a tela cheia, aumenta a tipografia e atualiza os dados a cada **60 segundos** (`Esc` sai do modo).
- **Imprimir Quadro (A4)** usa CSS `@media print` com `@page` A4 paisagem injetado apenas para a Gestão, sem controles, com os 8 cards em `4 × 2` em uma única folha e quebras evitadas dentro dos cards. **Exportar PDF/XLSX** gera o mesmo quadro pelo backend.

---

## RBAC

- `db.UPA_PERMISSOES_GESTOR` e os perfis iniciais agora incluem `gerenciar_gestao`.
- `gestao.garantir_dados()` faz **backfill** da permissão para usuários `gestor`/`admin` já existentes, sem apagar ou substituir outras permissões.
- `avisarSemPermissao()` continua centralizando o aviso; o GESTOR não cai mais no guard nas rotas de operação, importação/histórico e integração.
- Verificado no navegador com `gestor/gestor123`: `#obs_pacientes`, `#obs_importar`, `#obs_importacoes`, `#obs_integracao` e `#censo` abriram sem toast de permissão.

---

## Validação

### Sintaxe
- `python3 -m py_compile`: `app.py`, `bi.py`, `db.py`, `gestao.py`, `observacao.py`, `pdf.py`, `xlsx.py` — OK.
- `node --check` (Node v22.12.0): `app.js`, `bi.js`, `censo.js`, `login.js`, `obs.js` — OK.
- `node --check` e `python3 -m py_compile` dos validadores incluídos em `evidencias/` — OK.

### Navegador (Playwright, `https://localhost:8444`, GESTOR)
Relatório completo: `evidencias/validate-gestao-report.json`.

- **8 cards** presentes nas faixas `2 + 3 + 3`.
- Em **1920×1080**, altura total do documento **1080 px** — todos os painéis visíveis sem rolagem e sem `overflow` nos números/rótulos.
- Em **1100×800**, faixas com 2 colunas; em **390×844**, 1 coluna; `scrollWidth = viewport` em ambos.
- Modal com **4 abas** e **69 campos**; salvar atualizou `Intervenções Farmacêuticas` de `95,0%` para `96,5%` e exibiu confirmação.
- Competência `OUTUBRO/2026` sem dados: `0`, `0,00%`, aviso e atalho de preenchimento.
- `NaN`: **0**; `—` vazio: **0**; toast de permissão: **0**; `pageerror`: **0**; `console.error`: **0**.
- Modo TV: `body.pro-tv gq-tv`, sidebar/topbar `display:none`, timer ativo, 8 painéis, título em 30 px.
- PDF A4 paisagem gerado em `evidencias/screenshots/gestao-quadro.pdf`.
- Validação anterior de login, topbar, sidebar, Censo e tabela: `evidencias/validate-fixes-report.json`.

### Evidências
`evidencias/screenshots/` contém `gestao-1920-oficial.png`, `gestao-modal-1920.png`, `gestao-1920-vazio.png`, `gestao-tv-1920.png`, `gestao-print-1920.png`, `gestao-1100.png`, `gestao-390.png` e `gestao-quadro.pdf`.

As capturas foram geradas automaticamente; a conferência visual final é do usuário.

---

## Ambiente de teste

- Cópia isolada em `/tmp/observaupa-teste`; banco original em `/opt/observacao-upa/data/` **não foi alterado**.
- Servidor de teste `python3 app.py 8100` → HTTP `8100` e HTTPS `8444`; `/health` respondeu `200`.
- Credenciais usadas apenas na cópia: `admin/admin123` e `gestor/gestor123`.
- Os valores de exemplo do quadro oficial (14.223 atendimentos, 11.499/2.724 classificados, 75 transferências, 02:56:32 USB, 02:57:14 USA, 1.441 pesquisas, 98,4%) foram **lançados no banco da cópia** para validar a renderização; em produção os indicadores automáticos vêm do Censo e os demais devem ser lançados pelo gestor.

---

## Aplicação

```bash
./aplicar.sh /caminho/do/projeto
```

O script atualiza `static/` e todos os módulos Python necessários (`app.py`, `backup.py`, `bi.py`, `censo.py`, `db.py`, `emailer.py`, `gestao.py`, `integracao.py`, `observacao.py`, `pdf.py`, `security.py`, `xlsx.py`), mantém backup fora do projeto e reinicia o servidor/Compose. Na inicialização, `observacao.py` acrescenta a coluna `perfil` em `obs_pacientes` se ela não existir e faz backfill a partir de setor/unidade/leito; `gestao.py` cria `gestao_indicadores` com `CREATE TABLE IF NOT EXISTS` e concede `gerenciar_gestao` ao GESTOR; `integracao.py` cria as tabelas `int_*` com `CREATE TABLE IF NOT EXISTS`, concede `integrar_prontuario` a ADMIN/GESTOR e inicia o agendador — nenhum dado clínico é apagado ou sobrescrito.

---

## Nginx Proxy Manager (implantado neste ambiente)

Foi criado o **Proxy Host #2** no NPM existente, sem alterar o host #1 (`gestao.local`):

| Item | Valor |
|---|---|
| Domínio | `observaupa.gestao.local` |
| Destino | `http://172.17.0.1:8100` |
| SSL | Forçado, certificado autoassinado válido até 22/11/2036 |
| Config avançada | `X-Forwarded-Host`, `X-Forwarded-Proto`, `X-Forwarded-For`, `X-Real-IP` |
| Host #1 (intacto) | `gestao.local`, `192.0.2.10`, `192.0.2.10.sslip.io` → `http://172.17.0.1:8000` (Gestão TI) |

O `app.py` agora reconhece `X-Forwarded-Proto: https` e `X-Forwarded-Scheme: https`, evitando loop de redirecionamento quando o NPM termina o TLS (o NPM não envia `X-Forwarded-Host` por padrão).

Validação pelo domínio `https://observaupa.gestao.local` (com resolução local para `127.0.0.1`): **todas as verificações passaram**, com `pageerror`/`console.error` = 0. O Gestão TI continuou respondendo normalmente em `https://gestao.local`.

**Atenção:** o destino `172.17.0.1:8100` é a cópia isolada de teste (`/tmp/observaupa-teste`), com dados de exemplo e senhas padrão. Para uso definitivo, o proxy deve apontar para um serviço persistente do ObservaUPA com o banco de produção — o banco original não foi tocado nesta entrega.

Para acessar por nome neste servidor, adicione no DNS (ou no `/etc/hosts` de cada máquina):

```
<IP-DO-SERVIDOR>  observaupa.gestao.local
```

---

## Ajuste final de layout — Gestão à Vista (sem cortes)

### Modo TV

- `.gq-wrap`: `height: 100vh`, `display: flex`, `flex-direction: column`, `overflow: hidden`, `padding: 12px 16px`.
- Cabeçalho compacto de **52 px** com `REDE PÚBLICA · UPA MODELO`, `Gestão à Vista`, competência, total de atendimentos e **Sair do Modo TV (Esc)**. Quando a competência está vazia, aparece um selo discreto `SEM LANÇAMENTO` no próprio cabeçalho.
- Os 8 painéis agora são filhos diretos de `.gq-grid` (`display: contents` nas faixas), organizados em **`repeat(4, 1fr) × repeat(2, 1fr)`**, `gap: 12px`, `min-height: 0`:
  - linha 1: `01 Classificação de Risco`, `02 Perfis`, `03 Protocolos & Procedimentos`, `04 Farmácia Clínica`;
  - linha 2: `05 Taxa de Saída`, `06 Tempo Médio USB/USA`, `07 Mortalidade 2x2`, `08 Pesquisa de Satisfação`.
- Nomes e barras dos perfis/risco usam duas linhas curtas, mantendo números e percentuais inteiros dentro do card. Os dois gráficos da Farmácia ficam empilhados e visíveis.
- Regras extras para TVs `720p/768p` compactam espaçamentos **sem remover nenhum dado**.

### Modo normal

- `#content` com `overflow-y: auto` quando o módulo Gestão à Vista está aberto.
- Cards **03 (Protocolos & Procedimentos)** e **04 (Farmácia Clínica)** com `height: auto` e `overflow: visible`: 3 protocolos, 6 procedimentos e os 2 gráficos completos.
- A antiga regra que forçava alturas/fontes reduzidas em 1920×1080 foi removida; não há mais Corte por altura fixa.

### Evidências

Script: `evidencias/validate-layout.js`. Relatório: `evidencias/validate-layout-report.json`. Capturas: `evidencias/screenshots/layout-*.png` e `gestao-quadro.pdf`.

Resultado em 1920×1080:`.gq-wrap` 1080 px, cabeçalho 52 px, grid 4×2, linhas `[1,2,3,4]` e `[5,6,7,8]`, **0 cards cortados**, **0 cards fora da tela**, `scrollHeight === innerHeight`, `NaN = 0`, `— = 0`, `pageerror = 0`, `console.error = 0`. Modo normal: `overflowY = auto`, card 03 com 3/6 itens e card 04 com 2 gráficos (3 colunas cada), `0 cards cortados`. Também validado sem cortes em 1600×900, 1440×900, 1366×768 e 1280×720.

---

## Correção da tabela "Registros de observação" e do rodapé da sidebar

- `obsTable()` agora aceita larguras mínimas por coluna, gera `<colgroup>` e aplica `min-width` na tabela; o wrapper continua com `overflow-x: auto`.
- Na tela **Pacientes**, as 9 colunas passaram a ter espaços próprios: `Paciente` com `padding-right: 16px`, `Origem` com `min-width: 125px` e `white-space: nowrap` (`Emergência` não quebra), `Alerta` com largura reservada para o badge inteiro e `Ações` com botões compactos. `Evoluções (n)` e o botão `+` formam um único grupo compacto ao lado de `Registrar saída`.
- Cabeçalhos e células usam o mesmo padding (inclusive alinhamento à direita em `Ações`), eliminando desalinhamento entre `<thead>` e `<tbody>`.
- Seed de demonstração corrigido em `observacao.py`: `PACIENTE DEMO 07` (41 anos) agora usa `Observação Adulto · UPA-MOD-OA02`. Também foram alinhados os demais registros adultos (`DEMO 08` e `DEMO 11`), mantendo leitos pediátricos apenas para pacientes pediátricos.
- Rodapé da sidebar: `padding: 12px 16px 20px`, texto do perfil sem `ellipsis`/`overflow: hidden`, para o subtítulo `Gestor · Observação Adulto` aparecer completo acima da base da tela.

Evidências: `evidencias/validate-pacientes.js`, `evidencias/validate-pacientes-report.json` e capturas `pacientes-*-layout.png`.

Validação em 1920×1080, 1440×900, 1366×768 e 1100×800: cabeçalhos alinhados com as células, **0 sobreposições entre colunas**, `Emergência` em uma linha, badge `Acima de 24h` completo, ações sem invadir `Alerta`, `DEMO 07` em `Observação Adulto · UPA-MOD-OA02`, rodapé sem corte, `pageerror`/`console.error` = 0.

---

## Migração para tema claro clínico (Clean White + Verde-Esmeralda)

A paleta global foi migrada de escura para clara **sem alterar estrutura, permissões, larguras mínimas, alinhamentos, padding de ícones nem a rolagem dos painéis**:

- `style.css`, `obs.css`, `censo.css` e `theme-dark.css`: variáveis e cores fixas convertidas para branco-gelo `#F4F8F7`, superfícies `#FFFFFF`, bordas `#DCE7E4`/`#E2E8F0`, texto `#0F172A`, subtítulos `#475569`/`#64748B` e acento `#10B981` (hover `#059669`).
- `pro.css`: continuou como camada final, com um bloco `@media screen` no fim do arquivo aplicando os contrastes finais de sidebar, topbar, cards, botões, inputs, cabeçalhos, badges, Censo, Pacientes e Gestão à Vista. A camada de impressão foi reescrita no padrão institucional descrito abaixo.
- `login.css`: fundo `#F0F6F5`, card branco com borda `#DCE7E4`, selo `ACESSO SEGURO` em `#E6F7F2`/`#0F766E`, botão `Entrar no sistema` em `#10B981` com texto branco. O `padding-left` dos inputs com ícone foi preservado (38 px no resultado efetivo, valor original).
- Sidebar branca com item ativo `#E6F7F2`, texto `#0F766E` e borda esquerda `3px solid #10B981`; topbar branca com data `#475569` e avatar `#10B981`/branco.
- `<thead>` em `#F8FAFC`, borda `#E2E8F0`, texto `#475569` em negrito.
- Badges de permanência/risco: a paleta pastel inicial (`#DCFCE7`, `#DBEAFE`, `#FEF3C7`, `#FEE2E2`) foi **substituída** pelas cores vivas e sólidas descritas na seção final deste relatório.
- Modais com `max-height: 90vh` e `overflow-y: auto`, corpo com rolagem interna preservada.
- Gestão à Vista normal e TV: cards brancos, borda `#DCE7E4`, títulos `#0F172A`, verde `#10B981` e azul clínico `#0284C7` nos gráficos; grid TV 4×2 sem cortes.

Evidências: `evidencias/validate-tema-claro.js`, `validate-tema-claro-report.json`, `validate-badges.js` e capturas `tema-claro-*.png`.

Validação: **0 violações de cor** nos pontos verificados (login, sidebar, topbar, cards, inputs/foco/placeholder, thead, badges, Censo, Pacientes, Gestão normal/TV), **0 erros de console**, grid TV `4×2` com **0 cards cortados**, modal `972px` (`90vh` em 1080p) com `overflow-y: auto`. Os validadores `validate-layout.js`, `validate-pacientes.js`, `validate-npm.js` e `validate-cores-vivas.js` também passaram após a migração.

O pacote passou a incluir todas as folhas de estilo alteradas; `aplicar.sh` atualiza `css/style.css`, `css/obs.css`, `css/censo.css`, `css/theme-dark.css`, `css/login.css` e `css/pro.css`.

---

## Cores vivas e sólidas — Manchester, status, permanência e alertas

Todos os badges, selos, tags de status e alertas passaram a usar **fundo sólido vibrante**, sem transparência, degradê ou tons pastel. O override final fica no bloco `@media screen` ao final de `static/css/pro.css`, depois do `@media print`; a impressão também preserva essas cores com `print-color-adjust: exact`. Nenhuma largura mínima, alinhamento, padding de input, permissão ou altura de modal foi alterado.

### Classificação de Risco (Manchester)

| Classificação | Fundo | Texto | Borda |
|---|---|---|---|
| Vermelho (Emergência) | `#DC2626` | `#FFFFFF` | `#DC2626` |
| Laranja (Muito Urgente) | `#F97316` | `#FFFFFF` | `#F97316` |
| Amarelo (Urgente) | `#FACC15` | `#1E293B` | `#FACC15` |
| Verde (Pouco Urgente) | `#16A34A` | `#FFFFFF` | `#16A34A` |
| Azul (Não Urgente) | `#2563EB` | `#FFFFFF` | `#2563EB` |
| Branco/Eletivo | `#F1F5F9` | `#334155` | `1px solid #94A3B8` |

Todos com `font-weight: 700`. `eletivo` foi incluído em `OBS_RISCO_LABELS`, em `observacao.CLASSIFICACOES_RISCO` e no seletor de classificação; `laranja` já existia e agora tem cor distinta do amarelo.

### Status, permanência e alertas

| Situação | Fundo | Texto |
|---|---|---|
| `Acima de 24h`, `> 48 HS`, alertas críticos | `#EF4444` | `#FFFFFF` |
| `Reavaliação pendente`, `Próximo de 24h`, `24HS A 48HS`, `Em atendimento`, `Sem avaliação` | `#F59E0B` | `#1E293B` |
| `Em observação`, `< 06HS`, `Dentro do esperado`, `Ativo`, `Livre` | `#10B981` | `#FFFFFF` |
| `< 24 HS`, `Finalizado` | `#0284C7` | `#FFFFFF` |

Destinos do Censo, badges genéricos `.badge-*` e tags `.sla-tag*` seguiram a mesma regra (vermelho crítico, âmbar de atenção, verde de ativo/normal, azul de concluído e cinza-sólido para neutro/óbito). Nenhum badge usa `background-image` ou `rgba()` pastel.

### Cabeçalho "Permanência"

`obsTable()` passou a marcar automaticamente as colunas com rótulo `Permanência` com a classe `obs-th-permanencia`; o cabeçalho equivalente do Censo (`Tempo de Permanência`) recebeu a mesma classe. `pro.css` aplica `white-space: nowrap !important` e `overflow-wrap: normal !important`. Validação por `Range.getClientRects()`: **1 linha** em Pacientes e Censo; em Pacientes o resultado também foi conferido em **1920, 1440, 1366, 1100 e 390 px**, sempre com `white-space: nowrap` e uma linha, sem alterar larguras nem alinhamentos.

### Evidências e validação

- Script: `evidencias/validate-cores-vivas.js`; relatório: `evidencias/validate-cores-vivas-report.json`; capturas: `evidencias/screenshots/cores-vivas-obs_pacientes.png` e `cores-vivas-censo.png`.
- **31 classes** verificadas por `getComputedStyle` (fundo, texto, borda, `font-weight >= 700` e `background-image: none`): **0 falhas**.
- `/api/obs/config` respondeu `200` com `vermelho`, `laranja`, `amarelo`, `verde`, `azul` e `eletivo` e também com `perfis_assistenciais: ['UTI', 'ENFERMARIA']`.
- `validate-layout.js`, `validate-pacientes.js`, `validate-npm.js` e `validate-tema-claro.js` repetidos após a alteração: **0 erros**, `pageerror = 0`, `console.error = 0`, grid TV `4×2` sem cortes, tabela Pacientes sem sobreposições e rodapé da sidebar sem corte.

---

## Painel de Observação — 8 KPIs com cores semânticas

Os 8 cards deixaram de usar o mesmo ícone verde-pastel. `obs.js` passou a marcar cada indicador com uma classe semântica (`kpi-operacao`, `kpi-fluxo`, `kpi-critico`, `kpi-monitoramento`, `kpi-desfecho`) e `pro.css` aplica o destaque **somente dentro de `#obsConteudoPainel`**, sem afetar os KPIs do Censo nem os cards da Gestão à Vista.

| KPI | Categoria | Caixa do ícone | Borda superior |
|---|---|---|---|
| Em observação | Operação ativa | `#10B981` / ícone `#FFFFFF` | `3px solid #10B981` |
| Ocupação de leitos | Operação ativa | `#10B981` / ícone `#FFFFFF` | `3px solid #10B981` |
| Permanência < 24h | Fluxo / no prazo | `#0284C7` / ícone `#FFFFFF` | `3px solid #0284C7` |
| Taxa de transferência | Fluxo / no prazo | `#0284C7` / ícone `#FFFFFF` | `3px solid #0284C7` |
| Acima de 24h | Alerta crítico | `#EF4444` / ícone `#FFFFFF` | `3px solid #DC2626` |
| Média de permanência | Tempo / monitoramento | `#F59E0B` / ícone `#FFFFFF` | `3px solid #F59E0B` |
| Óbitos | Desfecho crítico | `#991B1B` / ícone `#FFFFFF` | `3px solid #991B1B` |
| Taxa de óbito | Desfecho crítico | `#991B1B` / ícone `#FFFFFF` | `3px solid #991B1B` |

O card **Acima de 24h** também recebeu borda `1.5px solid #EF4444` (borda lateral/inferior; o navegador arredonda a largura computada para `1px`) e mantém o número principal em `#DC2626`. Os demais números ficam em `#0F172A` com `font-weight: 800`; os títulos em `#475569` com `font-weight: 600`; fundo dos cards permanece `#FFFFFF`. O traço dos SVGs foi forçado para branco dentro da caixa colorida.

### Evidências e validação

- Script: `evidencias/validate-kpis-painel.js`; relatório: `evidencias/validate-kpis-painel-report.json`; captura: `evidencias/screenshots/cores-vivas-painel-kpis.png`.
- **8 cards** verificados por `getComputedStyle`: fundo branco, cor/largura da borda superior, fundo/cor do ícone, `stroke` do SVG, cor/peso do título e do número — **0 falhas**.
- Borda crítica conferida em `#EF4444` e número `10` em `#DC2626`.
- Grid do Painel em **4 colunas**, `scrollWidth = clientWidth` em 1920 px, sem overflow horizontal.
- `validate-cores-vivas.js`, `validate-layout.js`, `validate-pacientes.js`, `validate-npm.js` e `validate-tema-claro.js` repetidos após a alteração: **0 erros**, `pageerror = 0`, `console.error = 0`.

---

## Padronização institucional de PDF, impressão e XLSX

### Identidade única

PDFs gerados pelo backend, impressão do navegador e planilhas passaram a usar a mesma assinatura:

- faixa branca com borda inferior `2px solid #10B981`, ícone/logo **Rede Pública · ObservaUPA** à esquerda e título principal à direita;
- subtítulo **UPA MODELO · REDE DE URGÊNCIA E EMERGÊNCIA**;
- metadados alinhados à direita: `Emissão: DD/MM/AAAA HH:MM:SS`, `Competência` (com `Período` quando informado), `Emitido por Nome · Perfil` e `Código de Autenticidade OA-...` (HMAC-SHA256);
- marca d'água diagonal central e fixa, `rotate(-32deg)`, opacidade entre `0.06` e `0.08`, com o texto **REDE PÚBLICA · UPA MODELO — DOCUMENTO OFICIAL**, repetida em todas as páginas;
- rodapé com linha sutil, **ObservaUPA · Sistema de Gestão Clínica — Uso Interno / Auditoria Assistencial** e **Página X de Y**.

### Orientação e impressão

- `@page` global permanece **A4 retrato** (fichas individuais); tabelas largas e o quadro da Gestão usam **A4 paisagem**. No navegador, `imprimir(opcoes)` injeta a regra paisagem somente para a Gestão ou quando a tabela tem 10+ colunas, e `afterprint` a remove.
- A margin box `@bottom-right { content: "Página " counter(page) " de " counter(pages); }` numera as páginas do navegador; os PDFs stdlib já desenham `Página X de Y` diretamente no rodapé.
- `@media print` oculta sidebar, topbar, botões, filtros e controles; aplica `print-color-adjust: exact`, `thead { display: table-header-group; }` e `break-inside: avoid` em linhas/cards. Manchester, status, faixas e alertas continuam com as cores vivas; tabelas zebradas `#F8FAFC`/`#FFFFFF` usam `9.5pt`–`10pt`, `tabular-nums` e sem corte lateral. `Permanência` mantém `white-space: nowrap`.

### Conteúdo dos relatórios

- **Censo/Pacientes em PDF**: bloco **Resumo Executivo** com 5 KPIs de permanência e as contagens `Ativos`, `Transferidos`, `Altas` e `Óbitos`, seguido da tabela completa.
- **Gestão à Vista em PDF**: 8 painéis em uma única folha A4 paisagem, com percentuais, metas USB/USA, mortalidade institucional/observação e satisfação. O quadro também está disponível em `/api/pdf/gestao` e `/api/xlsx/gestao`.
- **XLSX real (OOXML, sem dependências)**: aba `Censo_Assistencial` com linhas institucionais 1–3, KPIs nas linhas 5–10 (`AVERAGE`, `AVERAGEIFS`, formato `[h]:mm:ss`) e tabela a partir da linha 12; aba `Resumo_Gerencial` com `COUNTIF`/`COUNTIFS` para Perfil, Destino/Desfecho, Hospital de Destino e Faixa de Permanência. Relatórios genéricos usam uma aba `Relatorio`, sem KPIs ou formatação condicional espúrios.
- Acabamento: `headerFooter` com a marca institucional, cabeçalhos `#065F46`/branco/negrito, painéis congelados, AutoFiltro, larguras sem `###`, bordas `#CBD5E1`, zebra e formatação condicional em `Tempo de Permanência` (`< 06HS` verde, `< 24 HS` azul, `24HS A 48HS` âmbar, `> 48 HS` vermelho).

### Validação das exportações

- Scripts: `evidencias/validate-exportacao.py` e `evidencias/validate-impressao.js`; relatórios: `validate-exportacao-report.json` e `validate-impressao-report.json`.
- `validate-exportacao.py`: **6 endpoints** com HTTP `200` — Censo PDF (1 página), Censo XLSX (2 abas), Pacientes PDF (2 páginas), Pacientes XLSX (1 aba), Gestão PDF (1 página) e Gestão XLSX (1 aba). Todos os PDFs são A4 paisagem (`841.89 × 595.28 pt`), contêm as 4 marcas institucionais, numeração sequencial e nenhum artefato de repr Python; Censo/Pacientes contêm o Resumo Executivo e a Gestão contém os 8 painéis, `Meta USB/USA`, `Desfechos`, `Satisfação geral` e `Institucional < 24h`. Todos os XML das planilhas parseiam; `headerFooter`, `pane`, `autoFilter`, fórmulas e `dxfs` conferidos.
- `validate-impressao.js`: cabeçalho `rgb(255, 255, 255)` com borda `2px rgb(16, 185, 129)`, marca `position: fixed` com matriz de rotação `-32deg` e opacidade `0.08` em print, `thead` = `table-header-group`, sidebar/topbar/botões ocultos, `print-color-adjust: exact`, Gestão com `4 colunas × 2 linhas` e **8/8 cards visíveis**, PDF de uma folha — **0 falhas, 0 erros**.
- Teste complementar no Chrome 131: um documento com `@bottom-right` gerou ~7104 bytes contra ~5744 bytes sem a regra, confirmando que a margin box é desenhada na margem.
- `validate-cores-vivas.js`, `validate-kpis-painel.js`, `validate-layout.js`, `validate-pacientes.js`, `validate-tema-claro.js` e `validate-gestao.js` foram repetidos após a sincronização final: **0 erros**, `pageerror = 0`, `console.error = 0`.

Evidências: `evidencias/screenshots/relatorio-*.pdf`, `relatorio-*.xlsx`, `gestao-impressao.pdf`, `print-censo-1440.png` e os relatórios JSON acima.

---

## Ajustes finais — `Perfil` assistencial, legenda e cabeçalhos da Gestão

Esta rodada atendeu aos três pontos revisados sem alterar tema claro, cores vivas, RBAC, larguras, `white-space: nowrap` de `Permanência`, `max-height: 90vh` dos modais nem o padrão institucional de PDF/impressão/XLSX. A geração continua stdlib-only.

### 1. `Perfil` substitui `Risco` em `Registros de observação`

- A tabela de Pacientes passou a exibir a coluna **Perfil**, com os valores do cadastro `UTI` e `ENFERMARIA`. `Risco`/Manchester continua apenas no formulário, no Painel de Observação e no campo `classificacao_risco`; a coluna e o filtro `Risco` foram removidos da listagem.
- Badges (fundo sólido, texto branco e negrito `800`):
  - `UTI`: fundo/borda `#7C3AED`, texto `#FFFFFF` (`.obs-perfil-uti`);
  - `ENFERMARIA`: fundo/borda `#0284C7`, texto `#FFFFFF` (`.obs-perfil-enfermaria`).
- O filtro `Risco` foi substituído por **Perfil**, com exatamente `UTI` e `ENFERMARIA`. A seleção `UTI` retornou somente registros UTI; **Limpar** restabeleceu UTI e ENFERMARIA.
- Persistência em `observacao.py`: `SCHEMA_OBS` inclui `perfil TEXT DEFAULT 'ENFERMARIA'`; `_aplicar_migracoes()` acrescenta a coluna em bancos existentes, normaliza variações, deduz o perfil a partir de `setor_nome`/`unidade_sigla`/`leito_codigo` quando vazio e cria `idx_obs_pac_perfil` **após** a migração. `normalizar_perfil()` mantém domínio fechado e não gera erro para valor desconhecido.
- Seed de demonstração, criação manual e modelo de importação passaram a incluir `perfil`; foram inseridos registros UTI de adulto e pediátrico no banco isolado de teste. Um CSV com `perfil=UTI` foi importado com `0 erros` e consultado de volta como `UTI`.
- `app.py` trocou em `PDF_COLS["obs_pacientes"]` a coluna `("classificacao_risco", "Risco", 65)` por `("perfil", "Perfil", 85)`. Os PDF/XLSX de Pacientes agora contêm **Perfil** e não contêm **Risco**; o padrão institucional foi preservado.

### 2. Legenda no rodapé de `Registros de observação`

- A faixa usa classes exatas `bg-slate-50 border-t border-slate-200 px-4 py-3 text-xs`, precedidas de `obs-legenda`, e fica como último filho do card. Valores computados conferidos: fundo `#F8FAFC`, borda superior `#E2E8F0`, padding `12px 16px` e fonte `12px`.
- Os três textos, exatos, são:
  1. `Perfil Assistencial: UTI (Unidade de Terapia Intensiva / Sala Vermelha) · ENFERMARIA (Leito de Observação / Enfermaria).`
  2. `Status de Atendimento: Em observação (Ativo na unidade) · Em atendimento (Aguardando conduta/reavaliação) · Finalizado (Alta, transferência ou óbito registrado).`
  3. `Tempo de Permanência & Alerta: < 24h / Dentro do esperado (Verde) · ≥ 24h / Acima de 24h (Vermelho — prioridade de regulação/giro de leito).`
- `proAplicarIcones()` em `app.js` passou a ignorar `.obs-legenda`: o substituidor global de emojis estava convertendo o `·` em `<span class="pro-icon">`, quebrando os textos. Com a exclusão, os `·` permanecem literais em tela e na impressão; os pontos coloridos da legenda continuam nos mesmos tons dos badges.

### 3. Cabeçalhos `ADULTO` e `PEDIÁTRICO` simétricos

- Os dois cabeçalhos do quadro oficial usam exatamente `display: flex; flex-direction: column; gap: 2px;`.
- O título em negrito (`<strong>`) é o primeiro filho e a contagem (`<b> N Pacientes Classificados`) fica na linha abaixo, alinhada à esquerda.
- Valores oficiais conferidos: **11.499 Pacientes Classificados** e **2.724 Pacientes Classificados**, com larguras iguais (`379 px`) em 1920×1080. A simetria também aparece no Modo TV (`body.pro-tv gq-tv`).

### Validação específica

- `evidencias/validate-ajustes-perfil.js` → `evidencias/validate-ajustes-perfil-report.json`: **`ok: true`**, `pageerror`/`console.error` = **0**. Cabeçalhos `[Paciente, Faixa etária, Origem, Local, Perfil, Entrada, Permanência, Alerta, Ações]`; `colunaPerfil = true`, `semColunaRisco = true`, filtro `Perfil` com `UTI,ENFERMARIA`, `semFiltroRisco = true`, `Permanência` em uma linha. Badges UTI/ENFERMARIA com fundo, texto, borda e peso confirmados por `getComputedStyle`; impressão manteve as cores (`print-color-adjust: exact`). Modal com `max-height: 972px` e ambos os campos `perfil` e `classificacao_risco`. Dois blocos de Gestão encontrados, `simétricos = true`.
- `evidencias/validate-exportacao.py` → `validate-exportacao-report.json`: **6 endpoints** com HTTP `200` e `ok: true`; `coluna_perfil = true` no PDF e no XLSX de Pacientes, sem `Risco`. Censo e Gestão seguem com cabeçalho, marca d'água, autenticidade, paginação e dados oficiais intactos.
- `evidencias/validate-cores-vivas.js` → `validate-cores-vivas-report.json`: **31 classes** verificadas, **0 falhas**; `/api/obs/config` trouxe `perfis_assistenciais: ['UTI', 'ENFERMARIA']`; `Permanência` em uma linha em Pacientes e Censo.
- `evidencias/validate-fixes.js` → `validate-fixes-report.json`: **8 cards**, totais `14.223 / 11.499 / 2.724`, ações em linha, coluna `Perfil` sem `Risco`, Modo TV `pro-tv gq-tv`, **0 erros**.
- `evidencias/validate-pacientes.js` → `validate-pacientes-report.json`: em **1920, 1440, 1366 e 1100 px**, cabeçalhos alinhados às células, **0 sobreposições**, legenda no rodapé do card com as seis classes exatas e os três textos idênticos, sem corte do rodapé.
- Sintaxe final: `python3 -m py_compile` nos seis módulos e no validador Python; `node --check` em `app.js`, `obs.js` e nos validadores JavaScript — **OK**.

Capturas desta rodada: `evidencias/screenshots/ajustes-perfil/01-pacientes-perfil.png`, `02-pacientes-impressao.pdf`, `03-gestao-cabecalhos.png`; `evidencias/screenshots/cores-vivas-finais/`; `evidencias/screenshots/correcoes-finais/`; `evidencias/screenshots/pacientes-finais/`. Os arquivos `relatorio-obs-pacientes.pdf/.xlsx` em `evidencias/screenshots/` foram regenerados com a coluna **Perfil**. Como nas seções anteriores, as capturas foram geradas automaticamente; a conferência visual final é do usuário. O banco original em `/opt/observacao-upa/data/` não foi alterado.

---

## Inteligência Clínica (BI)

### Integração e regra de dados
- Novo item **Inteligência Clínica (BI)** no menu lateral, imediatamente abaixo de **Gestão à Vista**, com `data-perm="ver_bi"`.
- Nova chave `ver_bi` no catálogo de permissões e nos conjuntos padrão de `admin`/`gestor`; `bi.garantir_dados()` acrescenta a chave a usuários já existentes sem sobrescrever as demais. Perfis como `medico` recebem **403** na API e não veem o item do menu.
- Rota `GET /api/bi/resumo` registrada em `app.py` antes dos catch-alls, com `require_auth(permissao="ver_bi")` e escopo por unidade. Resposta plana via `json_ok`, sem wrapper.
- Nenhuma tabela é criada pelo BI. As séries vêm de `censo_atendimentos` (com `censo.listar()`/`censo._decorar()` para permanência em tempo real), `censo_hospitais`, `censo_diagnosticos`, `obs_leitos` e `helpdesk_usuarios`. Diagnósticos e hospitais são lidos do banco, não fixos no código.
- `formatar_hhhmmss()` produz `[hhh]:mm:ss`; `_media_segundos()`, `_percentual()` e `_comparativo()` tratam listas vazias e denominador zero. Nenhum `NaN`, `Infinity` ou divisão por zero aparece na resposta.

### Filtros globais
- **Período**: `Hoje`, `Últimos 7 dias`, `Últimos 30 dias`, `Mês/Ano` e `Período Personalizado (De / Até)`. O período anterior de mesma duração é calculado automaticamente para o comparativo.
- **Segmentadores**: `Perfil` (`Todos`/`UTI`/`ENFERMARIA`), `Faixa Etária` (`Todas`/`ADULTO`/`PEDIATRIA`), `Diagnóstico` (lista do banco), `Destino` (domínio do Censo) e `Hospital de Destino` (`censo_hospitais`).
- Botão **Limpar filtros** e contador **Registros analisados: N · De/Até**. Toda mudança atualiza simultaneamente os 5 KPIs e os 4 painéis, com proteção contra respostas fora de ordem.

### KPIs e painéis
1. Tempo Médio de Permanência (`[hhh]:mm:ss`), meta 24h e diferença em relação ao teto.
2. Tempo Médio até Regulação/Transferência (`TRANSFERIDO` ou `VAGA ZERO`).
3. Índice de Permanência Crítica (`>24h` e `>48h`), com percentual e totais.
4. Taxa de Resolutividade Interna (`ALTA MEDICA` entre saídas).
5. Taxa de Giro de Leito (concluídos ÷ leitos ativos).
- Cada card tem borda superior colorida e variação contra o período anterior: seta/texto verdes quando melhora e vermelhos quando piora; sem base anterior exibe `—`.
- Painéis: **Evolução Temporal** (barras de entradas/altas/transferências/óbitos + linha de permanência média em SVG), **Gargalos por Hospital de Destino** (ranking com transferidos e espera média), **Curva ABC de Diagnósticos** (frequência, participação acumulada, permanência e desfecho crítico) e **Mapa de Calor** (7 dias × 4 turnos, gradiente verde-claro → vermelho).

### Validação do BI
- `python3 -m py_compile`: `app.py`, `bi.py`, `db.py` e demais módulos — OK. `node --check`: `app.js`, `bi.js` e validadores — OK. `bash -n aplicar.sh` — OK.
- API HTTP: gestor `200`, admin `200`, médico `403`, anônimo `401`. Sete cenários diretos (`hoje`, 7/30 dias, mês, período vazio, `perfil=UTI`, hospital) com `0` ocorrências de `NaN`/`Infinity`.
- `evidencias/validate-bi.js` → `validate-bi-report.json`: **`ok: true`**, `0` erros de console/pageerror. Menu presente, visível e logo após Gestão à Vista; 5 KPIs com cores e deltas; 4 painéis, gráfico SVG, 28 células do mapa de calor; filtros reativos (`7d`, `UTI`, limpar, personalizado); módulos existentes (`obs_pacientes`, `obs_gestao`, `censo`) continuam renderizando; médico não vê o item e é redirecionado para `#censo`.
- `evidencias/validate-bi-layout.js` → `validate-bi-layout-report.json`: **`ok: true`** em 1100, 1366, 1440 e 1920 px — sem overflow horizontal, sobreposição de cards/painéis ou corte nos filtros; gráfico e heatmap visíveis em todas as larguras.
- Capturas: `evidencias/screenshots/inteligencia-clinica-bi/bi-completo.png`, `bi-filtro-uti.png`, `bi-1440.png` e `bi-filtros.png`.
- O banco original não foi alterado: todos os testes usaram somente `/tmp/observaupa-teste/data/gestao_ti.db`.

---

## Evolução do BI — cross-filter, drill-down, insights e exportação executiva

### Cross-filter e pílulas removíveis
- Clicar em uma barra da série temporal filtra o período (`periodo='personalizado'`, `de=ate=chave`); clicar em um ponto da linha de permanência abre os pacientes daquele dia/mês.
- Clicar em uma linha da **Curva ABC** aplica `diagnostico`; clicar no ranking aplica `hospital_rotulo` (rótulo normalizado, cobre também registros importados sem `hospital_destino_id`); clicar em uma célula do mapa de calor aplica `dia_semana` + `turno`.
- `bi._filtros_usuario()` passou a aceitar `hospital_rotulo`, `dia_semana` e `turno`. Dia/turno são derivados em Python de `data_entrada` (`bi._filtrar_derivados()`), sem colunas ou tabelas novas.
- Acima dos gráficos aparece a faixa **Cross-filter** com pílulas do tipo `Diagnóstico: SEPSE [×]`. O `×` remove apenas aquele filtro; `Limpar filtros` continua zerando tudo. As pílulas ficam em `#biPills`, atualizado em cada resposta (a barra de filtros só era reconstruída quando `opcoes` mudava).
- O clique em KPI/categoria não conflita com `data-action`, `data-obs-action` ou `data-censo-action`: todos usam o prefixo exclusivo `data-bi-*`.

### Drill-down de pacientes
- KPIs, botões **Ver pacientes** dos painéis e links das linhas abrem um drawer próprio (`#biDrawerOverlay > .bi-drawer`) sobre os demais módulos.
- Colunas exatas: **Paciente**, **Nº FastMedic**, **Perfil (UTI/ENFERMARIA)**, **Diagnóstico**, **Entrada**, **Permanência** (badge colorido: verde `<24h`, âmbar `24–48h`, vermelho `>48h`) e **Destino / Hospital**.
- Altura `max-height: 90vh !important` e `overflow-y: auto !important` no drawer e no corpo; cabeçalho e rodapé sticky. Fecha por `×`, clique no overlay ou `Esc`.
- A rota `GET /api/bi/pacientes` usa `require_auth(permissao="ver_bi")`, o mesmo escopo por unidade e `bi.pacientes()`. O recorte é feito no servidor por contexto (`kpi`, `diagnostico`, `hospital`, `serie`, `heat`, etc.), então a lista corresponde exatamente ao indicador clicado. Limite padrão de 500 registros com sinalização `truncado`.

### Insights Automáticos
- Novo card verde-esmeralda suave (`#ECFDF5 → #F0FDF9`, borda `#A7F3D0`, acento `#10B981`) entre os filtros e os KPIs.
- Sempre 3 ou 4 frases objetivas em português, recalculadas a cada mudança de filtro: diagnóstico com mais permanências >48h, hospital com maior espera de regulação, pico de entradas por turno/dia e situação da permanência média/resolutividade. Com base vazia, são exibidas três frases explicativas — sem `NaN`.

### Exportação executiva
- Novas rotas registradas antes dos fallbacks genéricos: `GET /api/pdf/bi`, `GET /api/xlsx/bi`, ambas com `ver_bi`, escopo por unidade, metadados institucionais (`_meta_institucional()`) e auditoria (`exportar_pdf`/`exportar_xlsx`). Botões no cabeçalho da página: **Exportar Relatório Executivo (PDF)** e **Exportar Cubo de Dados (XLSX)**.
- `pdf.build_bi()`: A4 paisagem com `PDFWriter(..., opacidade=0.07)`, marca d’água diagonal institucional, cabeçalho `Rede Pública · UPA Modelo`, data/usuário emissor/código de autenticidade, KPIs, `RESUMO INTELIGENTE`, **INDICADORES CONSOLIDADOS** e numeração `Página X de Y`. `PDFWriter.tabela()` ganhou parâmetro `y` opcional para compor os blocos sem sobreposição; as demais exportações permanecem intactas.
- `xlsx.build_bi()`: abas `Resumo_BI` e `Base_Analitica`. A primeira traz KPIs e tabelas cruzadas por **Perfil, Diagnóstico, Destino e Hospital** com `COUNTIFS`, `AVERAGEIFS` e `IFERROR` (nunca `#DIV/0!`); a segunda contém os registros filtrados com permanência numérica em `[h]:mm:ss`. Fórmulas usam referências absolutas à base e `fullCalcOnLoad="1"`.
- `bi.carregar_registros()` foi extraído de `bi.resumo()`: resumo, drill-down e exportação compartilham exatamente os mesmos filtros, siglas de hospital, escopo e permanência calculada (`censo.listar()` com o mesmo `agora`). `hospitais` agora também expõe `hospital_id`.

### Validação da evolução
- `python3 -m py_compile app.py bi.py pdf.py xlsx.py db.py` — OK; `node --check static/js/bi.js` (Node 22) — OK; `bash -n aplicar.sh` — OK.
- HTTP no ambiente isolado (`/tmp/observaupa-teste`, porta 8100): `/api/bi/resumo`, `/api/bi/pacientes`, `/api/pdf/bi` e `/api/xlsx/bi` retornaram `200` para gestor/admin; `403` para `medico`; `401` para anônimo. PDF com `%PDF-1.4` e `/ca 0.07`; XLSX com 2 abas, `COUNTIFS`, `AVERAGEIFS`, `IFERROR` e XML válido em todas as partes.
- `evidencias/validate-exportacao.py` → `validate-exportacao-report.json`: **`ok: true`** para as 8 exportações, incluindo `bi_pdf` e `bi_xlsx` (opacidade 0,07, resumo inteligente, tabela consolidada, tabelas cruzadas e formato de tempo).
- `evidencias/validate-bi-evolucao.js` → `validate-bi-evolucao-report.json`: **`ok: true`**, `0` erros de console/pageerror. Confirmados: 4 insights dinâmicos; cross-filter por diagnóstico (8→1 registros + pílula), hospital (8→1), data (8→1, `periodo='personalizado'`) e dia/turno (pílulas `Dia: Seg` e `Turno: Manhã`); remoção individual das pílulas; drawer com 7 colunas exigidas, badges e `max-height`/`overflow-y` corretos; dois downloads disparados pelos botões; módulos `obs_pacientes` e `censo` intactos; sem `NaN`/`Infinity`.
- `validate-bi.js` e `validate-bi-layout.js` continuam **`ok: true`**. Capturas: `evidencias/screenshots/inteligencia-clinica-bi/bi-evolucao-insights.png`, `bi-evolucao-crossfilter.png` e `bi-evolucao-drawer.png` (além dos relatórios PDF/XLSX em `evidencias/screenshots/`).
- Nenhuma tabela ou coluna nova foi criada; `data/`, `ssl/`, o banco original e as chaves TLS não foram alterados.

---

## Ajuste final de diagramação dos PDFs (BI e demais relatórios)

### Cards do Resumo Executivo
- `PDFWriter.resumo_executivo()` deixou de usar `_encurtar(..., 22)` nos rótulos. Os cinco KPIs agora quebram naturalmente em até duas linhas, com `11px` convertido para `8,25pt`, `line-height: 1.25` e área reservada equivalente a `min-height: 28px`.
- A altura do card passou de `46pt` para `58pt` e é a mesma para os cinco indicadores, inclusive quando o rótulo ocupa apenas uma linha. Os nomes completos — inclusive **Índice de Permanência Crítica** e **Taxa de Resolutividade Interna** — aparecem sem reticências.
- O mesmo bloco é usado pelos relatórios de Censo e Pacientes, portanto o padrão foi aplicado a todos os PDFs com `RESUMO EXECUTIVO`.

### Indicadores Consolidados e tabelas
- `_cabecalho_tabela()` e `tabela()` passaram a compartilhar exatamente o mesmo `total` de largura, com borda direita também no cabeçalho. O retângulo verde `#065F46` e as linhas de dados têm a mesma extensão.
- Todas as células usam padding equivalente a `9px 12px`, borda inferior `#CBD5E1` e centralização vertical; o texto da primeira linha não encosta mais na faixa verde.
- Cabeçalhos de colunas estreitas (como `Perfil` e `Permanência` no relatório de Pacientes) quebram em até duas linhas com fonte reduzida, em vez de virarem `Pe...`/`Per...`. Nenhuma informação é perdida.
- No BI, as larguras foram redefinidas para **Indicador 30% (210 pt)**, **Valor 15% (105 pt)**, **Contexto / meta 38% (266 pt)** e **Variação 17% (119 pt)**, totalizando `700pt`.

### Resumo Inteligente
- `build_bi()` envia os insights como lista para `PDFWriter.bloco()`, que passou a renderizar cada item numerado em sua própria linha (`display: block`), com `line-height: 1.4` e `margin-bottom: 5px` equivalentes. Os quatro itens (`1.` a `4.`) são desenhados como blocos separados, não como um parágrafo contínuo.

### Cabeçalho de emissão
- `_meta_institucional()` compara nome do usuário e rótulo do perfil de forma normalizada (espaços e caixa). Quando são iguais, exibe apenas `Emitido por: Administrador`; quando diferentes, mantém `Nome · Perfil`. A regra vale para PDFs, impressão e XLSX.

### Validação
- `validate-exportacao.py` → **`ok: true`** para as 8 exportações, agora com checagens adicionais no PDF do BI: `kpis_sem_reticencias`, `insights_linhas_individuais`, `tabela_largura_uniforme`, `tabela_padding_12px` e `emitido_sem_duplicidade` (esta última para todos os PDFs).
- `validate-bi.js`, `validate-bi-layout.js` e `validate-bi-evolucao.js` continuam **`ok: true`**, com `0` erros de console/pageerror.
- `python3 -m py_compile app.py bi.py pdf.py xlsx.py db.py` e `node --check static/js/bi.js` — OK.

---

## Integração com Prontuário — interoperabilidade agnóstica de ERP

### Superfície publicamente disponível

- Menu **Integração com Prontuário** (`#obs_integracao`) restrito a `ADMIN`/`GESTOR` via `integrar_prontuario`. O item é ocultado com o atributo `hidden` (reforçado em `integracao.css`) e o guard centralizado redireciona perfis sem permissão sem erro de renderização.
- API versionada em `/api/v1/integracao/...`, autenticada por `X-API-Key` ou `Bearer <token>`, com gerenciamento pelo painel (`ADMIN`/`GESTOR`). As chaves recém-geradas usam prefixo `oui_` e são exibidas **uma única vez**; o banco guarda somente o hash SHA-256. Tokens legados `obs_` continuam válidos.
- Endpoints documentados interativamente (7 no total):
  `POST /admissoes`, `PATCH /atendimentos/:codigo_externo/movimentacao`, `POST /atendimentos/:codigo_externo/desfecho`, `GET /censo`, `GET /indicadores`, `POST /fhir/Encounter`, `POST /hl7`.
- `GET /api/v1/integracao/documentacao` é público para fins de descoberta; todas as demais rotas v1 retornam `401` sem credencial e `403` para escopo insuficiente. A configuração da tela usa `/api/integracao/config/...` com sessão e `require_auth(permissao="integrar_prontuario")`.

### Contratos e normalização

- Idempotência por `numero_atendimento`/`fast_medic`/`origem_id`: repetição de uma admissão gera `200` com `atualizados=1`, sem duplicar registros.
- `PATCH /movimentacao` aceita perfil, setor, leito e evolução. `POST /desfecho` valida `data_saida >= data_entrada` (`422` quando anterior) e traduz valores externos como `ALTA MELHORADA` → `ALTA MEDICA`.
- `POST /fhir/Encounter` aceita `Bundle` com `Patient` + `Encounter` (FHIR R4), usando identificador, período, localização e diagnóstico.
- `POST /hl7` interpreta mensagens ADT `A01` (admissão), `A02` (movimentação/perfil) e `A03` (desfecho), lendo `PV1-3` (localização), `PV1-7` (entrada), `PV1-19` (código externo) e `PV1-45` (saída).
- `GET /censo` e `GET /indicadores` reaproveitam as tabelas reais e o mesmo escopo por unidade; movimentações/desfechos com payload parcial recuperam campos do censo e de `obs_pacientes` antes de atualizar, sem apagar informações já gravadas.
- Erros padronizados: `422` validação, `404` não encontrado, `500` falha interna com log e fila de reprocessamento.

### De-Para, webhooks e conectores

- Perfis de conexão (`Conector Genérico`, `ERP FastMedic`, `ERP MV Soul`, `ERP Tasy`, `e-SUS APS`) com mapeamento visual **Campo no ERP Externo ➔ Campo no ObservaUPA** e tabela de traduções. Perfis novos clonam o De-Para padrão.
- Traduções padrão incluem `ALTA MELHORADA` → `ALTA MEDICA` e `SALA VERMELHA` → `UTI`; o De-Para é aplicado também em movimentação/desfecho, não apenas em lotes.
- Webhooks de saída para `paciente.admitido`, `paciente.movimentado`, `paciente.alerta_permanencia` e `paciente.desfecho`, cada um com segredo próprio. Assinatura `HMAC-SHA256` enviada em `X-ObservaUPA-Signature` sobre o corpo JSON exato; o botão de testar dispara apenas o webhook selecionado.
- Conectores **REST Pull** com periodicidade de 5/15 minutos, execução manual e registro de log; importação `.xlsx`/`.csv`/`.json` com saneamento de datas, deduplicação e limites de lote. Alarmes de permanência em 24h/48h alimentam o evento `paciente.alerta_permanencia`.
- Tabela `int_logs` com filtros **Sucesso 200**, **Erro de Validação 422**, **Falha de Conexão 500**, visualização de payload e botão **Reprocessar** para a fila `int_queue`.

### Tela em quatro abas

1. **Conectores & Credenciais (API Keys)** — chaves, unidade vinculada, escopos, perfil de mapeamento, conectores REST Pull, documentação com headers/exemplos e o botão **Testar Conexão / Simular Recebimento** (`json`, `fhir`, `hl7`, `webhook`).
2. **Mapeamento De-Para** — perfis, duas tabelas lado a lado com seta `➔`, cadastro de mapeamentos e traduções.
3. **Webhooks de Saída** — quatro eventos, URL, segredo, eventos marcados, último envio e edição em modal.
4. **Logs de Sincronização & Fila de Reprocessamento** — contadores, filtros, busca, payload e reprocessamento.

### Validação da integração

- `python3 -m py_compile` em todos os módulos Python e `node --check` em `app.js`, `obs.js`, `integracao.js` e nos validadores; `bash -n aplicar.sh` — OK.
- `evidencias/validate-integracao.py` → `validate-integracao-report.json`: **`ok: true`**, **18 verificações**, `falhas=[]`. Cobrem login/RBAC (anônimo `401`, médico `403`), documentação, criação de chave `oui_`, idempotência, De-Para em movimentação, desfecho `422`/tradução, FHIR R4, HL7 `A01`+`A02`+`A03`, censo/indicadores, HMAC de webhook, Pull, importação CSV/JSON/XLSX, filtros, payload/reprocessamento e painel.
- `evidencias/validate-integracao.js` → `validate-integracao-ui-report.json`: **`ok: true`**, **19 verificações**, `falhas=[]`, `pageerror`/`console.error` = 0. Confirma o menu restrito, as 4 abas, o tema `#F4F8F7`/`#10B981`, criação de chave, documentação, exemplos copiáveis, simulador, criação/edição de webhooks, filtros/payload/reprocessamento e o bloqueio visual do médico sem redirecionamento com erro.
- Capturas: `evidencias/screenshots/integracao-01-conectores.png`, `integracao-02-dePara.png`, `integracao-03-webhooks.png` e `integracao-04-logs.png`.
- Ambiente isolado: cópia em `/tmp/observaupa-teste`, servidor na porta `8100`, banco `/tmp/observaupa-teste/data/gestao_ti.db`. O banco original em `/opt/observacao-upa/data/` e `ssl/` não foram alterados.

---

## Regulação & SAMU, Protocolos Gerenciados e Pendências de Cadastro

### Rotas, escopo e persistência

- `GET /api/operacional/config`: marcos, destinos de regulação, tipos `USB`/`USA`, 6 motivos padronizados de retenção, meta de transferência (3 h) e os 3 protocolos com metas/itens.
- `GET /api/operacional/painel`: resumo único para badges, hosts do Censo/Observação e contadores; aceita `competencia`.
- `GET /api/operacional/pendencias`: fila calculada sobre `censo_atendimentos` e `obs_pacientes`, respeitando a unidade do usuário.
- `GET /api/operacional/tempos`: tempos de transferência agregados por mês/unidade.
- `GET /api/operacional/regulacao?origem=&registro_id=`: regulação de um atendimento ou listagem; `POST /api/operacional/regulacao` e `PUT /api/operacional/regulacao/<id>` gravam/atualizam os marcos.
- `GET /api/operacional/protocolo?origem=&registro_id=`: protocolos abertos; `POST /api/operacional/protocolo` e `PUT /api/operacional/protocolo/<id>` abrem/atualizam/checklist/fecham com justificativa.
- RBAC reaproveita `ver_censo`/`gerenciar_censo` e `ver_observacao`/`gerenciar_observacao`, com recorte por `ids_unidades_permitidas()`. Toda escrita passa por `self.auditar(...)`.
- Tabelas próprias: `operacional_regulacao` (`UNIQUE(origem, registro_id)`), `operacional_protocolo` e `operacional_protocolo_item` (`UNIQUE(protocolo_id, item)` + `ON DELETE CASCADE`), todas com `CREATE TABLE IF NOT EXISTS` e índices por unidade/origem/data. Nenhuma coluna clínica foi migrada; nenhum dado foi apagado.

### Linha do tempo da regulação

- Seis marcos obrigatórios na sequência: `hora_solicitacao_vaga`, `protocolo_central`, `hora_aceite_vaga` + `hospital_destino`, `tipo_ambulancia` (`USB`/`USA`), `hora_acionamento_samu`, `hora_saida_efetiva`. O botão **Agora** preenche cada marco com o horário atual.
- Validação cronológica sequencial: aceite anterior à solicitação é rejeitado com `400`; saída anterior ao acionamento também. As esperas derivadas são exibidas como **Espera até Aceite** e **Espera até Remoção**, além do tempo total.
- Motivos padronizados de retenção: `SEM ATRASO / DENTRO DA META`, `AGUARDANDO VAGA NA REDE`, `AGUARDANDO TRANSPORTE (USB/USA)`, `AGUARDANDO EXAME / TOMOGRAFIA`, `INSTABILIDADE CLÍNICA PARA TRANSPORTE` e `OUTRO (ESPECIFICAR)`.
- Stepper: concluído em `#10B981`, atual em `#F59E0B`, pendente em cinza; modal com `max-height: 90vh; overflow-y: auto`. O registro da saída efetiva sincroniza `data_saida` no Censo pelas funções existentes.
- A Gestão à Vista consome USB/USA dos marcos reais (com fallback histórico) e o ranking de gargalos do BI passa a usar a espera média regulada quando há marcos (`fonte_espera = "regulacao"`).

### Cronômetro de protocolos gerenciados

- `SEPSE` — meta `01:00:00` (lactato, hemocultura, antibiótico e expansão condicional); `DOR TORÁCICA / IAM` — `00:10:00` (ECG, avaliação médica, troponina e AAS); `AVC NA JANELA` — `00:45:00` (Delta-T, NIHSS/Cincinnati e tomografia/vaga zero).
- Cada item do checklist registra `concluido_em` automaticamente; o cronômetro é recalculado no front a cada segundo em cards e na tabela.
- Verde/azul dentro da meta, âmbar `#F59E0B` nos últimos 20 % e vermelho `#DC2626` ao estourar, com campo de justificativa obrigatório na correção/fechamento.
- A Gestão conta os protocolos abertos no mês; o valor manual continua prevalecendo quando maior que zero, preservando a sobrescrita já existente.

### Fila de pendências de cadastro

- Regras: ausência de `Nº FastMedic`/prontuário, diagnóstico ausente ou genérico, destino `TRANSFERIDO`/`VAGA ZERO`/`AG VAGA` sem hospital ou sem `protocolo_central`/`tipo_ambulancia`, ausência de `Perfil` (`UTI`/`ENFERMARIA`) ou `Faixa Etária`, e inconsistência cronológica.
- Badge vermelho `#DC2626` no topo do Censo e da Gestão; badges por linha identificam regulação e protocolo. **Corrigir Agora** abre o modal/registro no campo faltante (foco direto em `protocolo_central`, `tipo_ambulancia`, etc.), sem apagar dados.
- Os badges são reaplicados por `setInterval(atualizarBadges, 1000)` porque o Censo e a Observação renderizam de forma assíncrona. `censoRenderSeq` e `obsRenderSeq` impedem que uma renderização antiga sobrescreva a tela atual após a troca de hash.

### Validação e evidências do Operacional

- Sintaxe: `python3 -m py_compile app.py operacional.py db.py censo.py gestao.py bi.py` e `node --check` em `static/js/operacional.js`, `static/js/censo.js`, `static/js/obs.js` — OK; `bash -n aplicar.sh` — OK.
- `evidencias/validate-operacional.py` (cópia de `/tmp/observaupa-teste/validate-operacional.py`) → `OK operacional`: configuração com 3 protocolos/6 motivos, rejeição `400` da cronologia inválida, esperas `1800 s`/`2400 s`/`4200 s`, sincronização de `data_saida`, checklist `SEPSE` concluído, justificativa de `AVC`, contagem na Gestão, `fonte_espera = "regulacao"` no BI e fila de pendências com itens reais.
- `evidencias/validate-operacional-ui.js` → `evidencias/validate-operacional-ui-report.json`: **`ok: true`**, 15 verificações, `erros=[]`. Confirma badge vermelho `rgb(220, 38, 38)`, badges por linha, modal de regulação com 6 passos/4 botões **Agora**/`max-height: 900px`/`overflow-y: auto`, stepper `rgb(16, 185, 129)`, 3 metas de protocolo, cronômetro em tempo real (`9m 57s` → `9m 55s`), fila com todos os botões **Corrigir Agora**, foco em `protocolo_central`, Gestão com `USB 02:56:32`/`USA 02:57:14` e contagem `SEPSE 12 / DOR TORÁCICA 8 / AVC 5`, além do tema `#F4F8F7`/`#10B981`.
- Capturas: `evidencias/screenshots/operacional/01-censo.png` a `06-gestao.png`, com `report.json` no mesmo diretório.
- Correção incluída nesta rodada: o despacho das rotas operacionais no `app.py` usava `parts[:3] == ["api", "operacional"]` e nunca casava; foi trocado por `parts[:2] == ["api", "operacional"]` nos handlers GET/POST/PUT. `_registro()` em `operacional.py` retorna `dict` (evitando `AttributeError` em `sqlite3.Row.get`).
- Suíte final repetida no ambiente isolado: `backend-operacional`, `backend-integracao`, `ui-operacional`, `ui-integracao`, `ui-bi`, `ui-gestao` e `ui-fixes` — todos `status True`, **`SUITE OK`**. O banco original e `ssl/` não foram alterados.

---

## PageHeader padronizado — Censo, Gestão à Vista, Pacientes, BI e Integração

### Componente compartilhado

- `pageHeader()` em `static/js/app.js` recebe `(title, subtitle, actions, options)` e devolve `<header data-page-header class="page-header ph-header ...">`, com blocos `ph-identidade`, `ph-icon`, `ph-texto`, `ph-title`, `ph-subtitle`, `ph-selo`, `ph-meta`, `ph-competencia` e `ph-acoes`. Os aliases legados (`obs-hero`, `censo-hero`, `gq-topbar`, `int-hero`, `header-actions`) continuam presentes para preservar seletores e handlers já existentes.
- Novas opções: `classes`, `icon`, `iconClass`, `actionsClass`, `identityClass`, `selo`, `seloClass`, `meta`, `metaClass` e **`metaId`**. O `metaId: 'gqResumo'` restaura o `id` usado pelo validador de Gestão (`validate-fixes.js`), perdido na conversão inicial.
- Layout: `justify-content: space-between` sem espremer o texto; bloco esquerdo com `min-width: 260px` e `flex-shrink: 0`; ícone **44 × 44 px** com fundo `#10B981` e ícone/SVG branco; título **24 px**, `font-weight: 700`, `text-slate-900` (`#0F172A`) e `white-space: nowrap`; subtítulo **14 px**, `#64748B`, em uma única linha com ellipsis; ações com `height: 36px`, `padding: 0 12px` (`0 8px` em telas ≤ 1600 px), `font-size` 10–11 px, `font-weight: 700`, `white-space: nowrap` e `align-items: center`.
- `static/index.html` carrega `/css/page-header.css` **por último**, depois de `/css/operacional.css`; `aplicar.sh` inclui `css/page-header.css` na lista `WEB=(...)`, com backup prévio dos arquivos substituídos.

### Gestão à Vista

- Selo **REDE PÚBLICA · UPA MODELO** acima do título e resumo `Competência: MÊS/ANO · Total de Atendimentos: N` (14.223 no quadro oficial) abaixo, ambos dentro da identidade; o resumo mantém `id="gqResumo"`.
- O rótulo solto **Mês/Ano** foi removido da interface (visually hidden, `aria-label` no `<select>` e no `<label>`), e o calendário passou a ser um SVG interno ao seletor. Seletor e botões (**+ Lançar / Editar Indicadores**, **Imprimir Quadro (A4)**, **Exportar PDF**, **Exportar XLSX**, **Atualizar**, **Modo TV**) ficam na mesma linha em 1920 px e 1440 px, com a mesma altura de 36 px.
- Densidade extra em `@media (max-width: 1600px)`; abaixo de 1180 px o cabeçalho vira dois níveis limpos (identidade / ações) e em 700 px título, subtítulo e resumo podem quebrar linha.

### Badge de pendências

- O contador numérico aparece em texto branco puro (`#FFFFFF`) dentro de uma pílula escura `background: rgba(153, 27, 27, 0.6)` (`bg-red-800/60`), com `padding: 2px 8px`, `border-radius: 999px` e `font-weight: 800`; o badge externo continua vermelho `#DC2626`.

### Validação e evidências

- Sintaxe final: `bash -n aplicar.sh`, `node --check` nos seis JS alterados (`app`, `obs`, `censo`, `bi`, `integracao`, `operacional`) no projeto e no pacote, `python3 -m py_compile` nos módulos Python do pacote e `node --check` no validador — todos OK. Nenhum `.pyc` foi gravado no pacote (`PYTHONPYCACHEPREFIX` apontou para fora dele).
- `evidencias/validate-page-header.js` (com `TMPDIR=/dev/shm` para estabilidade do Chromium) → **`{"ok": true, "falhas": [], "erros": []}`** em **1920 px e 1440 px** para Censo, Gestão, Pacientes, BI e Integração. As medições confirmam ícone `44 × 44` / `rgb(16, 185, 129)`, título `24px` / `nowrap`, subtítulo `14px` / `nowrap`, todos os controles em `36px`, uma única linha de ações e contador `rgb(255, 255, 255)` sobre `rgba(153, 27, 27, 0.6)`, sem rótulo solto `Mês/Ano`.
- Relatório legível: `evidencias/validate-page-header-report.json`. Capturas: `evidencias/screenshots/pageheader-{censo,pacientes,gestao,bi,integracao}-{1920,1440}.png` (10 imagens).
- `validate-gestao.js`, `validate-fixes.js` e `validate-integracao.js` passaram após restaurar `gqResumo`; `validate-operacional.py` passou com período explícito (`de=2026-11-01&ate=2026-11-30`) → `OK operacional`.
- Validadores legados sensíveis ao estado do fixture, **sem relação com o PageHeader**: `validate-bi-layout.js` marca `heatVisivel: false` porque o período padrão do BI é o dia corrente (`2026-11-27`), sem registros no banco isolado; `validate-operacional-ui.js` reporta `badges_linha_tabela`, `corrigir_agora`, `gestao_integrada` e `gestao_tempos_reais` conforme o estado das regulas/protocolos do fixture. Nenhum deles altera a padronização validada acima, e nenhum dado original foi modificado.

---

## SQLite: WAL, filtros indexáveis e retenção de logs

Implementado primeiro na cópia isolada `/tmp/observaupa-teste`, validado e somente então replicado no projeto original e neste pacote. **Não houve migração para PostgreSQL**: o SQLite atende ao volume atual e até ao banco de teste de ~211 MB / ~820 mil linhas de integração, mantendo a restrição de biblioteca padrão.

### 1. WAL

- `db.py`: `PRAGMA journal_mode = WAL` aplicado **uma única vez** em `init_db()` (o modo é persistente no arquivo) e `PRAGMA synchronous = NORMAL` por conexão. `timeout` de `sqlite3.connect` subiu de 10 s para 30 s para absorver a janela em que o agendador de integração mantém escrita.
- Antes: `journal_mode = delete`, com escritor bloqueando leitores; depois: `journal_mode = wal`, leitura concorrente com escrita.
- O `foreign_keys = ON` e a função `normalizar_serial` foram preservados. Nenhuma tabela ou dado foi alterado.

### 2. Filtros de data com índice

- Novo módulo `periodo.py` (stdlib) com `limite_inicio()` / `limite_fim()`: converte `AAAA-MM-DD` em `'AAAA-MM-DD 00:00:00'` e no início do dia seguinte (limite exclusivo), cobrindo qualquer horário do dia.
- `censo.py`, `observacao.py` e `app.py` deixaram de envolver a coluna em `date(...)` nos filtros `de`/`ate`.
- Novo índice `idx_censo_entrada ON censo_atendimentos(data_entrada)`; `obs_pacientes` já possuía `idx_obs_pac_entrada`.
- `EXPLAIN QUERY PLAN` passou de `SCAN + USE TEMP B-TREE FOR ORDER BY` para `SEARCH ... USING INDEX idx_censo_entrada (data_entrada>? AND data_entrada<?)` e `SEARCH p USING INDEX idx_obs_pac_entrada`.

### 3. Retenção de 90 dias

- `integracao.py`: constante `DIAS_RETENCAO_LOGS = 90` e função `limpar_dados_antigos(conn, dias=90)`.
- Remove `int_logs` com `criado_em` anterior ao corte e `int_queue` anterior ao corte **somente com status finalizado** (`status != 'pendente'`). Reprocessamentos pendentes nunca são descartados.
- Executada pelo agendador com throttle de 24 h (`_AGENDADOR['ultima_limpeza']`). Novos índices `idx_int_logs_criado` e `idx_int_queue_criado` para a limpeza.
- Teste em cópia scratch: registros antigos de log/fila finalizada removidos; pendentes antigos e registros recentes preservados.

### Backup e aplicação

- Antes de mexer no banco original: cópia em `/opt/backups-observaupa/gestao_ti-20261127-193404.db` e dos cinco módulos Python substituídos em `/opt/backups-observaupa/codigo-pre-wal-20261127-193404/`.
- Banco original migrado para WAL com `init_db(seed=False)`; `PRAGMA integrity_check` = `ok`, índices presentes. Nenhuma linha foi apagada: todos os logs do banco original são recentes, dentro da janela de 90 dias.
- `aplicar.sh`: lista `PY=(...)` passou a incluir `periodo.py`.

### Validação

- `journal_mode = wal`, `integrity_check = ok` no banco original e no isolado; `synchronous = 1` nas conexões da aplicação.
- `EXPLAIN QUERY PLAN` confirmando uso de índice; nenhum filtro `date(...)` restante em `data_entrada`.
- `database is locked`: 0 após o ajuste de timeout (houve 1 registro durante concorrência entre validadores e o agendador antes do ajuste).
- APIs no banco de teste: `bi/resumo` 0,15 s · `censo` 0,11 s · `obs_pacientes` 0,39 s · painel de integração ~0,7 s.
- Suíte repetida: `validate-page-header.js` `ok: true`, `validate-gestao.js` `errors: []`, `validate-fixes.js` `errors: []`, `validate-integracao.js` `ok: true`, `validate-operacional.py` `OK operacional`.

---

## Instalação portátil (Docker + systemd)

Novos arquivos na raiz do pacote:

| Arquivo | Função |
|---|---|
| `Dockerfile` | imagem `python:3.11-slim` + `openssl`, cópia de `*.py` e `static/`, volumes `/app/data` e `/app/ssl` |
| `docker-compose.yml` | build, portas configuráveis (`8080`/`8443`), volumes persistentes, healthcheck em `/health` |
| `.env.example` | domínio/IP do certificado, portas publicadas e validade |
| `gerar-certificado.sh` | certificado autoassinado com SAN (domínio, `localhost`, `127.0.0.1`, IP extra), criado só se não existir |
| `docker-entrypoint.sh` | gera o certificado no volume e executa a app |
| `install.sh` | instalador Linux/systemd: usa `--dir/--http/--https/--domain`, cria usuário de serviço, certificado, banco e unidade `observaupa.service` |
| `README-INSTALACAO.md` | guia completo de instalação, portas, credenciais, NPM, backup e solução de problemas |

Ajustes de suporte no código:

- `app.py`: `OBS_HTTP_PORT` e `OBS_HTTPS_PORT` sobrepõem a porta padrão (o `argv[1]` continua valendo) e `OBS_SEED_DEMO=0` chama `db.init_db(seed=False)`.
- `db.py`: `OBS_SEED_DEMO=0` também suprime os chamados e contratos/licenças de demonstração. Com isso, um banco novo contém apenas schema, unidades/leitos/setores e usuários padrão — sem pacientes ou chamados de teste.
- O app reconhece `X-Forwarded-Proto`, `X-Forwarded-Scheme` e `X-Forwarded-Host`, permitindo proxy reverso sem loop de redirecionamento.

### Validação do instalador

- `bash -n` em `install.sh`, `gerar-certificado.sh` e `docker-entrypoint.sh` — OK nos três diretórios (pacote, original e isolado).
- Certificado gerado em diretório scratch: `CN=observaupa.local`, SAN `DNS:observaupa.local`, `DNS:localhost`, `IP:127.0.0.1`, `IP:192.0.2.10`, válido por 3650 dias, `key.pem` com permissão `600`; segunda execução preservou o certificado existente.
- Banco novo com `OBS_SEED_DEMO=0`: `helpdesk_usuarios=7`, `helpdesk_unidades=4`, `obs_leitos=56`, `obs_pacientes=0`, `helpdesk_chamados=0`, `contratos=0`, `int_logs=0`, `journal_mode=wal`, `integrity_check=ok`.
- Subida completa em diretório scratch com `OBS_HTTP_PORT=8180` / `OBS_HTTPS_PORT=8181`: `https://localhost:8181/health` e `/login` → `200`; `http://127.0.0.1:8180/health` → `200`; requisição com `Host` externo → `308` para `https://192.0.2.10:8181/health`.
- Após sincronizar os ajustes, servidor isolado reiniciado e suíte repetida: `page-header` `ok: true`, `integracao` `ok: true`, `operacional` `OK operacional`.
- Docker não foi executado neste ambiente (sem acesso ao daemon), mas o Compose e o Dockerfile foram validados por leitura e pelo fluxo equivalente executado diretamente em Python.

---

## Sidebar esmeralda — inversão de cores exclusiva do menu lateral

A sidebar passou a usar o verde-esmeralda como cor principal, mantendo o restante da interface (topbar, cards, tabelas e fundo claro) exatamente como estava.

- Novo arquivo `static/css/sidebar-emerald.css`, carregado **por último** em `static/index.html`. Todos os seletores são prefixados por `#sidebar`, para não alcançar nenhum outro componente.
- Fundo da sidebar `#059669`, borda direita `1px solid #065F46`, mantendo `display: flex` em coluna e altura total da tela.
- Topo: caixa do logo branca (`#FFFFFF`, raio 12 px), título `ObservaUPA` em branco/negrito, subtítulo `Gestão da Observação - UPA` em `#D1FAE5` e divisória `rgba(255,255,255,.18)`.
- Links inativos em `#ECFDF5`; hover `rgba(255,255,255,.14)` com texto/ícone brancos; item ativo com fundo `#FFFFFF`, texto/ícone `#047857`, negrito, raio 8 px e sombra `0 1px 2px rgba(15,23,42,.12)`.
- Rodapé: divisória `rgba(255,255,255,.18)`, avatar branco com iniciais `GU` em `#047857`, nome branco, cargo `#D1FAE5` sem corte e indicador online `#6EE7B7` com borda branca.
- `aplicar.sh` passou a copiar `css/sidebar-emerald.css` para instalações existentes.

Validação visual com Playwright/Chromium, nas larguras **1920, 1440 e 1280 px**, em `evidencias/validate-sidebar-report.json` (0 erros de página):

| Ponto | Valor computado |
|---|---|
| Fundo da sidebar | `rgb(5, 150, 105)` = `#059669` |
| Borda direita | `rgb(6, 95, 70)` = `#065F46` |
| Item ativo | fundo `#FFFFFF`, texto/ícone `rgb(4, 120, 87)` = `#047857`, peso 700 |
| Hover | fundo `rgba(255,255,255,.14)`, texto/ícone brancos |
| Avatar | fundo `#FFFFFF`, texto `#047857`, peso 800 |
| Cargo | `#D1FAE5`, `fullyVisible: true` (base em 880 px, rodapé em 900 px) |
| Topbar / body | `#FFFFFF` / `#F4F8F7` (inalterados) |

Capturas: `evidencias/screenshots/sidebar-esmeralda-1920.png`, `-1440.png` e `-1280.png`.

## Instaladores de um comando (Linux + Windows)

Foram gerados dois arquivos autocontidos em `/opt/instalador-um-comando/`. Cada um traz o tarball completo codificado em base64: não é preciso extrair nada nem manter os outros arquivos por perto.

| Arquivo | Sistema | Comando único |
|---|---|---|
| `instalar-observaupa.sh` | Linux (systemd) | `bash instalar-observaupa.sh --domain observaupa.local --http 8080 --https 8443` |
| `instalar-observaupa.ps1` | Windows (Docker Desktop) | `powershell -ExecutionPolicy Bypass -File .\instalar-observaupa.ps1 -Domain observaupa.local` |

Comportamento:

- **Linux:** extrai o pacote para um diretório temporário e chama o `install.sh` interno, que cuida de `sudo`, usuário de serviço, certificado, banco e unidade systemd. Aceita `-h`/`--help` sem pedir senha.
- **Windows:** extrai o pacote, grava o `.env` com domínio/IP/portas, copia para `%USERPROFILE%\observaupa` e executa `docker compose up -d --build`. O parâmetro `-InstallDocker` baixa o Docker Desktop quando ele ainda não existe; `-Ip` define o IP extra no SAN do certificado.

Correção incluída nesta rodada: o `install.sh` passou a ter `mostrar_ajuda()` e a detectar `-h/--help` **antes** do bloco que reexecuta com `sudo`. Antes, `bash instalar-observaupa.sh --help` falhava com `sudo: A terminal is required to authenticate`.

Validação:

- `bash -n` passou para `install.sh`, `gerar-certificado.sh`, `docker-entrypoint.sh` e `instalar-observaupa.sh`.
- `bash instalar-observaupa.sh --help` e `-h` imprimem a ajuda e saem com código `0`, sem invocar `sudo`.
- Os payloads base64 dos dois instaladores foram regerados a partir do tarball final, e o `install.sh` extraído do payload contém a correção da ajuda.
- PowerShell não está disponível neste ambiente; o `.ps1` foi conferido por leitura, não executado.

Como o tarball inclui este relatório, o SHA-256 final é gravado **após** o empacotamento em `/opt/observaupa.tar.gz.sha256` — arquivo externo ao pacote, para evitar autorreferência.

## Robustez de implantação — banco limpo e troca obrigatória de senha

Esta rodada tornou a instalação nova segura por padrão e passou a exigir a
troca da senha inicial no primeiro acesso.

### Banco limpo por padrão

- `OBS_SEED_DEMO` agora tem padrão **`0`** em `app.py`, `db.py` e `observacao.py`.
  Dados de demonstração só são gravados quando a variável vale **`1`**.
- O gate foi alinhado nos três pontos que semeiam dados: chamados de helpdesk,
  contratos/licenças e pacientes de observação.
- Banco novo validado: `helpdesk_chamados=0`, `contratos=0`, `licencas=0`,
  `obs_pacientes=0`; permanecem apenas schema, setores, unidades, leitos
  (`obs_leitos=56`) e os 7 usuários padrão.

### Troca obrigatória de senha

- Nova coluna `helpdesk_usuarios.deve_trocar_senha` (`INTEGER DEFAULT 0`), com
  migração idempotente para bancos existentes.
- Usuários padrão, usuários criados pelo administrador e senhas redefinidas
  pelo administrador recebem `deve_trocar_senha=1`. Quando o próprio usuário
  altera a senha, o campo volta para `0`.
- O login devolve `requer_troca_senha`; o frontend redireciona para
  `/trocar-senha.html`, que chama `POST /api/auth/alterar-senha`.
- O bloqueio é aplicado no roteamento HTTP: enquanto a senha inicial não for
  trocada, qualquer `/api/...` responde `403` com
  `{"requer_troca_senha": true}`, exceto login, logout, sessão atual, troca de
  senha e configuração pública. Isso cobre também endpoints que consultavam o
  usuário diretamente, sem passar por `require_auth()`.
- A nova senha exige no mínimo 8 caracteres e deve ser diferente da atual.

### Validação executada

Em cópia isolada, com banco novo e `OBS_SEED_DEMO=0`:

| Cenário | Resultado |
|---|---|
| Login `admin/admin123` | `200`, `requer_troca_senha=true` |
| `/api/dashboard` antes da troca | `403` com `requer_troca_senha=true` |
| `/api/helpdesk_usuarios` antes da troca | `403` (bloqueio central) |
| Senha atual incorreta / confirmação divergente / senha curta | `400` com mensagem específica |
| Troca válida | `200`, `requer_troca_senha=false` |
| `/api/dashboard` após a troca | `200` |
| Login com senha antiga | `401` |
| Login com senha nova | `200`, `requer_troca_senha=false` |
| Usuário criado pelo admin | `deve_trocar_senha=1` |
| Senha redefinida pelo admin | `deve_trocar_senha=1` |

Sintaxe validada com `python3 -m py_compile app.py db.py observacao.py`.
