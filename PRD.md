---
date: 2026-03-02T00:00:00-03:00
topic: "Aplicativo de Gestão de Assinaturas - Laravel + Vue.js + Inertia.js"
tags: [research, saas, subscriptions, laravel, vuejs, inertia, stripe]
status: complete
---

# PRD: Aplicativo de Gestão de Assinaturas

**Data**: 02/03/2026

## Questão de Pesquisa

Criar um aplicativo de gestão de assinaturas utilizando Laravel + Vue.js + Inertia.js. Definir a stack, banco de dados inicial e roteiro de implementação.

---

## 1. Stack Tecnológica Recomendada

| Tecnologia | Versão | Função |
|---|---|---|
| **Laravel** | 12.x | Backend, API, regras de negócio |
| **Vue.js** | 3.5.x | Frontend reativo |
| **Inertia.js** | v2.x | Bridge entre Laravel e Vue (SPA sem API separada) |
| **Laravel Cashier** | 16.x | Integração com Stripe (assinaturas, cobranças, webhooks) |
| **Tailwind CSS** | 4.x | Estilização |
| **shadcn-vue** | latest | Componentes UI prontos |
| **TypeScript** | 5.x | Tipagem no frontend |
| **Vite** | latest | Build tool |
| **MySQL** ou **PostgreSQL** | 8.x / 16.x | Banco de dados |
| **Stripe** | API | Gateway de pagamento |

### Como iniciar o projeto

```bash
# 1. Criar projeto Laravel com starter kit Vue (já inclui Inertia v2 + Vue 3 + Tailwind + shadcn-vue)
laravel new gestao-assinaturas
# Selecionar: Vue with Inertia

# 2. Entrar no projeto
cd gestao-assinaturas

# 3. Instalar Laravel Cashier (Stripe)
composer require laravel/cashier

# 4. Publicar migrations do Cashier
php artisan vendor:publish --tag="cashier-migrations"

# 5. Instalar dependências frontend
npm install

# 6. Rodar migrations
php artisan migrate

# 7. Rodar o projeto
composer run dev
```

---

## 2. Funcionalidades Core (MVP)

### Fase 1 - Fundação
- [x] Autenticação (já vem no starter kit: login, registro, recuperação de senha)
- [x] Perfil do usuário (editar dados, trocar senha)
- [ ] Página de planos/preços (pública)
- [ ] Checkout de assinatura (via Stripe Checkout ou Stripe Elements)
- [ ] Dashboard do assinante

### Fase 2 - Gestão de Assinaturas
- [ ] Listagem de planos disponíveis
- [ ] Assinar um plano (com ou sem trial)
- [ ] Upgrade/downgrade de plano
- [ ] Cancelamento de assinatura (com grace period)
- [ ] Retomada de assinatura cancelada
- [ ] Portal de billing (Stripe Customer Portal ou custom)

### Fase 3 - Cobranças e Faturas
- [ ] Histórico de faturas
- [ ] Download de faturas em PDF
- [ ] Gestão de métodos de pagamento (adicionar/remover cartão)
- [ ] Notificações de falha de pagamento (dunning)

### Fase 4 - Administração
- [ ] Painel admin: listar todos os assinantes
- [ ] Painel admin: ver detalhes de assinatura de cada cliente
- [ ] Painel admin: criar/editar planos
- [ ] Painel admin: métricas (MRR, churn, novos assinantes)
- [ ] Logs de webhooks recebidos

### Fase 5 - Avançado (pós-MVP)
- [ ] Trial sem cartão de crédito
- [ ] Cupons e códigos promocionais
- [ ] Billing por uso (metered billing)
- [ ] Multi-tenancy (organizações/times)
- [ ] Notificações por email (trial expirando, pagamento falhou, etc.)

---

## 3. Banco de Dados - Schema Inicial

### Diagrama de Relacionamentos

```
users
 ├── hasMany → subscriptions
 │                ├── hasMany → subscription_items
 │                └── hasMany → subscription_usages
 ├── hasMany → invoices
 │                └── hasMany → invoice_line_items
 └── hasMany → payments

plans
 ├── hasMany → plan_prices
 ├── hasMany → plan_features
 └── hasMany → subscriptions

coupons
 └── hasMany → coupon_redemptions

webhook_events (log independente)
```

