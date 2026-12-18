# dio-estrutura_projetos_crewai_ollama_qwen

Projeto de exemplo com [CrewAI](https://docs.crewai.com) executando modelos locais via [Ollama](https://ollama.com). A configuração é feita em arquivos JSON (JSONC), sem necessidade de escrever código Python para definir agentes e tarefas.

A crew possui dois agentes que trabalham em sequência:

1. **Especialista Didático**: gera um resumo didático sobre um tema (`{topic}`) para iniciantes em tecnologia.
2. **Criador de Exercícios**: cria exercícios práticos com base nesse resumo.

## Pré-requisitos

- Python `>=3.10` e `<3.14`
- [uv](https://docs.astral.sh/uv/) e a CLI do CrewAI
- [Ollama](https://ollama.com) instalado e em execução, com o modelo baixado:

```bash
ollama pull llama3.1
```

## Criação e execução

```bash
# 1. Criar o projeto
crewai create crew dio-estrutura_projeto_crewai_ollama_qwen

# 2. Instalar as dependências
crewai install

# 3. Executar a crew
crewai run
```

Durante o `crewai run`, o valor de `{topic}` será solicitado no terminal caso ainda não tenha sido definido.

## Estrutura do projeto

```text
.
├── agents/
│   ├── agente_criador_exercicios.jsonc
│   └── agente_especialista_didatico.jsonc
├── knowledge/
│   └── user_preference.txt
├── skills/
│   └── .gitkeep
├── crew.jsonc
├── pyproject.toml
├── uv.lock
├── AGENTS.md / CLAUDE.md / CURSOR.md / GEMINI.md
├── .gitignore
└── README.md
```

## Principais arquivos e pastas

| Item | Descrição |
|------|-----------|
| `crew.jsonc` | Define a crew: nome, lista de agentes, tarefas (descrição, saída esperada e agente responsável), processo (`sequential`) e `inputs`. |
| `agents/` | Um arquivo `.jsonc` por agente, com `role`, `goal`, `backstory`, `llm` (aqui `ollama/llama3.1`) e `tools`. O nome do arquivo deve corresponder ao informado em `crew.jsonc`. |
| `knowledge/` | Arquivos de conhecimento que podem ser usados pelos agentes (atualmente apenas um placeholder). |
| `skills/` | Pasta reservada para skills do projeto (vazia por enquanto). |
| `tools/` | Ferramentas customizadas em Python (`custom:<nome>` carrega `tools/<nome>.py`). Não existe neste projeto, mas é criada quando necessário. |
| `pyproject.toml` | Metadados do projeto, dependências (`crewai[tools]`) e configuração do CrewAI. |
| `uv.lock` | Versões travadas das dependências, geradas pelo `uv`. |
| `AGENTS.md`, `CLAUDE.md`, `CURSOR.md`, `GEMINI.md` | Instruções geradas pelo CrewAI para assistentes de código (Claude Code, Cursor, Gemini etc.). |
| `.gitignore` | Ignora `.env`, `__pycache__/`, `.crewai/` e `report.md`. |

## Observação de segurança

Referências `custom:<nome>` executam o arquivo `tools/<nome>.py` como código Python local ao carregar a crew. Execute projetos CrewAI apenas de fontes em que você confia.