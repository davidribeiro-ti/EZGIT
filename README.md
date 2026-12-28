<div align="center">

```text
███████╗███████╗ ██████╗ ██╗████████╗
██╔════╝╚══███╔╝██╔════╝ ██║╚══██╔══╝
█████╗    ███╔╝ ██║  ███╗██║   ██║
██╔══╝   ███╔╝  ██║   ██║██║   ██║
███████╗███████╗╚██████╔╝██║   ██║
╚══════╝╚══════╝ ╚═════╝ ╚═╝   ╚═╝
```

# EZGIT

**CLI interativa em Node.js para padronizar e acelerar fluxos Git e GitHub no terminal**

[![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Version](https://img.shields.io/badge/Versão-2.0.0-0EA5E9?style=flat-square)](#início-rápido)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-FE5196?style=flat-square)](https://www.conventionalcommits.org/)
[![License](https://img.shields.io/badge/License-MIT-2EA043?style=flat-square)](#licença)

</div>

---

## Sumário

- [Visão Geral](#visão-geral)
- [Pré-requisitos](#pré-requisitos)
- [Instalação](#instalação)
- [Guia de Comandos](#guia-de-comandos)
- [Conventional Commits](#conventional-commits)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Resolução de Problemas](#resolução-de-problemas)
- [Roadmap](#roadmap)
- [Licença](#licença)

---

## Visão Geral

O **EZGIT** simplifica o dia a dia com Git e GitHub por meio de menus guiados no terminal (`@clack/prompts`), reduzindo erros operacionais e garantindo histórico limpo e padronizado.

### Principais Recursos

- **Conventional Commits nativo:** seleção guiada de tipo, escopo opcional e reutilização do histórico recente de mensagens.
- **Fluxo seguro de Push:** valida o repositório, exibe `git status` e `git diff --stat`, oferece `git pull --rebase` e pede confirmação antes do envio.
- **Integração com a API do GitHub:** consulta perfil/repositórios, cria repositórios remotos associando `origin`, abre Pull Requests (inclusive *drafts*) e lista issues.
- **Gestão completa de Branches e Logs:** lista, cria, alterna, renomeia e remove branches, além de exibir histórico colorido por tipo de commit.
- **Reversão assistida (`undo`):** desfaz o último commit nos modos **Soft**, **Mixed** ou **Hard** (com confirmação extra).

---

## Pré-requisitos

| Requisito | Versão Mínima | Verificação |
| --- | --- | --- |
| **Node.js** | `>= 18.0.0` | `node --version` |
| **npm** | `>= 8.0.0` | `npm --version` |
| **Git** | Qualquer versão ativa no `PATH` | `git --version` |

---

## Instalação

```bash
# 1. Clone o repositório
git clone https://github.com/davidribeiro-ti/EZGIT.git
cd EZGIT

# 2. Instale as dependências
npm install

# 3. Vincule o comando globalmente
npm link
```

---

## Guia de Comandos

| Comando | Descrição |
| --- | --- |
| `ezgit` | Inicia o fluxo guiado completo (`status` → `diff --stat` → `pull --rebase` opcional → Conventional Commit → `push`). |
| `ezgit log` | Exibe o histórico recente categorizado por tipo de commit, autor, data e referências. |
| `ezgit branch` | Menu interativo para listar, criar, alternar, renomear e excluir branches. |
| `ezgit undo` | Reverte o último commit nos modos **Soft** (mantém staged), **Mixed** (mantém no working tree) ou **Hard** (descarta com confirmação). |
| `ezgit github` / `ezgit gh` | Integração com a API do GitHub via PAT (`~/.ezgitrc`): repositórios, criação de remoto, Pull Requests e issues. |

---

## Conventional Commits

O EZGIT segue a especificação [Conventional Commits](https://www.conventionalcommits.org/):

| Tipo | Finalidade |
| --- | --- |
| `feat` | Nova funcionalidade |
| `fix` | Correção de bug |
| `docs` | Alterações em documentação |
| `refactor` | Refatoração sem mudança de comportamento |
| `style` | Formatação e espaçamento |
| `test` | Adição ou ajuste de testes |
| `chore` | Manutenção, dependências e configurações |
| `perf` | Melhorias de desempenho |
| `ci` | Integração contínua e pipelines |

```text
feat(auth): adiciona suporte a autenticação OAuth2
fix(api): corrige tratamento de exceções na rota de login
```

---

## Estrutura do Projeto

```text
EZGIT/
├── index.js                  # Ponto de entrada e roteamento da CLI
├── package.json              # Metadados, binário global e dependências
├── README.md
└── src/
    ├── commands/
    │   ├── push.js           # Fluxo guiado de stage, commit e push
    │   ├── log.js            # Visualizador colorido de histórico
    │   ├── branch.js         # Gerenciamento de branches
    │   ├── undo.js           # Reversão segura de commits
    │   └── github.js         # Integração com a API do GitHub
    └── utils/
        ├── style.js          # Componentes visuais no terminal
        ├── git.js            # Wrapper de comandos Git via execa
        └── config.js         # Persistência local (~/.ezgitrc)
```

---

## Resolução de Problemas

- **Git não reconhecido no Windows:** confirme que o diretório `bin` do Git está no `PATH` do sistema e reinicie o terminal.
- **Rejeição no `push`:** sincronize commits remotos antes de enviar com `git pull origin <branch> --rebase`.
- **Sem remoto `origin`:** configure manualmente com `git remote add origin <url>` ou crie o repositório direto por `ezgit gh`.

---

## Roadmap

- [x] Fluxo guiado de commit e push com validações
- [x] Suporte completo a Conventional Commits
- [x] Integração com a API do GitHub
- [x] Reversão segura de commits (`soft` / `mixed` / `hard`)
- [ ] Gerenciamento interativo de `git stash`
- [ ] Versionamento automatizado com `git tag`
- [ ] Alerta de arquivos sensíveis antes do commit
- [ ] Modo de simulação (`--dry-run`)

---

## Licença

Distribuído sob a licença **MIT**.