### 3.1 Tabela `users` (modificada pelo Cashier)

O Cashier adiciona colunas automaticamente à tabela `users`:

```php
// Migration gerada pelo Cashier
Schema::table('users', function (Blueprint $table) {
    $table->string('stripe_id')->nullable()->index();
    $table->string('pm_type')->nullable();
    $table->string('pm_last_four', 4)->nullable();
    $table->timestamp('trial_ends_at')->nullable();
});
```

### 3.2 Tabela `subscriptions` (criada pelo Cashier)

```php
// Migration gerada pelo Cashier
Schema::create('subscriptions', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id');
    $table->string('type');
    $table->string('stripe_id')->unique();
    $table->string('stripe_status');
    $table->string('stripe_price')->nullable();
    $table->integer('quantity')->nullable();
    $table->timestamp('trial_ends_at')->nullable();
    $table->timestamp('ends_at')->nullable();
    $table->timestamps();
    $table->index(['user_id', 'stripe_status']);
});
```

### 3.3 Tabela `subscription_items` (criada pelo Cashier)

```php
// Migration gerada pelo Cashier
Schema::create('subscription_items', function (Blueprint $table) {
    $table->id();
    $table->foreignId('subscription_id');
    $table->string('stripe_id')->unique();
    $table->string('stripe_product');
    $table->string('stripe_price');
    $table->integer('quantity')->nullable();
    $table->timestamps();
    $table->index(['subscription_id', 'stripe_price']);
});
```

### 3.4 Tabela `plans` (CRIAR MANUALMENTE)

```php
Schema::create('plans', function (Blueprint $table) {
    $table->id();
    $table->string('name');                          // 'Starter', 'Pro', 'Enterprise'
    $table->string('slug')->unique();                // 'starter', 'pro', 'enterprise'
    $table->text('description')->nullable();
    $table->string('stripe_product_id')->nullable(); // prod_xxx do Stripe
    $table->boolean('is_active')->default(true);
    $table->boolean('is_public')->default(true);     // visível na página de preços
    $table->integer('trial_days')->default(0);
    $table->smallInteger('sort_order')->default(0);
    $table->json('metadata')->nullable();
    $table->timestamps();
});
```

### 3.5 Tabela `plan_prices` (CRIAR MANUALMENTE)

Suporta múltiplos intervalos (mensal, anual) por plano:

```php
Schema::create('plan_prices', function (Blueprint $table) {
    $table->id();
    $table->foreignId('plan_id')->constrained()->cascadeOnDelete();
    $table->string('stripe_price_id')->unique();     // price_xxx do Stripe
    $table->string('nickname')->nullable();           // 'Mensal', 'Anual'
    $table->integer('price');                         // em centavos (ex: 2990 = R$29,90)
    $table->string('currency', 3)->default('brl');
    $table->enum('interval', ['day', 'week', 'month', 'year'])->default('month');
    $table->tinyInteger('interval_count')->default(1);
    $table->boolean('is_default')->default(false);
    $table->timestamps();
});
```

### 3.6 Tabela `plan_features` (CRIAR MANUALMENTE)

```php
Schema::create('plan_features', function (Blueprint $table) {
    $table->id();
    $table->foreignId('plan_id')->constrained()->cascadeOnDelete();
    $table->string('key');                           // 'max_users', 'max_projects', 'storage_gb'
    $table->string('value');                         // '5', '100', 'unlimited', 'true'
    $table->string('label')->nullable();             // 'Máximo de usuários'
    $table->boolean('is_highlighted')->default(false); // destacar na página de preços
    $table->timestamps();
    $table->unique(['plan_id', 'key']);
});
```

### 3.7 Tabela `subscription_usages` (CRIAR MANUALMENTE)

Rastreia consumo de features com limite:

