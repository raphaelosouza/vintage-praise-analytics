# Medidas DAX — Vintage Praise Analytics

Todas as medidas ficam na tabela `_Medidas` do modelo. Elas estão organizadas pelos temas do painel. A seção 4 traz também a tabela de datas (`dCalendario`), criada em DAX.

**Tabelas usadas**
- `dEscalas`: uma linha por escala (culto).
- `fEscalacoes`: uma linha por pessoa, por função, por escala (formato longo, gerado no Power Query).
- `dFuncoes`: lista das funções.
- `fRepertorio`: uma linha por música tocada em cada escala.
- `fInstagram`: totais do painel do Instagram (90 dias), sem relação com as outras tabelas.

---

## 1. Visão geral e escalas

### Total de Escalas
Número de escalas (cultos) no período.
```dax
Total de Escalas =
COUNTROWS ( dEscalas )
```

### Voluntários
Número de voluntários diferentes que serviram.
```dax
Voluntários =
DISTINCTCOUNT ( fEscalacoes[codigo_voluntario] )
```

### Funções
Número de funções diferentes preenchidas, sem contar o diretor musical (ele é uma atribuição de liderança, não uma função no palco).
```dax
Funções =
VAR FuncoesUsadas =
    SUMMARIZE ( fEscalacoes, dFuncoes[funcao_nome] )
VAR SemDiretor =
    FILTER ( FuncoesUsadas, dFuncoes[funcao_nome] <> "Diretor musical" )
RETURN
    COUNTROWS ( SemDiretor )
```

### Faltas
Os dados de origem não registram faltas. O valor foi informado pela liderança: no período, não houve ausência sem aviso prévio. Ajustes feitos antes do culto (trocas e afastamentos planejados) não contam como falta.
```dax
Faltas =
0
```

### Cultos Servidos
Número de escalas diferentes em que o voluntário (ou o grupo filtrado) participou. Uma pessoa com duas funções no mesmo culto conta uma vez só.
```dax
Cultos Servidos =
DISTINCTCOUNT ( fEscalacoes[id_escala] )
```

### Vezes como Diretor Musical
Número de cultos em que o voluntário foi o diretor musical.
```dax
Vezes como Diretor Musical =
CALCULATE (
    [Cultos Servidos],
    dFuncoes[funcao_nome] = "Diretor musical"
)
```

### Pessoas por Escala
Média de voluntários diferentes por escala. Medida auxiliar, não usada nos visuais do painel; serve para consulta e análises futuras.
```dax
Pessoas por Escala =
AVERAGEX (
    dEscalas,
    [Voluntários]
)
```

---

## 2. Repertório

### Músicas Distintas
Número de músicas diferentes tocadas no período.
```dax
Músicas Distintas =
DISTINCTCOUNT ( fRepertorio[musica] )
```

### Total de Usos
Número total de vezes que alguma música foi tocada (cada repetição conta).
```dax
Total de Usos =
COUNTROWS ( fRepertorio )
```

---

## 3. Instagram

A tabela `fInstagram` guarda os totais do painel do Instagram em formato longo (colunas `metrica`, `formato` e `valor`). Cada medida filtra a linha que precisa.

### Visualizações
Total de visualizações no período (linha "Total", sem dividir por formato).
```dax
Visualizações =
CALCULATE (
    SUM ( fInstagram[valor] ),
    fInstagram[metrica] = "visualizacoes",
    fInstagram[formato] = "Total"
)
```

### Visualizadores
Contas diferentes que viram o conteúdo.
```dax
Visualizadores =
CALCULATE (
    SUM ( fInstagram[valor] ),
    fInstagram[metrica] = "visualizadores"
)
```

### Visitas ao Perfil
```dax
Visitas ao Perfil =
CALCULATE (
    SUM ( fInstagram[valor] ),
    fInstagram[formato] = "Visitas ao perfil"
)
```

### Seguidores
Total de seguidores, como o painel do Instagram informa.
```dax
Seguidores =
CALCULATE (
    SUM ( fInstagram[valor] ),
    fInstagram[metrica] = "seguidores_total"
)
```

### Visualizações por Formato
Visualizações divididas por formato (Reels, Posts, Stories). `KEEPFILTERS` tira a linha "Total" sem apagar o filtro de formato que vem do gráfico.
```dax
Visualizações por Formato =
CALCULATE (
    SUM ( fInstagram[valor] ),
    fInstagram[metrica] = "visualizacoes",
    KEEPFILTERS ( fInstagram[formato] <> "Total" )
)
```

### Interações por Formato
Interações por formato, como o painel do Instagram informa.
```dax
Interações por Formato =
CALCULATE (
    SUM ( fInstagram[valor] ),
    fInstagram[metrica] = "interacoes"
)
```

---

## 4. Tabela calculada: dCalendario

Tabela de datas criada em DAX. Ela é dinâmica: começa no primeiro dia do mês da primeira escala e termina no último dia do mês da última escala. Se novas escalas entrarem na planilha, o calendário se ajusta sozinho.

No modelo, a coluna de data gerada pelo `CALENDAR` (`Date`) foi renomeada para `data`.

```dax
dCalendario =
VAR DataInicio =
    DATE ( YEAR ( MIN ( dEscalas[data] ) ), MONTH ( MIN ( dEscalas[data] ) ), 1 )
VAR DataFim =
    EOMONTH ( MAX ( dEscalas[data] ), 0 )
RETURN
    ADDCOLUMNS (
        CALENDAR ( DataInicio, DataFim ),
        "Ano", YEAR ( [Date] ),
        "Mes_num", MONTH ( [Date] ),
        "Mes", FORMAT ( [Date], "mmm", "pt-BR" ),
        "Semana_ano", WEEKNUM ( [Date], 2 ),
        "Dia_semana", FORMAT ( [Date], "dddd", "pt-BR" ),
        "Fase", IF ( [Date] >= DATE ( 2026, 10, 18 ), "Com Pequeno Reino", "Antes do Pequeno Reino" )
    )
```

- `Semana_ano` usa semanas começando na segunda-feira (parâmetro `2`).
- `Fase` marca o início da escala do Pequeno Reino (18/10/2026), para comparar o antes e o depois.

### Coluna calculada: Semana_inicio
Data da segunda-feira de cada semana. É o eixo do gráfico "Escalas e pessoas por semana" (usado como eixo categórico, para mostrar uma coluna por semana).
```dax
Semana_inicio =
dCalendario[data] - WEEKDAY ( dCalendario[data], 2 ) + 1
```

---

## 5. Medidas de apoio para os cartões

Os cartões de Visualizações e Visualizadores usam versões em texto, para mostrar o número completo com ponto de milhar (36.582) em vez da abreviação automática do Power BI (36,58 mil).

### Visualizações (texto)
```dax
Visualizações (texto) =
FORMAT ( [Visualizações], "#,0", "pt-BR" )
```

### Visualizadores (texto)
```dax
Visualizadores (texto) =
FORMAT ( [Visualizadores], "#,0", "pt-BR" )
```
