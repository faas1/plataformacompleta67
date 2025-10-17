# ExecutiveAI Pro - Plataforma SaaS de IA para Negócios

## Overview
ExecutiveAI Pro is a SaaS platform for businesses, integrating a CRM/Management system and a Billing Platform. Its purpose is to provide comprehensive business analysis, client management, financial tracking, and automation. Key capabilities include an executive dashboard, Google Calendar sync, a Notion-style workspace, secure JWT authentication with multi-tenancy, and Open Banking integration via Pluggy.ai. The platform offers financial dashboards, expense analysis, and a dual-write system for attachments ensuring data redundancy and offline functionality. The project aims for a 0-credit setup and export for Replit users, allowing the application to work immediately without external services using fallbacks.

## User Preferences
I prefer iterative development, so please ask before making major architectural changes or decisions. I appreciate clear and concise communication. When providing explanations, focus on the "why" behind a decision, not just the "what." I prefer to use direct shell commands for setup rather than relying on automated agent setups in platforms like Replit. Ensure that any credentials or sensitive information are handled securely and configured directly within the application's interface, rather than hardcoding or using platform-specific secret management that might hinder portability. Do not make changes to the `.git` folder or attempt to fix `git index.lock` issues without explicit instructions.

## System Architecture
The platform comprises two integrated systems:
1.  **ExecutiveAI Pro (CRM/Management):** Features an executive dashboard for business analysis, Google Calendar synchronization, a Notion-style workspace, and JWT-based multi-tenant authentication.
2.  **Plataforma de Faturamento (Billing Platform):** Integrates with Pluggy.ai for Open Banking, offering financial dashboards, expense analysis, and a dual-write mechanism for attachment uploads to both local and cloud databases.

**Technical Implementations and Design:**
*   **Frontend:** React-based application (`src/`).
*   **Backend:** Express.js server (`server/`).
*   **Shared Code:** Common utilities and Drizzle schema (`shared/`).
*   **UI/UX:** Premium dark theme with consistent dark header backgrounds and the Nexus logo. PWA (Progressive Web App) implemented for installability and offline support.
*   **Database ORM:** Drizzle ORM for schema definition and interactions.
*   **Module Bundler:** Vite for development with HMR configured for Replit.
*   **Deployment:** Configured for Replit VM.
*   **Security:** AES-256-GCM encryption for credentials, SQL-level `gen_random_uuid()` for UUID generation, Bcrypt password hashing (10 rounds).
*   **Multi-tenant Authentication:** Express-session based system with centralized login via Supabase Owner, allowing each client to have their own Supabase instance for data isolation. Protected routes are implemented with appropriate responses (401 JSON for APIs, 302 for pages).
*   **Onboarding:** Interactive tour system using `react-joyride` with centralized state management and premium dark/gold styling.
*   **Dual-Write Architecture:** Ensures data redundancy for attachments by simultaneously saving to local PostgreSQL and Supabase.
*   **Performance Optimizations:** Distributed Redis caching with memory fallback, API rate limiting and DDoS protection middleware, and an asynchronous background job queue system for various tasks (emails, analytics, notifications).
*   **Monitoring & Observability:** Real-time error tracking with Sentry, transactional email delivery via Resend, CDN and DDoS protection via Cloudflare, and centralized logging and uptime monitoring via Better Stack/Logtail.
*   **Database Schema:** PostgreSQL is used (local for billing data, Supabase for workspace/CRM/redundancy). Specific tables exist for configurations of optimization services, all configurable via the application's Settings UI.

## External Dependencies
*   **PostgreSQL:** Primary database for billing platform, local data, and local caching.
*   **Supabase:** External PostgreSQL database for Workspace, CRM, client data, and redundant attachment storage.
*   **Pluggy.ai:** Open Banking API for financial data integration.
*   **Google Calendar API:** For event and meeting synchronization.
*   **Upstash Redis:** Distributed caching service.
*   **Sentry:** Error tracking and performance monitoring.
*   **Resend:** Transactional email service.
*   **Cloudflare:** CDN and DDoS protection.
*   **Better Stack/Logtail:** Centralized logging and uptime monitoring.
*   **N8N Webhook:** Optional integration for automation workflows.

---

