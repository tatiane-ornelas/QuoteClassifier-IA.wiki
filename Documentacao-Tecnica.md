# 🛠️ Documentação Técnica

## 📌 Requisitos Funcionais

- RF01: Cadastro de constructos via interface ou planilha;
- RF02: Upload de quotes (.xlsx);
- RF03: Classificação automática por IA;
- RF04: Avaliação dos resultados;
- RF05: Geração de planilhas com marcações e acurácia.

## 📌 Requisitos Não-Funcionais

- RNF01: Interface Gradio responsiva;
- RNF02: Modularidade e baixo acoplamento;
- RNF03: Tempo de resposta proporcional ao volume;
- RNF04: Uso seguro de API Keys;
- RNF05: Expansível para novos classificadores.

## 📐 Arquitetura

Modular (MVC implícito):
- `app.py`: interface Gradio
- `main_controller.py`: orquestra o sistema
- `core/`: loaders e pipeline
- `classifiers/`: modelos LLM, embedding, híbrido
- `results/`: saída automática

## 🧱 Padrões SOLID

- SRP: cada módulo tem uma função clara;
- OCP: fácil adicionar novos classificadores;
- LSP: todos os classificadores seguem interface comum;
- ISP: classes não dependem de métodos que não usam;
- DIP: dependência de abstrações, não de implementações.