```php
Schema::create('subscription_usages', function (Blueprint $table) {
    $table->id();
    $table->foreignId('subscription_id')->constrained()->cascadeOnDelete();
    $table->string('feature_key');                   // 'api_calls', 'exports'
    $table->unsignedBigInteger('used')->default(0);
    $table->timestamp('reset_at')->nullable();       // quando o contador reseta
    $table->timestamps();
    $table->unique(['subscription_id', 'feature_key']);
});
```

### 3.8 Tabela `invoices` (CRIAR MANUALMENTE - espelho local do Stripe)

```php
Schema::create('invoices', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->foreignId('subscription_id')->nullable()->constrained()->nullOnDelete();
    $table->string('stripe_id')->unique();
    $table->string('stripe_status');                 // draft, open, paid, uncollectible, void
    $table->string('number')->nullable();            // número da fatura
    $table->string('currency', 3)->default('brl');
    $table->integer('subtotal');                     // em centavos
    $table->integer('tax')->default(0);
    $table->integer('total');
    $table->integer('amount_due');
    $table->integer('amount_paid')->default(0);
    $table->string('billing_reason')->nullable();
    $table->timestamp('period_start')->nullable();
    $table->timestamp('period_end')->nullable();
    $table->timestamp('due_date')->nullable();
    $table->timestamp('paid_at')->nullable();
    $table->string('pdf_url', 2048)->nullable();
    $table->json('metadata')->nullable();
    $table->timestamps();
    $table->index(['user_id', 'stripe_status']);
});
```

### 3.9 Tabela `webhook_events` (CRIAR MANUALMENTE - idempotência)

```php
Schema::create('webhook_events', function (Blueprint $table) {
    $table->id();
    $table->string('provider', 50)->default('stripe');
    $table->string('event_id');                      // evt_xxx do Stripe
    $table->string('event_type');                    // customer.subscription.updated
    $table->json('payload');
    $table->boolean('processed')->default(false);
    $table->timestamp('processed_at')->nullable();
    $table->text('error')->nullable();
    $table->timestamps();
    $table->unique(['provider', 'event_id']);
});
```

---

## 4. Models Laravel

### User.php

```php
use Laravel\Cashier\Billable;

class User extends Authenticatable
{
    use Billable;

    public function currentPlan(): ?Plan
    {
        $priceId = $this->subscription('default')?->stripe_price;
        if (!$priceId) return null;

        return Plan::whereHas('prices', fn ($q) =>
            $q->where('stripe_price_id', $priceId)
        )->first();
    }

    public function canUseFeature(string $feature, int $amount = 1): bool
    {
        $plan = $this->currentPlan();
        if (!$plan) return false;

        $limit = $plan->features()->where('key', $feature)->value('value');
        if ($limit === 'unlimited') return true;

        $used = SubscriptionUsage::where('subscription_id', $this->subscription('default')->id)
            ->where('feature_key', $feature)
            ->value('used') ?? 0;

        return ($used + $amount) <= (int) $limit;
    }
}
```

### Plan.php

```php
class Plan extends Model
{
    public function prices(): HasMany
    {
        return $this->hasMany(PlanPrice::class);
    }

    public function features(): HasMany
    {
        return $this->hasMany(PlanFeature::class);
    }

    public function monthlyPrice(): HasOne
    {
        return $this->hasOne(PlanPrice::class)->where('interval', 'month');
    }

    public function yearlyPrice(): HasOne
    {
        return $this->hasOne(PlanPrice::class)->where('interval', 'year');
    }
}
```

---

## 5. Estrutura de Diretórios Sugerida

