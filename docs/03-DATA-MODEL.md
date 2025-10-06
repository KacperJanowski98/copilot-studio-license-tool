# Data Model & TypeScript Interfaces - Copilot Studio Calculator

> **Przeznaczenie:** Kompletny model danych dla kalkulatora kosztów Copilot Studio
>
> **Framework-agnostic:** Użyj z React, Vue, Angular, lub vanilla TypeScript

---

## 🎯 Core Constants

```typescript
/**
 * Billing rates effective September 1, 2025+
 * Currency: USD
 */
export const BILLING_RATES = {
  // Core Features (Copilot Credits)
  CLASSIC_ANSWER: 1,
  GENERATIVE_ANSWER: 2,
  AGENT_ACTION: 5,
  TENANT_GRAPH_GROUNDING: 10,
  AGENT_FLOW_ACTIONS_PER_100: 13,

  // AI Tools (per 10 responses)
  AI_TOOLS_BASIC_PER_10: 1,
  AI_TOOLS_STANDARD_PER_10: 15,
  AI_TOOLS_PREMIUM_PER_10: 100,

  // Pricing Models (USD)
  PAY_AS_YOU_GO_PER_CREDIT: 0.01,
  CREDIT_PACK_PRICE: 200, // per month, billed annually
  CREDITS_PER_PACK: 25000,
  M365_COPILOT_PER_USER: 30, // per month, billed annually
  PROFESSIONAL_SUPPORT_PER_USER: 9, // per month, billed annually
  PROFESSIONAL_SUPPORT_MAX_LICENSES: 250,

  // Enforcement
  OVERAGE_ENFORCEMENT_THRESHOLD: 1.25, // 125%

  // Dataverse Default Capacity (FREE)
  DATAVERSE_DEFAULT_DB_GB: 5,
  DATAVERSE_DEFAULT_FILE_GB: 20,
  DATAVERSE_DEFAULT_LOG_GB: 2,

  // Power Platform
  POWER_PLATFORM_REQUESTS_DAILY_LIMIT: 250000, // for credit pack, tenant level

  // Break-even
  BREAKEVEN_CREDITS_PER_PACK: 20000, // $200 / $0.01
} as const;

/**
 * M365 Apps where usage is FREE for M365 Copilot licensed users
 */
export const M365_FREE_APPS = [
  "Word",
  "Excel",
  "PowerPoint",
  "Outlook",
  "Exchange",
  "SharePoint",
  "OneNote",
  "OneDrive",
  "Microsoft Stream",
  "Microsoft Bookings",
  "Microsoft Access",
  "Viva Engage",
  "Viva Insights",
  "Microsoft Lists",
  "Microsoft Forms",
  "Sway",
  "Visio",
  "Microsoft Planner",
  "Microsoft To Do",
  "Microsoft Loop",
  "Clipchamp",
  "M365 Copilot Chat",
  "Teams",
] as const;

/**
 * Default working days per month for business calculations
 */
export const DEFAULT_WORKING_DAYS_PER_MONTH = 22;
export const DEFAULT_CALENDAR_DAYS_PER_MONTH = 30;
```

---

## 📊 Type Definitions

### Agent Interaction Configuration

```typescript
/**
 * Configuration for a single agent interaction
 * Represents what happens during ONE conversation/trigger
 */
export interface AgentInteractionConfig {
  // Basic answer types
  classicAnswers: number;
  generativeAnswers: number;
  agentActions: number;

  // Advanced features
  useTenantGraphGrounding: boolean;
  agentFlowActions: number; // total actions, will be divided by 100

  // AI Tools usage (number of responses)
  aiToolsUsage: {
    basicResponses: number;
    standardResponses: number;
    premiumResponses: number; // includes deep reasoning
  };

  // M365 Copilot context (for free usage calculation)
  m365CopilotContext?: {
    isM365CopilotUser: boolean;
    isInM365Apps: boolean;
  };

  // Autonomous triggers
  isAutonomouslyTriggered: boolean;
}

/**
 * Result of calculating credits for a single interaction
 */
export interface InteractionCreditsResult {
  // Total credits consumed
  totalCredits: number;

  // Breakdown by feature
  breakdown: {
    classicAnswers: number;
    generativeAnswers: number;
    agentActions: number;
    tenantGraphGrounding: number;
    agentFlowActions: number;
    aiToolsBasic: number;
    aiToolsStandard: number;
    aiToolsPremium: number;
  };

  // M365 exemption applied
  m365Exemption: boolean;
  m365ExemptionAmount: number; // credits that would have been charged

  // Notes
  notes: string[];
}
```

### Agent Configuration

