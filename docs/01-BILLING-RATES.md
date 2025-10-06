# Microsoft Copilot Studio - Billing Rates & Pricing

> **Źródło:** Billing rates and management - Microsoft Copilot Studio.pdf + Microsoft Copilot Studio Licensing Guide July 2025.pdf
>
> **Data aktualizacji:** Październik 2025
>
> **Ważna zmiana:** Od 1 września 2025 jednostką rozliczeniową są **Copilot Credits** (wcześniej "messages")

---

## 🔑 Podstawowe informacje

### Copilot Credits - Jednostka rozliczeniowa

**Copilot Credits** są jednostką mierzącą użycie agentów. Całkowity koszt jest kalkulowany na podstawie sumy Copilot Credits użytych przez organizację.

**Liczba zużytych Copilot Credits zależy od:**
- Projektu agenta
- Częstotliwości interakcji z klientami
- Używanych funkcji

**Konwersja z poprzedniego modelu:**
- 1 message (stary model) = 1 Copilot Credit (nowy model)
- **Ceny pozostają bez zmian**

---

## 💰 Modele cenowe

### 1. Pay-as-you-go Meter

```
Cena: $0.01 USD per Copilot Credit
Model: Post-pay (płatność po zużyciu)
Commitment: Brak minimalnego zobowiązania
```

**Zalety:**
- Elastyczność
- Skalowalność
- Brak przerw z powodu overage
- Idealne dla zmiennego obciążenia/sezonowości

### 2. Credit Pack Subscription

```
Cena: $200 USD/miesiąc (rozliczane rocznie)
Pojemność: 25,000 Copilot Credits per pack
Model: Pre-pay (płatność z góry)
```

**Zalety:**
- Niższa cena za credit ($0.008 vs $0.01)
- Przewidywalny budżet
- Idealne dla stałego obciążenia

**Break-even point:**
```
20,000 Credits/miesiąc = $200 (credit pack) = $200 (pay-as-you-go)
```

**Poniżej 20k Credits/miesiąc:** Pay-as-you-go tańszy
**Powyżej 20k Credits/miesiąc:** Credit pack tańszy

### 3. Microsoft 365 Copilot

```
Cena: $30 USD/user/miesiąc (rozliczane rocznie)
Credits: Unlimited* (w aplikacjach M365)
```

**\*Ograniczenia:**
- Tylko w aplikacjach Microsoft 365
- Limited Generative AI
- Tylko tworzenie wtyczek do M365 Copilot (nie standalone agentów)

**Lista aplikacji M365 (FREE usage):**
- Word, Excel, PowerPoint, Outlook, Exchange
- SharePoint, OneNote, OneDrive, Microsoft Stream
- Microsoft Bookings, Microsoft Access, Viva Engage
- Viva Insights, Microsoft Lists, Microsoft Forms
- Sway, Visio, Microsoft Planner, Microsoft To Do
- Microsoft Loop, Clipchamp, M365 Copilot Chat, Teams

### 4. Professional Direct Support (opcjonalne)

```
Cena: $9 USD/user/miesiąc (rozliczane rocznie)
Limit: Maksymalnie 250 licencji
```

---

## 📊 Tabela Billing Rates - Copilot Credits

### Core Features

| Feature | Billing Rate | M365 Copilot (w M365 apps) | Autonomous Triggers |
|---------|--------------|----------------------------|---------------------|
| **Classic answer** | 1 Credit | No charge | N/A |
| **Generative answer** | 2 Credits | No charge | 2 Credits |
| **Agent action** | 5 Credits | No charge | 5 Credits |
| **Tenant graph grounding** | 10 Credits | No charge | 10 Credits |
| **Agent flow actions** | 13 Credits per 100 actions | No charge | 13 Credits per 100 |

### AI Tools

| AI Tool Type | Billing Rate | M365 Copilot (w M365 apps) | Autonomous Triggers |
|--------------|--------------|----------------------------|---------------------|
| **Basic** (GPT-4o Mini) | 1 Credit per 10 responses | No charge | 1 Credit per 10 |
| **Standard** (GPT-4o) | 15 Credits per 10 responses | No charge | 15 Credits per 10 |
| **Premium** (o1, deep reasoning) | 100 Credits per 10 responses | No charge | 100 Credits per 10 |

