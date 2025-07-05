# 📘 Manual do Usuário – QuoteClassifier-IA

Este manual oferece uma visão clara e prática do uso do sistema **QuoteClassifier-IA**, com orientações detalhadas sobre cada etapa do processo.


---


## 🟢 Tela Inicial

📘  Manual do Usuário – QuoteClassifier-IA

Este manual oferece uma visão clara e prática do uso do sistema  QuoteClassifier-IA , abordando cada etapa desde o cadastro até a avaliação dos resultados.

🟢  Tela inicial


---

## 🔹 Etapa 1 – Definir o Escopo da Pesquisa



O primeiro passo consiste em descrever o  escopo da pesquisa  qualitativa. Esse escopo é fundamental para que os modelos baseados em linguagem possam entender o contexto da análise.

Ao preencher o campo de escopo e clicar em  Salvar escopo , o sistema prossegue automaticamente para a Etapa 2.

🔹  Etapa 2 – Cadastro de Constructos

Nesta etapa, o usuário informa os  constructos teóricos  que serão utilizados como categorias para a classificação dos quotes.

Opção A – Cadastro Manual

Informe quantos constructos deseja cadastrar (máximo: 10);

Para cada um, preencha os campos de  Nome  e  Definição ;

Clique em  Salvar Constructos  ao finalizar.

Opção B – Cadastro via Planilha

Faça upload de um arquivo  .xlsx  contendo os constructos;

Assim que o arquivo é colocado, aparece para o usuário o conteúdo do arquivo na tela.   O sistema exibirá os dados da planilha na tela;   As colunas devem conter  Nome  e  Definição .

🔹  Etapa 3 – Upload da Planilha com Quotes

O usuário carrega uma planilha com os trechos de entrevistas (quotes) que serão classificados.

Após o upload:

Selecione a  coluna que contém os quotes ;

Escolha a  coluna onde será salva a classificação gerada

Faça a adequada associação entre as colunas da planilha e o  que o sistema espera.

Após definir as colunas de quotes e classificação, aparece a etapa 4 .

🔹  Etapa 4 – Classificação com IA

Escolha o modelo de IA mais adequado ao seu objetivo de pesquisa:

EmbeddingQuoteClassifier  (sem custo);

openai-3.5  ou  openai-4.0  (modelos LLM);

HybridQuoteClassifier  (embeddings + LLM);

ConstructSimilarityClassifier  (baseado em similaridade direta).

🔎  Inclusão de Exemplos Anotados (opcional)

Para modelos LLM e híbridos, é possível fornecer uma planilha com exemplos. Deve conter:

Coluna  Quote

Coluna  Constructo

Coluna  Justificativa

Ao incluir a planilha com exemplos  rotulados , o usuário deve associar as colunas da planilha referente a Quote, Constructo e Justificativa respectivamente

Confirmar Exemplos

Caso clique no botão confirmar exemplos , será exibido textualmente os exemplos dados, conforme tela abaixo.

▶️  Iniciar Classificação com IA

Clique em  Iniciar Classificação com IA ;

Confirme ou recuse o modelo;

Pode ser interrompido clicando em  Interromper Classificação .

Ao clicar em não, você pode escolher um novo modelo e clicar novamente em Iniciar Classificação .

Ao clicar em sim o processo de classificação   inicia :

OBS.: O processo pode ser interrompido apertando-se o botão Interromper Classificação.


---

## 🔹 Etapa 5 – Avaliação dos Resultados



Com a classificação automática concluída, o sistema permite comparar com uma classificação manual.

Faça o upload da planilha  com os dados da classificação e  da anotação manual ;

Selecione as colunas de classificação manual, automática e resultado (ou crie uma nova).

Clique em Avaliar Classificação .

OBS.: Antes de fazer o Upload abra  a planilha ,   f aça os ajustes necessários   para  o  processo de classificação , garantido que as  informações de classificação manual e automática estejam no arquivo.

Após a etapa de avaliação, o usuário  pode  fazer o download da avaliação e verificar os resultados na planilha célula a célula bem como fazer o download do pdf com os dados gerais da avaliação.

💬  Suporte com Assistente IA

No to p o da tela, c lique em  Preciso de Ajuda  para abrir o chat de assistência com IA. Você pode  tirar suas dúvidas sobre os modelos com a ferramenta.

📤  Acesso Direto à Avaliação

Se já possuir classificações (inclusive de outros sistemas), use o botão  Já tenho Classificações: Quero avaliar! .