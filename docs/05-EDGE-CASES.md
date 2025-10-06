# Edge Cases & Special Scenarios - Copilot Studio

> **Przeznaczenie:** Dokumentacja wszystkich edge cases, corner cases i specjalnych scenariuszy
>
> **Ważność:** Krytyczna dla poprawnej implementacji kalkulatora

---

## 🎯 M365 Copilot - Free Usage Scenarios

### Edge Case 1: Partial M365 Usage

**Scenariusz:**
Agent używany zarówno w M365 apps (FREE) jak i poza nimi (płatne)

**Przykład:**
```
- 100 total interakcji/dzień
- 60% użytkowników ma M365 Copilot license
- 80% ich interakcji jest w M365 apps (Teams, SharePoint)
- 20% ich interakcji jest external (np. website)
```

**Kalkulacja:**
```typescript
// M365 free portion
const m365FreePercentage = 0.60 × 0.80 = 0.48 (48%)

// Non-M365 users + M365 external usage
const billablePercentage = 1 - 0.48 = 0.52 (52%)

// If 8 credits per interaction, 100 interactions/day:
const totalCreditsDay = 8 × 100 = 800
const m365FreedCredits = 800 × 0.48 = 384
const billableCredits = 800 × 0.52 = 416 credits/day
```

**Implementacja:**
```typescript
const m365FreeRate =
  (percentageM365Users / 100) ×
  (percentageInM365Apps / 100);

const billableCredits =
  totalCredits × (1 - m365FreeRate);
```

---

### Edge Case 2: M365 Copilot User Outside M365 Apps

**Scenariusz:**
User ma licencję M365 Copilot, ale używa agenta poza M365 apps (np. na external website)

**Reguła:**
```typescript
if (userHasM365Copilot && inM365Apps) {
  cost = 0; // FREE
} else {
  cost = normalBillingRates; // PŁATNE
}
```

**Uwaga:**
M365 Copilot license **NIE zapewnia** free usage poza M365 apps - nawet dla authenticated users.

---

### Edge Case 3: Lista M365 Apps - Dokładne dopasowanie

**M365 Apps (FREE usage):**
Word, Excel, PowerPoint, Outlook, Exchange, SharePoint, OneNote, OneDrive, Microsoft Stream, Microsoft Bookings, Microsoft Access, Viva Engage, Viva Insights, Microsoft Lists, Microsoft Forms, Sway, Visio, Microsoft Planner, Microsoft To Do, Microsoft Loop, Clipchamp, M365 Copilot Chat, Teams

**POZA M365 Apps (płatne nawet dla M365 Copilot users):**
- External website
- Mobile app (nie Teams)
- Facebook Messenger
- WhatsApp
- SMS
- Custom integration

---

## 🤖 Autonomous Triggers

### Edge Case 4: Classic Answer w Autonomous Trigger

**Scenariusz:**
Agent autonomous z classic answer

**Reguła:**
```typescript
if (isAutonomouslyTriggered && classicAnswers > 0) {
  // Classic answers are N/A for autonomous triggers
  throw new Error("Classic answers not available for autonomous triggers");
}
```

**Billing rate dla autonomous:**
```
- Classic answer: N/A (not applicable)
- Generative answer: 2 Credits (same as interactive)
- Agent action: 5 Credits (same as interactive)
- etc.
```

---

### Edge Case 5: Autonomous Trigger + M365 Copilot

**Scenariusz:**
Autonomous trigger w środowisku M365 Copilot

**Pytanie:**
Czy autonomous trigger dla M365 Copilot user jest FREE?

**Odpowiedź:**
**TAK** - jeśli autonomous trigger działa w kontekście M365 apps (np. trigger w SharePoint, Teams)

**Przykład:**
```
Trigger: Nowy plik w SharePoint
Agent: Przetwarza plik i tworzy summary
User: M365 Copilot licensed
Result: FREE (0 Credits)
```

---

## 🔄 Agent Actions - Podwójne naliczanie

### Edge Case 6: Agent Action + Tool Usage

**Scenariusz:**
Agent wywołuje AI Tools prompt w ramach Agent Action

**Billing:**
```typescript
// Agent invokes AI Tools Standard (10 responses)
const agentActionCost = 5; // invocation itself
const toolUsageCost = 15; // AI Tools Standard (10 responses)
const totalCost = agentActionCost + toolUsageCost; // 20 Credits
```

