
# 📘 Manual do Usuário – QuoteClassifier-IA

Este manual oferece uma visão clara e prática do uso do sistema **QuoteClassifier-IA**, com orientações detalhadas sobre cada etapa do processo.

---

## 🟢 Tela Inicial

**Figura 01**  
![Figura 01](img/imagem01.png)

---

## 🔹 Etapa 1 – Definir o Escopo da Pesquisa

Na tela inicial, insira o escopo da sua pesquisa qualitativa. Esse campo serve para contextualizar a atuação da IA durante a classificação dos quotes.

**Figura 02**  
![Figura 02](img/imagem02.png)

---

## 🔄 Transição entre Etapas

Após salvar o escopo, o sistema avança automaticamente para o cadastro de constructos.

**Figura 03**  
![Figura 03](img/imagem03.png)

---

## 🔹 Etapa 2 – Cadastro de Constructos

Você pode cadastrar os constructos teóricos manualmente ou por planilha.

### 📝 Cadastro Manual

- Informe a quantidade de constructos (até 10).
- Preencha o **Nome** e a **Definição** de cada constructo.
- Clique em **Salvar constructos**.

**Figura 04**  
![Figura 04](img/imagem04.png)

### 📁 Cadastro por Planilha

- Faça upload de um arquivo `.xlsx` com colunas nomeadas `Nome` e `Definição`.
- A visualização dos dados carregados será exibida automaticamente.

**Figura 05**  
![Figura 05](img/imagem05.png)

---

## 🔹 Etapa 3 – Upload da Planilha com Quotes

Nesta etapa, você deve carregar a planilha que contém os quotes a serem classificados.

- Selecione a coluna com os quotes.
- Escolha a coluna onde a classificação será inserida.

**Figura 06**  
![Figura 06](img/imagem06.png)

---

## 🔹 Etapa 4 – Classificação com IA

Selecione o modelo de IA mais adequado à sua abordagem:

- `EmbeddingQuoteClassifier` – baseado em similaridade semântica.
- `openai-3.5` ou `openai-4.0` – modelos LLM com compreensão de contexto.
- `HybridQuoteClassifier` – combina embeddings com LLM.
- `ConstructSimilarityClassifier` – foca na proximidade com os constructos.

**Figura 07**  
![Figura 07](img/imagem07.png)

### 📌 Fornecer Exemplos Anotados (opcional)

Para modelos LLM e híbridos, você pode fornecer uma planilha com:

- `Quote`
- `Constructo`
- `Justificativa`

**Figura 08**  
![Figura 08](img/imagem08.png)

Após o upload, associe cada coluna corretamente e clique em **Confirmar exemplos**.

**Figura 09**  
![Figura 09](img/imagem09.png)

### ▶️ Iniciar a Classificação

- Clique em **Iniciar Classificação com IA**.
- Confirme ou revise o modelo selecionado.
- Você pode interromper o processo clicando em **Interromper Classificação**.

**Figura 10**  
![Figura 10](img/imagem10.png)

**Figura 11**  
![Figura 11](img/imagem11.png)

---

## 🔹 Etapa 5 – Avaliação dos Resultados

Compare a classificação automática com a classificação manual para avaliar a acurácia.

- Faça upload da planilha com classificações manuais.
- Selecione as colunas: `Classificação Manual`, `Classificação Automática`, e `Resultado`.
- Se desejar, crie uma nova coluna para o resultado (Certa/Errada).

**Figura 12**  
![Figura 12](img/imagem12.png)

**Figura 13**  
![Figura 13](img/imagem13.png)

Clique em **Avaliar Classificação**.

**Figura 14**  
![Figura 14](img/imagem14.png)

---

## 💬 Suporte com Assistente IA

Você pode acessar um chatbot de apoio clicando em **Preciso de Ajuda**.  
O assistente responde com base no escopo da pesquisa e nas etapas do sistema.

**Figura 15**  
![Figura 15](img/imagem15.png)

---

## 📤 Acesso Direto à Avaliação

Se você já tiver um arquivo com classificações automáticas e manuais, clique em:

**"Já tenho Classificações: Quero avaliar!"**

**Figura 16**  
![Figura 16](img/imagem16.png)

---

## ✅ Resultado Final

O sistema gera um arquivo `.xlsx` com:

- A classificação automática;
- A comparação com a classificação manual (Certa/Errada);
- A acurácia final informada no final da planilha.

**Figura 17**  
![Figura 17](img/imagem17.png)
