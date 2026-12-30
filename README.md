# QuestLink (`gt6-builder`) — Diagnóstico e Formulários Inteligentes

Plataforma web em produção para criação visual de formulários dinâmicos e avaliação institucional de maturidade em interoperabilidade em saúde (escala **IMAPS de 1 a 5**), desenvolvida no âmbito do **GT-6 (Interoperabilidade)** do programa **PET-Saúde Digital (UFPI/CSHNB)**.

🌐 **Demonstração em produção:** [gt6-builder.vercel.app](https://gt6-builder.vercel.app)

---

## ✨ Principais Funcionalidades

- **Construtor visual de formulários:** criação e edição dinâmica de seções, perguntas, regras de obrigatoriedade e pré-visualização em tempo real.
- **Diagnóstico automático de maturidade IMAPS (1–5):** consolidação de respostas nas camadas **TIMAPS** (Técnica), **SIMAPS** (Semântica), **OIMAPS** (Organizacional) e **LIMAPS** (Legal), classificando o serviço em *Ad Hoc*, *Oportunista*, *Essencial*, *Sustentável* ou *Contínuo*.
- **Dashboard analítico em tempo real:** gráfico radar por eixo, destaque automático de gargalos críticos versus pontos fortes e acompanhamento individual de envios.
- **Compartilhamento e exportação:** links para respondentes e suporte à importação/exportação estruturada em **XML**.
- **Testes automatizados E2E:** suíte completa em **Playwright** cobrindo autenticação, builder, tipos de campo, preview, compartilhamento, XML, responsividade, jornada do usuário e consistência.

---

## 🛠️ Stack Tecnológica

- **Front-End:** Next.js 16 (App Router) • React 19 • TypeScript • Tailwind CSS 4 • Lucide Icons
- **Back-End & Banco:** Supabase (PostgreSQL e autenticação) • `fast-xml-parser`
- **Testes & Deploy:** Playwright (E2E) • ESLint • Vercel

---

## 🚀 Como Executar Localmente

```bash
# Instalar dependências
npm install

# Configurar variáveis de ambiente (.env.local)
# NEXT_PUBLIC_SUPABASE_URL=...
# NEXT_PUBLIC_SUPABASE_ANON_KEY=...

# Rodar em desenvolvimento
npm run dev
```

Acesse `http://localhost:3000`.

### Executar testes E2E (Playwright)

```bash
npm run test:all        # Executa toda a suíte
npm run test:smoke      # Smoke tests
npm run test:builder    # Fluxos do construtor
npm run test:responsive # Testes de responsividade
```

---

## 📌 Créditos

Fork mantido em colaboração com o repositório institucional [`careufpi/gt6-builder`](https://github.com/careufpi/gt6-builder).