---

## 📖 Definicje funkcji

### 1. Classic Answer
**Koszt: 1 Copilot Credit**

- Predefiniowane odpowiedzi manualnie stworzone przez twórców agentów
- Statyczne - nie zmieniają się bez manualnej aktualizacji
- Używane gdy potrzebne są precyzyjne i kontrolowane odpowiedzi
- **NIE dostępne dla autonomous triggers**

### 2. Generative Answer
**Koszt: 2 Copilot Credits**

- Dynamicznie generowane przy użyciu modeli AI (GPT)
- Adaptują się i zmieniają w zależności od kontekstu
- Połączone ze źródłami wiedzy (knowledge sources)
- Użyteczne do szerokiego zakresu tematów
- Zapewniają elastyczne i naturalne interakcje

### 3. Agent Action
**Koszt: 5 Copilot Credits**

Odnosi się do kroków takich jak:
- Triggers
- Deep reasoning
- Topic transitions
- Widoczne w activity map podczas testowania agenta

**WAŻNE - Podwójne naliczanie:**
```
Gdy agent wywołuje Knowledge Search/Retrieval lub AI Tools prompt:
- Samo wywołanie = 5 Credits (Agent Action)
- Użycie narzędzia = dodatkowe Credits według stawki narzędzia

Przykład:
Agent wywołuje AI Tools Standard (10 responses)
Total = 5 (invocation) + 15 (tool usage) = 20 Credits
```

### 4. Tenant Graph Grounding
**Koszt: 10 Copilot Credits**

- Wyższa jakość groundingu używając RAG (Retrieval-Augmented Generation)
- Działa na tenant-wide Microsoft Graph
- Włącza external data zsynchronizowane przez connectors
- Bardziej relevantne i ulepszone odpowiedzi
- Informacje groundingowe są up-to-date
- **OPCJONALNE** - można włączyć/wyłączyć dla każdego agenta

### 5. Agent Flow Actions
**Koszt: 13 Copilot Credits per 100 actions**

- Predefiniowane sekwencje flow actions
- Wykonują powtarzalne zadania szybko
- Bez wymagania reasoning i orkiestracji na każdym kroku
- **Od 25 marca 2025:** Deep reasoning w agent flows używa tej stawki

### 6. Text and Generative AI Tools

Prompt tools wbudowane w agenta umożliwiające:
- Inteligentne przetwarzanie dokumentów i obrazów
- Zachowanie specyficzne dla zadania
- Generowanie outputów specyficznych dla scenariusza

**3 poziomy (bazowane na underlying language model):**

#### Basic - 1 Credit per 10 responses
- Model: GPT-4o Mini
- Użycie: Proste zadania tekstowe
- Funkcje: Text recognition, sentiment analysis, language detection, key phrase extraction, prediction

#### Standard - 15 Credits per 10 responses
- Model: GPT-4o
- Użycie: Zaawansowane przetwarzanie
- Funkcje: Text translation, entity extraction, category classification

#### Premium - 100 Credits per 10 responses
- Model: o1 (advanced reasoning)
- Użycie: Deep reasoning, zaawansowane zadania
- **NOWOŚĆ (od 25 marca 2025):** Deep reasoning w AI prompts

---

## 🔄 Autonomous Triggers

**Definicja:** Zdarzenia lub warunki automatycznie inicjujące akcję agenta, bez manualnego wywołania przez użytkownika.

**Stawki dla autonomous triggers:**
- Classic answer: **N/A** (nie dostępne)
- Generative answer: 2 Credits
- Agent action: 5 Credits
- Tenant graph grounding: 10 Credits
- Agent flow actions: 13 per 100
- AI Tools: Zgodnie z tabelą (1/15/100 per 10)

---

## 🆓 Microsoft 365 Copilot - Zero Cost Scenarios