**Reguła:**
Gdy agent wywołuje Knowledge Search/Retrieval lub AI Tools:
1. **Invocation** = 5 Credits (Agent Action)
2. **Tool usage** = według stawki narzędzia (osobno)

**Implementacja:**
```typescript
if (agentUsesTools) {
  credits += AGENT_ACTION; // invocation
  credits += calculateToolUsage(); // tool-specific
}
```

---

### Edge Case 7: Wiele Agent Actions w jednej interakcji

**Scenariusz:**
Single user prompt → agent wykonuje 4 actions (check availability, get pricing, calculate discount, send email)

**Kalkulacja:**
```typescript
const agentActions = 4;
const credits = agentActions × 5 = 20 Credits;
```

**Uwaga:**
Każda akcja (trigger, topic transition, deep reasoning step) = osobny Agent Action

---

## 🧠 Deep Reasoning

### Edge Case 8: Deep Reasoning w AI Prompts vs Agent Flows

**Scenariusz:**
Agent używa deep reasoning (model o1)

**Billing zależy od kontekstu:**

**W AI Prompts:**
```typescript
// Uses: Text and generative AI tools (premium)
const cost = Math.ceil(responses / 10) × 100; // 100 Credits per 10 responses
```

**W Agent Flows:**
```typescript
// Uses: Flow actions rate
const cost = (actions / 100) × 13; // 13 Credits per 100 actions
```

**Implementacja:**
```typescript
if (deepReasoningContext === "ai-prompt") {
  credits += Math.ceil(responses / 10) × AI_TOOLS_PREMIUM_PER_10;
} else if (deepReasoningContext === "agent-flow") {
  credits += (actions / 100) × AGENT_FLOW_ACTIONS_PER_100;
}
```

---

## 📦 Overage & Enforcement

### Edge Case 9: Exacty 125% Threshold

**Scenariusz:**
Usage = exactly 125.000% of capacity

**Pytanie:**
Czy enforcement jest wyzwalany?

**Odpowiedź:**
```typescript
const threshold = capacity × 1.25;

if (usage > threshold) { // STRICTLY greater than
  triggerEnforcement();
}

// At exactly 125%:
// usage = capacity × 1.25
// usage > threshold = false
// NO enforcement
```

**Reguła:**
Enforcement wyzwalany przy **PRZEKROCZENIU** 125%, nie AT 125%

---

### Edge Case 10: Overage w ostatnim dniu miesiąca

**Scenariusz:**
30. dzień miesiąca, usage przekracza 125%

**Pytanie:**
Czy enforcement będzie aktywny zanim miesiąc się zresetuje?

**Odpowiedź:**
**TAK** - enforcement działa natychmiast, niezależnie od dnia miesiąca

**Timeline:**
```
Day 30, 11:00 AM: Usage = 126% → Enforcement triggered
Day 30, 11:01 AM: Agents disabled, users see error
Day 30, 11:59 PM: Still disabled
Day 1 (new month), 12:00 AM: Capacity resets, agents enabled (if no other issues)
```

---

### Edge Case 11: Multi-Environment - Environment bez allocation

**Scenariusz:**
Environment bez dedykowanej alokacji

**Reguła:**
```typescript
if (env.allocation === 0) {
  // Environment draws ENTIRELY from tenant pool
  tenantPoolUsage += env.usage;
}
```

**Enforcement check:**
```typescript
const tenantPoolThreshold = tenantPoolRemaining × 1.25;

if (tenantPoolUsage > tenantPoolThreshold) {
  // Disable agents in ALL environments drawing from tenant pool
  // (except those with pay-as-you-go)
}
```

---

### Edge Case 12: Environment z allocation + pay-as-you-go

**Scenariusz:**
Environment ma 10k allocation + pay-as-you-go enabled

**Behavior:**
```typescript
// Usage scenarios:
if (usage <= 10000) {
  cost = 0; // covered by allocation (part of credit pack subscription)
  source = "allocated credits";
}

if (usage > 10000 && usage <= tenantPoolLimit) {
  overage = usage - 10000;
  cost = 0; // draws from tenant pool
  source = "tenant pool";
}

if (tenantPool exhausted) {
  overage = usage - 10000 - tenantPoolDraw;
  cost = overage × 0.01; // pay-as-you-go kicks in
  source = "pay-as-you-go";
}
```

**Enforcement:**
Pay-as-you-go **CHRONI** environment przed enforcement

---

## 🔢 Rounding & Precision

### Edge Case 13: AI Tools - Niecałe "10 responses"

