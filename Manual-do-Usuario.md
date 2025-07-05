# 📘 Manual do Usuário – QuoteClassifier-IA


## 📘 Manual do Usuário – QuoteClassifier-IA

Este manual oferece uma visão clara e prática do uso do sistema QuoteClassifier-IA, abordando cada etapa desde o cadastro até a avaliação dos resultados.

**Figura 01**

![Figura 01](img/imagem01.png)


## 🟢 Tela inicial



**Figura 02**

![Figura 02](img/imagem02.png)


## Etapa 1: Definir o Escopo da Pesquisa

O primeiro passo consiste em descrever o escopo da pesquisa qualitativa. Esse escopo é fundamental para que os modelos baseados em linguagem possam entender o contexto da análise.

Ao preencher o campo de escopo e clicar em Salvar escopo, o sistema prossegue automaticamente para a Etapa 2.

**Figura 03**

![Figura 03](img/imagem03.png)


## 🔹 Etapa 2 – Cadastro de Constructos

Nesta etapa, o usuário informa os constructos teóricos que serão utilizados como categorias para a classificação dos quotes.

**Opção A – Cadastro Manual**

- Informe quantos constructos deseja cadastrar (máximo: 10);
- Para cada um, preencha os campos de Nome e Definição;
- Clique em Salvar Constructos ao finalizar.

**Opção B – Cadastro via Planilha**

- Faça upload de um arquivo `.xlsx` contendo os constructos;
- Assim que o arquivo é colocado, o sistema exibirá os dados da planilha na tela;
- As colunas devem conter `Nome` e `Definição`.

**Figura 04**

![Figura 04](img/imagem04.png)


## 🔹 Etapa 3 – Upload da Planilha com Quotes

O usuário carrega uma planilha com os trechos de entrevistas (quotes) que serão classificados.

Após o upload:

- Selecione a coluna que contém os quotes;
- Escolha a coluna onde será salva a classificação gerada.

Faça a associação entre as colunas da planilha e o que o sistema espera.

Após definir as colunas, aparece a Etapa 4.

**Figura 05**

![Figura 05](img/imagem05.png)


## 🔹 Etapa 4 – Classificação com IA

Escolha o modelo de IA mais adequado ao seu objetivo de pesquisa:

- `EmbeddingQuoteClassifier` (sem custo);
- `openai-3.5` ou `openai-4.0` (modelos LLM);
- `HybridQuoteClassifier` (embeddings + LLM);
- `ConstructSimilarityClassifier` (baseado em similaridade direta).

**Figura 06**

![Figura 06](img/imagem06.png)


## 🔎 Inclusão de Exemplos Anotados (opcional)

Para modelos LLM e híbridos, é possível fornecer uma planilha com exemplos. Deve conter:

- Coluna `Quote`
- Coluna `Constructo`
- Coluna `Justificativa`

Após carregar a planilha, associe as colunas corretamente.

Clique em **Confirmar Exemplos** para visualizar os dados interpretados pela IA.

**Figura 07**

![Figura 07](img/imagem07.png)


## ▶️ Iniciar Classificação com IA

- Clique em **Iniciar Classificação com IA**;
- Confirme ou recuse o modelo;
- O processo pode ser interrompido clicando em **Interromper Classificação**.

Se clicar em **Não**, será possível escolher outro modelo e reiniciar.

Se clicar em **Sim**, o processo começa imediatamente.

**Figura 10**

![Figura 10](img/imagem10.png)


## Etapa 5 – Avaliação dos Resultados

Com a classificação automática concluída, o sistema permite comparar com uma classificação manual.

- Faça o upload da planilha com os dados da classificação e da anotação manual;
- Selecione as colunas de classificação manual, automática e resultado (ou crie uma nova);
- Clique em **Avaliar Classificação**.

> Antes de fazer o upload, abra a planilha e garanta que as informações estejam corretamente organizadas.

Após a avaliação, será possível baixar a planilha com os resultados célula a célula e um relatório em PDF com os dados gerais.

**Figura 13**

![Figura 13](img/imagem13.png)


## 💬 Suporte com Assistente IA

No topo da tela, clique em **Preciso de Ajuda** para abrir o chat com IA. Você pode tirar dúvidas sobre os modelos e o uso da ferramenta.

**Figura 16**

![Figura 16](img/imagem16.png)


## 📤 Acesso Direto à Avaliação

Se já possuir classificações (inclusive de outros sistemas), clique em **Já tenho Classificações: Quero avaliar!** para pular direto para a avaliação.

**Figura 17**

![Figura 17](img/imagem17.png)
