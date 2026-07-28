# 🏪 Loja Inteligente com Agentes de IA

Sistema de gerenciamento de loja que utiliza múltiplos agentes de Inteligência Artificial autônomos para automatizar decisões, gerar insights e otimizar processos de gestão em tempo real.

## 📋 Sobre o projeto

Este projeto foi desenvolvido de forma independente com o objetivo de explorar arquiteturas multi-agente de IA aplicadas a um contexto prático de negócio: a gestão de uma loja. Diferentes agentes de IA, cada um com uma função específica, trabalham de forma colaborativa para analisar dados, gerar recomendações e automatizar tarefas do dia a dia da operação.

## 🚀 Tecnologias utilizadas

- **[CrewAI](https://www.crewai.com/)** — orquestração e coordenação dos agentes de IA
- **[Groq API](https://groq.com/)** — infraestrutura de inferência de LLM de alta velocidade
- **[Supabase](https://supabase.com/)** — banco de dados e backend
- **[Streamlit](https://streamlit.io/)** — interface web interativa
- **Python** — linguagem principal do projeto

## 🧩 Arquitetura

O sistema é estruturado em múltiplos agentes de IA especializados, que se comunicam entre si para executar tarefas de forma autônoma, como:

- Análise de dados de estoque e vendas
- Geração de insights e recomendações de negócio
- Apoio à tomada de decisão em tempo real

Os dados são armazenados e consultados via Supabase, e os resultados são apresentados através de uma interface construída em Streamlit.

## 🛠️ Desafios técnicos

Durante o desenvolvimento, um dos principais desafios foi um erro de compatibilidade (`BadRequestError`) causado por um bug do CrewAI, que injetava um parâmetro `cache_breakpoint` não suportado nas chamadas à API da Groq. O problema foi resolvido através de um monkey-patch e da configuração `litellm.drop_params = True`, garantindo a comunicação correta entre os agentes e a API.

## ⚙️ Como executar

```bash
# Clone o repositório
git clone https://github.com/Dudagneroso/smart-store-ai-agents.git

# Acesse a pasta do projeto
cd smart-store-ai-agents

# Instale as dependências
pip install -r requirements.txt

# Configure suas variáveis de ambiente (chaves de API do Groq e Supabase)
# Crie um arquivo .env com:
# GROQ_API_KEY=sua_chave_aqui
# SUPABASE_URL=sua_url_aqui
# SUPABASE_KEY=sua_chave_aqui

# Execute a aplicação
streamlit run app.py
```

## 📌 Status do projeto

Projeto em desenvolvimento contínuo, com melhorias sendo implementadas na comunicação entre agentes e na interface do usuário.

## 👩‍💻 Autora

**Maria Eduarda Generoso**
Estudante de Análise e Desenvolvimento de Sistemas (IFSP Campinas) | Tecnóloga em Gestão da TI (Fatec Campinas)

- [LinkedIn](https://www.linkedin.com/in/mariageneroso)
- [GitHub](https://github.com/Dudagneroso)
