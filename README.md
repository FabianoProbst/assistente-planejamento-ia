# Assistente de Planejamento com IA

## Projeto final — Meu plano, com meu assistente

Este projeto apresenta um assistente de planejamento reutilizável, composto por um Planner no Notion e cinco habilidades de inteligência artificial. O estudo de caso é inspirado na implantação de uma nova plataforma acadêmica UNEPI, utilizando exclusivamente dados fictícios e sem informações internas da instituição.

## 1. Problema e diferencial

Projetos com várias atividades, dependências e prazos podem perder organização quando as informações ficam dispersas. O assistente centraliza o planejamento e ajuda a transformar objetivos em ações, antecipar dificuldades e acompanhar entregas.

Seu diferencial é separar o método de planejamento do objetivo. As etapas Preparação, Execução, Verificação e Conclusão são reutilizáveis. Cada habilidade tem uma responsabilidade específica e pode ser acionada independentemente, sem exigir que o usuário reescreva as instruções a cada conversa.

## 2. Ferramentas e recursos

| Ferramenta ou recurso | Finalidade |
| --- | --- |
| Notion — páginas e bases de dados | Centralizar objetivos, tarefas, obstáculos e revisões. |
| Notion — relações e rollups | Associar registros e calcular o progresso das tarefas. |
| Notion — visualizações, filtros e calendário | Acompanhar etapas, prioridades e prazos. |
| ChatGPT | Elaborar e demonstrar as cinco habilidades com o estudo de caso. |
| Markdown e GitHub | Documentar o método e disponibilizar o projeto publicamente. |

As bases e visualizações abaixo descrevem a configuração proposta para o Notion. A implementação e os testes no ambiente Notion ainda precisam ser registrados. A integração direta com o ChatGPT é uma evolução opcional, não um requisito para o funcionamento manual do método.

## 3. Estrutura do Planner

Página principal: **Planner — Assistente de Planejamento com IA**.

### Bases de dados e propriedades

| Base | Propriedades (tipo no Notion) |
| --- | --- |
| Objetivos | Nome (Título), descrição (Texto), critério de conclusão (Texto), início (Data), prazo (Data), prioridade (Seleção), status (Status), tarefas (Relação), progresso (Rollup) |
| Etapas | Nome (Título), ordem (Número), tarefas (Relação) |
| Tarefas | Nome (Título), objetivo (Relação), etapa (Relação), dependências (Autorrelacionamento), início (Data), prazo (Data), prioridade (Seleção), status (Status), concluída (Fórmula) |
| Obstáculos | Nome (Título), objetivo (Relação), tarefa (Relação opcional), impacto (Seleção), alternativa (Texto), status (Seleção) |
| Revisões | Nome (Título), objetivo (Relação), data (Data), progresso registrado (Número), resumo (Texto), próximos passos (Texto), próxima revisão (Data) |

### Relações

- Um objetivo pode possuir várias tarefas, obstáculos e revisões.
- Cada tarefa pertence a um objetivo e a uma etapa genérica.
- Uma tarefa pode depender de outras tarefas da mesma base.
- As quatro etapas são compartilhadas por todos os objetivos, evitando duplicação.
- Cada revisão pertence a um único objetivo, permitindo acompanhamento individualizado.

```mermaid
erDiagram
    OBJETIVOS ||--o{ TAREFAS : possui
    ETAPAS ||--o{ TAREFAS : classifica
    OBJETIVOS ||--o{ OBSTACULOS : apresenta
    OBJETIVOS ||--o{ REVISOES : recebe
    TAREFAS }o--o{ TAREFAS : depende
    TAREFAS o|--o{ OBSTACULOS : afeta
```

### As quatro partes do Planner

| Parte | Visualização |
| --- | --- |
| Plano de ação | Quadro de tarefas agrupado por etapa e filtrado pelo objetivo selecionado. |
| Rotina | Calendário pelo prazo e tabela de tarefas da semana, ordenada por prioridade. |
| Obstáculos | Tabela de riscos ativos com impacto e alternativas. |
| Acompanhamento | Lista de objetivos ativos, percentual concluído e histórico de revisões. |

