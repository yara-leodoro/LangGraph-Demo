# <center> LangGraph Demo

Este projeto foi desenvolvido com fins **educacionais e de estudo**, com o objetivo de explorar a biblioteca [LangGraph](https://github.com/langchain-ai/langgraph) e sua integração com fluxos de execução baseados em grafos, LLMs e funções personalizadas.

A proposta inclui:
- Uso de **LangGraph** para montar e compilar um grafo de estados.
- Criação de nós com **RunnableLambda** e funções personalizadas.
- Busca de informações na web usando **googlesearch-python** 
- Execução de fluxos baseados em entradas do usuário.

## <center> Requisitos de Ambiente (.env)

Para o funcionamento correto do projeto, é necessário configurar as seguintes variáveis de ambiente no arquivo **conf.yaml** na raiz do projeto:

```dotenv
OPENAI_API_KEY=chave-da-sua-api-openai
```

## <center> Requisitos

- Python 3.11+
- Ambiente virtual recomendado

## <center> Instalação

```bash
git clone url
cd pasta_projeto

py -3.11 -m venv .venv
source .venv/bin/activate  # Linux/macOS
.venv\Scripts\activate     # Windows
