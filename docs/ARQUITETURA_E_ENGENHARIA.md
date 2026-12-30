# 🏗️ Arquitetura & Engenharia — Cats Office

[← Voltar para a Capa](../README.md)

---

## 1. Visão Geral da Arquitetura

```mermaid
flowchart LR
  User["Browser / PWA Mobile"] --> MW["Next.js Middleware (Fail-Closed + 6s Timeout)"]
  MW --> App["Next.js 15 App Router (RSC + Client Boards)"]
  App --> API["Route Handlers Server-Only (/api/*)"]
  API --> Supa["Supabase PostgreSQL (RLS + Atomic RPCs)"]
  API --> Pluggy["Pluggy Open Finance API v2"]
  API --> Push["Web Push (VAPID / Service Worker)"]
  Cron["Vercel Crons"] --> API
```

---

## 2. Stack Tecnológica

| Camada | Tecnologias |
| :--- | :--- |
| **Front-end & SSR** | Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS v4, Lucide Icons |
| **Banco de Dados & Auth** | Supabase (PostgreSQL, Auth, Row Level Security, PL/pgSQL RPCs) |
| **Integrações** | Pluggy Open Finance (`GET /v2/transactions` com paginação por cursor), `web-push` (VAPID), Parser OFX/CSV próprio |
| **Infra & PWA** | Vercel (Hosting + Crons), Service Worker privacy-safe, Web App Manifest (`standalone`) |

---

## 3. Modelo de Dados (13 Tabelas com RLS)

Todas as tabelas possuem `user_id` com **Row Level Security (RLS)** estrito (`auth.uid() = user_id`), garantindo isolamento completo no nível do banco:

- **Núcleo:** `categories`, `notes`, `events`, `transactions`, `monthly_budgets`, `account_settings`
- **Open Finance & Automação:** `bank_connections`, `category_rules`
- **Planejamento & Metas:** `fixed_bills`, `fixed_bill_payments`, `savings_goals`, `credit_card_invoice_payments`
- **Notificações:** `push_subscriptions`

---

## 4. Desafios Técnicos Resolvidos

### 1. Integridade Financeira (Centavos + RPCs Atômicas)
- **Zero erro de ponto flutuante:** todos os cálculos de saldo, orçamento, parcelas e faturas convertem valores para inteiros em centavos (`toCents` / `fromCents`), distribuindo eventual centavo de arredondamento na 1ª parcela.
- **Transações atômicas no PostgreSQL (`SECURITY INVOKER`):** operações que alteram múltiplas tabelas ao mesmo tempo rodam via RPCs transacionais (`save_manual_transaction`, `delete_transaction_atomic`, `complete_agenda_event_as_expense`, `pay_fixed_bill`, `contribute_savings_goal`, `pay_credit_card_invoice`), evitando inconsistência entre extrato e saldo disponível.

### 2. Parser Brasileiro de Extratos (`.OFX` / `.CSV`)
- Suporta bancos brasileiros populares (Nubank, Inter, Itaú, Bradesco, BB, Santander) com fallback automático de encoding (`UTF-8` → `Windows-1252`), detecção de delimitador pós-cabeçalho, alternância explícita entre **Extrato de Conta** vs **Fatura de Cartão**, limite seguro de tamanho/linhas (5 MB / 5.000 linhas), deduplicação determinística via hash **SHA-256** (`external_id`) e upsert em lotes de 500 registros.

### 3. Segurança, Privacidade & Resiliência
- **Middleware fail-closed com resiliência:** verifica primeiro a presença de cookie de sessão (evitando chamadas desnecessárias ao Supabase em `/login`) e aplica timeout de 6s na validação de sessão para nunca travar em 504.
- **Service Worker privacy-safe:** habilita instalação PWA e recebimento de Web Push **sem cachear** rotas autenticadas ou dados financeiros.
- **Headers HTTP de segurança:** `CSP`, `X-Frame-Options`, `X-Content-Type-Options` e `Referrer-Policy` configurados em `next.config.ts`.
- **Automações agendadas (`vercel.json`):**
  - `/api/keepalive` (2×/semana): consulta mínima `head: true` sem expor dados para manter o banco ativo;
  - `/api/push/daily` (diário às ~08:00 BRT): dispara Web Push **apenas** quando há compromissos planejados ou contas fixas vencendo no dia, removendo automaticamente inscrições expiradas (`404`/`410`).