Para calcular o progresso, a propriedade de fórmula `Concluída` da base Tarefas utiliza:

```text
if(prop("Status") == "Concluída", 1, 0)
```

Na base Objetivos, configurar o rollup pela relação Tarefas, propriedade Concluída e cálculo Média, exibido como percentual. Objetivos sem tarefas ainda não possuem progresso calculável.

## 4. Instruções gerais do assistente

- Trabalhe com qualquer objetivo de estudo, carreira ou negócio.
- Identifique o objetivo antes de consultar ou sugerir alterações em registros.
- Reutilize as etapas Preparação, Execução, Verificação e Conclusão.
- Considere os prazos, prioridades, dependências e disponibilidade informada.
- Não invente informações nem marque tarefas como concluídas sem confirmação.
- Quando faltarem informações essenciais, solicite esclarecimento; identifique suposições em propostas preliminares.
- Não modifique registros, prazos ou compromissos sem autorização.
- Apresente respostas objetivas, com próximos passos claros e dados que possam ser registrados no Planner.

## 5. Habilidades reutilizáveis

As instruções abaixo podem ser cadastradas individualmente como habilidades ou utilizadas no ChatGPT como instruções reutilizáveis. Cada uma possui objetivo, acionamento, entrada, ações, resultado e limites.

### Habilidade 1 — Esclarecer e registrar objetivo

**Descrição:** transforma uma intenção em um objetivo claro e verificável.

- **Objetivo:** definir o que se deseja alcançar e como verificar a conclusão.
- **Acionamento:** quando o usuário apresenta um objetivo novo ou pouco definido.
- **Entrada:** intenção, contexto, prazo e restrições disponíveis.
- **Ações:** esclarecer escopo, identificar entregáveis, propor critério de conclusão, prazo e prioridade.
- **Resultado:** registro estruturado para a base Objetivos.
- **Limites:** não criar tarefas detalhadas nem assumir compromissos não confirmados.

### Habilidade 2 — Transformar objetivo em plano de ação

**Descrição:** divide um objetivo em atividades executáveis.

- **Objetivo:** produzir um plano organizado com tarefas e dependências.
- **Acionamento:** quando existir um objetivo definido e o usuário solicitar planejamento.
- **Entrada:** objetivo, critério de conclusão, prazo e recursos.
- **Ações:** distribuir tarefas nas quatro etapas existentes, definir entregáveis, ordenar dependências e sugerir prioridades.
- **Resultado:** tabela de tarefas pronta para registro na base Tarefas.
- **Limites:** não criar novas etapas por objetivo nem definir datas definitivas sem considerar a rotina.

### Habilidade 3 — Adaptar o plano à rotina

**Descrição:** converte tarefas em uma programação viável.

- **Objetivo:** ajustar a execução à disponibilidade do usuário.
- **Acionamento:** quando houver tarefas planejadas ou necessidade de reprogramação.
- **Entrada:** tarefas, dependências, disponibilidade, prazos e compromissos.
- **Ações:** estimar esforço, ordenar atividades, distribuir horários, reservar margem e sinalizar conflitos.
- **Resultado:** programação semanal com prioridades e datas sugeridas.
- **Limites:** não agendar compromissos nem alterar prazos automaticamente; explicitar estimativas.

### Habilidade 4 — Antecipar obstáculos e definir alternativas

**Descrição:** identifica riscos e prepara respostas preventivas.

- **Objetivo:** reduzir a possibilidade de interrupções do plano.
- **Acionamento:** antes da execução ou quando surgirem dificuldades.
- **Entrada:** objetivo, tarefas, dependências e restrições.
- **Ações:** identificar riscos, classificar impacto, definir prevenção, alternativa e condição de acionamento.
- **Resultado:** registros para a base Obstáculos.
- **Limites:** tratar riscos como possibilidades, não como fatos; não aplicar alternativas sem aprovação.

### Habilidade 5 — Revisar progresso

**Descrição:** avalia o andamento de um objetivo e recomenda próximos passos.

