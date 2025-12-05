# Predicting Airplane Delays
Previsão de Atrasos de Aeronaves

O notebook contém:

1. Carregar os dados
- Fazer upload direto de arquivos .zip ou .csv no Colab (via files.upload()), ou carregar a partir do Google Drive.
- Ler os dados em um DataFrame pandas.

2. Exibir informações-chave
- Dimensão (.shape).
- Amostra (.head()).
- Tipos de variáveis (.info()).

3. Classificar colunas em numéricas × categóricas
- Identificar e separar as colunas por tipo.
- Apurar valores ausentes com .isnull().sum().

4. Gerar estatísticas descritivas
- Média, mediana, desvio-padrão, amplitude, etc.
- Usar .describe() e cálculos complementares quando necessário.

5. Inspecionar a variável-alvo (atraso)
- Distribuição geral.
- Proporção de atrasos > 15 min.
- Identificação de outliers.

6. Produzir no mínimo 2 visualizações
- Exemplo: histograma/KDE de atrasos.
- Exemplo: heatmap de correlações.

7. Registrar insights em células Markdown
- Destacar anomalias, colunas irrelevantes ou inconsistentes.
- Apontar hipóteses para tratamento futuro.

| Etapa | Ações mínimas requeridas | Funções/Ferramentas-chave | 
|------ | ------| ------|
| Carregamento seguro | Ler todos os .zip para um único DataFrame. | pd.read_csv, compression="zip", dtype= |
|     | Garantir que separador, decimal e codificação estejam corretos. |     |
|Visão geral da estrutura | Dimensão (shape). | df.shape, df.head(), df.info(), df.isna().sum() |
|    | Amostra (head, tail). |  |
|    | Tipos & nulos (info). |  |
| Tratamento de valores ausentes | Quantificar % de nulos por coluna. | isna, fillna, dropna, SimpleImputer |
|    | Definir estratégia: descartar, imputar (média/mediana/moda) ou criar flag de nulo.|     |
|    | Documentar sua decisão. |    |
| Conversão e limpeza de tipos |  Converter datas para datetime. | pd.to_datetime, astype, str.strip, replace |
|    | Garantir que atrasos estejam em formato numérico. |     |
|    | Corrigir categorias inconsistentes (ex.: “AA ” vs “AA”). |     |
| Feature engineering inicial | Criar coluna binária “Atraso > 15 min”. | np.where, dt.month, dt.dayofweek |
|    | Extrair mês, dia da semana, hora do horário de partida. |     |
|    | Calcular atraso absoluto = ArrDelay.abs(). |     |
| Filtragem e segmentação | Exemplos: voos de um aeroporto específico, somente atrasos > 0, temporadas alta/baixa. | query, boolean indexing |
|    | Usar filtros para análises específicas. |     |
| Estatísticas descritivas e outliers | describe() em numéricas. | describe, quantile, clip, skew, kurtosis |
|    | Identificar quartis e usar regra IQR (1,5×IQR) para flag de outlier. |     |
|    | Calcular skewness e kurtosis se necessário. |    |
| Visualizações exploratórias    | Distribuição dos atrasos: histplot, boxplot. | seaborn (histplot, boxplot, heatmap, barplot), plt.savefig |
|     | Heatmap de correlações para variáveis numéricas. |     |
|    | Barplot dos 10 aeroportos com maior média de atraso. |    |
|     |  Salvar figuras (.png) para inserir no Word.  |    |
| Documentação de insights | Em células Markdown, registrar anomalias, colunas irrelevantes, hipóteses (ex.: clima, horário de pico). | Markdown |
|     | Lista de colunas candidatas a remoção ou transformação posterior. |    |
| Salvar dataset limpo | Exportar df_clean para CSV ou Parquet para reutilizar no Step 3. | to_csv, to_parquet |
|     | Versão com e sem outliers, se aplicável. |     |


DICAS

Para facilitar sua pesquisa e aprendizado durante a prática 1, fique de olho em algumas dicas:

1. Busque informações sobre os seguintes tópicos nos capítulos anteriores, em tutoriais, vídeos ou documentação.
2. Variáveis em Python: Revisite como float, int e object são exibidos em pandas.Estruturas condicionais (if, elif, else): Busque exemplos que mostrem como tomar decisões no código, executando comandos diferentes conforme as respostas do usuário.
3. df.describe() & df.value_counts(): Geram estatísticas numéricas e frequências categóricas.
4. Visualizações básicas: sns.histplot, sns.boxplot, sns.heatmap
5. Tratamento de nulos: df.isna().sum(), fillna ou dropna com critério justificado.
6. Funções reutilizáveis: Crie def carregar_dados() ou def plot_distrib(col)
