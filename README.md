# project-documentation-architect

Plugin para Claude Code que gera documentação técnica e estratégica de projetos de software:

| Documento | Arquivo | Para quê |
|---|---|---|
| Proposta | `docs/01-PROPOSTA.md` | Escopo, KPIs, riscos, estimativa |
| Arquitetura | `docs/02-ARQUITETURA.md` | Stack, diagramas, ADRs, segurança |
| Plano de Execução | `docs/03-PLANO-EXECUCAO.md` | Roadmap, backlog, DoD |
| Handoff | `docs/04-HANDOFF.md` | Setup, `.env`, CI/CD, dívidas técnicas |

## Instalação

1. Suba esta pasta como repositório no GitHub (ex.: `seu-usuario/project-documentation-architect`).
2. No Claude Code:

```
/plugin marketplace add seu-usuario/project-documentation-architect
/plugin install project-documentation-architect@project-documentation-architect-marketplace
```

## Uso

Peça em linguagem natural, por exemplo: "documenta este projeto", "cria a proposta técnica", "prepara o handoff para o novo time".