**Scenariusz:**
Agent używa AI Tools Standard: 7 responses

**Kalkulacja:**
```typescript
const responses = 7;
const sets = Math.ceil(responses / 10); // ceil(0.7) = 1
const credits = sets × 15; // 1 × 15 = 15 Credits
```

**Reguła:**
Zawsze **zaokrąglaj W GÓRĘ** do pełnego "10 responses" set

**Przykłady:**
```
1 response → 1 set → 15 Credits
10 responses → 1 set → 15 Credits
11 responses → 2 sets → 30 Credits
20 responses → 2 sets → 30 Credits
21 responses → 3 sets → 45 Credits
```

---

### Edge Case 14: Agent Flow Actions - Niecałe "100 actions"

**Scenariusz:**
Agent Flow wykonuje 50 actions

**Kalkulacja:**
```typescript
const actions = 50;
const credits = (actions / 100) × 13; // 0.5 × 13 = 6.5 Credits
```

**Pytanie:**
Czy zaokrąglić?

**Odpowiedź:**
Dokumentacja nie specyfikuje - **prawdopodobnie** dozwolone fractional credits

**Rekomendacja dla kalkulatora:**
```typescript
// Option 1: Keep fractional (more accurate)
const credits = (actions / 100) × 13; // 6.5

// Option 2: Round to 2 decimals (for display)
const credits = Math.round((actions / 100) × 13 × 100) / 100; // 6.50

// Option 3: Round up (conservative)
const credits = Math.ceil((actions / 100) × 13); // 7
```

---

## 💰 Cost Precision

### Edge Case 15: Sub-cent amounts

**Scenariusz:**
50 Credits × $0.01 = $0.50

**Pytanie:**
Jak obsługiwać sub-cent amounts?

**Przykład:**
```typescript
const credits = 0.5;
const cost = credits × 0.01; // $0.005
```

**Rekomendacja:**
```typescript
// Round to 2 decimal places (standard currency)
const cost = Math.round(credits × 0.01 × 100) / 100;

// For display
const displayCost = cost.toFixed(2); // "$0.01"
```

---

## 📊 Dataverse

### Edge Case 16: Dataverse capacity overage

**Scenariusz:**
Użycie Dataverse przekracza default capacity (5GB DB, 20GB File, 2GB Log)

**Reguła:**
```
Dodatkowa pojemność można zakupić w przyrostach 1 GB
Cena: NIE OKREŚLONA w dokumentacji
```

**Implementacja kalkulatora:**
```typescript
if (dataverseUsage.databaseGB > DATAVERSE_DEFAULT_DB_GB) {
  const additionalGB = dataverseUsage.databaseGB - DATAVERSE_DEFAULT_DB_GB;

  warning.push(
    `Dataverse Database: ${additionalGB} GB additional capacity needed. ` +
    `Pricing not available in documentation - contact Microsoft Sales.`
  );
}
```

---

### Edge Case 17: Dataverse accrual w multi-product tenants

**Scenariusz:**
Tenant ma: Copilot Studio + Power Apps + Dynamics 365

**Reguła:**
```
Dataverse capacity AKUMULUJE się across products:
- First product = 10GB DB, 20GB File, 2GB Log (default)
- Additional products = ADD accrued capacity
- Copilot Studio default = 5GB DB, 20GB File, 2GB Log
```

**Przykład:**
```
Tenant purchases (in order):
1. Power Apps Premium (10 licenses)
   → Default: 10GB DB, 20GB File, 2GB Log
   → Accrued: 10×250MB DB, 10×2GB File = 2.5GB DB, 20GB File
   → Total: 12.5GB DB, 40GB File, 2GB Log

2. Copilot Studio (5 packs)
   → Default: ALREADY HAS (from Power Apps)
   → Accrued: NONE (Copilot Studio doesn't accrue per-pack)
   → Total: 12.5GB DB, 40GB File, 2GB Log (unchanged)
```

**Implementacja:**
Kalkulator powinien **założyć**, że Copilot Studio jest JEDYNYM produktem (conservative estimate)

---

## 🎫 Professional Support

### Edge Case 18: Support licenses > 250

**Scenariusz:**
User próbuje zakupić 300 Professional Support licenses

**Reguła:**
```typescript
const MAX_SUPPORT_LICENSES = 250;
const requestedLicenses = 300;
const actualLicenses = Math.min(requestedLicenses, MAX_SUPPORT_LICENSES); // 250

warning.push(
  `Professional Support is limited to ${MAX_SUPPORT_LICENSES} licenses. ` +
  `Requested: ${requestedLicenses}, Applied: ${actualLicenses}`
);
```

