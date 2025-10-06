# Calculator Specification - Copilot Studio Cost Calculator

> **Przeznaczenie:** Kompletna specyfikacja aplikacji webowej kalkulatora kosztów
>
> **Target:** Web application (React/Next.js recommended)

---

## 🎯 Product Vision

**Copilot Studio Cost Calculator** to narzędzie webowe umożliwiające:
- Szybkie oszacowanie kosztów budowy i użytkowania agentów Copilot Studio
- Porównanie modeli licencjonowania
- Optymalizację wydatków
- Planowanie capacity i unikanie enforcement
- Eksport raportów i udostępnianie konfiguracji

---

## 👥 User Personas

### 1. Business Decision Maker
**Potrzeby:**
- Szybka estymacja ROI
- Porównanie Copilot Studio vs. alternatywy
- High-level cost breakdown

**Use cases:**
- "Ile będzie kosztować customer support agent obsługujący 1000 klientów dziennie?"
- "Czy Copilot Studio jest tańsze niż zatrudnienie dodatkowego pracownika?"

### 2. IT Architect / Solution Designer
**Potrzeby:**
- Szczegółowa konfiguracja agentów
- Multi-environment planning
- Capacity planning
- Enforcement risk analysis

**Use cases:**
- "Jak rozdzielić capacity między środowiska Dev/Test/Prod?"
- "Jaki buffer capacity potrzebujemy na wzrost użycia?"

### 3. Finance / Procurement
**Potrzeby:**
- TCO (Total Cost of Ownership)
- Budget planning
- Contract negotiation data
- Export do Excel/PDF

**Use cases:**
- "Jaki będzie roczny koszt dla 5 agentów?"
- "Porównanie pay-as-you-go vs credit pack na 12 miesięcy"

---

## 🎨 User Interface - Struktura

### Navigation Flow

```
┌─────────────────────────────────────┐
│         Home / Welcome              │
│  - Quick start                      │
│  - Load saved config                │
│  - Templates                        │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│      SIMPLE MODE (Quick)            │
│  ┌───────────────────────────────┐  │
│  │ • Credits/month estimate      │  │
│  │ • Licensing model selector    │  │
│  │ • Instant results             │  │
│  └───────────────────────────────┘  │
│          [Switch to Advanced]       │
└─────────────────────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│     ADVANCED MODE (Detailed)        │
│  ┌───────────────────────────────┐  │
│  │ Section 1: Agent Config       │  │
│  │ Section 2: Licensing          │  │
│  │ Section 3: Optimization       │  │
│  │ Section 4: Multi-Env (opt)    │  │
│  │ Section 5: TCO                │  │
│  └───────────────────────────────┘  │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│          RESULTS PAGE               │
│  - Cost breakdown                   │
│  - Comparison charts                │
│  - Recommendations                  │
│  - Export (PDF/Excel/JSON)          │
│  - Share link                       │
└─────────────────────────────────────┘
```

---

## 📱 Simple Mode - Specification

### Layout

```
┌─────────────────────────────────────────────────┐
│  📊 Copilot Studio Cost Calculator - Simple     │
├─────────────────────────────────────────────────┤
│                                                 │
│  Quick Estimate                                 │
│  ┌───────────────────────────────────────────┐ │
│  │ Estimated Credits/Month:                  │ │
│  │ [_________________] (e.g., 50,000)        │ │
│  │                                           │ │
│  │ Or use our Agent Template:                │ │
│  │ [ Customer Support ▼]                     │ │
│  │   → Est. 8 credits/interaction            │ │
│  │   → 1000 interactions/day                 │ │
│  │   → 22 working days = ~176,000 credits    │ │
│  └───────────────────────────────────────────┘ │
│                                                 │
│  Licensing Model                                │
│  ┌───────────────────────────────────────────┐ │
│  │ ○ Pay-as-you-go ($0.01/credit)            │ │
│  │ ● Credit Packs ($200/pack = 25k credits)  │ │
│  │ ○ M365 Copilot ($30/user)                 │ │
│  └───────────────────────────────────────────┘ │
│                                                 │
│  ┌───────────────────────────────────────────┐ │
│  │         [Calculate Costs] 🚀              │ │
│  └───────────────────────────────────────────┘ │
│                                                 │
│  ┌─ RESULTS ──────────────────────────────────┐│
│  │                                            ││
│  │  Monthly Cost: $1,400                     ││
│  │  Annual Cost: $16,800                     ││
│  │                                            ││
│  │  Recommendation: Credit Pack (7 packs)    ││
│  │  vs Pay-as-you-go savings: $360/month     ││
│  │                                            ││
│  │  [View Detailed Breakdown]                ││
│  │  [Switch to Advanced Mode]                ││
│  └────────────────────────────────────────────┘│
│                                                 │
└─────────────────────────────────────────────────┘
```

