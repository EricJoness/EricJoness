# Olá, sou Eric Jones Silva 👋

Desenvolvedor Python com foco em **automação, RPA e arquitetura de software**. Crio bibliotecas, SDKs e APIs que resolvem problemas reais em cenários de automação corporativa.

---

## 🚀 Projetos em destaque

| Repositório | O que faz |
|---|---|
| [bot-runner](https://github.com/EricJoness/bot-runner) | Executor de workflows YAML com CLI e integração ao bot-report-api |
| [bot-report-api](https://github.com/EricJoness/bot-report-api) | API REST para centralizar status e métricas de execução de bots |
| [botflow](https://github.com/EricJoness/botflow) | Orquestrador de steps com retry automático, hooks e plugins |
| [yaml-workflow-engine](https://github.com/EricJoness/yaml-workflow-engine) | Engine que executa fluxos declarativos definidos em YAML |
| [web-automation-core](https://github.com/EricJoness/web-automation-core) | Abstração de automação web com waits inteligentes sobre Selenium |

---

## 🔗 Como os projetos se conectam

```
bot-runner
  ├── executa workflows via → yaml-workflow-engine
  ├── orquestra steps via   → botflow
  ├── automatiza web via    → web-automation-core
  └── reporta resultados →   bot-report-api
```

O **bot-runner** é o ponto central: ele lê um arquivo YAML, executa o workflow e envia o resultado (sucesso/falha/duração) para o **bot-report-api**, que centraliza todas as métricas de execução. O **botflow** orquestra os steps individuais, o **yaml-workflow-engine** interpreta a definição YAML, e o **web-automation-core** abstrai as interações com o navegador.

---

## 🛠️ Stack principal

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-testes-green?logo=pytest)
![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-black?logo=github)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

---

## 📫 Contato

- **GitHub:** [github.com/EricJoness](https://github.com/EricJoness)
- **E-mail:** ericjonsilva@outlook.com
