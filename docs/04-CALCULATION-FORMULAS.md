# Calculation Formulas - Copilot Studio Calculator

> **Przeznaczenie:** Implementacja wszystkich formuł matematycznych dla kalkulatora
>
> **Language:** TypeScript (łatwo przetłumaczyć na inny język)

---

## 📐 Core Calculations

### 1. Calculate Credits for Single Interaction

```typescript
import { BILLING_RATES } from "./constants";
import type {
  AgentInteractionConfig,
  InteractionCreditsResult,
} from "./types";

/**
 * Calculates Copilot Credits consumed by a single agent interaction
 */
export function calculateInteractionCredits(
  config: AgentInteractionConfig
): InteractionCreditsResult {
  let totalCredits = 0;
  const breakdown = {
    classicAnswers: 0,
    generativeAnswers: 0,
    agentActions: 0,
    tenantGraphGrounding: 0,
    agentFlowActions: 0,
    aiToolsBasic: 0,
    aiToolsStandard: 0,
    aiToolsPremium: 0,
  };
  const notes: string[] = [];

  // Classic Answers
  if (config.classicAnswers > 0) {
    if (config.isAutonomouslyTriggered) {
      notes.push(
        "Classic answers are not available for autonomous triggers (N/A)"
      );
    } else {
      breakdown.classicAnswers = config.classicAnswers * BILLING_RATES.CLASSIC_ANSWER;
      totalCredits += breakdown.classicAnswers;
    }
  }

  // Generative Answers
  if (config.generativeAnswers > 0) {
    breakdown.generativeAnswers =
      config.generativeAnswers * BILLING_RATES.GENERATIVE_ANSWER;
    totalCredits += breakdown.generativeAnswers;
  }

  // Agent Actions
  if (config.agentActions > 0) {
    breakdown.agentActions = config.agentActions * BILLING_RATES.AGENT_ACTION;
    totalCredits += breakdown.agentActions;

    notes.push(
      `Agent actions include invocation cost. Tool usage (Knowledge Search, AI Tools) is billed separately.`
    );
  }

  // Tenant Graph Grounding
  if (config.useTenantGraphGrounding) {
    breakdown.tenantGraphGrounding = BILLING_RATES.TENANT_GRAPH_GROUNDING;
    totalCredits += breakdown.tenantGraphGrounding;
  }

  // Agent Flow Actions
  if (config.agentFlowActions > 0) {
    breakdown.agentFlowActions =
      (config.agentFlowActions / 100) * BILLING_RATES.AGENT_FLOW_ACTIONS_PER_100;
    totalCredits += breakdown.agentFlowActions;
  }

  // AI Tools - Basic
  if (config.aiToolsUsage.basicResponses > 0) {
    const sets = Math.ceil(config.aiToolsUsage.basicResponses / 10);
    breakdown.aiToolsBasic = sets * BILLING_RATES.AI_TOOLS_BASIC_PER_10;
    totalCredits += breakdown.aiToolsBasic;
  }

  // AI Tools - Standard
  if (config.aiToolsUsage.standardResponses > 0) {
    const sets = Math.ceil(config.aiToolsUsage.standardResponses / 10);
    breakdown.aiToolsStandard = sets * BILLING_RATES.AI_TOOLS_STANDARD_PER_10;
    totalCredits += breakdown.aiToolsStandard;
  }

  // AI Tools - Premium (Deep Reasoning)
  if (config.aiToolsUsage.premiumResponses > 0) {
    const sets = Math.ceil(config.aiToolsUsage.premiumResponses / 10);
    breakdown.aiToolsPremium = sets * BILLING_RATES.AI_TOOLS_PREMIUM_PER_10;
    totalCredits += breakdown.aiToolsPremium;
  }

  // M365 Copilot Exemption
  let m365Exemption = false;
  let m365ExemptionAmount = 0;

  if (config.m365CopilotContext) {
    const { isM365CopilotUser, isInM365Apps } = config.m365CopilotContext;

    if (isM365CopilotUser && isInM365Apps) {
      m365Exemption = true;
      m365ExemptionAmount = totalCredits;
      totalCredits = 0;

      notes.push(
        "M365 Copilot user in M365 apps - all usage is FREE (no charge)"
      );
    }
  }

  return {
    totalCredits,
    breakdown,
    m365Exemption,
    m365ExemptionAmount,
    notes,
  };
}
```

