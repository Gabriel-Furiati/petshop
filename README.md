# PetGestor

Sistema SaaS de gestão para pet shops (banho, tosa, estética e venda de produtos). Cada loja é um *tenant* isolado no banco de dados. O sistema é usado no balcão pela recepção, na área de banho e tosa (muitas vezes em tablet) e pelo dono da loja.

O foco do produto é:
1. **Evitar erros operacionais:** horários conflitantes, pet alérgico recebendo o produto errado, pet reativo sem aviso.
2. **Aumentar a recorrência:** pacotes de sessões, lembretes de retorno, pets que sumiram.
3. **Centralizar o financeiro:** comanda única, caixa que fecha sem divergência e comissões automáticas.

> **Status:** em desenvolvimento. A Fase 1 está concluída e a Fase 2 está em andamento. Veja o [roadmap](#roadmap).

<!-- Adicione aqui prints das telas, por exemplo:
![Ficha do pet com alertas](docs/img/pet.png)
-->

## Funcionalidades

### Prontas

- **Multi-loja com isolamento total:** Row Level Security (RLS) do Postgres em todas as tabelas de domínio, com testes que tentam ler e alterar dados de outra loja.
- **Autenticação e equipe:** login, recuperação de senha, convite de membros por link e quatro papéis: dono, gerente, recepção e banhista/tosador.
- **Tutores e pets:** cadastro completo com busca, filtros, ordenação e paginação. Também há busca global pelo atalho `/`, por nome, telefone ou CPF.
- **Ficha de alertas do pet:** alergias e comportamento aparecem numa faixa no topo da ficha, para não passarem despercebidos no atendimento.
- **Prontuário:** linha do tempo do pet, com fotos de antes e depois.
- **Profissionais:** grade de horários, folgas, habilidades e comissão.
- **Catálogo de serviços:** preço e duração por porte e pelagem.
- **Pacotes:** venda de pacotes de sessões com controle de saldo e validade.
- **Agendamentos (camada de domínio):** bloqueio de conflito de horário no banco, sugestão de horários livres, encadeamento de serviços, máquina de estados do atendimento e cálculo de comissão.

### Em construção

- Telas da agenda (visões Dia, Semana e Profissional).
- Kanban dos atendimentos do dia, com atualização automática.
- Contato com o tutor pelo WhatsApp (link `wa.me`).

## Stack

| Camada | Tecnologia |
| --- | --- |
| App | Next.js 16 (App Router, Server Components, Server Actions), React, TypeScript strict |
| UI | Tailwind CSS, componentes no estilo shadcn/ui (Radix), Lucide |
| Banco | PostgreSQL com RLS; PGlite (Postgres em WebAssembly) em desenvolvimento e testes |
| Dados | Drizzle ORM, com migrations SQL versionadas |
| Validação | Zod em todas as fronteiras |
| Auth | Better Auth (e-mail e senha, sessão em cookie httpOnly) |
| Arquivos | Disco local em dev e qualquer storage compatível com S3 em produção |
| Testes | Vitest (unitários e integração com banco real) e Playwright (E2E e responsividade) |
| Deploy | Dockerfile multi-stage, roda em VPS ou em qualquer Postgres gerenciado |

## Decisões de arquitetura

- **Isolamento por RLS:** toda consulta de domínio passa por um wrapper `withTenant()`. Ele abre uma transação, assume um papel sem privilégios (`app_tenant`) e define a loja ativa na sessão do Postgres. O `organization_id` nunca vem do corpo da requisição.
- **Dinheiro em centavos inteiros** (`bigint`) e percentuais em pontos-base, sem erro de arredondamento.
- **Snapshot de preços:** o agendamento copia preço e duração do catálogo, então alterar o catálogo não muda o histórico.
- **Nada some sem rastro:** cadastros usam soft-delete, atendimentos e registros financeiros são cancelados com motivo, e as ações sensíveis ficam num log de auditoria.
- **Uploads seguros:** o tipo do arquivo é conferido pelos bytes, a imagem é reprocessada sem metadados de localização e os arquivos só são entregues por rota autenticada.
- **Sem Docker no desenvolvimento:** o PGlite sobe um Postgres local com um comando.

O documento de design completo está em [`docs/superpowers/specs/2026-11-17-petshop-saas-design.md`](docs/superpowers/specs/2026-11-17-petshop-saas-design.md).

## Como rodar

Pré-requisito: **Node.js 24** ou mais novo.

```bash
git clone https://github.com/<seu-usuario>/<seu-repositorio>.git
cd <seu-repositorio>
npm ci
cp .env.example .env.local
```

No `.env.local`, preencha:
- `BETTER_AUTH_SECRET` (gere com `node -e "console.log(require('crypto').randomBytes(32).toString('base64url'))"`);
- `SEED_PASSWORD`, com pelo menos 10 caracteres.

Suba o banco de desenvolvimento e deixe-o rodando:

```bash
npm run db:dev
```

Em outro terminal, crie as lojas de demonstração e inicie o app:

```bash
npm run db:seed
npm run dev
```

Acesse http://localhost:3000 e entre com `dono@patasecia.test` ou `dono@banhobom.test`, usando a senha definida em `SEED_PASSWORD`.

## Scripts

| Comando | O que faz |
| --- | --- |
| `npm run dev` | Inicia o app em modo de desenvolvimento |
| `npm run db:dev` | Sobe o Postgres local (PGlite) em `127.0.0.1:5433` |
| `npm run db:migrate` | Aplica as migrations |
| `npm run db:seed` | Cria as lojas e os dados de demonstração |
| `npm run platform:create-org` | Cria uma nova loja e gera o convite do dono |
| `npm run typecheck` | Checagem de tipos |
| `npm run lint` | ESLint sem nenhum aviso permitido |
| `npm test` | Testes unitários e de integração (Vitest) |
| `npm run test:e2e` | Testes ponta a ponta (Playwright) |
| `npm run build` | Build de produção |

Para os testes E2E, instale antes o navegador com `npx playwright install chromium`.

## Estrutura

```text
src/
  app/          rotas (área logada em /app, login e convite em (auth))
  modules/      um módulo por domínio: tutors, pets, staff, catalog,
                packages, appointments, timeline, search, organizations
                (cada um com domain, schemas, repository e service)
  components/   componentes de UI por área e o design system em ui/
  server/       auth, conexão com o banco, auditoria, e-mail e imagens
  lib/          utilitários (dinheiro, datas, formatos brasileiros)
db/             migrations e seed
tests/          unit, integration (com banco real) e e2e
docs/           design, planos das fases e guia de deploy
```

## Roadmap

- [x] **Fase 1 — Fundação:** auth multi-loja, RLS, auditoria, tutores, pets, alertas e prontuário.
- [ ] **Fase 2 — Agenda:** profissionais, catálogo, pacotes, agenda, Kanban e comissões. *(em andamento)*
- [ ] **Fase 3 — Portal público:** o tutor solicita horário pelo celular e a loja aprova.
- [ ] **Fase 4 — Gestão:** estoque, PDV e comanda, caixa, financeiro, retenção de clientes e dashboard.

## Deploy

Veja [`docs/deploy.md`](docs/deploy.md). O projeto inclui um `Dockerfile` e funciona com qualquer PostgreSQL 16+ e qualquer storage compatível com S3 (Cloudflare R2, AWS S3, MinIO).

## Autor

Feito por **Gabriel Henrique Furiati**, estudante do técnico em Desenvolvimento de Sistemas no SENAI Campinas.

<!-- Adicione seu LinkedIn ou e-mail aqui -->