### Reguła bezpłatnego użycia

```typescript
IF (user ma licencję M365 Copilot)
   AND (interakcja w aplikacji M365)
THEN cost = 0 dla:
   - Classic answers
   - Generative answers
   - Agent actions
   - Tenant graph grounding
   - Agent flow actions
   - AI Tools (wszystkie poziomy)
```

**Uwaga:** Użycie POZA aplikacjami M365 wymaga dodatkowych licencji (pay-as-you-go lub credit pack)

---

## 💡 Przykłady kalkulacji

### Przykład 1: Customer Support Agent

**Scenariusz:**
- Agent na stronie internetowej
- Odpowiada na pytania o zwroty i produkty
- Średnia interakcja: 4 classic answers + 2 generative answers
- 900 klientów/dzień

**Kalkulacja per interakcja:**
```
(4 × 1) + (2 × 2) = 4 + 4 = 8 Credits
```

**Dziennie:**
```
8 Credits × 900 customers = 7,200 Credits/day
```

**Miesięcznie (30 dni):**
```
7,200 × 30 = 216,000 Credits/month
```

**Koszt:**
- **Pay-as-you-go:** 216,000 × $0.01 = **$2,160/month**
- **Credit pack:** 9 packs × $200 = **$1,800/month** (oszczędność $360)

---

### Przykład 2: Sales Performance Agent (z Tenant Graph)

**Scenariusz:**
- Agent w Microsoft 365 Copilot Chat
- Dane sprzedażowe z Microsoft Graph
- Średnia: 4 generative answers + 4 tenant graph grounding
- 50 licencjonowanych M365 Copilot users (FREE)
- 100 nielicencjonowanych users (płatne)

**Kalkulacja per interakcja (tylko unlicensed):**
```
(4 × 2) + (4 × 10) = 8 + 40 = 48 Credits
```

**Dziennie (100 unlicensed users):**
```
48 Credits × 100 users = 4,800 Credits/day
```

**Miesięcznie (30 dni):**
```
4,800 × 30 = 144,000 Credits/month
```

**Koszt:**
- **Pay-as-you-go:** 144,000 × $0.01 = **$1,440/month**
- **Credit pack:** 6 packs × $200 = **$1,200/month** (oszczędność $240)

**PLUS M365 Copilot dla 50 users:**
```
50 × $30 = $1,500/month (za unlimited użycie w M365 apps)
```

---

### Przykład 3: Order Processing Agent (Autonomous)

**Scenariusz:**
- Autonomous trigger przy każdym zamówieniu
- 1 knowledge source + 4 agent actions (availability, shipping, approve, email)
- Generative orchestration mode

**Kalkulacja per zamówienie:**
```
4 × 5 = 20 Credits per order
```

**Dziennie (500 zamówień):**
```
20 × 500 = 10,000 Credits/day
```

**Miesięcznie (30 dni):**
```
10,000 × 30 = 300,000 Credits/month
```

**Koszt:**
- **Pay-as-you-go:** 300,000 × $0.01 = **$3,000/month**
- **Credit pack:** 12 packs × $200 = **$2,400/month** (oszczędność $600)

---

## 📦 Dataverse Capacity

### Domyślna pojemność (FREE z każdą licencją Copilot Studio)

```
Database: 5 GB
File: 20 GB
Log: 2 GB
```

### Dodatkowa pojemność

```
Jednostka zakupu: 1 GB increments
Cena: NIE OKREŚLONA w dokumentacji
```

**Uwaga:** Dodatkowa pojemność Dataverse można zakupić, ale cena nie jest podana w oficjalnych dokumentach PDF.

---

## 🔗 Odniesienia

**Oficjalna dokumentacja:**
- Microsoft Copilot Studio Licensing Guide (July 2025)
- Billing rates and management - Microsoft Copilot Studio
- Pricing | Microsoft Copilot Studio: https://aka.ms/CopilotStudioPricing

**Kontakt:**
- USA: Microsoft Sales (800) 642-7676
- International: Lista numerów dostępna w dokumentacji