### Agent Templates (Pre-configured)

```typescript
const TEMPLATES = [
  {
    name: "Customer Support",
    description: "Website chatbot for customer inquiries",
    config: {
      classicAnswers: 4,
      generativeAnswers: 2,
      interactionsPerDay: 900,
    },
    estimatedCredits: 176000, // per month
  },
  {
    name: "Sales Assistant",
    description: "Internal sales data analysis agent",
    config: {
      generativeAnswers: 4,
      tenantGraphGrounding: true,
      interactionsPerDay: 100,
    },
    estimatedCredits: 144000,
  },
  {
    name: "Order Processing",
    description: "Autonomous order processing agent",
    config: {
      agentActions: 4,
      autonomous: true,
      interactionsPerDay: 500,
    },
    estimatedCredits: 300000,
  },
  {
    name: "HR Assistant",
    description: "Employee self-service HR queries",
    config: {
      generativeAnswers: 3,
      aiToolsBasic: 10,
      interactionsPerDay: 200,
    },
    estimatedCredits: 158400,
  },
  {
    name: "Custom",
    description: "Build from scratch",
    config: {},
    estimatedCredits: 0,
  },
];
```

---

## 🔧 Advanced Mode - Specification

### Section 1: Agent Configuration

```
┌─────────────────────────────────────────────────┐
│  Section 1: Agent Configuration                 │
├─────────────────────────────────────────────────┤
│                                                 │
│  Agent #1: Customer Support Agent               │
│  [Remove] [Duplicate]                           │
│                                                 │
│  ┌─ Basic Info ────────────────────────────┐   │
│  │ Name: [Customer Support Agent______]    │   │
│  │ Type: ○ Conversational ● Autonomous     │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  ┌─ Interaction Pattern ──────────────────┐   │
│  │ Classic Answers:       [4___]           │   │
│  │ Generative Answers:    [2___]           │   │
│  │ Agent Actions:         [0___]           │   │
│  │ Tenant Graph Grounding: ☐              │   │
│  │                                         │   │
│  │ Agent Flow Actions:    [0___]           │   │
│  │                                         │   │
│  │ AI Tools:                               │   │
│  │   Basic responses:     [0___]           │   │
│  │   Standard responses:  [0___]           │   │
│  │   Premium responses:   [0___]           │   │
│  │                                         │   │
│  │ 💡 Estimated credits/interaction: 8     │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  ┌─ Volume ────────────────────────────────┐   │
│  │ Interactions/Day:  [900____]            │   │
│  │ Days/Month:        ● 22 (working)       │   │
│  │                    ○ 30 (calendar)      │   │
│  │                                         │   │
│  │ 💡 Estimated: 176,000 credits/month     │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  ┌─ M365 Copilot Distribution ─────────────┐   │
│  │ % M365 Copilot Users:     [0___] %      │   │
│  │ % In M365 Apps:           [0___] %      │   │
│  │                                         │   │
│  │ 💡 Billable: 100% (no M365 exemption)   │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  [+ Add Another Agent]                          │
│                                                 │
│  ═══════════════════════════════════════════   │
│  Total Credits/Month: 176,000                   │
│  ═══════════════════════════════════════════   │
│                                                 │
│  [Next: Licensing Model →]                      │
└─────────────────────────────────────────────────┘
```

