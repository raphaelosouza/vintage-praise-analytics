# Power Query (código M) — Vintage Praise Analytics

Este arquivo mostra como os dados brutos viram o modelo do painel. São 7 consultas:

| Consulta | Origem | Resultado |
|---|---|---|
| `fEscalacoes` | aba **Escalas** da planilha | uma linha por pessoa, por função, por escala (tabela fato) |
| `dEscalas` | a própria `fEscalacoes` | uma linha por escala (36) |
| `dVoluntarios` | aba **Voluntarios** da planilha | uma linha por voluntário (25), só com código e equipe |
| `dFuncoes` | tabela digitada no Power BI | uma linha por coluna de função da planilha, com nome amigável e ordem |
| `fRepertorio` | aba **Musicas** da planilha | uma linha por música tocada em cada escala |
| `fInstagram` | arquivo `instagram_resumo_90d.csv` | totais do painel do Instagram (sem relação com as outras tabelas) |
| `_Medidas` | tabela vazia | só guarda as medidas DAX |

A `dCalendario` não aparece aqui porque é uma tabela calculada em DAX.

**Sobre os caminhos dos arquivos:** no .pbix, as consultas leem a planilha original, que fica fora do repositório. Neste documento, o caminho foi trocado por `C:\...\`. A versão publicada da planilha é `dados/coleta_escalas_codigos.xlsx`.

Os comentários (`//`) foram acrescentados nesta documentação para explicar cada passo; o código em si é o mesmo do .pbix.

---

## fEscalacoes

A coleta foi feita em formato largo (uma linha por culto, uma coluna por função), porque é mais fácil de preencher e de conferir contra o LouveApp. Aqui ela vira formato longo, que é o que o modelo precisa.

```m
let
    // Lê a aba Escalas da planilha de coleta
    Origem = Excel.Workbook(File.Contents("C:\...\vintage_praise_coleta_escalas.xlsx"), null, true),
    Escalas_Sheet = Origem{[Item="Escalas",Kind="Sheet"]}[Data],
    #"Cabeçalhos Promovidos" = Table.PromoteHeaders(Escalas_Sheet, [PromoteAllScalars=true]),

    // Define o tipo de cada coluna
    #"Tipo Alterado" = Table.TransformColumnTypes(#"Cabeçalhos Promovidos",{{"id_escala", type text}, {"data", type date}, {"culto", type text}, {"voz_lead", type text}, {"backing_1", type text}, {"backing_2", type text}, {"violao", type text}, {"teclado", type text}, {"guitarra", type text}, {"baixo", type text}, {"bateria", type text}, {"cajon", type text}, {"gaita", type text}, {"sonoplasta", type text}, {"roadie 1", type text}, {"roadie 2", type text}, {"diretor_musical", type text}, {"observacao", type text}}),

    // Remove as linhas vazias do modelo de preenchimento
    #"Linhas Filtradas" = Table.SelectRows(#"Tipo Alterado", each ([id_escala] <> "")),

    // Padroniza os nomes das colunas de roadie (sem espaço)
    #"Colunas com Nome Mudado" = Table.RenameColumns(#"Linhas Filtradas",{{"roadie 1", "roadie_1"}, {"roadie 2", "roadie_2"}}),

    // Despivota: cada coluna de função vira uma linha (função + código do voluntário).
    // Funções vazias naquele culto não geram linha.
    #"Outras Colunas Convertidas Em Valores" = Table.UnpivotOtherColumns(#"Colunas com Nome Mudado", {"id_escala", "data", "culto", "observacao"}, "Atributo", "Valor"),
    #"Colunas com Nome Mudado1" = Table.RenameColumns(#"Outras Colunas Convertidas Em Valores",{{"Atributo", "funcao"}, {"Valor", "codigo_voluntario"}})
in
    #"Colunas com Nome Mudado1"
```

---

## dEscalas

A dimensão de escalas nasce da própria tabela fato, sem ler a planilha de novo: fica só com os dados do culto e remove as repetições.

```m
let
    Origem = fEscalacoes,
    #"Outras Colunas Removidas" = Table.SelectColumns(Origem,{"id_escala", "data", "culto", "observacao"}),
    #"Duplicados Removidos" = Table.Distinct(#"Outras Colunas Removidas")
in
    #"Duplicados Removidos"
```

---

## dVoluntarios

```m
let
    Origem = Excel.Workbook(File.Contents("C:\...\vintage_praise_coleta_escalas.xlsx"), null, true),
    Voluntarios_Sheet = Origem{[Item="Voluntarios",Kind="Sheet"]}[Data],
    #"Cabeçalhos Promovidos" = Table.PromoteHeaders(Voluntarios_Sheet, [PromoteAllScalars=true]),

    // ATENÇÃO: funcoes_habituais existe só na planilha original (não publicada).
    // Para usar a cópia publicada (dados/coleta_escalas_codigos.xlsx), retire essa
    // coluna dos passos "Tipo Alterado" e "Colunas Removidas".
    #"Tipo Alterado" = Table.TransformColumnTypes(#"Cabeçalhos Promovidos",{{"codigo", type text}, {"equipe", type text}, {"funcoes_habituais", type text}, {"vezes_em_funcoes", Int64.Type}, {"escalas_distintas", Int64.Type}, {"vezes_diretor_musical", Int64.Type}}),

    // Remove as linhas sem voluntário
    #"Linhas Filtradas" = Table.SelectRows(#"Tipo Alterado", each ([equipe] <> null)),

    // Remove as colunas de conferência calculadas no Excel (o painel calcula tudo em DAX)
    #"Colunas Removidas" = Table.RemoveColumns(#"Linhas Filtradas",{"vezes_em_funcoes", "escalas_distintas", "vezes_diretor_musical", "funcoes_habituais"})
in
    #"Colunas Removidas"
```