```typescript
/**
 * Complete configuration for an agent
 */
export interface AgentConfiguration {
  // Metadata
  id: string;
  name: string;
  description: string;

  // Deployment
  deploymentType: "conversational" | "autonomous";

  // Usage pattern
  averageInteraction: AgentInteractionConfig;

  // Volume
  volume: {
    interactionsPerDay: number;
    workingDaysPerMonth?: number; // defaults to 22
    calendarDaysPerMonth?: number; // defaults to 30
    useWorkingDays: boolean; // true = working days, false = calendar days
  };

  // M365 Copilot distribution
  m365Distribution?: {
    percentageM365Users: number; // 0-100
    percentageInM365Apps: number; // 0-100
  };

  // Publishing channels (for reference/reporting)
  channels?: {
    internal: string[]; // e.g., ["Teams", "SharePoint"]
    external: string[]; // e.g., ["Website", "WhatsApp"]
  };
}

/**
 * Result of calculating monthly credits for an agent
 */
export interface AgentMonthlyCreditsResult {
  // Credits
  totalCreditsPerMonth: number;
  creditsPerInteraction: number;
  interactionsPerMonth: number;

  // M365 impact
  m365FreePercentage: number; // 0-100
  m365FreedCredits: number;
  billableCredits: number;

  // Breakdown
  breakdown: InteractionCreditsResult;
}
```

### Licensing Models

```typescript
/**
 * Pay-as-you-go licensing configuration
 */
export interface PayAsYouGoConfig {
  type: "pay-as-you-go";
  // No additional config needed
}

/**
 * Credit pack licensing configuration
 */
export interface CreditPackConfig {
  type: "credit-pack";
  numberOfPacks: number;
  enablePayAsYouGoForOverage: boolean;
}

/**
 * M365 Copilot licensing configuration
 */
export interface M365CopilotConfig {
  type: "m365-copilot";
  numberOfUsers: number;
  externalUsageCreditsPerMonth: number; // usage outside M365 apps
  externalUsageLicensing: PayAsYouGoConfig | CreditPackConfig;
}

/**
 * Hybrid licensing configuration (credit pack + pay-as-you-go)
 */
export interface HybridLicensingConfig {
  type: "hybrid";
  numberOfPacks: number;
  // pay-as-you-go automatically handles overage
}

/**
 * Union type for all licensing models
 */
export type LicensingModel =
  | PayAsYouGoConfig
  | CreditPackConfig
  | M365CopilotConfig
  | HybridLicensingConfig;
```

### Cost Calculation Results

```typescript
/**
 * Status of capacity usage
 */
export type CapacityStatus =
  | "ok" // within capacity
  | "grace_period" // 100-125% overage
  | "enforcement" // >125% overage
  | "ok_with_overage"; // overage handled by pay-as-you-go

/**
 * Result of cost calculation for credit pack model
 */
export interface CreditPackCostResult {
  model: "credit-pack";

  // Base costs
  numberOfPacks: number;
  baseMonthlyCost: number;
  baseAnnualCost: number;

  // Capacity
  totalCapacity: number;
  creditsUsed: number;
  utilizationRate: number; // percentage 0-100

  // Overage
  overage: number;
  overagePercentage: number; // percentage of capacity
  overageCost: number; // $0 if no pay-as-you-go, or calculated

  // Total
  totalMonthlyCost: number;
  totalAnnualCost: number;

  // Status
  status: CapacityStatus;
  enforcementTriggered: boolean;
  message: string;
}

/**
 * Result of cost calculation for pay-as-you-go model
 */
export interface PayAsYouGoCostResult {
  model: "pay-as-you-go";

  // Usage
  creditsUsed: number;

  // Costs
  monthlyCost: number;
  annualCost: number;
  costPerCredit: number; // always 0.01

  // Status
  status: "ok";
}

/**
 * Result of cost calculation for M365 Copilot model
 */
export interface M365CopilotCostResult {
  model: "m365-copilot";

  // M365 Copilot
  numberOfUsers: number;
  m365MonthlyCost: number;
  m365AnnualCost: number;
  creditsIncluded: "unlimited"; // in M365 apps

  // External usage
  externalCreditsUsed: number;
  externalCost: number; // from external licensing model

  // Total
  totalMonthlyCost: number;
  totalAnnualCost: number;

  // Status
  status: "ok";
  note: string;
}

/**
 * Union type for all cost results
 */
export type CostCalculationResult =
  | CreditPackCostResult
  | PayAsYouGoCostResult
  | M365CopilotCostResult;
```

### Optimization

```typescript
/**
 * Comparison of different licensing models
 */
export interface LicensingComparison {
  creditsPerMonth: number;

  // Pay-as-you-go
  payAsYouGo: {
    monthlyCost: number;
    annualCost: number;
  };

  // Credit pack (optimal)
  creditPack: {
    monthlyCost: number;
    annualCost: number;
    numberOfPacks: number;
    utilizationRate: number;
  };

  // Recommendation
  recommended: "pay-as-you-go" | "credit-pack";
  savings: number;
  savingsPercentage: number;

  // Break-even analysis
  breakeven: {
    creditsPerMonth: number;
    message: string;
  };
}
```

### Multi-Environment

