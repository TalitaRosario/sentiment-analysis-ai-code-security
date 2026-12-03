# Análise de Sentimentos sobre Percepções de Segurança em Códigos Gerados por Inteligência Artificial

Este repositório reúne os códigos e experimentos desenvolvidos durante meu Trabalho de Conclusão de Curso (TCC) em Ciências Exatas e Tecnológicas, na Universidade Federal do Recôncavo da Bahia (UFRB). A pesquisa foi realizada em 2025 e apresentada no início de 2026.

## Sobre a pesquisa

A crescente utilização de modelos de linguagem de grande escala (LLMs) na geração de código tem levantado discussões sobre a segurança e a confiabilidade dos sistemas desenvolvidos com auxílio de inteligência artificial.

Esta pesquisa tem como objetivo investigar as percepções expressas em discussões no Reddit sobre a segurança de códigos gerados por IA, utilizando técnicas de Processamento de Linguagem Natural (PLN) e aprendizado de máquina para classificar sentimentos em três categorias: **negativo, neutro e positivo**.

Foram implementadas e avaliadas três abordagens de classificação, com diferentes níveis de complexidade, buscando identificar aquela com maior capacidade de generalização no domínio de cibersegurança.

## Modelos implementados

| Notebook | Modelo | Descrição |
| --- | --- | --- |
| [modeloNavieBayes.ipynb](modeloNavieBayes.ipynb) | Naive Bayes | Classificador Multinomial Naive Bayes com representação textual TF-IDF, unigramas, bigramas e validação cruzada de 10 folds. |
| [modelo_LSTM_cybersecury.ipynb](modelo_LSTM_cybersecury.ipynb) | BiLSTM | Rede neural bidirecional LSTM com embeddings extraídos do modelo `bert-base-cased` e camada de classificação Softmax. |
| [modeloBert.ipynb](modeloBert.ipynb) | CySecBERT | Fine-tuning do modelo `markusbayer/CySecBERT`, pré-treinado no domínio de cibersegurança, para classificação de sentimentos. |

## Conjuntos de dados

A metodologia utiliza dois conjuntos de dados distintos:

### D1 — Cibersegurança geral

