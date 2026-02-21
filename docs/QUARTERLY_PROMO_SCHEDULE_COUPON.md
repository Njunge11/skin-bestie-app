# Quarterly Promo: Subscription Schedule + Coupon Approach

Pay $100 upfront, get 3 months access, then $100/month subscription.

## Overview

This approach uses:
- **Recurring price** ($100/month)
- **100% off coupon** - applied to months 2-3
- **Subscription Schedule** - 3 phases with different discounts

## How It Works

```
Month 1:  Phase 1 - Full price ($100), no coupon
Month 2:  Phase 2 - 100% off coupon ($0)
Month 3:  Phase 2 - 100% off coupon ($0)
Month 4+: Phase 3 - Full price ($100/month), no coupon
```

## Verified From Official Stripe Docs

### Phases with Different Coupons

From [Subscription Schedules](https://docs.stripe.com/billing/subscriptions/subscription-schedules):

> "You might offer a coupon for 50% off for the first three months of a subscription. In this scenario, you'd create a subscription schedule where the first phase is three months long and contains the 50% off coupon. In the second phase, the subscription reverts to the normal cost and the coupon is removed."

> "Each phase can be customized to have different durations, plans, and coupons."

### Phase Discounts Parameter

From [Create Subscription Schedule API](https://docs.stripe.com/api/subscription_schedules/create):

> `phases.discounts`: "Coupons to redeem into discounts for the schedule phase."

> "Pass an empty string to avoid inheriting any discounts."

### Duration Parameter (2025 API)

From [API Changelog](https://docs.stripe.com/changelog/basil/2025-07-30/add-schedule-phase-duration):

> "Use `duration` instead of `iterations` to create or update mixed interval subscription schedules."

---

## Tasks

### Phase 1: Stripe Dashboard Setup

| # | Task | Details | Owner |
|---|------|---------|-------|
| 1.1 | Verify monthly recurring price exists | Products → Your Product → Confirm $100/month price | Admin |
| 1.2 | Create 100% off coupon | Products → Coupons → Create coupon | Admin |
| 1.3 | Note coupon ID | Copy coupon ID for use in code | Admin |

**Coupon Settings:**

| Field | Value |
|-------|-------|
| Name | Promo - 100% Off |
| Type | Percentage |
| Discount | 100% |
| Duration | Forever (we control via schedule phases) |

---

### Phase 2: Environment Variables

| # | Task | Details | Owner |
|---|------|---------|-------|
| 2.1 | Add `STRIPE_100_OFF_COUPON_ID` | The 100% off coupon ID | Dev |
| 2.2 | Verify `STRIPE_PRICE_ID` | Existing monthly recurring price ID | Dev |
| 2.3 | Add `NEXT_PUBLIC_OFFER_TYPE` | Feature flag: `PROMO` or `STANDARD` | Dev |

```bash
# .env additions
STRIPE_100_OFF_COUPON_ID=coupon_xxx
STRIPE_PRICE_ID=price_yyy          # Already exists
NEXT_PUBLIC_OFFER_TYPE=PROMO       # or STANDARD
```

---

### Phase 3: Checkout Route Changes

**File:** `src/app/api/checkout/session/route.ts`

| # | Task | Details | Owner |
|---|------|---------|-------|
| 3.1 | Accept `offerType` in request body | `"promo"` or `"standard"` | Dev |
| 3.2 | Pass `offerType` in metadata | For webhook to know which flow | Dev |

**Code Changes:**

```typescript
// src/app/api/checkout/session/route.ts

type Body = {
  quantity?: number;
  customerEmail?: string;
  metadata?: Record<string, string>;
  offerType?: "promo" | "standard";  // NEW
};

export async function POST(req: Request) {
  try {
    const {
      quantity = 1,
      customerEmail,
      metadata = {},
      offerType = "standard",  // NEW
    } = (await req.json()) as Body;

    // ... existing customer logic ...

    if (PAYMENT_TYPE === "REDIRECT") {
      const baseUrl = process.env.NEXT_PUBLIC_BASE_URL || "http://localhost:3000";
      const userProfileId = metadata.userProfileId || "";

      const session = await stripe.checkout.sessions.create({
        mode: "subscription",
        customer: customerId,
        line_items: [
          { price: process.env.STRIPE_PRICE_ID!, quantity }
        ],
        success_url: `${baseUrl}/onboarding?payment_success=true&session_id={CHECKOUT_SESSION_ID}&profile_id=${userProfileId}`,
        cancel_url: `${baseUrl}/onboarding?payment_canceled=true&profile_id=${userProfileId}`,
        allow_promotion_codes: true,
        metadata: {
          ...metadata,
          offerType,  // Pass to webhook
        },
      });

      const price = await stripe.prices.retrieve(process.env.STRIPE_PRICE_ID!);

      return NextResponse.json({
        mode: "redirect",
        url: session.url,
        plan_unit_amount: price.unit_amount ?? null,
        plan_currency: price.currency ?? null,
      });
    }

    // ... existing IN_APP mode logic ...
  } catch (e) {
    // ... error handling ...
  }
}
```

---

### Phase 4: Webhook Handler Changes

**File:** `src/app/api/webhooks/stripe/handler.ts`

| # | Task | Details | Owner |
|---|------|---------|-------|
| 4.1 | Check `offerType` from metadata | Determine if promo flow | Dev |
| 4.2 | Get subscription ID from session | `session.subscription` | Dev |
| 4.3 | Create subscription schedule | `from_subscription` parameter | Dev |
| 4.4 | Update schedule with 3 phases | Full → 100% off → Full | Dev |

**Code Changes:**

```typescript
// src/app/api/webhooks/stripe/handler.ts

import Stripe from "stripe";

export type StripeWebhookDeps = {
  stripe: Stripe;
  updateUserProfile: (id: string, updates: UserProfileUpdateInput) => Promise<Result<unknown>>;
  webhookSecret: string;
};

export function makeStripeWebhookHandler(deps: StripeWebhookDeps) {
  return async function handler(request: Request): Promise<Response> {
    // ... existing signature verification ...

    if (event.type === "checkout.session.completed") {
      const session = event.data.object as Stripe.Checkout.Session;
      const userProfileId = session.metadata?.userProfileId;
      const offerType = session.metadata?.offerType;
      const subscriptionId = session.subscription as string;

      if (!userProfileId) {
        return NextResponse.json(
          { error: "Missing userProfileId" },
          { status: 400 }
        );
      }

      // PROMO FLOW: Create subscription schedule with phases
      if (offerType === "promo" && subscriptionId) {
        try {
          // Step 1: Create schedule from the existing subscription
          const schedule = await deps.stripe.subscriptionSchedules.create({
            from_subscription: subscriptionId,
          });

          // Step 2: Update schedule with 3 phases
          await deps.stripe.subscriptionSchedules.update(schedule.id, {
            end_behavior: "release",
            phases: [
              {
                // Phase 1: Month 1 - Full price (no discount)
                items: [
                  { price: process.env.STRIPE_PRICE_ID!, quantity: 1 }
                ],
                discounts: [],  // No coupon
                duration: { interval: "month", interval_count: 1 },
              },
              {
                // Phase 2: Months 2-3 - 100% off
                items: [
                  { price: process.env.STRIPE_PRICE_ID!, quantity: 1 }
                ],
                discounts: [
                  { coupon: process.env.STRIPE_100_OFF_COUPON_ID! }
                ],
                duration: { interval: "month", interval_count: 2 },
              },
              {
                // Phase 3: Month 4+ - Full price (ongoing)
                items: [
                  { price: process.env.STRIPE_PRICE_ID!, quantity: 1 }
                ],
                discounts: [],  // No coupon
                // No duration = continues indefinitely
              },
            ],
          });

          console.log("[Stripe Webhook] Subscription schedule created:", schedule.id);
        } catch (err) {
          console.error("[Stripe Webhook] Failed to create schedule:", err);
          // Log but don't fail - subscription still works, just without phases
        }
      }

      // Update user profile (both flows)
      const result = await deps.updateUserProfile(userProfileId, {
        isSubscribed: true,
        completedSteps: [
          "PERSONAL",
          "SKIN_TYPE",
          "SKIN_CONCERNS",
          "ALLERGIES",
          "SUBSCRIBE",
        ],
      });

      if (!result.success) {
        return NextResponse.json(
          { error: "Failed to update user profile" },
          { status: 500 }
        );
      }
    }

    return NextResponse.json({ received: true });
  };
}
```

---

### Phase 5: Frontend Changes

**File:** `src/app/onboarding/step5.tsx`

| # | Task | Details | Owner |
|---|------|---------|-------|
| 5.1 | Check `NEXT_PUBLIC_OFFER_TYPE` flag | Determine which UI to show | Dev |
| 5.2 | Pass `offerType` to checkout API | Include in request body | Dev |
| 5.3 | Update UI copy for promo (optional) | Show "3 months for $100" messaging | Dev |

**Code Changes:**

```typescript
// In the payment handler function

const offerType = process.env.NEXT_PUBLIC_OFFER_TYPE === "PROMO"
  ? "promo"
  : "standard";

const response = await fetch("/api/checkout/session", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    customerEmail: currentProfile.email,
    offerType,  // NEW
    metadata: {
      userProfileId: currentProfile.id,
      firstName: currentProfile.firstName,
      lastName: currentProfile.lastName,
    },
  }),
});
```

---

### Phase 6: Testing

| # | Task | Details | Owner |
|---|------|---------|-------|
| 6.1 | Test promo flow in Stripe test mode | Complete checkout | Dev |
| 6.2 | Verify subscription schedule created | Check Stripe Dashboard → Subscriptions → Schedules | Dev |
| 6.3 | Verify 3 phases visible | Phase 1: no discount, Phase 2: 100% off, Phase 3: no discount | Dev |
| 6.4 | Verify first invoice is $100 | Full price charged immediately | Dev |
| 6.5 | Test standard flow still works | No schedule created, normal subscription | Dev |
| 6.6 | Test webhook handles errors gracefully | Schedule creation failure doesn't break subscription | Dev |

---

## Customer Experience

### Month 1

- Customer pays $100 at checkout
- Subscription created
- Schedule attached with 3 phases

### Months 2-3

- Invoices generated at $0 (100% off coupon)
- Customer sees $0 charges in billing

### Month 4+

- Phase 3 active
- $100/month charges resume

---

## Viewing Schedule in Stripe Dashboard

1. Go to **Customers** → Select customer
2. Click on the subscription
3. View **Schedule** tab to see phases

```
Phase 1 (Month 1)     | Active  | No discount    | $100
Phase 2 (Months 2-3)  | Pending | 100% off       | $0
Phase 3 (Month 4+)    | Pending | No discount    | $100/month
```

---

## Switching Back to Standard

To disable the promo offer:

```bash
# Change environment variable
NEXT_PUBLIC_OFFER_TYPE=STANDARD

# Redeploy
```

New customers get standard subscription without schedule. Existing promo customers continue with their schedule phases.

---

## Comparison: This vs One-Time + Trial

| Aspect | This Approach | One-Time + Trial |
|--------|---------------|------------------|
| Prices needed | 1 (recurring) | 2 (one-time + recurring) |
| Coupon needed | Yes (100% off) | No |
| Webhook changes | Yes (create schedule) | No |
| Complexity | Higher | Lower |
| Invoices | 3 invoices (month 1, 2, 3) | 1 invoice upfront |
| Stripe Dashboard | Shows schedule with phases | Shows trial status |

---

## Sources

- [Subscription Schedules](https://docs.stripe.com/billing/subscriptions/subscription-schedules)
- [Create Subscription Schedule API](https://docs.stripe.com/api/subscription_schedules/create)
- [Coupons and Promotion Codes](https://docs.stripe.com/billing/subscriptions/coupons)
- [Duration Parameter (2025)](https://docs.stripe.com/changelog/basil/2025-07-30/add-schedule-phase-duration)
