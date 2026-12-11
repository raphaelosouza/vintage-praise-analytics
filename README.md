# Vintage Praise Analytics

Painel em Power BI sobre a operação de um ministério de música voluntário: escalas, carga entre voluntários, cobertura por função, repertório e presença no Instagram. Dados reais de setembro a novembro de 2026.

> **English summary:** Power BI dashboard built on real data from a volunteer church music team (36 services, 25 volunteers, Sep–Nov 2026). The source app has no export, so the data was collected into a structured spreadsheet, validated against the system's totals, transformed in Power Query and modeled as a star schema with DAX measures. It analyzes workload balance, role coverage, repertoire repetition and Instagram reach. Volunteers are identified by code only.

![Visão geral e escalas](imagens/02_geral_escalas.png)

![Repertório e Instagram](imagens/03_repertorio_instagram.png)

---

## Contexto

O Vintage Praise é o ministério de música da Igreja Vintage, em Porto Alegre: mais de 20 voluntários na banda e uma equipe de sonoplastia. A equipe serve em quatro tipos de culto:

| Culto | Frequência |
|---|---|
| Culto Principal | todo domingo |
| Homens Fortes | toda sexta-feira |
| Mulheres Fortes | um sábado por mês |
| Pequeno Reino (culto infantil) | a partir de 18/10/2026 |

As escalas são organizadas no LouveApp, que não oferece exportação de dados. O projeto transforma esse registro em informação para a liderança acompanhar a operação.

## Perguntas

**Página 2 — Visão geral e escalas**
1. Qual é o tamanho da operação?
2. Como a carga se distribui entre os voluntários?
3. Quais funções dependem de poucas pessoas?
4. O que mudou com o início do Pequeno Reino?

**Página 3 — Repertório e Instagram**

5. O repertório é variado ou repetitivo?
6. Quais músicas mais se repetem?
7. Qual é o tamanho da presença digital?
8. Qual formato tem mais visualizações e mais interações?

## O que os dados mostram

A amostra é pequena (3 meses, 36 escalas). Os pontos abaixo descrevem padrões; não afirmam causas.

- **Operação:** 36 escalas, 25 voluntários e 11 funções no período, com média de 6 pessoas por escala.
- **Carga:** a quantidade de cultos por voluntário cai de forma gradual (22 → 15 → 13...), mas o voluntário com mais escalas (V12) tem quase 1,5 vez o segundo colocado.
- **Dependência por função:** Teclado e Gaita foram cobertos por 1 pessoa cada; Baixo, por 2.
- **Pequeno Reino:** o início do culto infantil (18/10) coincide com a passagem de 2 para 3–4 escalas por semana; o número de pessoas escaladas por semana passa de cerca de 13 para cerca de 15.
- **Repertório:** 73 músicas diferentes em 88 usos; 60 delas foram tocadas uma única vez.
- **Instagram:** Reels lideram em visualizações (16 mil); Posts lideram em interações (883).

## O que os dados não respondem

- **Por que as visualizações não viram seguidores.** O painel do Instagram traz só totais do período, sem dados por publicação ou por origem do público.
- **Tendência de longo prazo.** Três meses não bastam para falar em tendência ou sazonalidade.
- **Repertório completo.** O LouveApp não registra parte das músicas de Homens Fortes e Mulheres Fortes; essas foram completadas pelo grupo de WhatsApp da equipe (49 usos pelo app, 39 pelo WhatsApp).
- **Confirmação de presença.** Os voluntários confirmam pouco no app, mas cumprem a escala; confirmação é um hábito de uso, não um indicador de risco de falta.
- **Efeito do segundo roadie.** Entre 13/09 e 11/10, um segundo roadie acrescentou uma pessoa ao Culto Principal; a mudança não aparece de forma visível no total semanal de pessoas, que varia por outros fatores.

## Dados e método

**Coleta.** A fonte não oferece exportação; os dados foram coletados, padronizados e validados contra os totais do sistema. A coleta foi estruturada em formato largo (uma linha por culto) para facilitar o preenchimento e a conferência contra o sistema de origem; a transformação para formato longo é feita no Power Query, de forma reprodutível.

**Validação contra o LouveApp (01/09 a 30/11/2026)**

