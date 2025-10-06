# Overage Enforcement Policy - Copilot Studio

> **Źródło:** Billing rates and management - Microsoft Copilot Studio.pdf
>
> **Dotyczy:** Wszystkich tenantów używających prepaid capacity model (Credit Packs)

---

## ⚠️ Kluczowa reguła

```
ENFORCEMENT THRESHOLD = 125% of prepaid capacity
```

**Microsoft pozwala na pewien poziom overage (grace period), aby uniknąć blokowania procesów biznesowych.**

Po przekroczeniu 125% threshold - **agenci są wyłączani**.

---

## 📏 Usage Threshold (Próg użycia)

### Kalkulacja progu enforcement

```typescript
const packCapacity = numberOfPacks × 25000;
const enforcementThreshold = packCapacity × 1.25;

// Przykład:
// 10 packs = 250,000 Credits
// Enforcement przy: 250,000 × 1.25 = 312,500 Credits
```

### Strefy użycia

| Użycie | % Capacity | Status | Akcja |
|--------|-----------|--------|-------|
| 0 - 100% | 0-100% | ✅ Normal | Brak akcji |
| 100.01% - 125% | 100.01-125% | ⚠️ Grace Period | Warning, ale agenci działają |
| 125%+ | >125% | 🛑 Enforcement | Agenci są wyłączani |

---

## 🚨 Action on Overage (125%+)

### Co się dzieje przy enforcement:

1. **Custom agents są DISABLED (wyłączone)**
   - Wyłączenie NIE przerywa trwającej konwersacji
   - Bieżąca konwersacja może się zakończyć normalnie
   - Wszystkie **kolejne próby** wywołania agenta są **odrzucane**

2. **Agents pozostają disabled dopóki:**
   - Capacity nie zostanie zwiększona (zakup packs), LUB
   - Capacity nie zostanie zresetowana (nowy miesiąc), LUB
   - Pay-as-you-go meter nie zostanie włączony

---

## 📧 Notification Mechanism

### Powiadomienia są wysyłane gdy enforcement jest wyzwalany:

1. **Email notification**
   - Wysyłany do designated administrator tenant
   - Informuje o przekroczeniu limitu

2. **Power Platform Admin Center notification**
   - Widoczny alert w PPAC
   - Dashboard pokazuje status overage

---

## 💬 Agent Behavior Post-Enforcement

### Co widzą użytkownicy końcowi:

Po wyzwoleniu enforcement i zakończeniu bieżącej konwersacji, użytkownicy próbujący wejść w interakcję z agentem otrzymują jeden z komunikatów:

```
"There is a billing issue."
```

```
"This agent is currently unavailable. It has reached its usage limit."
```

**Agent jest całkowicie niedostępny** do czasu rozwiązania problemu capacity.

---

## 🏢 Multi-Environment Enforcement - Szczegółowe zasady

### Scenariusz przykładowy

**Tenant configuration:**
```
Total tenant capacity: 25,000 Copilot Credits (1 pack)

Environment A: 10,000 Credits allocated
Environment B: No allocation
Environment C: No allocation
Environment D: 500 Credits allocated + pay-as-you-go enabled

Remaining tenant pool: 25,000 - 10,000 - 500 = 14,500 Credits
```

### Zasady enforcement dla każdego environment:

#### Environment A (Dedicated allocation: 10,000)
```typescript
IF (Environment A zużyło < 10,000 Credits)
   THEN czerpie tylko ze swojej alokacji
   AND nie wpływa na tenant pool

IF (Environment A zużyło 10,000 Credits)
   THEN może czerpać z tenant pool (14,500)
   AND dołącza do Env B i C w konsumpcji tenant pool

// WAŻNE:
IF (tenant już jest na 125% przez Env B i C)
   AND (Env A ma pozostałe Credits w swojej alokacji)
   THEN enforcement NIE dotyczy Env A
```

#### Environment B i C (No allocation - tenant pool only)
```typescript
Shared pool: 14,500 Credits
Enforcement threshold: 14,500 × 1.25 = 18,125 Credits

IF (Env B consumption + Env C consumption > 18,125)
   THEN enforcement jest wyzwalany
   AND agenci w Env B i C są disabled
```

#### Environment D (500 Credits + pay-as-you-go)
```typescript
IF (Env D zużyło <= 500 Credits)
   THEN czerpie ze swojej alokacji
   AND cost = $0 (poza credit pack subscription)

IF (Env D zużyło > 500 Credits)
   THEN pay-as-you-go meter się włącza
   AND overage = (usage - 500) × $0.01
   AND agenci NIE są disabled (pay-as-you-go zapewnia ciągłość)

// KLUCZOWE:
// Env D NIE jest dotknięte tenant overage enforcement
// Działa niezależnie dzięki pay-as-you-go
```

### Enforcement logic summary

```typescript
function checkEnforcement(environments, tenantCapacity) {
  // 1. Calculate allocated and tenant pool
  let totalAllocated = environments
    .filter(e => e.allocation > 0)
    .reduce((sum, e) => sum + e.allocation, 0);

  let tenantPool = tenantCapacity - totalAllocated;
  let tenantPoolThreshold = tenantPool × 1.25;

  // 2. Calculate tenant pool consumption
  let tenantPoolUsage = 0;

  for (let env of environments) {
    if (env.allocation === 0) {
      // Env without allocation - draws from tenant pool
      tenantPoolUsage += env.usage;
    } else if (env.usage > env.allocation) {
      // Env exceeded allocation - draws overage from tenant pool
      tenantPoolUsage += (env.usage - env.allocation);
    }
  }

  // 3. Check enforcement
  let enforcementTriggered = tenantPoolUsage > tenantPoolThreshold;

  // 4. Determine which environments are affected
  let affectedEnvironments = [];

  for (let env of environments) {
    if (env.hasPayAsYouGo) {
      // Protected by pay-as-you-go
      continue;
    }

    if (env.allocation > 0 && env.usage <= env.allocation) {
      // Has allocation and within limit - not affected
      continue;
    }

    // Drawing from tenant pool - affected by enforcement
    affectedEnvironments.push(env.name);
  }

  return {
    enforcementTriggered,
    affectedEnvironments,
    tenantPoolUsage,
    tenantPoolCapacity: tenantPool,
    tenantPoolThreshold,
    utilizationPercentage: (tenantPoolUsage / tenantPool) × 100
  };
}
```