```typescript
/**
 * Configuration for a single environment
 */
export interface EnvironmentConfig {
  id: string;
  name: string;
  allocatedCredits: number; // 0 = no allocation, draws from tenant pool
  estimatedMonthlyUsage: number;
  hasPayAsYouGo: boolean;
  agents?: AgentConfiguration[]; // optional: agents in this environment
}

/**
 * Result for a single environment
 */
export interface EnvironmentResult {
  config: EnvironmentConfig;

  // Allocation usage
  utilizationOfAllocation: number; // percentage
  overageFromAllocation: number;
  willDrawFromTenant: boolean;

  // Status
  isProtectedByPayAsYouGo: boolean;
  isAffectedByEnforcement: boolean;
}

/**
 * Multi-environment scenario configuration
 */
export interface MultiEnvironmentConfig {
  totalTenantCreditPacks: number;
  environments: EnvironmentConfig[];
}

/**
 * Result of multi-environment calculation
 */
export interface MultiEnvironmentResult {
  environments: EnvironmentResult[];

  tenantPool: {
    totalCapacity: number;
    allocated: number;
    remaining: number;
    usageDrawing: number;
    utilization: number; // percentage
    enforcementThreshold: number;
    enforcementRisk: boolean;
  };

  // Summary
  totalCreditsUsed: number;
  totalCapacity: number;
  globalUtilization: number; // percentage

  // Enforcement
  enforcementTriggered: boolean;
  affectedEnvironments: string[]; // names of affected environments
}
```

### Total Cost of Ownership

```typescript
/**
 * Support configuration
 */
export interface SupportConfig {
  professionalDirectSupport: {
    enabled: boolean;
    numberOfLicenses: number; // max 250
  };
}

/**
 * Dataverse usage (pricing not available)
 */
export interface DataverseUsage {
  currentUsage: {
    databaseGB: number;
    fileGB: number;
    logGB: number;
  };

  additionalNeeded: {
    databaseGB: number;
    fileGB: number;
    logGB: number;
  };
}

/**
 * TCO calculation input
 */
export interface TCOCalculationInput {
  // Licensing (from cost calculation)
  licensingCost: number; // monthly

  // Support
  support: SupportConfig;

  // Dataverse
  dataverse?: DataverseUsage;

  // Time period
  months: number; // default 12
}

/**
 * TCO calculation result
 */
export interface TCOResult {
  // Monthly breakdown
  monthly: {
    licensing: number;
    professionalSupport: number;
    dataverse: number | null; // null if pricing unavailable
    total: number;
  };

  // Period costs
  period: {
    months: number;
    total: number;
  };

  // Annualized
  annualized: {
    total: number;
  };

  // Breakdown percentages
  breakdown: {
    licensingPercentage: number;
    supportPercentage: number;
  };

  // Notes
  notes: string[];
}
```

---

## 🔧 Utility Types

```typescript
/**
 * Validation result
 */
export interface ValidationResult {
  valid: boolean;
  errors: string[];
  warnings: string[];
}

/**
 * Calculator input (all sections combined)
 */
export interface CalculatorInput {
  agents: AgentConfiguration[];
  licensing: LicensingModel;
  support?: SupportConfig;
  dataverse?: DataverseUsage;
  multiEnvironment?: MultiEnvironmentConfig;
}

/**
 * Complete calculator output
 */
export interface CalculatorOutput {
  // Agent analysis
  agentResults: AgentMonthlyCreditsResult[];
  totalCreditsPerMonth: number;

  // Cost calculation
  costResult: CostCalculationResult;

  // Optimization
  optimization: LicensingComparison;

  // Multi-environment (if applicable)
  multiEnvironmentResult?: MultiEnvironmentResult;

  // TCO
  tco: TCOResult;

  // Validation
  validation: ValidationResult;

  // Metadata
  calculatedAt: Date;
  assumptions: string[];
}
```

---

## 📝 Example Usage

```typescript
// Example: Simple agent configuration
const customerSupportAgent: AgentConfiguration = {
  id: "agent-1",
  name: "Customer Support Agent",
  description: "Answers questions about returns and products",
  deploymentType: "conversational",

  averageInteraction: {
    classicAnswers: 4,
    generativeAnswers: 2,
    agentActions: 0,
    useTenantGraphGrounding: false,
    agentFlowActions: 0,
    aiToolsUsage: {
      basicResponses: 0,
      standardResponses: 0,
      premiumResponses: 0,
    },
    isAutonomouslyTriggered: false,
  },

  volume: {
    interactionsPerDay: 900,
    useWorkingDays: true,
    workingDaysPerMonth: 22,
  },

  m365Distribution: {
    percentageM365Users: 0, // external website
    percentageInM365Apps: 0,
  },
};

// Example: Credit pack licensing
const licensing: CreditPackConfig = {
  type: "credit-pack",
  numberOfPacks: 9,
  enablePayAsYouGoForOverage: true,
};

// Example: Complete input
const input: CalculatorInput = {
  agents: [customerSupportAgent],
  licensing: licensing,
  support: {
    professionalDirectSupport: {
      enabled: false,
      numberOfLicenses: 0,
    },
  },
};
```

---

## 🔗 Related Files

- `04-CALCULATION-FORMULAS.md` - Implementation of calculation functions
- `05-EDGE-CASES.md` - Special scenarios and corner cases
- `06-CALCULATOR-SPEC.md` - Complete calculator specification
