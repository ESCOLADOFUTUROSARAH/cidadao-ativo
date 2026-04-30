# 📓 Diário de Desenvolvimento — CidadãoAtivo

Este documento registra o progresso diário do desenvolvimento do aplicativo **CidadãoAtivo**. Cada entrada descreve o que foi feito, decisões tomadas e próximos passos.

---

## 📅 29 de abril de 2026 — Dia 1: Concepção e Criação do Repositório

### ✅ O que foi feito

- **Definição do nome do projeto:** após análise de algumas opções (DenunciaApp, VozCidadã, CidadãoAtivo), foi escolhido **CidadãoAtivo** por transmitir a ideia de protagonismo do cidadão na construção de uma cidade melhor.
- **Definição da licença:** o projeto adotará a **Licença MIT**, permissiva e adequada a um projeto educacional de código aberto.
- **Visibilidade do repositório:** o repositório será **público**, alinhado com a natureza educacional e colaborativa do projeto.
- **Criação do repositório no GitHub** da organização Escola do Futuro de Santo Antônio do Descoberto.
- **Criação dos arquivos iniciais:**
  - `README.md` — apresentação do projeto, objetivos e visão geral
  - `DEVLOG.md` — este diário de desenvolvimento
  - `LICENSE` — licença MIT
  - `.gitignore` — arquivos ignorados pelo Git (configurado para Android Studio / Kotlin)

### 💭 Decisões e Considerações

- O escopo técnico ainda não foi definido em detalhes. A prioridade de hoje foi **estabelecer a base organizacional** do projeto.
- Decidiu-se adotar **OOP, Clean Code, Clean Architecture e Design Patterns** como pilares do desenvolvimento.
- O app terá:
  - **Categorias de denúncia** (a definir)
  - **Níveis de prioridade** (denúncias urgentes ganham destaque)
  - **Direcionamento por órgão competente**
  - **Armazenamento estruturado** para análise futura pela Prefeitura
- A Prefeitura usará os dados para tomada de decisão nas áreas **civil, penal e de segurança pública**.

### 🎯 Próximos Passos

- [ ] Definir as **categorias de denúncia** com a participação dos professores e da Prefeitura
- [ ] Definir os **níveis de prioridade** e critérios de classificação
- [ ] Mapear os **órgãos públicos** que receberão as denúncias
- [ ] Levantar **requisitos funcionais e não-funcionais** detalhados
- [ ] Esboçar a **arquitetura do app** (Clean Architecture com camadas: data, domain, presentation)
- [ ] Definir o **stack técnico completo** (Jetpack Compose vs XML, Room, Retrofit, Hilt, etc.)
- [ ] Criar **wireframes / protótipos** das telas principais
- [ ] Definir o **fluxo de autenticação** do cidadão
- [ ] Discutir aspectos de **LGPD** (Lei Geral de Proteção de Dados) — crítico para dados de denúncias
- [ ] Criar o arquivo `CONTRIBUTING.md` com padrões para a equipe

### 👥 Participantes do Dia

- Gestão do projeto

---

<!--
Modelo para próximas entradas:

## 📅 DD de MMMM de AAAA — Dia X: Título do dia

### ✅ O que foi feito
- ...

### 💭 Decisões e Considerações
- ...

### 🎯 Próximos Passos
- [ ] ...

### 👥 Participantes do Dia
- ...

---
-->