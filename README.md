# 📊 Métricas de Classificação com Geração Automática de Insights

Este projeto tem como objetivo **calcular e interpretar as principais métricas de avaliação** de modelos de classificação binária, como acurácia, sensibilidade, especificidade, precisão e F-score. A matriz de confusão é **gerada de forma aleatória**, e o usuário pode clicar em um botão interativo para **recalcular os dados e obter novos insights automaticamente**.

---

## 🎯 Objetivos

- Calcular métricas de desempenho de um classificador com base em uma matriz de confusão.
- Gerar essa matriz randomicamente para simular diferentes cenários.
- Fornecer **interpretações automáticas** (insights) com base nos resultados obtidos.
- Apresentar os dados em **tabela e gráfico de barras** para melhor visualização.
- Permitir **interatividade** com o usuário via botão em notebooks Jupyter/Google Colab.

---

## 📌 Métricas Calculadas

- **Acurácia**: Proporção total de previsões corretas.  
- **Sensibilidade (Recall)**: Capacidade do modelo de identificar corretamente os positivos.  
- **Especificidade**: Capacidade do modelo de identificar corretamente os negativos.  
- **Precisão**: Proporção de positivos previstos que realmente são positivos.  
- **F-score**: Média harmônica entre precisão e sensibilidade.

---

## 🚀 Como Usar no Google Colab

1. Abra o Google Colab: [https://colab.research.google.com/](https://colab.research.google.com/)
2. Copie e cole o código do script Python completo no notebook.
3. Execute a célula.
4. Clique no botão **"Gerar Nova Matriz"** para criar novos dados e visualizar métricas e insights.

---

## 📈 Exemplo de Saída
### Matriz de Confusão
- VP (Verdadeiro Positivo): 87
- FN (Falso Negativo): 12
- FP (Falso Positivo): 7
- VN (Verdadeiro Negativo): 95
- Total de Elementos (N): 201

### Tabela de Métricas

| Métrica              | Valor   |
|----------------------|---------|
| Sensibilidade        | 0.8788  |
| Especificidade       | 0.9314  |
| Acurácia             | 0.9005  |
| Precisão             | 0.9256  |
| F-score              | 0.9016  |

### 🔍 Insights Gerados

- ✅ O modelo possui **alta acurácia**, indicando um bom desempenho geral.  
- ✅ **Alta sensibilidade (recall)**: o modelo identifica bem os casos positivos.  
- ✅ **Alta especificidade**: o modelo identifica bem os negativos.  
- ✅ **Alta precisão**: a maioria das previsões positivas estão corretas.  
- ✅ **F1-Score elevado**: equilíbrio excelente entre precisão e sensibilidade.

---

## 🛠️ Tecnologias Utilizadas

- `Python 3`
- `pandas` – para manipulação de dados
- `matplotlib` – para visualização gráfica
- `ipywidgets` – para interatividade com botão
- `IPython.display` – para exibição de Markdown e resultados formatados

---

## 📚 Conceitos Abordados

- Avaliação de modelos de machine learning
- Métricas de classificação binária
- Interatividade em notebooks Jupyter
- Interpretação automática de métricas

---

## ✍️ Autor

Roberta Schmidt  
Projeto desenvolvido com apoio do ChatGPT (OpenAI)

---

## 📄 Licença

Este projeto está licenciado sob a [MIT License](LICENSE).

