# Classificação de sentimento de avaliações

Este projeto contém um notebook de exemplo para treinamento de um modelo simples de análise de sentimento em português.

## Objetivo

Prever a classe `positivo` ou `negativo` de uma avaliação textual usando bag of words e regressão logística.

## Arquivos

| Arquivo | Descrição |
|---|---|
| `NLP-1.ipynb` | Notebook com carga dos dados, vetorização, treinamento e avaliação. |
| `dataset_avaliacoes.csv` | Conjunto de 15.501 avaliações e seus rótulos de sentimento. |

## Dados

O arquivo `dataset_avaliacoes.csv` possui as seguintes colunas:

- `ID_avaliacao`: identificador da avaliação.
- `avaliacao`: texto usado como entrada do modelo.
- `nota`: nota numérica associada à avaliação.
- `sentimento`: variável-alvo, com os valores `positivo` ou `negativo`.

Não há valores nulos nas colunas. O conjunto contém 7.890 avaliações positivas e 7.611 negativas.

## Pipeline

1. Ler o CSV com `pandas`.
2. Transformar `avaliacao` em uma matriz esparsa com `CountVectorizer`.
3. Limitar o vocabulário às 50 palavras mais frequentes.
4. Dividir os dados em 75% para treino e 25% para teste.
5. Treinar `LogisticRegression`.
6. Medir a acurácia no conjunto de teste.

O modelo registrado no notebook obteve acurácia aproximada de `0.7982` (79,82%).

## Execução

Execute o notebook a partir deste diretório para que `dataset_avaliacoes.csv` seja encontrado corretamente:

```bash
cd sentimentos
../.venv/bin/python -m pip install pandas numpy matplotlib seaborn scikit-learn
```

Em seguida, abra `NLP-1.ipynb` no VS Code ou no Jupyter e selecione o kernel `.venv`.

## Configuração utilizada

- `CountVectorizer(lowercase=False, max_features=50)`
- `train_test_split(..., random_state=4978)`
- `LogisticRegression()` com os parâmetros padrão da versão instalada

## Limitações

O modelo não considera a ordem das palavras nem o contexto completo. Além disso, o conjunto está limitado às 50 palavras mais frequentes e não aplica normalização textual. Para melhorar o resultado, podem ser testados TF-IDF, n-gramas, normalização de caixa e validação cruzada.