---

## 💡 Opcje przy braku capacity

### Gdy environment osiągnie overage, dostępne opcje:

### 1. Reallocate Capacity
```
Przesunięcie istniejącej capacity:
- Z organization (tenant) level
- Z innego environment
- Wymaga: Admin access do PPAC
```

### 2. Purchase More Capacity
```
Zakup dodatkowych credit packs:
- 1 pack = 25,000 Credits = $200/month
- Capacity jest dostępna natychmiast po zakupie
- Wymaga: Procurement process
```

### 3. Enable Pay-as-you-go Meter
```
Konfiguracja consumptive meter:
- Obsługuje overage automatycznie
- $0.01 per Credit powyżej prepaid capacity
- Zapobiega service disruption
- Wymaga: Azure subscription
```

---

## 🎯 Best Practices - Unikanie enforcement

### 1. Monitoring
```
✅ Regularnie sprawdzaj usage w PPAC
✅ Konfiguruj alerty przy 80%, 90%, 100% capacity
✅ Analizuj trendy miesięczne
```

### 2. Planning
```
✅ Kup credit packs z 10-20% buforem
✅ Uwzględnij sezonowość i wzrost użycia
✅ Testuj agentów przed produkcją
```

### 3. Hybrid Approach (REKOMENDOWANE)
```
✅ Credit packs dla baseline usage
✅ Pay-as-you-go dla overage i spikeów
✅ Zapewnia ciągłość + optymalizację kosztów
```

### 4. Environment Strategy
```
✅ Dedykuj allocation dla critical environments
✅ Włącz pay-as-you-go dla production environments
✅ Monitoruj tenant pool dla shared environments
```

---

## 📊 Monitoring w Power Platform Admin Center

### Jak sprawdzić usage:

1. **Otwórz PPAC**
   ```
   https://admin.powerplatform.microsoft.com
   ```

2. **Nawigacja:**
   ```
   Licensing (side navigation)
   → Copilot Studio
   → Summary tab (capacity summary)
   → Environments tab (per-environment details)
   ```

3. **Metryki do monitorowania:**
   ```
   - Total Credits consumed (tenant)
   - Credits consumed per environment
   - Utilization percentage
   - Remaining capacity
   - Overage amount (jeśli występuje)
   ```

---

## ⚡ Pay-as-you-go Setup (Ochrona przed enforcement)

### Konfiguracja pay-as-you-go meter:

1. **Link environment do Azure subscription**
   ```
   PPAC → Environments → Select environment
   → Settings → Billing policy
   → Link to Azure subscription
   ```

2. **Włącz Copilot Studio meter**
   ```
   Azure Portal → Cost Management + Billing
   → Copilot Studio pay-as-you-go meter
   → Enable for environment
   ```

3. **Weryfikacja**
   ```
   PPAC → Environment settings
   → Billing → Verify pay-as-you-go enabled
   ```

**Po włączeniu:**
- Usage powyżej prepaid capacity jest automatycznie rozliczane
- Brak service disruption
- Billing przez Azure subscription
- Możliwość unlink w dowolnym momencie

---

## 🔢 Przykładowy scenariusz enforcement

### Setup:
```
Tenant: 5 credit packs = 125,000 Credits
Environment Prod: 75,000 allocated
Environment Dev: No allocation
Environment Test: No allocation
```

### Month consumption:
```
Prod: 80,000 Credits (5,000 overage z alokacji)
Dev: 30,000 Credits (z tenant pool)
Test: 25,000 Credits (z tenant pool)
```

### Enforcement check:
```typescript
// Tenant pool
tenantPool = 125,000 - 75,000 = 50,000
tenantPoolThreshold = 50,000 × 1.25 = 62,500

// Tenant pool consumption
prodOverage = 80,000 - 75,000 = 5,000
devUsage = 30,000
testUsage = 25,000
total = 5,000 + 30,000 + 25,000 = 60,000

// Check
if (60,000 > 62,500) {
  // FALSE - still in grace period
  status = "Warning: 96% of tenant pool threshold";
  enforcement = false;
} else {
  status = "OK";
}
```

**Rezultat:** ⚠️ Warning - blisko enforcement, ale agenci działają

**Rekomendacja:** Zakup 1 dodatkowego packa LUB włączenie pay-as-you-go

---

## 📝 Podsumowanie kluczowych punktów

| Aspekt | Wartość/Opis |
|--------|--------------|
| **Threshold** | 125% of prepaid capacity |
| **Grace period** | 100.01% - 125% (warning, ale brak enforcement) |
| **Action** | Disable custom agents |
| **Current conversation** | Nie jest przerywana |
| **Notification** | Email + PPAC alert |
| **User message** | "Billing issue" lub "Usage limit reached" |
| **Rozwiązanie** | Reallocate / Purchase / Pay-as-you-go |
| **Environment allocation** | Chroni przed tenant enforcement (jeśli w limicie) |
| **Pay-as-you-go** | Całkowicie eliminuje enforcement risk |