---

### Section 2: Licensing Model

```
┌─────────────────────────────────────────────────┐
│  Section 2: Licensing Model                     │
├─────────────────────────────────────────────────┤
│                                                 │
│  Select Licensing Model:                        │
│                                                 │
│  ┌─────────────────────────────────────────┐   │
│  │ ● Pay-as-you-go                         │   │
│  │   $0.01 per credit                      │   │
│  │   No commitment                         │   │
│  │   ───────────────────────────────────   │   │
│  │   Monthly: $1,760                       │   │
│  │   Annual: $21,120                       │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  ┌─────────────────────────────────────────┐   │
│  │ ○ Credit Pack Subscription              │   │
│  │   $200/pack (25k credits)               │   │
│  │                                         │   │
│  │   Number of packs: [7___]               │   │
│  │   ☑ Enable pay-as-you-go for overage   │   │
│  │   ───────────────────────────────────   │   │
│  │   Capacity: 175,000 credits             │   │
│  │   Utilization: 100.6% ⚠️               │   │
│  │   Overage: 1,000 credits                │   │
│  │   ───────────────────────────────────   │   │
│  │   Base: $1,400                          │   │
│  │   Overage: $10 (pay-as-you-go)          │   │
│  │   Monthly: $1,410                       │   │
│  │   Annual: $16,920                       │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  ┌─────────────────────────────────────────┐   │
│  │ ○ Microsoft 365 Copilot                 │   │
│  │   $30/user/month                        │   │
│  │                                         │   │
│  │   Number of users: [___]                │   │
│  │   External credits/month: [___]         │   │
│  │   External licensing: [Pay-as-you-go ▼] │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  ┌─ Optional: Professional Support ────────┐   │
│  │ ☐ Enable Professional Direct Support    │   │
│  │   Number of licenses: [___] (max 250)   │   │
│  │   $9/user/month                         │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  [← Back] [Next: Optimization →]                │
└─────────────────────────────────────────────────┘
```

---

### Section 3: Optimization & Comparison

```
┌─────────────────────────────────────────────────┐
│  Section 3: Optimization & Comparison           │
├─────────────────────────────────────────────────┤
│                                                 │
│  Model Comparison for 176,000 credits/month:   │
│                                                 │
│  ┌─────────────────────────────────────────┐   │
│  │         Pay-as-you-go vs Credit Pack    │   │
│  │  ┌────────────────┬──────────────────┐  │   │
│  │  │ Pay-as-you-go  │   Credit Pack    │  │   │
│  │  ├────────────────┼──────────────────┤  │   │
│  │  │ $1,760/month   │  $1,410/month    │  │   │
│  │  │ $21,120/year   │  $16,920/year    │  │   │
│  │  │                │  7 packs         │  │   │
│  │  │                │  100.6% util.    │  │   │
│  │  └────────────────┴──────────────────┘  │   │
│  │                                         │   │
│  │  💡 RECOMMENDATION: Credit Pack         │   │
│  │     Savings: $350/month ($4,200/year)   │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  ┌─ Break-even Analysis ──────────────────┐   │
│  │  Credit pack becomes cheaper above:     │   │
│  │  20,000 credits/month per pack          │   │
│  │                                         │   │
│  │  Your usage: 176,000 credits/month      │   │
│  │  = 8.8 packs equivalent                 │   │
│  │  → Credit pack is 19.9% cheaper ✓       │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  ┌─ Capacity Planning ────────────────────┐   │
│  │  Current config: 7 packs (175k)         │   │
│  │  Usage: 176k (100.6%)                   │   │
│  │                                         │   │
│  │  ⚠️ Warning: Slight overage detected    │   │
│  │                                         │   │
│  │  Options:                               │   │
│  │  1. Keep 7 packs + pay-as-you-go        │   │
│  │     Cost: $1,410/mo                     │   │
│  │                                         │   │
│  │  2. Increase to 8 packs (no overage)    │   │
│  │     Cost: $1,600/mo                     │   │
│  │     Utilization: 88%                    │   │
│  │                                         │   │
│  │  💡 Recommend: Option 1 (hybrid)        │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  [← Back] [Next: Multi-Environment (opt) →]     │
└─────────────────────────────────────────────────┘
```

