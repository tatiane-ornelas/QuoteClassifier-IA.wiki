# 📘 Manual do Usuário – QuoteClassifier-IA


Este manual oferece uma visão clara e prática do uso do sistema **QuoteClassifier-IA**, abordando cada etapa desde o cadastro até a avaliação dos resultados.


## 🟢 Tela inicial


**Figura 01**

![Etapa 01](img/imagem01.png)


---

## 🔹 Etapa 1 – Definir o Escopo da Pesquisa


O primeiro passo consiste em descrever o **escopo da pesquisa** qualitativa. Esse escopo é fundamental para que os modelos baseados em linguagem possam entender o contexto da análise.


**Figura 02**

![Etapa 02](img/imagem02.png)


### 🔄 Transição da Etapa 1 para a Etapa 2


Após salvar o escopo, o sistema prossegue automaticamente para a próxima etapa.


**Figura 03**

![Etapa 03](img/imagem03.png)


---

## 🔹 Etapa 2 – Cadastro de Constructos


Nesta etapa, o usuário informa os **constructos teóricos** que serão utilizados como categorias para a classificação dos quotes.


### Opção A – Cadastro Manual


- Informe quantos constructos deseja cadastrar (máximo: 10);
- Para cada um, preencha os campos de **Nome** e **Definição**;
- Clique em **Salvar Constructos** ao finalizar.

**Figura 04**

![Etapa 04](img/imagem04.png)

### Opção B – Cadastro via Planilha


- Faça upload de um arquivo `.xlsx` contendo os constructos;
- O sistema exibirá os dados da planilha na tela;
- As colunas devem conter os títulos `Nome` e `Definição`.

**Figura 05**

![Etapa 05](img/imagem05.png)


---

## 🔹 Etapa 3 – Upload da Planilha com Quotes


O usuário carrega uma planilha com os trechos de entrevistas (quotes) que serão classificados.
Após o upload:
- Selecione a **coluna que contém os quotes**;
- Escolha a **coluna onde será salva a classificação gerada**.

**Figura 06**

![Etapa 06](img/imagem06.png)


---

## 🔹 Etapa 4 – Classificação com IA


Escolha o modelo de IA mais adequado ao seu objetivo de pesquisa:

- **EmbeddingQuoteClassifier** (sem custo);
- **openai-3.5** ou **openai-4.0** (modelos LLM);
- **HybridQuoteClassifier** (embeddings + LLM);
- **ConstructSimilarityClassifier** (baseado em similaridade direta).

**Figura 07**

![Etapa 07](img/imagem07.png)

### 🔎 Inclusão de Exemplos Anotados (opcional)
Para modelos LLM e híbridos, é possível fornecer uma planilha com exemplos.
Deve conter:
- Coluna `Quote`
- Coluna `Constructo`
- Coluna `Justificativa`

**Figura 08**

![Etapa 08](img/imagem08.png)

**Figura 09**

![Etapa 09](img/imagem09.png)

### ▶️ Iniciar Classificação com IA
- Clique em **Iniciar Classificação com IA**;
- Confirme ou recuse o modelo;
- Pode ser interrompido clicando em **Interromper Classificação**.

**Figura 10**

![Etapa 10](img/imagem10.png)

**Figura 11**

![Etapa 11](img/imagem11.png)


---

## 🔹 Etapa 5 – Avaliação dos Resultados


Com a classificação automática concluída, o sistema permite comparar com uma classificação manual.
- Faça o upload da planilha classificada;
- Selecione as colunas de classificação manual, automática e resultado (ou crie uma nova).

**Figura 12**

![Etapa 12](img/imagem12.png)

**Figura 13**

![Etapa 13](img/imagem13.png)

**Figura 14**

![Etapa 14](img/imagem14.png)


---

## 💬 Suporte com Assistente IA


Clique em **Preciso de Ajuda** para abrir o chat de assistência com IA. Você pode perguntar sobre qualquer etapa do processo.

**Figura 15**

![Etapa 15](img/imagem15.png)


---

## 📤 Acesso Direto à Avaliação


Se já possuir classificações (inclusive de outros sistemas), use o botão **Já tenho Classificações: Quero avaliar!**.

**Figura 16**

![Etapa 16](img/imagem16.png)


---

## ✅ Resultado Final


A planilha final inclui:
- Marcação de acertos/erros (Certa/Errada);
- Cálculo automático da acurácia final.

**Figura 17**

![Etapa 17](img/imagem17.png)