---

### 2. Calculate Monthly Credits for Agent

```typescript
import type {
  AgentConfiguration,
  AgentMonthlyCreditsResult,
} from "./types";
import { DEFAULT_WORKING_DAYS_PER_MONTH, DEFAULT_CALENDAR_DAYS_PER_MONTH } from "./constants";

/**
 * Calculates total monthly Copilot Credits for an agent
 */
export function calculateAgentMonthlyCredits(
  agent: AgentConfiguration
): AgentMonthlyCreditsResult {
  // Calculate credits per interaction
  const interactionResult = calculateInteractionCredits(
    agent.averageInteraction
  );

  // Calculate interactions per month
  const daysPerMonth = agent.volume.useWorkingDays
    ? agent.volume.workingDaysPerMonth ?? DEFAULT_WORKING_DAYS_PER_MONTH
    : agent.volume.calendarDaysPerMonth ?? DEFAULT_CALENDAR_DAYS_PER_MONTH;

  const interactionsPerMonth = agent.volume.interactionsPerDay * daysPerMonth;

  // Calculate total credits before M365 distribution
  const totalCreditsBeforeM365 =
    interactionResult.totalCredits * interactionsPerMonth;

  // Apply M365 distribution
  let m365FreePercentage = 0;
  let m365FreedCredits = 0;
  let billableCredits = totalCreditsBeforeM365;

  if (agent.m365Distribution) {
    m365FreePercentage =
      (agent.m365Distribution.percentageM365Users / 100) *
      (agent.m365Distribution.percentageInM365Apps / 100);

    m365FreedCredits = totalCreditsBeforeM365 * m365FreePercentage;
    billableCredits = totalCreditsBeforeM365 - m365FreedCredits;
  }

  return {
    totalCreditsPerMonth: billableCredits,
    creditsPerInteraction: interactionResult.totalCredits,
    interactionsPerMonth,
    m365FreePercentage: m365FreePercentage * 100, // convert to percentage
    m365FreedCredits,
    billableCredits,
    breakdown: interactionResult,
  };
}
```

---

## 💵 Cost Calculations

### 3. Pay-as-you-go Cost

```typescript
import { BILLING_RATES } from "./constants";
import type { PayAsYouGoCostResult } from "./types";

/**
 * Calculates cost for pay-as-you-go licensing model
 */
export function calculatePayAsYouGoCost(
  creditsPerMonth: number
): PayAsYouGoCostResult {
  const monthlyCost = creditsPerMonth * BILLING_RATES.PAY_AS_YOU_GO_PER_CREDIT;
  const annualCost = monthlyCost * 12;

  return {
    model: "pay-as-you-go",
    creditsUsed: creditsPerMonth,
    monthlyCost,
    annualCost,
    costPerCredit: BILLING_RATES.PAY_AS_YOU_GO_PER_CREDIT,
    status: "ok",
  };
}
```

---

### 4. Credit Pack Cost

