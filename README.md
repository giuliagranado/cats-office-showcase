# 🐾 Cats Office — Case Study & Product Showcase

> **Organizador pessoal e financeiro com estética retrô de papelaria felina** — unindo **Bloco de Notas**, **Agenda por 3 turnos** e **Controle Financeiro (Passado + Futuro)** em um só lugar, sem poluição visual.
>
> *Este repositório público apresenta o estudo de caso, as telas e a arquitetura técnica do projeto. O código-fonte completo é mantido em repositório privado visando a futura publicação comercial na Google Play Store.*

---

## 🎯 O Problema & A Proposta de Valor

A maioria dos aplicativos de organização comete um de dois erros:
1. **Separa tempo e dinheiro:** apps de agenda ignoram impacto financeiro, e apps financeiros ignoram seus compromissos futuros.
2. **Gera frieza ou ansiedade:** planilhas e apps bancários tradicionais são visualmente frios (gerando abandono), enquanto agendas rígidas de 30 em 30 minutos frustram quem tem rotina dinâmica.

O **Cats Office** nasceu para responder, de forma calma e acolhedora, a uma pergunta simples do dia a dia:
> *"O que eu tenho para fazer hoje, quanto já gastei no mês e quanto ainda posso gastar nos meus próximos compromissos?"*

---

## 🖼️ Prévia das Telas (Design System 2.0)

| 1. Mesa Acionável 2.0 (Home) | 2. Bloco de Notas (Texto & Patinhas) |
| :---: | :---: |
| ![Menu Principal](assets/01-menu-principal.jpg) | ![Bloco de Notas](assets/02-bloco-de-notas.jpg) |

| 3. Agenda por 3 Turnos | 4. Financeiro 2.0 (Passado + Futuro) |
| :---: | :---: |
| ![Agenda por Turnos](assets/03-agenda.jpg) | ![Financeiro 2.0](assets/04-financeiro.jpg) |

---

## ✨ Principais Funcionalidades Implementadas

### 🖥️ Mesa Acionável 2.0 & Hábito Diário
- **Visão viva do dia:** mostra o próximo turno, pílula de saldo livre após compromissos, checklist interativa de hoje (marcadores em formato de patinha) e **Busca Global Unificada** entre notas, agenda e lançamentos.
- **Modal "Fechar o Dia":** revisão noturna rápida de 1 minuto para conferir tarefas, efetivar gastos previstos do dia em 1 clique e visualizar a prévia de amanhã.
- **Gatinho Reativo:** ilustrações em estilo papelaria retrô que mudam de estado conforme a saúde do orçamento e o ritmo do dia (*calmo tomando chá*, *alerta gentil* ou *comemorando*).

### 📝 Bloco de Notas & 📅 Agenda por Turnos
- **Notas soltas ou datadas:** suporte a texto livre e checklists interativas com vínculo opcional a uma data específica do calendário.
- **Agenda em 3 turnos (Manhã / Tarde / Noite):** calendário mensal visual com categorias de cores pastéis editáveis, legenda inferior (`cor — categoria`), **compromissos recorrentes** (semanal/mensal com exclusão individual ou da série) e vínculo opcional com custo previsto + categoria financeira.

### 💰 Controle Financeiro (Passado + Futuro)
- **Passado (Extrato):** integração **Open Finance** (Pluggy REST v2, somente leitura), importador robusto de extratos brasileiros **`.OFX` e `.CSV`** (Nubank, Inter, Itaú, Bradesco, BB, Santander — UTF-8 e Windows-1252) com deduplicação via hash SHA-256, lançamentos manuais e **Regras de Auto-Categorização** (aplicadas na entrada, em lote e via sugestão em 1 clique).
- **Futuro (Planejamento):** cálculo automático de *Saldo Disponível − Previsto (Agenda + Contas Fixas pendentes) = Livre após compromissos*, limites mensais por categoria, **Contas Fixas do Mês** (baixa atômica ou marcação *"Já no extrato"* sem duplicar), **Cartão de Crédito com Parcelas** (`1/3`, `2/3`, `3/3` projetadas nos meses futuros + Fatura do mês), **Cofrinhos de Gato** (metas de economia com `+ Guardar` atômico) e **Boletim Mensal do Gato** (Top 3 categorias + gráfico de barras flat dos últimos 3 meses).

