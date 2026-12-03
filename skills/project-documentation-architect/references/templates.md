# Templates de Documentação

## 1. Proposta de Projeto (`01-PROPOSTA.md`)

**Objetivo:** alinhar expectativas de negócio, escopo, viabilidade e entregas antes do desenvolvimento.

- **Resumo Executivo:** o problema resolvido e a solução proposta em 1 parágrafo.
- **Objetivos e Métricas de Sucesso (KPIs):** o que define que o projeto deu certo.
- **Escopo (In-Scope vs. Out-of-Scope):** tabela explícita do que SERÁ feito e do que NÃO será feito nesta fase (evita scope creep).
- **Premissas e Dependências:** o que precisa existir ou ser fornecido pelo cliente/terceiros.
- **Riscos Mapeados:** tabela `| Risco | Impacto | Plano de Mitigação |`.
- **Estimativa Macro:** fases principais e prazos estimados.

## 2. Arquitetura e Estrutura (`02-ARQUITETURA.md`)

**Objetivo:** servir como fonte da verdade técnica para o time de engenharia.

- **Visão Geral da Arquitetura:** diagrama de componentes ou fluxo de dados em `mermaid`.
- **Stack Tecnológica:** tabela `| Camada | Tecnologia | Versão | Justificativa |`.
- **Estrutura de Diretórios:** árvore comentada das pastas principais.
- **Modelo de Dados / Integrações:** principais entidades do banco, contratos de API (endpoints críticos) e serviços externos.
- **Decisões Arquiteturais (ADRs):** registro curto do porquê de cada escolha técnica e das alternativas descartadas.
- **Segurança e Autenticação:** permissões, tokens e proteção de dados sensíveis.

## 3. Plano de Implementação (`03-PLANO-EXECUCAO.md`)

**Objetivo:** quebrar a arquitetura em tarefas executáveis e sequenciais.

- **Estratégia de Entrega:** abordagem escolhida (ex.: MVP incremental, entregas por módulo).
- **Roadmap / Milestones:** divisão por Sprints ou Fases.
- **Backlog Técnico:** checklists (`- [ ]`) agrupados por épico/funcionalidade, ordenados por dependência técnica (Infra → Banco → Backend → Frontend → Testes).
- **Definition of Done (DoD):** critérios obrigatórios para concluir uma tarefa (testes unitários, lint, code review, deploy em staging).

## 4. Documento de Handoff (`04-HANDOFF.md`)

**Objetivo:** garantir que qualquer desenvolvedor ou time assuma o projeto sem depender de reuniões de alinhamento.

- **Estado Atual do Projeto:** o que está em produção, em homologação e em andamento.
- **Setup do Ambiente Local:** passo a passo exato (comandos copiáveis) para rodar do zero, incluindo requisitos de sistema.
- **Variáveis de Ambiente (`.env`):** tabela `| Chave | Finalidade | Onde obter |` — sem expor segredos reais.
- **Fluxo de Deploy e CI/CD:** pipeline, branches principais (`main`, `develop`), comandos de build e rollback.
- **Dívidas Técnicas e Pontos de Atenção:** armadilhas conhecidas, soluções temporárias a refatorar, gargalos de performance.
- **Credenciais e Acessos Necessários:** serviços externos (AWS, Vercel, banco, gateways) aos quais o novo time deve solicitar acesso.
- **Contatos e Responsáveis:** quem responde por infraestrutura, regras de negócio e aprovações.
