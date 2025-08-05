# LangChain Agent Project

Sistema modular de agentes inteligentes utilizando LangChain para automatização de fluxos de trabalho complexos.

## Visão Geral

O projeto consiste em três agentes principais:
1. **Agente de Processamento**: Pré-processa e valida dados de entrada
2. **Agente de Análise**: Extrai insights e classifica informações
3. **Agente de Decisão**: Toma decisões baseadas em regras e aprendizado

## Configuração Inicial

1. Clone o repositório
2. Crie um ambiente virtual:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/Mac
   venv\Scripts\activate  # Windows
   ```
3. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```

## Estrutura de Diretórios

```
langchain_agent/
├── 01_PLANEJAMENTO/          # Documentação de planejamento
├── 03_DESENVOLVIMENTO/       # Código dos módulos
│   └── modulo_processamento/ # Primeiro agente implementado
│       ├── config/           # Arquivos de configuração
│       ├── data/             # Dados de entrada/saída
│       └── processador.py    # Implementação principal
├── requirements.txt          # Dependências do projeto
└── README.md                 # Este arquivo
```

## Como Executar

Para testar o agente de processamento:

```python
from modulo_processamento.processador import ProcessadorAgente

processor = ProcessadorAgente()
with open('modulo_processamento/data/input/exemplo_entrada.json') as f:
    dados = json.load(f)
resultado = processor.executar(dados)
```

## Dependências Principais

- LangChain (>=0.1.0)
- OpenAI (>=1.0.0)
- PyYAML (>=6.0.0)

## Próximos Passos

1. Implementar Agente de Análise
2. Desenvolver integração entre módulos
3. Criar sistema de monitoramento
4. Implementar testes automatizados

## Contribuição

1. Faça um fork do projeto
2. Crie sua branch (`git checkout -b feature/nova-feature`)
3. Commit suas mudanças (`git commit -am 'Adiciona nova feature'`)
4. Push para a branch (`git push origin feature/nova-feature`)
5. Abra um Pull Request
# Lang_chain
