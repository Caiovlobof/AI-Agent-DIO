# 📚 Planner AI Agent — Assistente de Planejamento com Claude + Notion

Projeto final da trilha **Assistente de Planejamento com IA** (DIO).
Um assistente que transforma um objetivo em plano de ação, encaixa o plano na rotina, antecipa obstáculos e faz a revisão semanal do progresso — tudo registrado automaticamente no Notion.

> **Observação:** o enunciado do desafio cita o ChatGPT. Neste projeto, a IA utilizada foi o **Claude** (Anthropic), conectado ao Notion. As habilidades da trilha foram implementadas como **Skills** do Claude.

---

## 1. Apresentação

**Finalidade:** ajudar a sair do "quero aprender X" para um plano concreto, com datas, prioridades, riscos e acompanhamento semanal.

**Problema que resolve:**
- Objetivos grandes ficam vagos e não viram tarefas.
- O plano não considera a rotina real (horas disponíveis, feriados, imprevistos).
- Obstáculos só são percebidos quando já atrapalharam.
- Falta um momento fixo para revisar e ajustar o caminho.

**Objetivo usado como exemplo:**
> *Estudar TypeScript, Next.js, Figma e fundamentos de dev* — em 4 semanas, com 2 a 5 h de estudo por dia.

---

## 2. Ferramentas e recursos

| Ferramenta | Recurso utilizado | Para quê |
|---|---|---|
| **Claude** | Projetos | Contexto e instruções do assistente reunidos em um só lugar |
| **Claude** | Skills | Cada habilidade da trilha virou uma instrução reutilizável que o Claude carrega sozinho quando o pedido combina |
| **Claude** | Conector do Notion | Ler e gravar diretamente nas bases do Planner |
| **Notion** | Bases de dados | Objetivos, Plano de ação, Obstáculos, Revisões semanais |
| **Notion** | Relações e rollup | Ligar tudo ao objetivo e calcular o progresso |
| **Notion** | Visualizações | Tabela, Quadro por etapa e Calendário (rotina) |
| **Notion** | Template + repetição | Revisão semanal criada automaticamente todo domingo |
| **Notion** | Botão | "Nova revisão" com um clique, já preenchida |
| **Notion** | Habilidade (Notion AI) | Página "Planner AI Agent" transformada em habilidade, para rodar o assistente direto no Notion |

---

## 3. Estrutura do Planner

Página principal: **Planner AI Agent**, com 4 bases de dados relacionadas.

```
🎯 Objetivos
 ├── ✅ Plano de ação   (Tarefas)
 ├── ⚠️ Obstáculos
 └── 📊 Revisões semanais
```

### 🎯 Objetivos
| Propriedade | Tipo |
|---|---|
| Objetivo | Título |
| Status | Status (Não iniciado / Em andamento / Concluído) |
| Início · Prazo | Data |
| Áreas | Seleção múltipla (TypeScript, Next.js, Figma, Fundamentos) |
| Por que importa | Texto |
| Tarefas · Obstáculos · Revisões | Relação |
| Progresso | Rollup (status das tarefas) |

### ✅ Plano de ação
| Propriedade | Tipo |
|---|---|
| Tarefa | Título |
| Objetivo | Relação |
| Etapa | Seleção (1. Fundamentos → 2. TypeScript → 3. Figma → 4. Next.js → 5. Projeto final) |
| Status | Status (A fazer / Fazendo / Feito) |
| Prioridade | Seleção (Alta / Média / Baixa) |
| Data | Data (com intervalo quando a tarefa dura mais de um dia) |
| Tempo estimado (h) | Número |
| Depende de · Bloqueia | Relação com a própria base (dependências) |

**Visualizações:** Tabela · **Quadro por etapa** · **Rotina (calendário)**

### ⚠️ Obstáculos
Obstáculo · Objetivo · Probabilidade · Impacto · **Alternativa** · Resolvido

### 📊 Revisões semanais
Revisão · Objetivo · Data · O que avancei · O que travou · Próximos passos · Nota da semana