---

### Section 4: Multi-Environment (Optional)

```
┌─────────────────────────────────────────────────┐
│  Section 4: Multi-Environment Planning (Opt.)   │
├─────────────────────────────────────────────────┤
│                                                 │
│  ☑ Enable multi-environment planning            │
│                                                 │
│  Total Tenant Credit Packs: [10___]             │
│  Total Capacity: 250,000 credits                │
│                                                 │
│  ┌─ Environment: Production ───────────────┐   │
│  │ Allocated: [100,000_] credits           │   │
│  │ Est. Usage: [120,000_] credits          │   │
│  │ ☑ Pay-as-you-go enabled                 │   │
│  │ ────────────────────────────────────    │   │
│  │ Utilization: 120% of allocation         │   │
│  │ Overage: 20,000 (from tenant pool)      │   │
│  │ Status: ✓ Protected by pay-as-you-go    │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  ┌─ Environment: Development ──────────────┐   │
│  │ Allocated: [0________] (tenant pool)    │   │
│  │ Est. Usage: [30,000__] credits          │   │
│  │ ☐ Pay-as-you-go enabled                 │   │
│  │ ────────────────────────────────────    │   │
│  │ Draws from: Tenant pool                 │   │
│  │ Status: ⚠️ Affected by tenant enforcement│   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  ┌─ Environment: Testing ──────────────────┐   │
│  │ Allocated: [0________] (tenant pool)    │   │
│  │ Est. Usage: [20,000__] credits          │   │
│  │ ☐ Pay-as-you-go enabled                 │   │
│  │ ────────────────────────────────────    │   │
│  │ Draws from: Tenant pool                 │   │
│  │ Status: ⚠️ Affected by tenant enforcement│   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  [+ Add Environment]                            │
│                                                 │
│  ┌─ Tenant Pool Analysis ──────────────────┐   │
│  │ Total capacity: 250,000                  │   │
│  │ Allocated: 100,000                       │   │
│  │ Tenant pool: 150,000                     │   │
│  │ ────────────────────────────────────     │   │
│  │ Tenant pool usage: 70,000 (Dev+Test+    │   │
│  │                            Prod overage) │   │
│  │ Utilization: 46.7%                       │   │
│  │ Enforcement threshold: 187,500 (125%)    │   │
│  │ ────────────────────────────────────     │   │
│  │ ✓ OK - Well within capacity              │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  [← Back] [Next: TCO →]                         │
└─────────────────────────────────────────────────┘
```

---

### Section 5: Total Cost of Ownership

```
┌─────────────────────────────────────────────────┐
│  Section 5: Total Cost of Ownership (TCO)       │
├─────────────────────────────────────────────────┤
│                                                 │
│  Calculation Period: [12___] months             │
│                                                 │
│  ┌─ Monthly Cost Breakdown ────────────────┐   │
│  │                                         │   │
│  │  Licensing:           $1,410            │   │
│  │  Professional Support: $0               │   │
│  │  Dataverse (est.):     N/A              │   │
│  │  ────────────────────────────────────   │   │
│  │  Total Monthly:       $1,410            │   │
│  │                                         │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  ┌─ Period Cost (12 months) ───────────────┐   │
│  │                                         │   │
│  │  Total:  $16,920                        │   │
│  │                                         │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  ┌─ Breakdown ─────────────────────────────┐   │
│  │  [████████████████████████] 100%        │   │
│  │  Licensing: $16,920 (100%)              │   │
│  │  Support: $0 (0%)                       │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  ┌─ Assumptions ───────────────────────────┐   │
│  │  • Pricing in USD ERP, subject to change│   │
│  │  • Billing rates from Sept 1, 2025      │   │
│  │  • M365 free usage only in M365 apps    │   │
│  │  • Dataverse add'l capacity not incl.   │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  [← Back] [Calculate & View Results →]          │
└─────────────────────────────────────────────────┘
```

---

