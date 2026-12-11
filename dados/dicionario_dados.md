# Dicionário de dados — Vintage Praise Analytics

Este documento descreve os arquivos da pasta `dados/` e as tabelas do modelo do Power BI.

**Período**
- Escalas e repertório: 01/09/2026 a 30/11/2026 (36 escalas).
- Instagram: 03/09/2026 a 01/12/2026 (90 dias, totais do painel do aplicativo).

**Privacidade:** voluntários identificados por código (V01 a V25), sem nomes. A tabela que liga nome a código não faz parte do repositório.

---

## Termos usados no projeto

| Termo | Significado |
|---|---|
| Escala | Um culto ou encontro com equipe escalada (uma linha da aba Escalas). |
| Escalação | Uma pessoa numa escala. Quem faz duas funções no mesmo culto conta uma vez. |
| Função | Posição ocupada na escala (voz principal, violão, sonoplasta etc.). Quem faz duas funções no mesmo culto conta nas duas. |
| Diretor musical | Atribuição de liderança no Culto Principal. Fica fora da contagem de funções. |
| Falta | Ausência sem aviso prévio. Trocas e afastamentos combinados antes do culto não contam como falta. |
| Tipos de culto | Culto Principal (domingo), Homens Fortes (sexta), Mulheres Fortes (um sábado por mês) e Pequeno Reino (culto infantil, a partir de 18/10/2026). |

---

## 1. `coleta_escalas_codigos.xlsx`

Planilha de coleta. O LouveApp não oferece exportação, então os dados foram digitados neste modelo e conferidos contra os totais do sistema (aba Controle). Células amarelas são preenchidas à mão; células azul-claras são calculadas.

### Aba Instrucoes
Regras de preenchimento, legenda de cores e uma linha de exemplo (ilustrativa, não faz parte dos dados).

### Aba Escalas
Formato largo: uma linha por escala, uma coluna por função. Cada célula de função recebe o código do voluntário; vazia quando ninguém ocupou a função naquele culto.

| Coluna | Tipo | Descrição |
|---|---|---|
| id_escala | texto | Identificador da escala (E001, E002...). |
| data | data | Data do culto (dd/mm/aaaa). |
| culto | texto | Tipo de culto (lista suspensa da aba Listas). |
| voz_lead | texto | Voz principal. |
| backing_1, backing_2 | texto | Backing vocals. |
| violao | texto | Violão. |
| teclado | texto | Teclado. |
| guitarra | texto | Guitarra. |
| baixo | texto | Baixo. |
| bateria | texto | Bateria. |
| cajon | texto | Cajon. |
| gaita | texto | Gaita. |
| sonoplasta | texto | Sonoplastia (mesa de som). |
| roadie 1, roadie 2 | texto | Apoio técnico. O segundo roadie existiu de 13/09 a 11/10/2026. |
| diretor_musical | texto | Diretor musical (só no Culto Principal). |
| observacao | texto | Observações sobre a escala. |

Regras:
- Quem canta e toca no mesmo culto aparece com o mesmo código nas duas colunas (por exemplo, voz principal e violão). É o padrão da equipe, não acúmulo de funções.
- No Power Query, esta aba é despivotada e vira a tabela `fEscalacoes` (uma linha por pessoa, por função, por escala).

### Aba Musicas
Uma linha por música tocada em cada escala.

| Coluna | Tipo | Descrição |
|---|---|---|
| id_escala | texto | Escala em que a música foi tocada (liga com a aba Escalas). |
| ordem | número | Ordem no repertório. Não preenchida nesta coleta; removida no Power Query. |
| musica | texto | Título da música. |
| artista | texto | Artista de referência. Músicas autorais aparecem como "Vintage Praise". |
| Fonte | texto | Onde o repertório foi registrado: **App** (LouveApp) ou **Whatsapp** (grupo da equipe). O app não registra parte das músicas de Homens Fortes e Mulheres Fortes. |

### Aba Voluntarios
Uma linha por voluntário.

| Coluna | Tipo | Descrição |
|---|---|---|
| codigo | texto | Código do voluntário (V01 a V25). |
| equipe | texto | Banda, Sonoplastia, ou Banda e Sonoplastia. |
| vezes_em_funcoes | número (calculado) | Quantas funções a pessoa ocupou no período, contando o diretor musical (colunas D a Q da aba Escalas). Diferente do LouveApp, que não conta o diretor musical em "Funções associadas". |
| escalas_distintas | número (calculado) | Em quantas escalas diferentes a pessoa apareceu. |
| vezes_diretor_musical | número (calculado) | Quantas vezes foi diretor musical. |

As três colunas calculadas existem só na planilha, para conferência. Elas são removidas no Power Query, e as contagens do painel são feitas em DAX.

### Aba Controle
Conferência da planilha contra a Visão geral do LouveApp, no mesmo período.