```typescript
import { BILLING_RATES } from "./constants";
import type { CreditPackCostResult, CapacityStatus } from "./types";

/**
 * Calculates cost for credit pack licensing model
 */
export function calculateCreditPackCost(
  creditsPerMonth: number,
  numberOfPacks: number,
  enablePayAsYouGoForOverage: boolean
): CreditPackCostResult {
  const totalCapacity = numberOfPacks * BILLING_RATES.CREDITS_PER_PACK;
  const baseMonthlyCost = numberOfPacks * BILLING_RATES.CREDIT_PACK_PRICE;
  const baseAnnualCost = baseMonthlyCost * 12;

  const utilizationRate = (creditsPerMonth / totalCapacity) * 100;
  const overage = Math.max(0, creditsPerMonth - totalCapacity);
  const overagePercentage = (creditsPerMonth / totalCapacity) * 100;

  let status: CapacityStatus;
  let enforcementTriggered = false;
  let message = "";
  let overageCost = 0;
  let totalMonthlyCost = baseMonthlyCost;

  if (overage === 0) {
    // Within capacity
    status = "ok";
    message = `Within capacity (${utilizationRate.toFixed(1)}% utilization)`;
  } else {
    // Overage detected
    const enforcementThreshold = totalCapacity * BILLING_RATES.OVERAGE_ENFORCEMENT_THRESHOLD;

    if (enablePayAsYouGoForOverage) {
      // Overage handled by pay-as-you-go
      status = "ok_with_overage";
      overageCost = overage * BILLING_RATES.PAY_AS_YOU_GO_PER_CREDIT;
      totalMonthlyCost = baseMonthlyCost + overageCost;
      message = `Overage of ${overage.toLocaleString()} credits (${overagePercentage.toFixed(1)}%) handled by pay-as-you-go ($${overageCost.toFixed(2)})`;
    } else if (creditsPerMonth > enforcementThreshold) {
      // Enforcement triggered
      status = "enforcement";
      enforcementTriggered = true;
      message = `⚠️ ENFORCEMENT: Usage exceeds 125% threshold. Agents will be DISABLED. Overage: ${overage.toLocaleString()} credits (${overagePercentage.toFixed(1)}%)`;
    } else {
      // Grace period
      status = "grace_period";
      message = `⚠️ WARNING: Overage detected (${overagePercentage.toFixed(1)}%), but within grace period. Recommend enabling pay-as-you-go or purchasing additional packs.`;
    }
  }

  return {
    model: "credit-pack",
    numberOfPacks,
    baseMonthlyCost,
    baseAnnualCost,
    totalCapacity,
    creditsUsed: creditsPerMonth,
    utilizationRate,
    overage,
    overagePercentage,
    overageCost,
    totalMonthlyCost,
    totalAnnualCost: totalMonthlyCost * 12,
    status,
    enforcementTriggered,
    message,
  };
}
```

---

### 5. M365 Copilot Cost

```typescript
import { BILLING_RATES } from "./constants";
import type {
  M365CopilotCostResult,
  PayAsYouGoConfig,
  CreditPackConfig,
} from "./types";

/**
 * Calculates cost for M365 Copilot licensing model
 */
export function calculateM365CopilotCost(
  numberOfUsers: number,
  externalCreditsPerMonth: number,
  externalLicensing: PayAsYouGoConfig | CreditPackConfig
): M365CopilotCostResult {
  const m365MonthlyCost = numberOfUsers * BILLING_RATES.M365_COPILOT_PER_USER;
  const m365AnnualCost = m365MonthlyCost * 12;

  let externalCost = 0;

  if (externalLicensing.type === "pay-as-you-go") {
    externalCost =
      externalCreditsPerMonth * BILLING_RATES.PAY_AS_YOU_GO_PER_CREDIT;
  } else if (externalLicensing.type === "credit-pack") {
    const packResult = calculateCreditPackCost(
      externalCreditsPerMonth,
      externalLicensing.numberOfPacks,
      externalLicensing.enablePayAsYouGoForOverage
    );
    externalCost = packResult.totalMonthlyCost;
  }

  const totalMonthlyCost = m365MonthlyCost + externalCost;
  const totalAnnualCost = totalMonthlyCost * 12;

  const note =
    externalCreditsPerMonth > 0
      ? `M365 Copilot provides unlimited usage in M365 apps. External usage (${externalCreditsPerMonth.toLocaleString()} credits) requires additional licensing.`
      : "M365 Copilot provides unlimited usage in M365 apps for authenticated users.";

  return {
    model: "m365-copilot",
    numberOfUsers,
    m365MonthlyCost,
    m365AnnualCost,
    creditsIncluded: "unlimited",
    externalCreditsUsed: externalCreditsPerMonth,
    externalCost,
    totalMonthlyCost,
    totalAnnualCost,
    status: "ok",
    note,
  };
}
```

---

## 🎯 Optimization

### 6. Find Optimal Licensing Model