- **Objetivo:** manter o planejamento atualizado e orientar a próxima semana.
- **Acionamento:** na revisão periódica ou quando solicitada.
- **Entrada:** objetivo selecionado, tarefas, status, prazos, obstáculos e revisão anterior, se houver.
- **Ações:** calcular progresso, identificar atrasos, comparar o previsto com o realizado, sugerir ajustes e próximos passos.
- **Resultado:** resumo de revisão para a base Revisões e recomendações de execução.
- **Limites:** revisar um objetivo por vez; não inventar progresso nem alterar registros sem confirmação.

## 6. Demonstração prática — Projeto UNEPI (cenário fictício)

As cinco execuções a seguir são demonstrações textuais realizadas no ChatGPT com entradas e respostas de exemplo. Não representam dados reais nem execução automatizada no Notion.

### Teste 1 — Esclarecer objetivo

**Entrada:** Quero implantar uma nova plataforma acadêmica inspirada na UNEPI, simplificando o uso para gestores e alunos e mantendo as funcionalidades essenciais. O prazo de exemplo é 29/01/2027.

**Resposta demonstrativa:**

| Campo | Resultado |
| --- | --- |
| Objetivo | Implantar uma nova plataforma acadêmica |
| Descrição | Organizar cursos, turmas, matrículas, notas e pagamentos em uma interface simplificada. |
| Início | 14/12/2026 |
| Prazo | 29/01/2027 |
| Prioridade | Alta |
| Status inicial | Em andamento (cenário de exemplo) |
| Critério de conclusão | Fluxos essenciais testados, sem falhas críticas abertas, com homologação dos perfis gestor e aluno e plano de disponibilização aprovado. |

**Verificação:** o objetivo possui escopo e critério de conclusão observável.

### Teste 2 — Criar plano de ação

**Entrada:** Transforme o objetivo anterior em tarefas, reutilizando as quatro etapas e indicando dependências.

**Resposta demonstrativa:**

| ID | Etapa | Tarefa | Dependências | Prazo | Prioridade | Status fictício em 21/12 |
| --- | --- | --- | --- | --- | --- | --- |
| T01 | Preparação | Levantar requisitos e funcionalidades | — | 15/12/2026 | Alta | Concluída |
| T02 | Preparação | Validar escopo e critérios de aceite | T01 | 17/12/2026 | Alta | Concluída |
| T03 | Execução | Organizar cadastro de cursos e turmas | T02 | 23/12/2026 | Alta | Em andamento |
| T04 | Execução | Adequar cadastro e alocação de alunos | T03 | 05/01/2027 | Alta | Não iniciada |
| T05 | Execução | Adequar lançamento e consulta de notas | T04 | 08/01/2027 | Alta | Não iniciada |
| T06 | Execução | Adequar controle de pagamentos | T04 | 13/01/2027 | Alta | Não iniciada |
| T07 | Verificação | Testar fluxos do gestor | T05, T06 | 18/01/2027 | Alta | Não iniciada |
| T08 | Verificação | Testar fluxos do aluno | T05, T06 | 20/01/2027 | Alta | Não iniciada |
| T09 | Conclusão | Homologar e aprovar disponibilização | T07, T08 | 26/01/2027 | Alta | Não iniciada |
| T10 | Conclusão | Disponibilizar plataforma e verificar acesso | T09 | 29/01/2027 | Alta | Não iniciada |

**Verificação:** todas as tarefas pertencem às etapas existentes e possuem sequência coerente.

### Teste 3 — Adaptar à rotina

**Entrada:** Considere disponibilidade fictícia de duas horas por dia útil, entre 21 e 23 de dezembro. Reserve tempo para imprevistos e não programe atividades em 24 e 25 de dezembro.

**Resposta demonstrativa:**

| Data | Atividade | Esforço estimado | Reserva |
| --- | --- | --- | --- |
| 21/12/2026 | T03: revisar cadastro de cursos e turmas | 1h30 | 30 min |
| 22/12/2026 | T03: implementar ajustes prioritários | 1h30 | 30 min |
| 23/12/2026 | T03: testar cadastro e registrar resultado | 1h30 | 30 min |