| Indicador | Planilha | LouveApp |
|---|---|---|
| Escalas | 36 | 36 |
| Funções preenchidas | 246 | 246 |
| Voluntários distintos | 25 | 25 |
| Escalações (pessoa por escala) | 216 | 209 |

A planilha registra a escala efetivamente realizada. Ajustes feitos previamente pela liderança (trocas e afastamentos planejados) explicam pequenas diferenças em relação aos totais do LouveApp. No período, não houve faltas, entendidas como ausência sem aviso prévio.

**Instagram.** Totais do painel do aplicativo para 90 dias (03/09 a 01/12/2026), registrados num CSV. Os valores por formato vêm arredondados pelo próprio Instagram, por isso a soma dos formatos (36.400) difere do total (36.582). A presença digital do ministério está em fase inicial: 714 seguidores e 4 reels publicados nos últimos 60 dias. A produção de conteúdo é feita pelos próprios músicos da banda, em paralelo às suas funções nos cultos (informação da liderança), e as publicações não seguem o calendário das escalas.

**Modelo.** Esquema em estrela, com relações 1:* em direção única. Duas tabelas fato (`fEscalacoes` e `fRepertorio`), quatro dimensões (`dEscalas`, `dVoluntarios`, `dFuncoes` e `dCalendario`, esta criada em DAX) e a `fInstagram` isolada, porque traz totais do perfil sem relação com os cultos.

![Modelo de dados](imagens/modelo_dados.png)

**Decisões de leitura do painel**
- O diretor musical é uma atribuição de liderança no Culto Principal; por isso aparece ao lado dos cultos servidos, e não na contagem de funções.
- O gráfico de repetição mostra apenas as músicas tocadas duas vezes ou mais (13 de 73), porque a maior parte do repertório aparece uma única vez no período. Com o filtro Mulheres Fortes, o gráfico fica vazio: nenhuma música se repetiu nesse culto no período.
- Na página 3, o filtro de culto atua apenas sobre o repertório; os dados do Instagram são totais do perfil e não se relacionam com os cultos.

## Privacidade

Voluntários identificados por código, sem nomes. A tabela que liga nome a código não faz parte do repositório. As interações entre visuais que cruzariam código de voluntário com função foram desativadas; os demais filtros cruzados funcionam normalmente. A dependência por função é mostrada de forma agregada.

## Identidade visual

O layout segue o Guide Book do ministério (paleta, tipografia e grafismos). Os títulos com as fontes da marca estão na imagem de fundo, porque o Power BI não garante fontes personalizadas em outros computadores. As cores dos visuais vêm de um tema JSON.

## Ferramentas

- **Excel:** modelo de coleta com listas suspensas, campos calculados e aba de conferência.
- **Power Query (M):** limpeza, tipagem e despivotagem das escalas.
- **Power BI:** modelagem em estrela, medidas DAX, tabela de calendário dinâmica e painel de 3 páginas com navegação.

## Estrutura do repositório

```
vintage-praise-analytics/
├── dashboard/
│   ├── vintage_praise_analytics.pbix   painel do Power BI
│   └── vintage_praise_analytics.pdf    painel em PDF (3 páginas)
├── dados/
│   ├── coleta_escalas_codigos.xlsx     planilha de coleta (só códigos)
│   ├── instagram_resumo_90d.csv        totais do Instagram
│   └── dicionario_dados.md             descrição de abas, colunas e tabelas
├── codigo/
│   ├── medidas_dax.md                  medidas DAX e tabela de calendário
│   └── power_query_m.md                consultas do Power Query
├── imagens/                            prints das páginas e do modelo
└── tema/                               tema JSON e imagens de fundo
```

## Como abrir

- **Sem Power BI:** abra o PDF em `dashboard/` ou veja os prints acima.
- **Com Power BI Desktop:** abra o `.pbix`. Os dados já vêm carregados no arquivo, então o painel funciona sem a planilha. Atualizar os dados é opcional.
- **Para atualizar a partir dos arquivos deste repositório:** em *Transformar dados → Configurações da fonte de dados*, aponte as fontes para `dados/coleta_escalas_codigos.xlsx` e `dados/instagram_resumo_90d.csv`. Na consulta `dVoluntarios`, retire a coluna `funcoes_habituais` dos passos indicados em `codigo/power_query_m.md`, porque ela existe só na planilha original.