```
app/
├── Http/
│   ├── Controllers/
│   │   ├── BillingController.php         # checkout, portal, métodos de pagamento
│   │   ├── PlanController.php            # listar planos (público)
│   │   ├── SubscriptionController.php    # assinar, upgrade, downgrade, cancelar
│   │   ├── InvoiceController.php         # listar faturas, download PDF
│   │   ├── WebhookController.php         # processar webhooks do Stripe
│   │   └── Admin/
│   │       ├── PlanController.php        # CRUD de planos
│   │       ├── SubscriberController.php  # listar/ver assinantes
│   │       └── DashboardController.php   # métricas
│   └── Middleware/
│       └── RequiresSubscription.php      # gate de acesso
├── Models/
│   ├── User.php
│   ├── Plan.php
│   ├── PlanPrice.php
│   ├── PlanFeature.php
│   ├── SubscriptionUsage.php
│   ├── Invoice.php
│   └── WebhookEvent.php
├── Services/
│   ├── SubscriptionService.php           # lógica de negócio de assinaturas
│   └── FeatureService.php                # verificação de limites de features
└── Notifications/
    ├── TrialEndingNotification.php
    ├── PaymentFailedNotification.php
    └── SubscriptionCancelledNotification.php

resources/js/
├── pages/
│   ├── Dashboard.vue
│   ├── Pricing.vue                       # página pública de preços
│   ├── Billing/
│   │   ├── Index.vue                     # status da assinatura
│   │   ├── Plans.vue                     # escolher/trocar plano
│   │   ├── Invoices.vue                  # histórico de faturas
│   │   └── PaymentMethods.vue            # gerenciar cartões
│   ├── Admin/
│   │   ├── Dashboard.vue                 # métricas MRR, churn, etc.
│   │   ├── Plans/
│   │   │   ├── Index.vue
│   │   │   └── Edit.vue
│   │   └── Subscribers/
│   │       ├── Index.vue
│   │       └── Show.vue
│   └── Settings/
│       └── Profile.vue
├── components/
│   ├── PricingCard.vue
│   ├── SubscriptionStatus.vue
│   └── InvoiceTable.vue
└── layouts/
    ├── AppLayout.vue
    ├── AuthLayout.vue
    └── AdminLayout.vue
```

---

## 6. Rotas Principais

```php
// Público
Route::get('/pricing', [PlanController::class, 'index'])->name('pricing');

// Autenticado
Route::middleware(['auth', 'verified'])->group(function () {
    Route::get('/dashboard', [DashboardController::class, 'index'])->name('dashboard');

    // Billing
    Route::prefix('billing')->name('billing.')->group(function () {
        Route::get('/', [BillingController::class, 'index'])->name('index');
        Route::get('/plans', [SubscriptionController::class, 'plans'])->name('plans');
        Route::post('/subscribe/{price}', [SubscriptionController::class, 'subscribe'])->name('subscribe');
        Route::post('/swap/{price}', [SubscriptionController::class, 'swap'])->name('swap');
        Route::post('/cancel', [SubscriptionController::class, 'cancel'])->name('cancel');
        Route::post('/resume', [SubscriptionController::class, 'resume'])->name('resume');
        Route::get('/invoices', [InvoiceController::class, 'index'])->name('invoices');
        Route::get('/invoices/{invoice}/download', [InvoiceController::class, 'download'])->name('invoices.download');
        Route::get('/portal', [BillingController::class, 'portal'])->name('portal');
    });
});

// Área restrita a assinantes
Route::middleware(['auth', 'subscribed'])->group(function () {
    // Rotas que exigem assinatura ativa
});

// Admin
Route::middleware(['auth', 'admin'])->prefix('admin')->name('admin.')->group(function () {
    Route::get('/dashboard', [Admin\DashboardController::class, 'index'])->name('dashboard');
    Route::resource('plans', Admin\PlanController::class);
    Route::get('/subscribers', [Admin\SubscriberController::class, 'index'])->name('subscribers.index');
    Route::get('/subscribers/{user}', [Admin\SubscriberController::class, 'show'])->name('subscribers.show');
});

// Webhook (sem CSRF)
Route::post('/webhook/stripe', [WebhookController::class, 'handleWebhook'])
    ->name('cashier.webhook');
```

---

## 7. Configuração do Stripe (.env)

```env
STRIPE_KEY=pk_test_...
STRIPE_SECRET=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
CASHIER_CURRENCY=brl
CASHIER_CURRENCY_LOCALE=pt_BR
```

---

## 8. Webhooks Críticos do Stripe

| Evento | Ação |
|---|---|
| `customer.subscription.created` | Provisionar acesso, email de boas-vindas |
| `customer.subscription.updated` | Sincronizar status, checar mudança de plano |
| `customer.subscription.deleted` | Revogar acesso, email de churn |
| `customer.subscription.trial_will_end` | Email "trial expirando em 3 dias" |
| `invoice.payment_succeeded` | Salvar fatura local, resetar contadores de uso |
| `invoice.payment_failed` | Iniciar dunning, email de falha de pagamento |
| `customer.updated` | Sincronizar dados do cliente |