- **Template "Semana N – dd/mm":** placar da semana, o que avancei, o que travou, obstáculos que apareceram, checklist de ajustes, próximos passos e aprendizado.
- **Repetição:** o template gera uma revisão nova todo domingo.
- **Botão "Nova revisão":** cria a página com o template, a data de hoje e o objetivo já vinculado.

![Visão geral do Planner](img/planner-visao-geral.png)
![Quadro por etapa](img/plano-quadro.png)
![Calendário da rotina](img/plano-calendario.png)
![Configuração do botão Nova revisão](img/botao-nova-revisao.png)

---

## 4. Skills criadas

As 5 habilidades da trilha foram agrupadas em 3 Skills do Claude, porque cada par de habilidades sempre roda junto na prática.

| Skill | Habilidades da trilha | Função |
|---|---|---|
| `planner-objetivo-e-plano` | 1. Esclarecer e registrar um objetivo · 2. Transformar em plano de ação | Faz até 4 perguntas, resume o objetivo em uma frase curta, registra em 🎯 Objetivos e divide em etapas e tarefas (1 a 5 h cada) com prioridade e dependências em ✅ Plano de ação |
| `planner-rotina-e-obstaculos` | 3. Adaptar o plano à rotina · 4. Antecipar obstáculos e alternativas | Distribui as tarefas no calendário usando a média de horas por dia, reserva domingos e dias de folga, respeita dependências; identifica riscos técnicos, de rotina e de motivação e exige alternativas concretas e mensuráveis |
| `planner-revisao-semanal` | 5. Revisar o progresso | Calcula o placar da semana, lista tarefas atrasadas, verifica obstáculos que aconteceram, propõe remarcações e registra a revisão em 📊 Revisões semanais (só após confirmação) |

**Como uma Skill funciona:** é uma pasta com um arquivo `SKILL.md`. O cabeçalho tem `name` e `description` — o Claude lê a descrição para decidir quando carregar a skill — e o corpo tem as instruções passo a passo.

```markdown
---
name: planner-revisao-semanal
description: Use para revisar o progresso semanal de um objetivo do Planner AI Agent no Notion e registrar a revisão com próximos passos.
---

# Revisar o progresso de um objetivo
1. Consulte as tarefas do objetivo com Data nos últimos 7 dias e nos próximos 7 dias.
2. Calcule tarefas feitas / previstas, horas feitas / previstas e % geral.
3. Liste as tarefas atrasadas.
...
```

---

## 5. Demonstração prática

**Skill:** `planner-rotina-e-obstaculos`

**Prompt:**
> use a skill do planner AI Agent de rotina e obstáculos para revisar os obstáculos no meu objetivo de estudos

**O que a skill fez:**
1. Carregou a skill e leu as bases 🎯 Objetivos, ✅ Plano de ação e ⚠️ Obstáculos no Notion.
2. Cruzou as datas do plano com feriados e prazos.
3. **Cadastrou 3 obstáculos novos** (probabilidade e impacto altos), todos na reta final:
   - Réveillon no meio do projeto final
   - Sem folga no fim (deploy no próprio dia do prazo)
   - React + Next.js (10 h) em apenas 3 dias
4. **Revisou os 5 obstáculos que já existiam** e apontou 3 alternativas vagas, sugerindo versões concretas e mensuráveis (ex.: "travou 30 min, pede ajuda; travou 1 h, pula e anota para a revisão").

![Prompt e skill carregada](img/demo-skill-prompt.png)
![Resultado da skill](img/demo-skill-resultado.png)
![Base de obstáculos atualizada no Notion](img/notion-obstaculos.png)

---

## Aprendizados

- A `description` de uma Skill é o que faz ela ser acionada: pedidos genéricos demais não a ativam.
- Instruções com regras claras ("alternativa precisa ser mensurável") geram respostas muito melhores que instruções genéricas.
- Planejar com a **média** de horas (e não com o máximo) e reservar dias de folga deixa o plano realista.
- Separar "registrar riscos" de "remarcar datas" mantém o usuário no controle: a skill sugere, a revisão semanal decide.

---

## 🔒 Privacidade

Os dados exibidos são de um plano de estudos sem informações confidenciais. Links e acesso ao Planner original não são compartilhados.
