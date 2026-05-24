POSTECH - Tech Challenge - Fase 5

Análise de Sentimento: Reclamações Bancárias (CFPB)

Desenvolver um modelo de Inteligência Artificial capaz de classificar o sentimento de narrativas reais de reclamações financeiras,
utilizando técnicas avançadas de Processamento de Linguagem Natural (NLP).

Arquitetura final do Modelo
Base: BERT-base-uncased (Hugging Face Transformers).
Modelo final treinado no Kaggle com CUDA GPU T4 x2
Janela de Contexto de 512 tokens.
Métricas Finais: * Acurácia Global: 95%
Recall: 99%.
F1-Score: 0.95.

Como o projeto foi executado

1 - Carregamento inicial e limpeza no notebook Jupyter:

- Inspeção dos dados e exploração dos dados
- Limpeza de linhas vazias de nulas
- Tratamento da coluna 'Consumer Complaint' para permitir o aprendizado.

2 - Classificação da coluna sentimento no notebook Colab:

- A sequencia foi no Colab devido a limitação de processamento de maquina local;
- Utilizamos o modelo léxico Vader para classificar inicialmente em positivos e negativas;
- Verificamos que muitos frases negativas foram classificadas como positivas;
- Utilizamos a nuvem de palavras para verificar os principais termos negativos que constavam nas positivas e 
  começamos um ajuste manual na rotulação;
- Fizemos graficos para identificar as principais queixas.

3 - Utilização do modelo BERT no Kaggle:

- A sequencia foi no Kaggle devido a maior disponibilidade para uso de GPU;
- O modelos treinado e refinado manualmente no Colab foi colocado para treinamento no BERT;
- Após treinamento e classificação em uma amostra estratificada, utilizamos a nuvem de palavras para verificar 
  a existencia de termos de 'dor e reclamação' classificados como positivo;
- Utilizamos um novo ajuste manual nos rotulos retirando do positivo todas as reclamaçoes que contiam tais termos;
- Aumentamos o numero de tokens, visto que identificamos algumas reclamações com diversas linhas;
- Ajustamos o limiar a probabilidade do modelo para 0.6;
- Foi feita uma nova amostragem e treinado novamente o modelo BERT, chegando nas metricas apresentadas no trabalho.

4 - Conteúdo do Repositório

- Notebooks utilizados
- Ultimo dataset classificado
- Arquivos de métrica de desenho e matriz de confusão
- Arquivos de exemplos de reclassificação (reclassificacao_bert_512.txt)
  e amostras de 5 casos positivos e negativos para conferência qualitativa (consulta_detalhada_v512.txt).

5 - Pesos do modelo BERT devido a limitação de espaço pode ser encontrados diretamente no notebook Kaggle:
    (https://www.kaggle.com/code/danielfernandes2999/tech-5-recuperado).

6 - Atualização: Validação em Produção (Dados de Abril de 2026)

Para teste, após a conclusão da Fase 5, submetemos o modelo treinado a um teste com uma base de dados 100% inédita
(dados de Abril de 2026), simulando o modelo em produção.

Resultados da Triagem (3.437 novas reclamações):
Classe 0 (Negativo): 3.209 casos.
Classe 1 (Positivo): 228 casos.

Conteúdo disponivel na pasta Atualizacao:

- Notebook atualizado (4_tech_5_Producao_Validacao_Kaggle.ipynb).
- Painel da apresentação (painel_fraudes_processos.png)
- Arquivo para análise de 5 exemplos positivos e 5 negativos (consulta_detalhada_apresentacao_v512.txt)
- Dataset utilizado (dfapresentacao_sentimento_bert_v512.parquet).    
