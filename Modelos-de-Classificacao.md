# 🤖 Modelos de Classificação

## 🔹 EmbeddingQuoteClassifier
- Baseado em SentenceTransformer ('MiniLM-L6-v2');
- Similaridade de cosseno entre quote e constructos;
- Rápido, offline e sem custo.

## 🔹 LLMQuoteClassifier
- Usa OpenAI GPT-3.5 ou GPT-4 via LangChain;
- Prompt com escopo, constructos e quote;
- Gera classificação e justificativa.

## 🔹 HybridQuoteClassifier
- Usa embeddings para selecionar top-N constructos;
- Usa LLM (ex: GPT-4) para decisão contextual;
- Balanceia precisão e custo.

## 🔹 ConstructSimilarityClassifier
- Comparação direta entre quote e constructos;
- Baseado em GPT com prompt sem escopo;
- Útil como baseline ou em poucos constructos.

## 💸 Custos Estimados (por quote)
| Modelo                    | Custo Médio | Usa exemplos? |
|---------------------------|-------------|----------------|
| EmbeddingQuoteClassifier | R$ 0,00     |  ❌             |
| openai-3.5               | R$ 0,005–0,02| ✅             |
| openai-4                 | R$ 0,02–0,08 | ✅             |
| HybridQuoteClassifier    | R$ 0,02–0,05 | ✅             |
| ConstructSimilarity      | R$ 0,03–0,06 | ✅             |