---

### Edge Case 19: Support bez primary licensing

**Scenariusz:**
User chce tylko Professional Support, bez Copilot Studio license

**Reguła:**
Professional Support wymaga **active Copilot Studio licensing**

**Walidacja:**
```typescript
if (support.enabled && !licensing.copilotstudio) {
  error.push(
    "Professional Direct Support requires active Copilot Studio licensing"
  );
}
```

---

## 🌍 Geographic & Compliance

### Edge Case 20: Tenant Graph Grounding - Data residency

**Scenariusz:**
Tenant w EU używa Tenant Graph Grounding

**Uwaga z dokumentacji:**
> "Disable data movement across geographic locations for Copilot Studio generative AI features outside the United States."

**Implementacja kalkulatora:**
```typescript
// Kalkulator NIE musi obsługiwać geo-restrictions
// Ale może dodać info note:

if (useTenantGraphGrounding) {
  note.push(
    "Tenant Graph Grounding: Ensure data residency policies are configured in PPAC"
  );
}
```

---

## 📅 Billing Cycles

### Edge Case 21: Mid-month purchase

**Scenariusz:**
User kupuje credit packs w połowie miesiąca

**Pytanie:**
Czy capacity jest pro-rated?

**Odpowiedź:**
Dokumentacja **NIE określa** pro-rating

**Założenie kalkulatora:**
```typescript
// Assume FULL month capacity regardless of purchase date
const monthlyCapacity = numberOfPacks × CREDITS_PER_PACK;

note.push(
  "Calculator assumes full month capacity. " +
  "Actual billing may be pro-rated for partial months - consult Microsoft documentation."
);
```

---

### Edge Case 22: Annual vs Monthly billing

**Scenariusz:**
Credit pack subscription - monthly vs annual billing

**Dokumentacja:**
> "billed annually"

**Reguła:**
```typescript
const monthlyPrice = 200; // per month
const billingCycle = "annual";
const upfrontCost = monthlyPrice × 12; // $2,400 paid annually
```

**Kalkulacja kosztów:**
```typescript
// Display monthly equivalent
const monthlyCost = numberOfPacks × 200; // $200/pack/month

// Display annual commitment
const annualCost = monthlyCost × 12; // billed annually
```

---

## 🔍 Validation Edge Cases

### Edge Case 23: Zero interakcji/dzień

**Scenariusz:**
Agent z 0 interakcji/dzień

**Walidacja:**
```typescript
if (interactionsPerDay <= 0) {
  error.push("Interactions per day must be greater than 0");
}
```

---

### Edge Case 24: Negatywne wartości

**Scenariusz:**
User wprowadza negatywne credits/costs

**Walidacja:**
```typescript
if (creditsPerMonth < 0) {
  error.push("Credits per month cannot be negative");
}

if (numberOfPacks < 0) {
  error.push("Number of packs cannot be negative");
}
```

---

### Edge Case 25: Bardzo duże liczby

**Scenariusz:**
1,000,000,000 Credits/month

**Handling:**
```typescript
const MAX_SAFE_CREDITS = Number.MAX_SAFE_INTEGER / 100; // dla oblicze precision

if (creditsPerMonth > MAX_SAFE_CREDITS) {
  warning.push(
    "Extremely large credit volume - results may lose precision. " +
    "Contact Microsoft Sales for enterprise pricing."
  );
}
```

---

## 📝 Summary - Kluczowe Edge Cases dla Implementacji

| # | Edge Case | Implementacja Required |
|---|-----------|------------------------|
| 1 | Partial M365 usage | ✅ CRITICAL - proper percentage calculation |
| 2 | M365 outside apps | ✅ CRITICAL - enforce app check |
| 4 | Autonomous + Classic | ✅ CRITICAL - validation error |
| 6 | Agent Action + Tools | ✅ CRITICAL - double billing |
| 9 | Exactly 125% threshold | ✅ IMPORTANT - use > not >= |
| 11 | Env no allocation | ✅ IMPORTANT - tenant pool logic |
| 13 | AI Tools rounding | ✅ IMPORTANT - Math.ceil() |
| 18 | Support > 250 | ✅ IMPORTANT - cap + warning |
| 23-25 | Input validation | ✅ IMPORTANT - prevent errors |

**Pozostałe:**
Informacyjne - dodać jako notes/warnings w UI