| Indicador | Planilha | LouveApp |
|---|---|---|
| Escalas | 36 | 36 |
| Escalações (pessoa por escala) | 216 | 209 |
| Funções preenchidas (sem diretor musical) | 246 | 246 |
| Voluntários distintos | 25 | 25 |
| Cultos com diretor musical | 13 | — |

A planilha registra a escala efetivamente realizada. Ajustes feitos previamente pela liderança (trocas e afastamentos planejados) explicam a diferença de 7 escalações em relação ao LouveApp.

### Aba Listas
Valores das listas suspensas: tipos de culto e equipes.

---

## 2. `instagram_resumo_90d.csv`

Totais do painel do Instagram do ministério nos últimos 90 dias. O aplicativo não oferece este resumo em CSV; o arquivo foi montado a partir do painel, em formato longo (uma linha por métrica e formato). Codificação UTF-8, separador vírgula.

| Coluna | Tipo | Descrição |
|---|---|---|
| periodo_inicio | data (aaaa-mm-dd) | Início do período do painel. |
| periodo_fim | data (aaaa-mm-dd) | Fim do período do painel. |
| metrica | texto | Grupo da métrica: visualizacoes, visualizadores, interacoes, atividade_perfil ou seguidores_total. |
| formato | texto | Detalhe da métrica: o formato do conteúdo (Total, Reels, Posts, Stories, Videos ao vivo), o tipo de atividade no perfil ou "Perfil" para seguidores. |
| valor | número inteiro | Valor informado pelo painel. |
| observacao | texto | Observações sobre a linha (arredondamentos e origem do dado). |

Conteúdo do arquivo (14 linhas):

| metrica | formato | valor | Observação |
|---|---|---|---|
| visualizacoes | Total | 36582 | |
| visualizadores | Total | 4223 | |
| visualizacoes | Reels | 16000 | arredondado ("16 mil" no painel) |
| visualizacoes | Posts | 11000 | arredondado ("11 mil" no painel) |
| visualizacoes | Stories | 9400 | arredondado ("9.4 mil" no painel) |
| visualizacoes | Videos ao vivo | 0 | |
| interacoes | Posts | 883 | |
| interacoes | Reels | 803 | |
| interacoes | Stories | 671 | |
| interacoes | Videos ao vivo | 0 | |
| atividade_perfil | Visitas ao perfil | 352 | |
| atividade_perfil | Toques no link da bio | 6 | |
| atividade_perfil | Toques no endereco comercial | 0 | |
| seguidores_total | Perfil | 714 | posição em 01/12/2026 (período 01/12 a 01/12) |

Observações:
- As 13 primeiras linhas cobrem de 03/09 a 01/12/2026. A de seguidores é uma posição em uma data (01/12/2026), não um total do período.
- Os valores de visualizações por formato vêm arredondados pelo próprio Instagram, por isso a soma dos formatos (36.400) difere do total (36.582).
- Não houve transmissões ao vivo no período: as linhas de "Videos ao vivo" ficam com 0 e são escondidas no painel.
- A medida Visitas ao Perfil filtra a coluna `formato` ("Visitas ao perfil"), porque as três atividades de perfil dividem a mesma `metrica` (atividade_perfil).
- Toques no link da bio (6) e no endereço comercial (0) estão no arquivo, mas não aparecem no painel.
- As datas estão no formato padrão aaaa-mm-dd, o que reduz problemas de leitura em computadores com outra configuração regional.

---

## 3. Tabelas do modelo (Power BI)

Esquema em estrela. Relações 1:* com filtro em direção única. Ver `imagens/modelo_dados.png`.

| Tabela | Tipo | Grão (uma linha por...) | Origem |
|---|---|---|---|
| fEscalacoes | fato | pessoa, por função, por escala | aba Escalas, despivotada |
| fRepertorio | fato | música tocada em uma escala | aba Musicas |
| fInstagram | fato (isolada) | métrica e formato | CSV do Instagram |
| dEscalas | dimensão | escala (36) | gerada a partir da fEscalacoes |
| dVoluntarios | dimensão | voluntário (25) | aba Voluntarios (só codigo e equipe) |
| dFuncoes | dimensão | coluna de função da planilha (14), com nome amigável e ordem | digitada no Power BI |
| dCalendario | dimensão | dia | tabela calculada em DAX |
| _Medidas | apoio | — | tabela vazia que guarda as medidas |

Relações:
- `dEscalas[id_escala]` → `fEscalacoes[id_escala]`
- `dEscalas[id_escala]` → `fRepertorio[id_escala]`
- `dVoluntarios[codigo]` → `fEscalacoes[codigo_voluntario]`
- `dFuncoes[funcao]` → `fEscalacoes[funcao]`
- `dCalendario[data]` → `dEscalas[data]`

A `fInstagram` não tem relação com as outras tabelas: os dados do Instagram são totais do período, sem data por publicação, e por isso não respondem ao filtro de culto.

Os passos de transformação estão em `codigo/power_query_m.md`, e as medidas em `codigo/medidas_dax.md`.