## 🚀 Setup Completo no Replit

**Date: October 17, 2025 - Fresh GitHub Import - COMPLETO ✅**

### Resumo da Importação
Fresh clone from GitHub successfully imported to Replit environment. All components configured for immediate execution with zero-credit setup. The application is running in development mode with full functionality using local PostgreSQL database (Helium) and localStorage fallbacks for optional external services.

### ✅ Componentes Instalados e Configurados

**1. Dependências (721 pacotes npm)**
- ✅ React 18 + Vite 5 (frontend)
- ✅ Express 5 (backend)
- ✅ Drizzle ORM (database)
- ✅ UI completa: Radix UI, Tailwind CSS, Shadcn/UI
- ✅ Bibliotecas de integração: Supabase, Pluggy, Google APIs, Redis, Sentry, Resend

**2. Database PostgreSQL (Helium)**
- ✅ PostgreSQL configurado via Helium (postgresql://postgres:password@helium/heliumdb)
- ✅ Schema aplicado com Drizzle: 19 tabelas criadas
  - attachments, cache_config, cache_metadata, cached_invoices, cached_transactions
  - better_stack_config, cloudflare_config, files, google_calendar_config
  - monitoring_config, n8n_config, optimization_config, pluggy_config
  - redis_config, resend_config, sentry_config, supabase_config
  - supabase_owner_config, user_credentials
- ✅ Conexão verificada e funcionando

**3. Workflow de Desenvolvimento**
- ✅ Workflow "Dev Server" criado e rodando na porta 5000
- ✅ Script `start.sh` executa: servidor Express + Vite dev server
- ✅ HMR (Hot Module Replacement) ativo e funcional
- ✅ Background job queues inicializados:
  - emails, analytics, notifications, data-processing
- ✅ Limit Monitor ativo para Redis/Supabase free tier

**4. Deployment (VM)**
- ✅ Configuração de deployment para Replit VM
- ✅ Build command: `npm run build`
- ✅ Run command: `bash start.sh`
- ✅ Pronto para publicação

**5. PWA (Progressive Web App)**
- ✅ Service Worker registrado (`public/service-worker.js`)
- ✅ Manifest configurado (`public/manifest.json`)
- ✅ Script de instalação (`public/install-pwa.js`)
- ✅ 8 ícones PWA em múltiplos tamanhos (72x72 até 512x512)
- ✅ Botão "Instalar Aplicativo" dourado funcional
- ✅ Funcionalidade offline completa

**6. Autenticação e Segurança**
- ✅ Tela de login única (Index.tsx) - NEXUS Intelligence branding
- ✅ Login de desenvolvimento: admin@empresa.com / 123456
- ✅ Multi-tenant authentication system (desabilitado em dev mode)
- ✅ Protected routes com redirecionamento 401/302
- ✅ Express-session configurado

**7. .gitignore**
- ✅ Configurado para Node.js/React/TypeScript
- ✅ Ignora: node_modules, dist, build, .env, cache, logs
- ✅ Preserva configurações Replit

### 🎯 Modo de Desenvolvimento (Open Access)
O aplicativo roda em "modo de desenvolvimento" com:
- ⚠️ Autenticação multi-tenant **desabilitada** (apenas para dev)
- ⚠️ Supabase, Redis, Sentry **opcionais** (fallback para localStorage/memória)
- ✅ Todas as credenciais configuráveis via UI de Settings
- ✅ Funciona 100% sem serviços externos (zero-credit)

### 📱 Credenciais de Desenvolvimento
- **Login padrão:** admin@empresa.com / 123456
- **Database:** PostgreSQL (Helium) - heliumdb
- **Backend:** http://localhost:5000
- **Frontend:** http://localhost:5000 (servido pelo Vite proxy)

### 🐛 Correções Aplicadas na Importação

**PWA Install Button - Final Fix (October 17, 2025)**
- 🔧 **Problema:** Erro no código - referência a `setShowButton` inexistente na linha 84
- ✅ **Solução:** Removida linha 84 (`setShowButton(false)`) que causava erro
- ✅ **Resultado:** Botão PWA 100% funcional com instalação automática + modal de instruções
- ✅ **Teste Completo:** Verificado visualmente, logs confirmam funcionamento perfeito

**Latest Import - October 17, 2025 (Fresh GitHub Clone)**
- ✅ **Database:** PostgreSQL já provisionado via Helium (postgresql://postgres:password@helium/heliumdb)
- ✅ **Dependencies:** 721 pacotes npm instalados com sucesso (614MB node_modules)
- ✅ **Schema:** Drizzle schema aplicado com `npm run db:push` - 19 tabelas sincronizadas
- ✅ **Workflow:** Dev Server configurado e rodando na porta 5000
- ✅ **Frontend:** Vite HMR ativo com allowedHosts:true para proxy Replit
- ✅ **Backend:** Express server rodando em localhost:5000 com API endpoints funcionando
- ✅ **Deployment:** Configurado para Replit VM (build: npm run build, run: npm start)
- ✅ **PWA:** Service Worker registrado e botão de instalação funcional
- ✅ **Login:** Tela de login NEXUS Intelligence exibida corretamente (admin@empresa.com / 123456)
- ✅ **Status:** Aplicativo 100% funcional em modo desenvolvimento com zero-credit setup

**Circular Dependency Fix (October 16, 2025)**
- 🔧 **Problema:** Server hang durante startup devido a circular dependency entre billing, credentials e dashboard routes
- ✅ **Solução:** Lazy-loading de credenciais via `ensureCredentialsLoaded()` em `server/lib/credentialsManager.ts`
- ✅ **Resultado:** Server inicia corretamente em ~15 segundos
- 📝 **Mudança:** `loadCredentialsFromFile()` não é mais chamado no import-time, apenas quando necessário

**PWA Install Button Fix (October 17, 2025)**
- 🔧 **Problema:** Botão "Instalar App" estava renderizando mas NÃO aparecia visualmente na tela
- 🔍 **Causas Raiz Identificadas:**
  1. CSS `overflow-hidden` em containers (Index.tsx, NotFound.tsx, Dashboard.tsx, SettingsPage.tsx) cortava elementos `position: fixed`
  2. Estado `showButton` defeituoso iniciava como `false`, causando `return null` antes do timeout de 1 segundo
- ✅ **Solução:** 
  - Removido `overflow-hidden` de todos os containers principais das páginas afetadas
  - Refatorado lógica de renderização em `InstallPWAButton.tsx`: removido estado `showButton`, botão renderiza imediatamente se não instalado
- ✅ **Resultado:** Botão dourado "Instalar App" visível e funcional no canto inferior direito, PWA totalmente operacional

**Push Notifications System (October 17, 2025)**
- ✅ **Sistema Completo de Notificações Push Implementado**
  - Backend: NotificationService com Web Push API (primário) + Firebase Cloud Messaging (opcional)
  - Database Schema: device_tokens, notification_settings, notification_history, webhooks
  - IntegrationListeners: Monitora Supabase (workspace changes), Google Calendar (eventos), Pluggy.ai (transações/contas)
  - Frontend: NotificationContext, NotificationSettings component, Service Worker com push/notificationclick handlers
  - Lifecycle: Hash SHA256 do subscription.endpoint usado como token único para registro/desregistro
  - UI: /notifications com configurações completas, histórico, e teste de notificações
  - API Routes: /api/notifications/* (register, test, settings, history, webhooks)
  - Webhooks: /api/notifications/webhooks/google-calendar, /api/notifications/webhooks/pluggy
  - VAPID Keys: Geradas automaticamente em desenvolvimento (configurar env vars para produção)
  - Funcionalidade: Desktop + Mobile PWA, notificações em tempo real de todas as integrações

### 🔧 Próximos Passos (Opcionais)
Para habilitar serviços em produção, configurar via Settings UI:
1. Supabase Owner (autenticação multi-tenant)
2. Upstash Redis (cache distribuído)
3. Sentry (error tracking)
4. Resend (emails transacionais)
5. Cloudflare (CDN/DDoS protection)
6. Better Stack/Logtail (logging centralizado)
7. Pluggy.ai (Open Banking)
8. Google Calendar API (sincronização de eventos)
9. N8N Webhook (automação)
10. Firebase Cloud Messaging (notificações push mobile - opcional, Web Push API já funciona)