---

## 9. Roteiro de Implementação (Por Onde Começar)

### Semana 1: Setup e Autenticação
1. `laravel new gestao-assinaturas` (Vue starter kit)
2. Configurar banco de dados (MySQL ou PostgreSQL)
3. `composer require laravel/cashier`
4. Criar conta Stripe + configurar chaves no `.env`
5. Rodar migrations (Cashier + custom)
6. Testar autenticação (já vem pronta no starter kit)

### Semana 2: Planos e Preços
1. Criar migrations para `plans`, `plan_prices`, `plan_features`
2. Criar Models + seeders com planos de exemplo
3. Criar os mesmos Products/Prices no Stripe Dashboard
4. Mapear os IDs do Stripe nos seeders
5. Criar página pública de Pricing (Vue)

### Semana 3: Checkout e Assinatura
1. Implementar `SubscriptionController` com Stripe Checkout
2. Criar middleware `RequiresSubscription`
3. Configurar webhook endpoint + `WebhookController`
4. Testar fluxo completo: registro → escolher plano → pagar → dashboard
5. Usar Stripe CLI para testar webhooks localmente: `stripe listen --forward-to localhost:8000/webhook/stripe`

### Semana 4: Gestão de Assinatura
1. Página de billing (status atual, plano, próxima cobrança)
2. Upgrade/downgrade de plano
3. Cancelamento com grace period
4. Retomada de assinatura
5. Stripe Customer Portal (ou UI custom)

### Semana 5: Faturas e Pagamentos
1. Listagem de faturas
2. Download de fatura PDF
3. Gestão de métodos de pagamento
4. Tratamento de falhas de pagamento (dunning emails)

### Semana 6: Admin
1. Dashboard admin com métricas básicas
2. CRUD de planos
3. Listagem de assinantes
4. Log de webhooks

---

## 10. Decisões de Design a Tomar

Antes de começar a codar, defina:

| Decisão | Opções | Recomendação MVP |
|---|---|---|
| **Quem paga?** | Usuário individual vs. Organização/Time | Usuário individual (mais simples) |
| **Trial** | Sem cartão vs. com cartão obrigatório | Com cartão (maior conversão) |
| **Checkout** | Stripe Checkout (hosted) vs. Custom (Elements) | Stripe Checkout (menos código) |
| **Portal de billing** | Stripe Customer Portal vs. Custom | Stripe Portal (MVP), Custom (depois) |
| **Moeda** | BRL, USD, multi-moeda | BRL (se Brasil) |
| **Proration no downgrade** | Imediato vs. fim do período | Fim do período |
| **Banco de dados** | MySQL vs. PostgreSQL | PostgreSQL (JSON nativo, melhor para SaaS) |

---

## 11. Referências

- [Laravel 12 Docs](https://laravel.com/docs/12.x)
- [Laravel Cashier Stripe Docs](https://laravel.com/docs/12.x/billing)
- [Laravel 12 Starter Kits](https://laravel.com/docs/12.x/starter-kits)
- [Inertia.js v2 Docs](https://inertiajs.com/)
- [Stripe API Docs](https://docs.stripe.com/api)
- [Stripe Billing/Subscriptions](https://docs.stripe.com/billing/subscriptions/overview)
- [Stripe Webhooks](https://docs.stripe.com/webhooks)
- [Vue.js 3 Docs](https://vuejs.org/)
- [shadcn-vue](https://www.shadcn-vue.com/)
- [Stripe CLI (para testar webhooks)](https://docs.stripe.com/stripe-cli)

---

## Questões em Aberto

- Precisa de multi-tenancy (times/organizações) no MVP?
- Vai aceitar apenas cartão de crédito ou também Pix/boleto?
- Precisa de billing metered (por uso) ou só planos fixos?
- Vai ter área de onboarding guiado após primeiro login?
- Precisa de internacionalização (i18n) desde o início?
