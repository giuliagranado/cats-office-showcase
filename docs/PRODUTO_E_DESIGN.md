# 🎨 Produto, Funcionalidades & Design System — Cats Office

[← Voltar para a Capa](../README.md)

---

## 1. O Problema & A Proposta de Valor

A maioria dos aplicativos de organização comete um de dois erros:
1. **Separa tempo e dinheiro:** apps de agenda ignoram o impacto financeiro dos compromissos, e apps financeiros ignoram o que está marcado para os próximos dias.
2. **Gera frieza ou ansiedade:** planilhas e apps bancários tradicionais são visualmente frios (gerando abandono em poucas semanas), enquanto agendas rígidas de 30 em 30 minutos frustram quem tem rotina dinâmica.

O **Cats Office** une os dois mundos em um espaço acolhedor e felino para responder, em segundos:
> *"O que eu tenho para fazer hoje, quanto já gastei no mês e quanto ainda posso gastar nos meus próximos compromissos?"*

---

## 2. Detalhamento das 4 Áreas do Produto

### 🖥️ Mesa Acionável 2.0 (Home)
- **Resumo vivo do dia:** próximo turno da agenda, pílula de saldo livre após compromissos e checklist clicável de hoje com marcadores de patinha.
- **Busca Global Unificada:** campo único no topo para encontrar qualquer nota, compromisso ou gasto do extrato.
- **Modal "Fechar o Dia":** rotina noturna rápida de 1 minuto para conferir tarefas, efetivar gastos previstos do dia em 1 clique e ver a prévia de amanhã.
- **Botões inteligentes na barra:** `Avisos` (Web Push com teste imediato) e `Instalar app` (PWA em 1 toque, some automaticamente quando já está instalado).

### 📝 Bloco de Notas
- Criação, edição e exclusão de notas em **texto livre** ou **checklist interativa com patinhas**.
- Vínculo opcional a uma **data específica** (aparece automaticamente no dia correspondente da Agenda) ou notas soltas.
- Filtros rápidos (`Todas`, `Texto`, `Checklist`, `Com data`, `Soltas`) + busca instantânea.

### 📅 Agenda por 3 Turnos
- Dia dividido de forma leve em **Manhã, Tarde e Noite**.
- Categorias coloridas editáveis em paleta retrô pastel fixa, com **legenda visual clicável** abaixo do calendário (`cor — categoria`).
- **Compromissos recorrentes:** repetição semanal ou mensal (padrão 8 semanas / 6 meses ajustável) com opção de apagar só um item ou toda a série.
- Vínculo opcional com **categoria financeira + gasto previsto**, com botão para efetivar o gasto real no Financeiro em 1 clique.

### 💰 Controle Financeiro (Passado + Futuro)
- **Passado (Extrato):**
  - Sincronização bancária somente leitura via **Open Finance (Pluggy v2)**;
  - Importador de extratos brasileiros **`.OFX` e `.CSV`** com detecção automática de conta corrente vs. fatura de cartão;
  - **Regras de Auto-Categorização** por palavra-chave (aplicadas no Pluggy, OFX/CSV, em lote e via sugestão em 1 clique no extrato).
- **Futuro (Orçamento & Metas):**
  - 3 cartões limpos no topo: *Saldo disponível*, *Previsto (Agenda + Fixas)* e *Livre após compromissos*;
  - Orçamento mensal por categoria separando claramente `Gasto · Agenda · Fixas pendentes`;
  - **Contas Fixas do Mês** com baixa atômica (`Pagar agora`) ou confirmação sem duplicar (`Já no extrato`);
  - **Cartão de Crédito & Parcelas** (`1/3`, `2/3`, `3/3` projetadas nos meses futuros sem descontar do saldo hoje + bloco **Fatura do Cartão**);
  - **Cofrinhos de Gato** (metas de economia com barra flat e botão `+ Guardar` atômico);
  - **Boletim Mensal do Gato** (Top 3 categorias, economia vs. orçamento e gráfico de barras flat dos últimos 3 meses).

---

## 3. Design System 2.0

- **Estilo:** Papelaria retrô aconchegante — **100% flat, zero degradês** e **zero sobreposição** entre elementos decorativos e texto.
- **Hierarquia visual:** bordas finas (`1.5px` cacau `#5C4433`), sombras sólidas caramelo-areia (`#D6C2AA`) apenas nos cartões principais e blocos internos sem borda (`.soft-row` `#F7F0E4`).
- **Paleta:** Areia `#EFE4D2` / `#F5EDE0`, Creme `#FFFDF7`, Café `#4A3728`, Verde-Sálvia `#A8C5A0`, Amarelo-Manteiga `#F2D388`, Rosa-Pétala `#F2CFC8` e Lavanda `#E2D4E8`.
- **Tipografia:** `Fraunces` (títulos e valores em R$) + `Nunito` (leitura leve).
- **Direção de Arte:** Kit unificado de **11 ilustrações felinas** em estilo papelaria retrô com fundo transparente + **Gatinho Reativo** ao estado real do orçamento e do dia.

---

## 4. Próximo Marco — Versão Android / Google Play Store

O app está em fase de **validação real no dia a dia (Web/PWA)**. Após essa validação, o roadmap para a Play Store inclui:
- Arquitetura **Local-First (Capacitor + SQLite)** funcionando 100% offline com exportação/restauração de backup JSON;
- **Planos Free vs. Assinatura (Premium)** + **tela de Cupom** para liberar Premium gratuitamente a testers iniciais;
- **Novos temas/designs de papelaria**, **suporte a idiomas (i18n)** baseado no aparelho, **saudação personalizada por horário** e **horário configurável das notificações**.