```typescript
import { BILLING_RATES } from "./constants";
import type { LicensingComparison } from "./types";

/**
 * Compares licensing models and recommends the best option
 */
export function optimizeLicensing(
  creditsPerMonth: number
): LicensingComparison {
  // Pay-as-you-go
  const paygResult = calculatePayAsYouGoCost(creditsPerMonth);

  // Credit pack - find optimal number of packs
  const optimalPacks = Math.ceil(
    creditsPerMonth / BILLING_RATES.CREDITS_PER_PACK
  );

  // Try optimal and optimal-1 (with pay-as-you-go for overage)
  const packExact = calculateCreditPackCost(
    creditsPerMonth,
    optimalPacks,
    true
  );

  let packReduced = packExact;
  if (optimalPacks > 1) {
    packReduced = calculateCreditPackCost(
      creditsPerMonth,
      optimalPacks - 1,
      true
    );
  }

  // Choose best credit pack option
  const bestPack =
    packReduced.totalMonthlyCost < packExact.totalMonthlyCost
      ? packReduced
      : packExact;

  // Determine recommendation
  const recommended =
    paygResult.monthlyCost < bestPack.totalMonthlyCost
      ? "pay-as-you-go"
      : "credit-pack";

  const savings =
    recommended === "pay-as-you-go"
      ? bestPack.totalMonthlyCost - paygResult.monthlyCost
      : paygResult.monthlyCost - bestPack.totalMonthlyCost;

  const savingsPercentage =
    (savings /
      Math.max(paygResult.monthlyCost, bestPack.totalMonthlyCost)) *
    100;

  return {
    creditsPerMonth,
    payAsYouGo: {
      monthlyCost: paygResult.monthlyCost,
      annualCost: paygResult.annualCost,
    },
    creditPack: {
      monthlyCost: bestPack.totalMonthlyCost,
      annualCost: bestPack.totalAnnualCost,
      numberOfPacks: bestPack.numberOfPacks,
      utilizationRate: bestPack.utilizationRate,
    },
    recommended,
    savings,
    savingsPercentage,
    breakeven: {
      creditsPerMonth: BILLING_RATES.BREAKEVEN_CREDITS_PER_PACK,
      message: `Credit pack becomes cheaper above ${BILLING_RATES.BREAKEVEN_CREDITS_PER_PACK.toLocaleString()} credits/month per pack`,
    },
  };
}
```

---

## 🏢 Multi-Environment

### 7. Calculate Multi-Environment Enforcement

```typescript
import { BILLING_RATES } from "./constants";
import type {
  MultiEnvironmentConfig,
  MultiEnvironmentResult,
  EnvironmentResult,
} from "./types";

/**
 * Calculates enforcement for multi-environment scenario
 */
export function calculateMultiEnvironment(
  config: MultiEnvironmentConfig
): MultiEnvironmentResult {
  const totalCapacity =
    config.totalTenantCreditPacks * BILLING_RATES.CREDITS_PER_PACK;

  // Calculate allocated total
  let allocatedTotal = 0;
  for (const env of config.environments) {
    allocatedTotal += env.allocatedCredits;
  }

  const tenantPoolRemaining = totalCapacity - allocatedTotal;
  const tenantPoolThreshold =
    tenantPoolRemaining * BILLING_RATES.OVERAGE_ENFORCEMENT_THRESHOLD;

  // Process each environment
  const environmentResults: EnvironmentResult[] = [];
  let tenantPoolUsage = 0;
  let totalCreditsUsed = 0;

  for (const env of config.environments) {
    totalCreditsUsed += env.estimatedMonthlyUsage;

    const utilizationOfAllocation =
      env.allocatedCredits > 0
        ? (env.estimatedMonthlyUsage / env.allocatedCredits) * 100
        : 0;

    const overageFromAllocation = Math.max(
      0,
      env.estimatedMonthlyUsage - env.allocatedCredits
    );

    const willDrawFromTenant =
      env.allocatedCredits === 0 || overageFromAllocation > 0;

    if (willDrawFromTenant) {
      if (env.allocatedCredits === 0) {
        tenantPoolUsage += env.estimatedMonthlyUsage;
      } else {
        tenantPoolUsage += overageFromAllocation;
      }
    }

    const isProtectedByPayAsYouGo = env.hasPayAsYouGo;
    const isAffectedByEnforcement =
      !isProtectedByPayAsYouGo &&
      willDrawFromTenant &&
      tenantPoolUsage > tenantPoolThreshold;

    environmentResults.push({
      config: env,
      utilizationOfAllocation,
      overageFromAllocation,
      willDrawFromTenant,
      isProtectedByPayAsYouGo,
      isAffectedByEnforcement,
    });
  }

  // Tenant pool analysis
  const tenantPoolUtilization =
    tenantPoolRemaining > 0 ? (tenantPoolUsage / tenantPoolRemaining) * 100 : 0;
  const enforcementRisk = tenantPoolUsage > tenantPoolThreshold;

  // Global metrics
  const globalUtilization = (totalCreditsUsed / totalCapacity) * 100;

  // Affected environments
  const affectedEnvironments = environmentResults
    .filter((e) => e.isAffectedByEnforcement)
    .map((e) => e.config.name);

  return {
    environments: environmentResults,
    tenantPool: {
      totalCapacity,
      allocated: allocatedTotal,
      remaining: tenantPoolRemaining,
      usageDrawing: tenantPoolUsage,
      utilization: tenantPoolUtilization,
      enforcementThreshold: tenantPoolThreshold,
      enforcementRisk,
    },
    totalCreditsUsed,
    totalCapacity,
    globalUtilization,
    enforcementTriggered: enforcementRisk,
    affectedEnvironments,
  };
}
```

