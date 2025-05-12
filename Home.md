# Plano de Gerenciamento de Configuração - MTG AudioCar

## Histórico de Modificações
| Data       | Versão | Descrição                  | Autor(es)                                 |
|------------|--------|----------------------------|-------------------------------------------|
| 12/05/2025 | 1.0    | Criação do documento       | Kayky Ferreira Soares, Pedro Henrique de Jesus Sousa, Vinicius Fernandes da Silva |

## Índice
- [1. Introdução](#1-introdução)
- [2. Itens de Configuração](#2-itens-de-configuração)
- [3. Ferramentas Utilizadas](#3-ferramentas-utilizadas)
- [4. Regras Básicas de Organização](#4-regras-básicas-de-organização)
  - [4.1 Commits](#41-commits)
  - [4.2 Branches](#42-branches)
  - [4.3 Pull Requests (PR)](#43-pull-requests-pr)
  - [4.4 Versão do Projeto](#44-versão-do-projeto)
- [5. Documentação](#5-documentação)
- [6. Monitoramento](#6-monitoramento)
- [7. Referências](#7-referências)

---

## 1. Introdução
Este documento tem o objetivo de ajudar a equipe do projeto MTG AudioCar a manter o controle das alterações no código e na documentação de forma simples e organizada. O foco é garantir que todos saibam como colaborar, sem complicar demais.

---

## 2. Itens de Configuração
Itens que faremos controle:
- Código do sistema (back-end e front-end)
- Documentos importantes (requisitos, atas, relatórios)
- Protótipos e diagramas
- Scripts de banco de dados

---

## 3. Ferramentas Utilizadas
- **Git/GitHub**: Para controle de versões do código
- **GitHub Actions**: Para automatizar testes e deploy
- **Postman**: Para testar as APIs

---

## 4. Regras Básicas de Organização

### 4.1 Commits
- Usar mensagens simples e claras
- Começar com um verbo, ex: `Adicionando tela de login`

### 4.2 Branches
- `main`: código final e estável
- `develop`: onde juntamos tudo que está sendo feito
- `BackEnd`: onde está concentrado as alterações feitas nas apis e back-end
- `TelaPrincipal`: onde está as alterações relacionadas as telas e front-end
- `feature/nome-da-funcionalidade`: ex: `feature/config-sound`
- `fix/nome-da-correção`: ex: `fix/login-error`

### 4.3 Pull Requests (PR)
- Todo código novo deve ser enviado via PR
- Pelo menos um colega deve revisar antes de aprovar

### 4.4 Versão do Projeto
- Usar o formato: `1.0.0`, `1.1.0`, etc.
  - Primeiro número (1): mudança grande
  - Segundo número (1): nova funcionalidade
  - Terceiro número (0): correção pequena

---

## 5. Documentação
- Guardar os documentos na pasta `/docs` ou no wiki do repositório
- Versão dos documentos pode seguir o padrão `1.0`, `1.1`, etc.

---

## 6. Monitoramento
A própria equipe será responsável por manter a organização e seguir essas regras. Todos podem ajudar a corrigir ou melhorar este plano com o tempo.

---

## 7. Referências
- [SemVer.org](https://semver.org)
- Plano de Configuração do projeto QueroCultura no GitHub