## 📊 Results Page

```
┌─────────────────────────────────────────────────┐
│  Results: Copilot Studio Cost Calculation       │
├─────────────────────────────────────────────────┤
│                                                 │
│  ┌─ Summary ───────────────────────────────┐   │
│  │  Total Credits/Month: 176,000           │   │
│  │  Model: Credit Pack (7 packs + PAYG)    │   │
│  │  Monthly Cost: $1,410                   │   │
│  │  Annual Cost: $16,920                   │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  ┌─ Charts ────────────────────────────────┐   │
│  │  [Cost Comparison Bar Chart]            │   │
│  │  [Credits Breakdown Pie Chart]          │   │
│  │  [Monthly Trend Line Chart]             │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  ┌─ Recommendations ───────────────────────┐   │
│  │  ✓ Credit pack is 19.9% cheaper         │   │
│  │  ✓ Hybrid approach (pack + PAYG)        │   │
│  │  ⚠️ Minor overage - consider 8 packs    │   │
│  │  💡 Enable pay-as-you-go for safety     │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  ┌─ Actions ───────────────────────────────┐   │
│  │  [📄 Export PDF]                        │   │
│  │  [📊 Export Excel]                      │   │
│  │  [💾 Save Configuration]                │   │
│  │  [🔗 Share Link]                        │   │
│  │  [📧 Email Report]                      │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  [← Edit Configuration] [Start New Calculation] │
└─────────────────────────────────────────────────┘
```

---

## 🎨 Design System

### Color Palette

```css
/* Primary */
--color-primary: #0078D4; /* Microsoft Blue */
--color-primary-dark: #106EBE;
--color-primary-light: #50E6FF;

/* Status */
--color-success: #107C10; /* Green */
--color-warning: #FFB900; /* Yellow */
--color-error: #D13438; /* Red */
--color-info: #0078D4; /* Blue */

/* Neutral */
--color-gray-50: #FAFAFA;
--color-gray-100: #F3F2F1;
--color-gray-200: #EDEBE9;
--color-gray-300: #E1DFDD;
--color-gray-500: #8A8886;
--color-gray-700: #605E5C;
--color-gray-900: #323130;
```

### Typography

```css
/* Headings */
--font-heading: 'Segoe UI', system-ui, sans-serif;
--heading-1: 32px / 40px (2rem / 2.5rem);
--heading-2: 24px / 32px (1.5rem / 2rem);
--heading-3: 20px / 28px (1.25rem / 1.75rem);
--heading-4: 16px / 24px (1rem / 1.5rem);

/* Body */
--font-body: 'Segoe UI', system-ui, sans-serif;
--body-large: 16px / 24px;
--body-regular: 14px / 20px;
--body-small: 12px / 16px;

/* Code/Numbers */
--font-mono: 'Consolas', 'Monaco', monospace;
```

### Components

```css
/* Cards */
.card {
  background: white;
  border: 1px solid var(--color-gray-200);
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  padding: 24px;
}

/* Buttons */
.button-primary {
  background: var(--color-primary);
  color: white;
  padding: 12px 24px;
  border-radius: 4px;
  font-weight: 600;
}

.button-secondary {
  background: white;
  color: var(--color-primary);
  border: 1px solid var(--color-primary);
  padding: 12px 24px;
  border-radius: 4px;
}

/* Inputs */
.input {
  border: 1px solid var(--color-gray-300);
  border-radius: 4px;
  padding: 8px 12px;
  font-size: 14px;
}

.input:focus {
  border-color: var(--color-primary);
  outline: 2px solid var(--color-primary-light);
}
```

---

## 📱 Responsive Design

### Breakpoints

```css
/* Mobile */
@media (max-width: 640px) { }

/* Tablet */
@media (min-width: 641px) and (max-width: 1024px) { }

/* Desktop */
@media (min-width: 1025px) { }
```

### Mobile Adaptations

- Stack sections vertically
- Collapsible advanced options
- Swipeable charts
- Bottom sheet for results
- Simplified navigation

---

## 🔌 Tech Stack Recommendations

### Frontend