---

## 💰 Total Cost of Ownership

### 8. Calculate TCO

```typescript
import { BILLING_RATES } from "./constants";
import type { TCOCalculationInput, TCOResult } from "./types";

/**
 * Calculates Total Cost of Ownership
 */
export function calculateTCO(input: TCOCalculationInput): TCOResult {
  const monthly = {
    licensing: input.licensingCost,
    professionalSupport: 0,
    dataverse: null as number | null,
    total: 0,
  };

  const notes: string[] = [];

  // Professional Support
  if (input.support.professionalDirectSupport.enabled) {
    const licenses = Math.min(
      input.support.professionalDirectSupport.numberOfLicenses,
      BILLING_RATES.PROFESSIONAL_SUPPORT_MAX_LICENSES
    );

    monthly.professionalSupport =
      licenses * BILLING_RATES.PROFESSIONAL_SUPPORT_PER_USER;

    if (
      input.support.professionalDirectSupport.numberOfLicenses >
      BILLING_RATES.PROFESSIONAL_SUPPORT_MAX_LICENSES
    ) {
      notes.push(
        `Professional Support is limited to ${BILLING_RATES.PROFESSIONAL_SUPPORT_MAX_LICENSES} licenses`
      );
    }
  }

  // Dataverse
  if (input.dataverse) {
    const totalAdditional =
      input.dataverse.additionalNeeded.databaseGB +
      input.dataverse.additionalNeeded.fileGB +
      input.dataverse.additionalNeeded.logGB;

    if (totalAdditional > 0) {
      notes.push(
        `Dataverse additional capacity pricing not available in documentation. Additional capacity needed: ${totalAdditional} GB`
      );
    }
  }

  // Total monthly
  monthly.total = monthly.licensing + monthly.professionalSupport;
  if (monthly.dataverse !== null) {
    monthly.total += monthly.dataverse;
  }

  // Period
  const periodTotal = monthly.total * input.months;

  // Annualized
  const annualizedTotal = monthly.total * 12;

  // Breakdown percentages
  const licensingPercentage = (monthly.licensing / monthly.total) * 100;
  const supportPercentage = (monthly.professionalSupport / monthly.total) * 100;

  return {
    monthly,
    period: {
      months: input.months,
      total: periodTotal,
    },
    annualized: {
      total: annualizedTotal,
    },
    breakdown: {
      licensingPercentage,
      supportPercentage,
    },
    notes,
  };
}
```

---

## 🔍 Validation

### 9. Validate Calculator Input