---

## dFuncoes

Tabela digitada direto no Power BI (**Inserir dados**). Ela liga o nome técnico de cada coluna da planilha a um nome amigável e define a ordem das funções nos gráficos. As duas colunas de backing vocal e as duas de roadie apontam para o mesmo nome, para contar como uma função só.

```m
let
    Origem = Table.FromRows(Json.Document(Binary.Decompress(Binary.FromText("hZFNbsIwEIWvEmXNokn/6JYisW+rbCIUTW0XDTie1PlRxXU4ChfDGdsERCVW8+a9z5qRpyzTn94IoHQWRGWoVq5Tvz02oyArVZ2uZ2U60L7SCqQzC9onjUUjsAHt+gUYCa5mDH6D2KHZVBknrJOBxBWZX5H5XXJA0rxm4cTxQBfAIwOdEhrk6H+dVSSemNj02IG1o7GaZGSew0L451/G6tOXkHbKon81KU+8MiFgS8Z176HGdO43ADd2HB9qTN84bclQo6Hl6PPfhidmD4xbAomKP/mD5S2YXYL5XVCiVR3Zqu5b9DdYeieZnPOl3VnWJw==", BinaryEncoding.Base64), Compression.Deflate)), let _t = ((type nullable text) meta [Serialized.Text = true]) in type table [Coluna1 = _t, Coluna2 = _t, Coluna3 = _t, Coluna4 = _t]),
    #"Tipo Alterado" = Table.TransformColumnTypes(Origem,{{"Coluna1", type text}, {"Coluna2", type text}, {"Coluna3", type text}, {"Coluna4", type text}}),
    #"Cabeçalhos Promovidos" = Table.PromoteHeaders(#"Tipo Alterado", [PromoteAllScalars=true]),
    #"Tipo Alterado1" = Table.TransformColumnTypes(#"Cabeçalhos Promovidos",{{"funcao", type text}, {"funcao_nome", type text}, {"equipe", type text}, {"ordem", Int64.Type}})
in
    #"Tipo Alterado1"
```

O texto codificado acima é como o Power BI guarda os dados digitados. Conteúdo da tabela:

| funcao | funcao_nome | equipe | ordem |
|---|---|---|---|
| voz_lead | Voz principal | Banda | 1 |
| backing_1 | Backing vocal | Banda | 2 |
| backing_2 | Backing vocal | Banda | 2 |
| violao | Violão | Banda | 3 |
| teclado | Teclado | Banda | 4 |
| guitarra | Guitarra | Banda | 5 |
| baixo | Baixo | Banda | 6 |
| bateria | Bateria | Banda | 7 |
| cajon | Cajon | Banda | 8 |
| gaita | Gaita | Banda | 9 |
| sonoplasta | Sonoplasta | Sonoplastia | 10 |
| roadie_1 | Roadie | Sonoplastia | 11 |
| roadie_2 | Roadie | Sonoplastia | 11 |
| diretor_musical | Diretor musical | Banda | 12 |

---

## fRepertorio

```m
let
    // Lê a aba Musicas da planilha de coleta
    Origem = Excel.Workbook(File.Contents("C:\...\vintage_praise_coleta_escalas.xlsx"), null, true),
    Musicas_Sheet = Origem{[Item="Musicas",Kind="Sheet"]}[Data],
    #"Cabeçalhos Promovidos" = Table.PromoteHeaders(Musicas_Sheet, [PromoteAllScalars=true]),
    #"Tipo Alterado" = Table.TransformColumnTypes(#"Cabeçalhos Promovidos",{{"id_escala", type text}, {"ordem", type any}, {"musica", type text}, {"artista", type text}, {"Fonte", type text}}),

    // Remove as linhas sem música
    #"Linhas Filtradas" = Table.SelectRows(#"Tipo Alterado", each ([musica] <> null)),

    // A coluna "ordem" não foi preenchida na coleta
    #"Colunas Removidas" = Table.RemoveColumns(#"Linhas Filtradas",{"ordem"}),

    // Padroniza o nome da coluna (minúsculas, como as demais)
    #"Colunas com Nome Mudado" = Table.RenameColumns(#"Colunas Removidas",{{"Fonte", "fonte"}})
in
    #"Colunas com Nome Mudado"
```

---

## fInstagram

O Instagram não oferece um CSV exportável com estes totais; o arquivo foi montado a partir do painel do aplicativo, já no formato longo (uma linha por métrica e formato).

```m
let
    Origem = Csv.Document(File.Contents("C:\...\instagram_resumo_90d.csv"),[Delimiter=",", Columns=6, Encoding=65001, QuoteStyle=QuoteStyle.None]),
    #"Cabeçalhos Promovidos" = Table.PromoteHeaders(Origem, [PromoteAllScalars=true]),
    #"Tipo Alterado" = Table.TransformColumnTypes(#"Cabeçalhos Promovidos",{{"periodo_inicio", type date}, {"periodo_fim", type date}, {"metrica", type text}, {"formato", type text}, {"valor", Int64.Type}, {"observacao", type text}})
in
    #"Tipo Alterado"
```

---

## _Medidas

Tabela vazia criada com **Inserir dados**. A coluna `Coluna1` fica escondida; a tabela só serve para agrupar as medidas DAX num lugar.

```m
let
    Origem = Table.FromRows(Json.Document(Binary.Decompress(Binary.FromText("i44FAA==", BinaryEncoding.Base64), Compression.Deflate)), let _t = ((type nullable text) meta [Serialized.Text = true]) in type table [Coluna1 = _t]),
    #"Tipo Alterado" = Table.TransformColumnTypes(Origem,{{"Coluna1", type text}})
in
    #"Tipo Alterado"
```