Carga planejada: 4h30 de atividades e 1h30 de margem. A estimativa é preliminar; caso a tarefa não caiba nesse período, a revisão deverá propor novo prazo para aprovação.

**Verificação:** a agenda respeita a disponibilidade e as dependências, sem ocupar os dias reservados.

### Teste 4 — Antecipar obstáculos

**Entrada:** Identifique riscos na implantação, considerando equipe reduzida, dados acadêmicos e homologação.

**Resposta demonstrativa:**

| Risco | Impacto | Prevenção | Alternativa / condição de acionamento |
| --- | --- | --- | --- |
| Requisitos incompletos | Alto | Validar escopo antes da execução | Revisar escopo se surgir requisito essencial omitido. |
| Inconsistência de dados | Alto | Testar com massa fictícia e manter backup | Suspender migração e revisar dados se houver divergências. |
| Pouca disponibilidade | Médio | Priorizar entregas essenciais | Replanejar prazos se a capacidade disponível for insuficiente. |
| Dificuldade de utilização | Médio | Testar interfaces com perfis fictícios | Simplificar fluxos se os testes revelarem dificuldades. |
| Falha crítica na homologação | Alto | Validar fluxos antes da publicação | Adiar disponibilização até correção e novo teste. |

**Verificação:** os riscos possuem ações preventivas e alternativas, sem afirmar que ocorreram.

### Teste 5 — Revisar progresso

**Entrada:** Simule a revisão de 21/12/2026. T01 e T02 concluídas, T03 em andamento e demais tarefas não iniciadas. Não há atrasos nem obstáculos materializados informados.

**Resposta demonstrativa:**

| Indicador | Resultado |
| --- | --- |
| Tarefas totais | 10 |
| Concluídas | 2 |
| Em andamento | 1 |
| Não iniciadas | 7 |
| Progresso por quantidade | 20% |
| Atrasos identificados | 0 |
| Próxima entrega | T03 — 23/12/2026 |
| Próxima revisão sugerida | 28/12/2026 |

Recomendação: finalizar T03, registrar seu resultado e preparar T04 para a próxima janela de trabalho. Acompanhar os riscos de inconsistência de dados e disponibilidade da equipe. Não alterar datas sem confirmação.

**Verificação:** o percentual corresponde a 2 de 10 tarefas. O indicador mede quantidade de tarefas, não esforço ou percentual real de desenvolvimento.

## 7. Ajustes realizados nas instruções

A demonstração textual levou às seguintes decisões de refinamento: reutilizar etapas genéricas, separar habilidades, tornar dependências explícitas, reservar margem na rotina, diferenciar riscos de ocorrências e calcular o progresso somente com status confirmados. A revisão deve ser individual por objetivo.

## 8. Acompanhamento periódico

A proposta é realizar uma revisão semanal por objetivo, às segundas-feiras. A revisão pode ser acionada manualmente no ChatGPT com os registros do Notion. Uma integração com o Notion e o agendamento automatizado são possibilidades futuras; não foram configurados neste projeto demonstrativo.

## 9. Evidências e publicação

As respostas da seção 6 demonstram as cinco habilidades em cenário fictício. A validação no Notion e a coleta de capturas de tela permanecem pendentes. Nenhuma captura foi fabricada ou referenciada sem existir.

Antes de entregar, criar a página e as bases no Notion, cadastrar os exemplos fictícios, executar as habilidades e registrar os resultados. Capturar a página principal, o plano de ação e pelo menos uma habilidade respondendo. Conferir que não há informações pessoais ou confidenciais nas imagens.

Nome sugerido para o repositório público: `assistente-planejamento-ia`.

## 10. Conclusão

O assistente organiza objetivos em ações, ajuda a adaptar a execução à rotina, antecipa obstáculos e facilita revisões periódicas. O estudo de caso demonstra como o método pode apoiar a implantação de uma plataforma acadêmica. Como as habilidades são independentes e as etapas são genéricas, o mesmo modelo pode ser aplicado a outros projetos sem reconstruir o processo de planejamento.