```
React 18+ or Next.js 14+
TypeScript
TailwindCSS or Material-UI
Chart.js or Recharts
React Hook Form (for forms)
Zod (for validation)
```

### State Management

```
Zustand or Jotai (lightweight)
React Query (for server state, if applicable)
```

### Export/PDF

```
jsPDF (PDF generation)
xlsx (Excel export)
html2canvas (screenshot for PDF)
```

### Deployment

```
Vercel (recommended for Next.js)
Netlify
Azure Static Web Apps
```

---

## 📂 File Structure

```
copilot-studio-calculator/
├── src/
│   ├── components/
│   │   ├── simple-mode/
│   │   │   ├── SimpleCalculator.tsx
│   │   │   ├── TemplateSelector.tsx
│   │   │   └── QuickResults.tsx
│   │   ├── advanced-mode/
│   │   │   ├── AgentConfig.tsx
│   │   │   ├── LicensingModel.tsx
│   │   │   ├── Optimization.tsx
│   │   │   ├── MultiEnvironment.tsx
│   │   │   └── TCO.tsx
│   │   ├── results/
│   │   │   ├── ResultsSummary.tsx
│   │   │   ├── CostChart.tsx
│   │   │   ├── Recommendations.tsx
│   │   │   └── ExportActions.tsx
│   │   └── shared/
│   │       ├── Input.tsx
│   │       ├── Card.tsx
│   │       ├── Button.tsx
│   │       └── Alert.tsx
│   ├── lib/
│   │   ├── constants.ts
│   │   ├── types.ts
│   │   ├── calculations.ts
│   │   ├── validation.ts
│   │   └── templates.ts
│   ├── hooks/
│   │   ├── useCalculator.ts
│   │   └── useValidation.ts
│   ├── pages/
│   │   ├── index.tsx (home)
│   │   ├── simple.tsx
│   │   ├── advanced.tsx
│   │   └── results.tsx
│   └── styles/
│       └── globals.css
├── docs/
│   ├── 01-BILLING-RATES.md
│   ├── 02-OVERAGE-ENFORCEMENT.md
│   ├── 03-DATA-MODEL.md
│   ├── 04-CALCULATION-FORMULAS.md
│   ├── 05-EDGE-CASES.md
│   └── 06-CALCULATOR-SPEC.md (this file)
├── public/
│   └── assets/
├── package.json
└── README.md
```

---

## 🚀 Development Phases

### Phase 1: MVP (2-3 weeks)
- ✅ Simple mode
- ✅ Basic agent configuration
- ✅ Pay-as-you-go & Credit pack models
- ✅ Results page with cost breakdown
- ✅ Export to PDF

### Phase 2: Advanced Features (2-3 weeks)
- ✅ Advanced mode (all sections)
- ✅ M365 Copilot model
- ✅ Multi-environment planning
- ✅ TCO calculation
- ✅ Optimization recommendations
- ✅ Charts & visualizations

### Phase 3: Polish & Deploy (1-2 weeks)
- ✅ Responsive design
- ✅ Error handling
- ✅ Loading states
- ✅ Tooltips & help text
- ✅ Excel export
- ✅ Save/load configurations
- ✅ Share functionality
- ✅ Analytics (optional)

---

## 📚 Documentation Requirements

### User Documentation
- Getting started guide
- Feature walkthrough
- FAQs
- Troubleshooting

### Technical Documentation
- API documentation (if backend exists)
- Calculation methodology
- Edge cases handling
- Testing strategy

---

## ✅ Success Criteria

**Functional:**
- ✅ Accurate calculations (validated against examples)
- ✅ All edge cases handled
- ✅ Responsive on mobile/tablet/desktop
- ✅ Export works reliably

**Non-functional:**
- ✅ < 3s load time
- ✅ Accessible (WCAG 2.1 AA)
- ✅ Browser support: Chrome, Firefox, Safari, Edge (latest 2 versions)
- ✅ SEO optimized

**Business:**
- ✅ Reduces sales cycle time
- ✅ Empowers self-service calculations
- ✅ Professional appearance
