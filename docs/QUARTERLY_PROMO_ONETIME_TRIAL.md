# Quarterly Promo: One-Time Payment + Trial Approach

Pay $100 upfront, get 3 months access, then $100/month subscription.

## Overview

This approach uses:
- **One-time price** ($100) - charged immediately
- **Recurring price** ($100/month) - with 90-day trial
- **Stripe Checkout** - mixed cart with both line items

## How It Works

```
Day 0:   Customer pays $100 (one-time) + subscription starts in trial
Day 1-89: No charges, subscription in trial status
Day 90:  Trial ends, first monthly charge ($100)
Day 120: Second monthly charge ($100)
...      $100/month ongoing
```

## Verified From Official Stripe Docs

### Mixed Cart Support

From [How Checkout Works](https://docs.stripe.com/payments/checkout/how-checkout-works):

> "You can create a mixed cart in Checkout that lets your customers purchase subscription items and one-time purchase items at the same time."

> "Line items with one-time Prices will be on the initial invoice only."

### Trial With One-Time Charge

From [Use Trial Periods](https://docs.stripe.com/billing/subscriptions/trials):

> "Trial periods for subscriptions can be combined with one-time prices... This may happen if you want to charge a one-time fee or add on at the same time as starting a trial."

### Line Items Limits

From [Create Checkout Session API](https://docs.stripe.com/api/checkout/sessions/create):

> "For subscription mode, there is a maximum of 20 line items with recurring Prices and 20 line items with one-time Prices."

---

## Tasks

### Phase 1: Stripe Dashboard Setup

| # | Task | Details | Owner |
|---|------|---------|-------|
| 1.1 | Create one-time price | Products → Your Product → Add Price → **One-time**, Amount: $100, Name: "3-Month Access Fee" | Admin |
| 1.2 | Verify monthly recurring price exists | Products → Your Product → Confirm recurring $100/month price exists | Admin |
| 1.3 | Note price IDs | Copy both price IDs for environment variables | Admin |

---

### Phase 2: Environment Variables

| # | Task | Details | Owner |
|---|------|---------|-------|
| 2.1 | Add `STRIPE_ONETIME_PRICE_ID` | The one-time $100 price ID | Dev |
| 2.2 | Verify `STRIPE_PRICE_ID` | Existing monthly recurring price ID | Dev |
| 2.3 | Add `NEXT_PUBLIC_OFFER_TYPE` | Feature flag: `PROMO` or `STANDARD` | Dev |

```bash
# .env additions
STRIPE_ONETIME_PRICE_ID=price_xxx
STRIPE_PRICE_ID=price_yyy          # Already exists
NEXT_PUBLIC_OFFER_TYPE=PROMO       # or STANDARD
```

---

### Phase 3: Checkout Route Changes

**File:** `src/app/api/checkout/session/route.ts`

| # | Task | Details | Owner |
|---|------|---------|-------|
| 3.1 | Accept `offerType` in request body | `"promo"` or `"standard"` | Dev |
| 3.2 | Build line items based on offer type | Promo: both prices, Standard: recurring only | Dev |
| 3.3 | Add trial period for promo | `subscription_data.trial_period_days: 90` | Dev |
| 3.4 | Pass `offerType` in metadata | For webhook tracking | Dev |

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

      // Determine line items based on offer type
      const isPromo = offerType === "promo";

      const lineItems = isPromo
        ? [
            // One-time upfront payment (charged immediately)
            {
              price: process.env.STRIPE_ONETIME_PRICE_ID!,
              quantity: 1
            },
            // Recurring monthly (with trial)
            {
              price: process.env.STRIPE_PRICE_ID!,
              quantity
            },
          ]
        : [
            // Standard: just recurring, no trial
            {
              price: process.env.STRIPE_PRICE_ID!,
              quantity
            },
          ];

      const session = await stripe.checkout.sessions.create({
        mode: "subscription",
        customer: customerId,
        line_items: lineItems,
        // Add trial for promo offer
        subscription_data: isPromo
          ? {
              trial_period_days: 90,  // 3 months
              metadata: { userProfileId, offerType },
            }
          : {
              metadata: { userProfileId },
            },
        success_url: `${baseUrl}/onboarding?payment_success=true&session_id={CHECKOUT_SESSION_ID}&profile_id=${userProfileId}`,
        cancel_url: `${baseUrl}/onboarding?payment_canceled=true&profile_id=${userProfileId}`,
        allow_promotion_codes: true,
        metadata: {
          ...metadata,
          offerType,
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

### Phase 4: Frontend Changes

**File:** `src/app/onboarding/step5.tsx`

| # | Task | Details | Owner |
|---|------|---------|-------|
| 4.1 | Check `NEXT_PUBLIC_OFFER_TYPE` flag | Determine which UI to show | Dev |
| 4.2 | Pass `offerType` to checkout API | Include in request body | Dev |
| 4.3 | Update UI copy for promo (optional) | Show "3 months for $100" messaging | Dev |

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

### Phase 5: Webhook (No Changes Required)

The existing webhook handler works as-is:
- Listens to `checkout.session.completed`
- Updates `isSubscribed: true`
- Stripe manages trial → active transition automatically

---

### Phase 6: Testing

| # | Task | Details | Owner |
|---|------|---------|-------|
| 6.1 | Test promo flow in Stripe test mode | Verify $100 charged, subscription in trial | Dev |
| 6.2 | Verify invoice shows both line items | One-time ($100) + recurring ($0 trial) | Dev |
| 6.3 | Test standard flow still works | No trial, normal subscription | Dev |
| 6.4 | Verify subscription status | Should show "trialing" in Stripe Dashboard | Dev |
| 6.5 | Test webhook receives event | Profile updated correctly | Dev |

---

## Customer Experience

### Checkout Page

Customer sees:
```
3-Month Access Fee          $100.00
Monthly Subscription         $0.00 (90-day free trial)
─────────────────────────────────────
Total due today            $100.00
```

### After Payment

- Subscription status: **Trialing**
- Trial ends: 90 days from now
- Next invoice: $100 on day 90

---

## Switching Back to Standard

To disable the promo offer:

```bash
# Change environment variable
NEXT_PUBLIC_OFFER_TYPE=STANDARD

# Redeploy
```

New customers see standard monthly subscription. Existing promo customers continue their trial.

---

## Sources

- [How Checkout Works - Mixed Cart](https://docs.stripe.com/payments/checkout/how-checkout-works)
- [Configure Free Trials](https://docs.stripe.com/payments/checkout/free-trials)
- [Use Trial Periods](https://docs.stripe.com/billing/subscriptions/trials)
- [Create Checkout Session API](https://docs.stripe.com/api/checkout/sessions/create)