Originado do [Cybersec Topic Classification Dataset](https://huggingface.co/datasets/naufalso/cybersec-topic-classification-dataset), disponível no Hugging Face. Inicialmente, foram selecionadas 164.750 amostras relacionadas à cibersegurança. Após o processamento, a rotulagem e o balanceamento, foram utilizadas 42.039 amostras, distribuídas igualmente entre as três classes:

| Sentimento | Quantidade |
| --- | ---: |
| Negativo | 14.013 |
| Neutro | 14.013 |
| Positivo | 14.013 |
| **Total** | **42.039** |

A rotulagem final de D1 foi realizada com o modelo `twitter-roberta-base-sentiment`. Esse conjunto foi utilizado no treinamento e na avaliação comparativa dos modelos.

### D2 — Segurança de códigos gerados por IA

Construído especificamente para a pesquisa por meio de web scraping no Reddit, contendo 1.940 instâncias, das quais 107 são postagens e 1.833 são comentários.

Esse conjunto foi utilizado para avaliar a capacidade de generalização do modelo selecionado e investigar as percepções sobre a segurança de códigos gerados por inteligência artificial.

## Metodologia

1. Seleção e coleta dos conjuntos de dados.
2. Limpeza, pré-processamento, rotulagem e balanceamento dos dados de treinamento.
3. Treinamento dos modelos Naive Bayes, BiLSTM e CySecBERT.
4. Avaliação comparativa por acurácia, precisão, recall, F1-score e matrizes de confusão.
5. Seleção do modelo com melhor desempenho.
6. Validação e aplicação do modelo selecionado ao conjunto D2.
7. Análise da distribuição dos sentimentos e dos erros de classificação.

## Resultados

### Comparação dos modelos em D1

Resultados consolidados na Tabela 4 do TCC:

| Modelo | Acurácia | Precisão | Recall | F1-score |
| --- | ---: | ---: | ---: | ---: |
| Naive Bayes | 65% | 65% | 65% | 64% |
| BiLSTM | 69% | 69% | 69% | 68% |
| **CySecBERT** | **81%** | **81%** | **81%** | **80%** |

O CySecBERT apresentou o melhor desempenho entre as abordagens avaliadas, com ganho de 16 pontos percentuais de acurácia em relação ao Naive Bayes e de 12 pontos percentuais em relação à BiLSTM.

### Generalização para D2

Na avaliação realizada sobre uma amostra de D2, o CySecBERT obteve 75% de acurácia, 78% de precisão, 75% de recall e 73% de F1-score.

Após a validação, o modelo foi aplicado ao conjunto D2 completo, produzindo a seguinte distribuição:

| Sentimento | Ocorrências | Percentual |
| --- | ---: | ---: |
| Negativo | 962 | 49,59% |
| Neutro | 385 | 19,85% |
| Positivo | 593 | 30,57% |

Os resultados indicaram predominância de sentimentos negativos no corpus analisado, evidenciando preocupações recorrentes sobre a segurança de códigos gerados por IA. A análise qualitativa identificou limitações relacionadas à interpretação de ironia e sarcasmo.

A pesquisa analisa percepções expressas em textos, e não a presença efetiva de vulnerabilidades nos códigos gerados.

## Tecnologias utilizadas

- Python e Google Colab
- Pandas e NumPy
- Scikit-learn
- TensorFlow e Keras
- PyTorch
- Hugging Face Transformers e Datasets
- Matplotlib e Seaborn

## Como executar

1. Abra o notebook desejado no Google Colab, a partir do arquivo `.ipynb` deste repositório.
2. Para os modelos BiLSTM e CySecBERT, recomenda-se selecionar um ambiente de execução com GPU.
3. Execute as células de instalação das dependências e montagem do Google Drive.
4. Disponibilize os conjuntos de dados pré-processados e ajuste a variável `DRIVE_FOLDER` conforme o local de armazenamento dos arquivos.
5. Execute as células de preparação dos dados, treinamento e avaliação na ordem apresentada no notebook.

Os notebooks Naive Bayes e BiLSTM utilizam o arquivo `df_hugging_balanceado.pkl`, lido com `pd.read_csv`, enquanto o CySecBERT utiliza `df_hugging_final.pkl`, lido com `pd.read_pickle`. Os formatos reais dos arquivos devem corresponder aos respectivos métodos de leitura.

A reprodução integral dos experimentos depende da disponibilidade dos datasets processados e de um ambiente compatível com as bibliotecas utilizadas. As etapas de coleta, rotulagem e aplicação em D2 são descritas no TCC e não devem ser confundidas com o conteúdo dos três notebooks de treinamento.

## Trabalhos futuros

- Ampliação do conjunto de dados específico sobre segurança de códigos gerados por IA.
- Investigação de abordagens para identificação de ironia e sarcasmo.
- Aplicação dos resultados em ferramentas de apoio à tomada de decisão sobre o uso de IA na geração de código.

## Informações acadêmicas

**Autora:** Talita Rosário Santos  
**Instituição:** Universidade Federal do Recôncavo da Bahia (UFRB)  
**Centro:** Centro de Ciências Exatas e Tecnológicas (CETEC)  
**Curso:** Bacharelado em Ciências Exatas e Tecnológicas  
**Período da pesquisa:** 2025  
**Apresentação do TCC:** início de 2026

## Referência

SANTOS, Talita Rosário. **Análise de Sentimentos sobre Percepções de Segurança em Códigos Gerados por Inteligência Artificial**. Trabalho de Conclusão de Curso (Bacharelado em Ciências Exatas e Tecnológicas) — Universidade Federal do Recôncavo da Bahia, Cruz das Almas, 2026.