### 📱 PWA & Notificações Inteligentes
- **Web App Instalável (PWA):** manifesto `standalone`, ícones full-bleed sem bordas e botão in-app de instalação.
- **Notificações Web Push (VAPID):** disparo automático diário às ~08:00 (BRT) **exclusivamente nos dias com compromissos na Agenda ou contas fixas vencendo** — zero spam em dias vazios e zero e-mails.

---

## 🏗️ Arquitetura & Desafios Técnicos Resolvidos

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

### Destaques de Engenharia
1. **Integridade financeira com aritmética em centavos + RPCs atômicas (`SECURITY INVOKER`):**
   - Todo cálculo monetário no front-end e back-end opera em inteiros (centavos) para evitar erros de ponto flutuante.
   - Operações críticas (*efetivar compromisso da agenda como gasto*, *pagar conta fixa*, *guardar em cofrinho*, *pagar fatura do cartão*, *salvar/estornar lançamento*) rodam dentro de funções SQL transacionais no PostgreSQL com `Row Level Security (RLS)` estrito (`auth.uid() = user_id`).
2. **Parser Brasileiro de Extratos (`.OFX` / `.CSV`):**
   - Detecção automática de encoding (`UTF-8` vs `Windows-1252`), delimitador pós-cabeçalho, modo *Conta Corrente* vs *Fatura de Cartão* e deduplicação determinística por hash SHA-256 (`external_id`), com upsert em chunks de 500 linhas.
3. **Resiliência de Infraestrutura & Segurança:**
   - Middleware *fail-closed* com detecção prévia de cookie de sessão e timeout curto (evitando 504 em cold starts ou indisponibilidade).
   - Headers de segurança (`CSP`, `X-Frame-Options`, `Referrer-Policy`) configurados no Next.js e Service Worker desenhado para **nunca armazenar em cache rotas autenticadas ou dados financeiros**.
   - Cron leve de *keep-alive* (`head: true`) e Cron diário de Web Push com remoção automática de inscrições expiradas (`404`/`410`).

---

## 🎨 Identidade Visual (Design System 2.0)

- **Conceito:** Papelaria retrô aconchegante — **100% flat, zero degradês**, bordas delicadas (`1.5px` cacau `#5C4433`), sombras sólidas caramelo-areia (`#D6C2AA`) e linhas internas sem borda (`.soft-row`).
- **Paleta:** Areia `#EFE4D2` / `#F5EDE0`, Creme `#FFFDF7`, Café `#4A3728`, Verde-Sálvia `#A8C5A0`, Amarelo-Manteiga `#F2D388`, Rosa-Pétala `#F2CFC8` e Lavanda Areia `#E2D4E8`.
- **Tipografia:** `Fraunces` (títulos e valores) + `Nunito` (leitura limpa).
- **Direção de Arte:** Kit unificado de 11 ilustrações felinas em estilo papelaria retrô + mini-ícones vetoriais de patinhas e cofrinho.

---

## 🛠️ Stack Tecnológica

| Camada | Tecnologias |
| :--- | :--- |
| **Front-end & SSR** | Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS v4, Lucide Icons |
| **Banco de Dados & Auth** | Supabase (PostgreSQL, Auth, Row Level Security, PL/pgSQL RPCs) |
| **Integrações** | Pluggy Open Finance (REST v2), `web-push` (VAPID), Parser OFX/CSV próprio |
| **Infra & PWA** | Vercel (Hosting + Crons), Service Worker, Web App Manifest |

---

## 🚀 Próximos Passos (Roadmap Público)

O aplicativo está atualmente em fase de **validação em uso real (Web/PWA)**. Após a conclusão dessa etapa, o próximo marco será a **versão Android nativa para a Google Play Store**, incluindo:
- Arquitetura **Local-First (Capacitor + SQLite)** com funcionamento 100% offline e backup/restauração JSON;
- Suporte a **múltiplos idiomas (i18n)**, **saudação personalizada por horário** e **horário configurável de notificações**;
- Modelo **Freemium** (planos Free vs. Premium com novos temas/designs de papelaria e tela de resgate de **Cupons** para testers).

---

*Desenvolvido por **Giulia Granado** (`@giuliagranado`) · Todos os direitos reservados.*