```typescript
import type { CalculatorInput, ValidationResult } from "./types";

/**
 * Validates calculator input
 */
export function validateInput(input: CalculatorInput): ValidationResult {
  const errors: string[] = [];
  const warnings: string[] = [];

  // Validate agents
  if (!input.agents || input.agents.length === 0) {
    errors.push("At least one agent configuration is required");
  } else {
    for (const agent of input.agents) {
      if (agent.volume.interactionsPerDay <= 0) {
        errors.push(
          `Agent "${agent.name}": Interactions per day must be greater than 0`
        );
      }

      if (agent.m365Distribution) {
        if (
          agent.m365Distribution.percentageM365Users < 0 ||
          agent.m365Distribution.percentageM365Users > 100
        ) {
          errors.push(
            `Agent "${agent.name}": M365 users percentage must be 0-100`
          );
        }
        if (
          agent.m365Distribution.percentageInM365Apps < 0 ||
          agent.m365Distribution.percentageInM365Apps > 100
        ) {
          errors.push(
            `Agent "${agent.name}": M365 apps percentage must be 0-100`
          );
        }
      }
    }
  }

  // Validate licensing
  if (!input.licensing) {
    errors.push("Licensing model is required");
  } else {
    if (input.licensing.type === "credit-pack") {
      if (input.licensing.numberOfPacks <= 0) {
        errors.push("Number of credit packs must be greater than 0");
      }
    } else if (input.licensing.type === "m365-copilot") {
      if (input.licensing.numberOfUsers <= 0) {
        errors.push("Number of M365 Copilot users must be greater than 0");
      }
    } else if (input.licensing.type === "hybrid") {
      if (input.licensing.numberOfPacks <= 0) {
        errors.push("Number of credit packs must be greater than 0");
      }
    }
  }

  // Validate support
  if (input.support?.professionalDirectSupport.enabled) {
    if (input.support.professionalDirectSupport.numberOfLicenses <= 0) {
      errors.push("Number of support licenses must be greater than 0");
    }
  }

  // Warnings
  if (
    input.licensing?.type === "credit-pack" &&
    !input.licensing.enablePayAsYouGoForOverage
  ) {
    warnings.push(
      "Pay-as-you-go for overage is disabled. Agents may be disabled if capacity is exceeded (125% threshold)."
    );
  }

  return {
    valid: errors.length === 0,
    errors,
    warnings,
  };
}
```

---

## 📚 Export All Functions

```typescript
// Export all calculation functions
export {
  calculateInteractionCredits,
  calculateAgentMonthlyCredits,
  calculatePayAsYouGoCost,
  calculateCreditPackCost,
  calculateM365CopilotCost,
  optimizeLicensing,
  calculateMultiEnvironment,
  calculateTCO,
  validateInput,
};
```

---

## 🧪 Example Complete Calculation

```typescript
// Example: Complete calculation flow
function completeCalculation(input: CalculatorInput): CalculatorOutput {
  // 1. Validate
  const validation = validateInput(input);
  if (!validation.valid) {
    throw new Error(`Validation failed: ${validation.errors.join(", ")}`);
  }

  // 2. Calculate agent credits
  const agentResults = input.agents.map(calculateAgentMonthlyCredits);
  const totalCreditsPerMonth = agentResults.reduce(
    (sum, r) => sum + r.totalCreditsPerMonth,
    0
  );

  // 3. Calculate costs based on licensing model
  let costResult: CostCalculationResult;

  if (input.licensing.type === "pay-as-you-go") {
    costResult = calculatePayAsYouGoCost(totalCreditsPerMonth);
  } else if (input.licensing.type === "credit-pack") {
    costResult = calculateCreditPackCost(
      totalCreditsPerMonth,
      input.licensing.numberOfPacks,
      input.licensing.enablePayAsYouGoForOverage
    );
  } else if (input.licensing.type === "m365-copilot") {
    costResult = calculateM365CopilotCost(
      input.licensing.numberOfUsers,
      input.licensing.externalUsageCreditsPerMonth,
      input.licensing.externalUsageLicensing
    );
  } else {
    // hybrid
    costResult = calculateCreditPackCost(
      totalCreditsPerMonth,
      input.licensing.numberOfPacks,
      true // always enable pay-as-you-go for hybrid
    );
  }

  // 4. Optimization
  const optimization = optimizeLicensing(totalCreditsPerMonth);

  // 5. Multi-environment (if applicable)
  let multiEnvironmentResult: MultiEnvironmentResult | undefined;
  if (input.multiEnvironment) {
    multiEnvironmentResult = calculateMultiEnvironment(
      input.multiEnvironment
    );
  }

  // 6. TCO
  const licensingCost =
    "totalMonthlyCost" in costResult
      ? costResult.totalMonthlyCost
      : costResult.monthlyCost;

  const tco = calculateTCO({
    licensingCost,
    support: input.support ?? {
      professionalDirectSupport: { enabled: false, numberOfLicenses: 0 },
    },
    dataverse: input.dataverse,
    months: 12,
  });

  return {
    agentResults,
    totalCreditsPerMonth,
    costResult,
    optimization,
    multiEnvironmentResult,
    tco,
    validation,
    calculatedAt: new Date(),
    assumptions: [
      "Pricing in USD ERP, subject to change",
      "Billing rates effective September 1, 2025",
      "M365 Copilot free usage only in M365 apps for authenticated users",
      "Dataverse additional capacity pricing not included",
    ],
  };
}
```
