# Quarterly Promo: One-Time Payment (3 Months Access)

Customer pays $100 once, gets 3 months access, then access ends.

## Overview

- **Payment:** One-time $100 charge
- **Access:** 3 months from purchase date
- **After expiry:** Access ends, customer must re-purchase
- **No auto-renewal:** Customer controls when to buy again

## How It Works

```
Day 0:    Customer pays $100 (one-time)
Day 0:    You store accessExpiresAt = now + 3 months
Day 1-89: Customer has access
Day 90:   Access expires
Day 91+:  Customer redirected to /renew
```

**Stripe handles payment. You handle access expiry.**

---

## Verified From Official Stripe Docs

### One-Time Payment Mode

From [Create Checkout Session API](https://docs.stripe.com/api/checkout/sessions/create):

> "You can allow customers to make **one-time payments** or subscribe by setting the `mode` parameter."

> "`mode: 'payment'` for one-time payments"

### Fulfillment

From [Fulfill Orders](https://docs.stripe.com/checkout/fulfillment):

> "When someone pays you, it creates a `checkout.session.completed` event."

> "Your fulfillment function might: **Provision access to services**... save a copy of the payment details in your own database."

---

## Tasks

### Phase 1: Stripe Dashboard

| # | Task | Details | Owner |
|---|------|---------|-------|
| 1.1 | Create one-time price | Products → Your Product → Add Price | Admin |
| 1.2 | Configure price settings | Type: **One-time**, Amount: **$100**, Name: "3-Month Access" | Admin |
| 1.3 | Copy price ID | Note the `price_xxx` ID for environment variable | Admin |

---

### Phase 2: Database Schema (External API Backend)

| # | Task | Details | Owner |
|---|------|---------|-------|
| 2.1 | Add `billingType` column | Type: `VARCHAR`, Values: `"subscription"`, `"one_time"`, `null` | Backend Dev |
| 2.2 | Add `accessExpiresAt` column | Type: `TIMESTAMP WITH TIME ZONE`, Nullable: `true` | Backend Dev |
| 2.3 | Create migration file | | Backend Dev |
| 2.4 | Run migration | Apply to dev/staging/prod databases | Backend Dev |
| 2.5 | Update API types | Add fields to user profile response | Backend Dev |

**Schema Addition:**

```sql
ALTER TABLE user_profiles
ADD COLUMN billing_type VARCHAR(50),
ADD COLUMN access_expires_at TIMESTAMP WITH TIME ZONE;
```

---

### Phase 3: Environment Variables

| # | Task | Details | Owner |
|---|------|---------|-------|
| 3.1 | Add `STRIPE_ONETIME_PRICE_ID` | The one-time price ID from Step 1.3 | Dev |
| 3.2 | Add `NEXT_PUBLIC_OFFER_TYPE` | Feature flag: `ONE_TIME` or `SUBSCRIPTION` | Dev |
| 3.3 | Update `.env.example` | Document new variables | Dev |
| 3.4 | Add to Vercel environment | Both Preview and Production | Dev |

```bash
# .env additions
STRIPE_ONETIME_PRICE_ID=price_xxx
NEXT_PUBLIC_OFFER_TYPE=ONE_TIME   # or SUBSCRIPTION
```

---

### Phase 4: Update TypeScript Types

**File:** `src/app/onboarding/actions.ts`

| # | Task | Details | Owner |
|---|------|---------|-------|
| 4.1 | Update `UserProfile` type | Add new fields | Dev |
| 4.2 | Update `UserProfileUpdateInput` type | Add new fields | Dev |

```typescript
// src/app/onboarding/actions.ts

export type UserProfile = {
  // ... existing fields ...
  billingType: "subscription" | "one_time" | null;  // NEW
  accessExpiresAt: string | Date | null;            // NEW
};

export type UserProfileUpdateInput = {
  // ... existing fields ...
  billingType?: "subscription" | "one_time" | null;  // NEW
  accessExpiresAt?: string | null;                   // NEW
};
```

---

### Phase 5: Checkout Route Changes

**File:** `src/app/api/checkout/session/route.ts`

| # | Task | Details | Owner |
|---|------|---------|-------|
| 5.1 | Add `offerType` to request body type | `"one_time"` or `"subscription"` | Dev |
| 5.2 | Add conditional logic for offer type | Check `offerType` or env var | Dev |
| 5.3 | Create one-time checkout session | `mode: "payment"` | Dev |
| 5.4 | Pass metadata | `userProfileId`, `offerType` | Dev |

**Code Changes:**

```typescript
// src/app/api/checkout/session/route.ts

import { NextResponse } from "next/server";
import Stripe from "stripe";

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: "2025-08-27.basil",
});

const PAYMENT_TYPE = process.env.NEXT_PUBLIC_PAYMENT_TYPE || "IN_APP";
const OFFER_TYPE = process.env.NEXT_PUBLIC_OFFER_TYPE || "SUBSCRIPTION";

type Body = {
  quantity?: number;
  customerEmail?: string;
  metadata?: Record<string, string>;
  offerType?: "one_time" | "subscription";  // NEW
};

async function getOrCreateCustomer(email?: string): Promise<string> {
  // ... existing code ...
}

export async function POST(req: Request) {
  try {
    const {
      quantity = 1,
      customerEmail,
      metadata = {},
      offerType,  // NEW: from request body
    } = (await req.json()) as Body;

    // Determine offer type: request body > env var > default
    const effectiveOfferType = offerType ||
      (OFFER_TYPE === "ONE_TIME" ? "one_time" : "subscription");

    const customerId = await getOrCreateCustomer(customerEmail);

    if (PAYMENT_TYPE === "REDIRECT") {
      const baseUrl = process.env.NEXT_PUBLIC_BASE_URL || "http://localhost:3000";
      const userProfileId = metadata.userProfileId || "";

      // ONE-TIME PAYMENT FLOW
      if (effectiveOfferType === "one_time") {
        const priceId = process.env.STRIPE_ONETIME_PRICE_ID;

        if (!priceId) {
          return NextResponse.json(
            { error: "Missing one-time price ID configuration" },
            { status: 500 }
          );
        }

        const session = await stripe.checkout.sessions.create({
          mode: "payment",  // One-time payment, not subscription
          customer: customerId,
          line_items: [
            { price: priceId, quantity: 1 }
          ],
          success_url: `${baseUrl}/onboarding?payment_success=true&session_id={CHECKOUT_SESSION_ID}&profile_id=${userProfileId}`,
          cancel_url: `${baseUrl}/onboarding?payment_canceled=true&profile_id=${userProfileId}`,
          metadata: {
            userProfileId,
            offerType: "one_time",
          },
        });

        const price = await stripe.prices.retrieve(priceId);

        return NextResponse.json({
          mode: "redirect",
          url: session.url,
          plan_unit_amount: price.unit_amount ?? null,
          plan_currency: price.currency ?? null,
        });
      }

      // SUBSCRIPTION FLOW (existing)
      const priceId = process.env.STRIPE_PRICE_ID;

      if (!priceId) {
        return NextResponse.json(
          { error: "Missing subscription price ID configuration" },
          { status: 500 }
        );
      }

      const session = await stripe.checkout.sessions.create({
        mode: "subscription",
        customer: customerId,
        line_items: [{ price: priceId, quantity }],
        success_url: `${baseUrl}/onboarding?payment_success=true&session_id={CHECKOUT_SESSION_ID}&profile_id=${userProfileId}`,
        cancel_url: `${baseUrl}/onboarding?payment_canceled=true&profile_id=${userProfileId}`,
        allow_promotion_codes: true,
        metadata: {
          userProfileId,
          offerType: "subscription",
        },
        subscription_data: {
          metadata: { userProfileId },
        },
      });

      const price = await stripe.prices.retrieve(priceId);

      return NextResponse.json({
        mode: "redirect",
        url: session.url,
        plan_unit_amount: price.unit_amount ?? null,
        plan_currency: price.currency ?? null,
      });
    }

    // ... existing IN_APP mode logic ...
  } catch (e) {
    const errorMessage = e instanceof Error ? e.message : "Server error";
    return NextResponse.json({ error: errorMessage }, { status: 500 });
  }
}
```

---

### Phase 6: Webhook Handler Changes

**File:** `src/app/api/webhooks/stripe/handler.ts`

| # | Task | Details | Owner |
|---|------|---------|-------|
| 6.1 | Install `date-fns` if not installed | `npm install date-fns` | Dev |
| 6.2 | Import `addMonths` from date-fns | | Dev |
| 6.3 | Check `offerType` from metadata | | Dev |
| 6.4 | Calculate `accessExpiresAt` for one-time | 3 months from now | Dev |
| 6.5 | Update profile with new fields | `billingType`, `accessExpiresAt` | Dev |

**Code Changes:**

```typescript
// src/app/api/webhooks/stripe/handler.ts

import { NextResponse } from "next/server";
import Stripe from "stripe";
import { addMonths } from "date-fns";
import {
  updateUserProfile,
  type UserProfileUpdateInput,
} from "@/app/onboarding/actions";

type Result<T> = { success: true; data: T } | { success: false; error: string };

export type StripeWebhookDeps = {
  stripe: Stripe;
  updateUserProfile: (
    id: string,
    updates: UserProfileUpdateInput,
  ) => Promise<Result<unknown>>;
  webhookSecret: string;
};

export function makeStripeWebhookHandler(deps: StripeWebhookDeps) {
  return async function handler(request: Request): Promise<Response> {
    console.log("[Stripe Webhook] Received request");

    const signature = request.headers.get("stripe-signature");

    if (!signature) {
      console.error("[Stripe Webhook] Missing stripe-signature header");
      return NextResponse.json(
        { error: "Missing stripe-signature header" },
        { status: 400 },
      );
    }

    const body = await request.text();

    let event: Stripe.Event;

    try {
      event = deps.stripe.webhooks.constructEvent(
        body,
        signature,
        deps.webhookSecret,
      );
    } catch (err) {
      const message = err instanceof Error ? err.message : "Unknown error";
      console.error("[Stripe Webhook] Signature verification failed:", message);
      return NextResponse.json(
        { error: `Webhook Error: ${message}` },
        { status: 400 },
      );
    }

    console.log("[Stripe Webhook] Event type:", event.type);

    // Handle checkout.session.completed for both one-time and subscription
    if (event.type === "checkout.session.completed") {
      const session = event.data.object as Stripe.Checkout.Session;
      const userProfileId = session.metadata?.userProfileId;
      const offerType = session.metadata?.offerType;

      console.log("[Stripe Webhook] Session metadata:", session.metadata);

      if (!userProfileId) {
        console.error("[Stripe Webhook] Missing userProfileId in session metadata");
        return NextResponse.json(
          { error: "Missing userProfileId in session metadata" },
          { status: 400 },
        );
      }

      let profileUpdate: UserProfileUpdateInput;

      if (offerType === "one_time") {
        // ONE-TIME PAYMENT: Calculate access expiry
        const accessExpiresAt = addMonths(new Date(), 3);

        console.log("[Stripe Webhook] One-time payment, access expires:", accessExpiresAt);

        profileUpdate = {
          isSubscribed: true,
          billingType: "one_time",
          accessExpiresAt: accessExpiresAt.toISOString(),
          completedSteps: [
            "PERSONAL",
            "SKIN_TYPE",
            "SKIN_CONCERNS",
            "ALLERGIES",
            "SUBSCRIBE",
          ],
        };
      } else {
        // SUBSCRIPTION: No expiry, Stripe manages access
        console.log("[Stripe Webhook] Subscription payment");

        profileUpdate = {
          isSubscribed: true,
          billingType: "subscription",
          accessExpiresAt: null,
          completedSteps: [
            "PERSONAL",
            "SKIN_TYPE",
            "SKIN_CONCERNS",
            "ALLERGIES",
            "SUBSCRIBE",
          ],
        };
      }

      console.log("[Stripe Webhook] Updating profile:", userProfileId);

      const result = await deps.updateUserProfile(userProfileId, profileUpdate);

      if (!result.success) {
        console.error("[Stripe Webhook] Failed to update profile:", result);
        return NextResponse.json(
          { error: "Failed to update user profile" },
          { status: 500 },
        );
      }

      console.log("[Stripe Webhook] Profile updated successfully");
    }

    return NextResponse.json({ received: true }, { status: 200 });
  };
}

// ... rest of file unchanged ...
```

---

### Phase 7: Access Control Utility

**File:** `src/lib/access.ts` (NEW FILE)

| # | Task | Details | Owner |
|---|------|---------|-------|
| 7.1 | Create new file | `src/lib/access.ts` | Dev |
| 7.2 | Implement `hasActiveAccess()` | Check billing type and expiry | Dev |
| 7.3 | Implement `getDaysUntilExpiry()` | For UI warnings | Dev |
| 7.4 | Add grace period logic | 24 hours after expiry | Dev |

**Code:**

```typescript
// src/lib/access.ts

import { isAfter, addHours, differenceInDays } from "date-fns";

export type AccessProfile = {
  isSubscribed: boolean;
  billingType: "subscription" | "one_time" | null;
  accessExpiresAt: string | Date | null;
};

/**
 * Check if user has active access to the application
 * - Subscription: Always active if isSubscribed (Stripe manages)
 * - One-time: Active until accessExpiresAt (with 24h grace period)
 */
export function hasActiveAccess(user: AccessProfile): boolean {
  if (!user.isSubscribed) {
    return false;
  }

  // Subscription: Stripe manages access
  if (user.billingType === "subscription") {
    return true;
  }

  // One-time: Check expiry with grace period
  if (user.billingType === "one_time" && user.accessExpiresAt) {
    const expiry = new Date(user.accessExpiresAt);
    const expiryWithGrace = addHours(expiry, 24); // 24h grace period
    return isAfter(expiryWithGrace, new Date());
  }

  return false;
}

/**
 * Get days until access expires
 * Returns null for subscriptions (no expiry)
 */
export function getDaysUntilExpiry(user: AccessProfile): number | null {
  if (user.billingType !== "one_time" || !user.accessExpiresAt) {
    return null;
  }

  const expiry = new Date(user.accessExpiresAt);
  const now = new Date();

  return differenceInDays(expiry, now);
}

/**
 * Check if access is expiring soon (within specified days)
 */
export function isExpiringSoon(user: AccessProfile, withinDays: number = 14): boolean {
  const daysLeft = getDaysUntilExpiry(user);

  if (daysLeft === null) {
    return false;
  }

  return daysLeft <= withinDays && daysLeft > 0;
}

/**
 * Check if access has expired
 */
export function hasExpired(user: AccessProfile): boolean {
  if (user.billingType !== "one_time" || !user.accessExpiresAt) {
    return false;
  }

  const expiry = new Date(user.accessExpiresAt);
  return isAfter(new Date(), expiry);
}
```

---

### Phase 8: Protect Application Routes

**File:** `src/app/(application)/dashboard/page.tsx` (and other protected pages)

| # | Task | Details | Owner |
|---|------|---------|-------|
| 8.1 | Import access utilities | | Dev |
| 8.2 | Check access on page load | | Dev |
| 8.3 | Redirect expired users | To `/renew` page | Dev |
| 8.4 | Show expiry warning banner | When < 14 days left | Dev |

**Code Example:**

```typescript
// src/app/(application)/dashboard/page.tsx

import { redirect } from "next/navigation";
import { getUserProfile } from "@/app/onboarding/actions";
import { hasActiveAccess, getDaysUntilExpiry, isExpiringSoon } from "@/lib/access";
import { ExpiryWarningBanner } from "./components";

export default async function DashboardPage() {
  const profileResult = await getUserProfile(/* get ID from session/cookie */);

  if (!profileResult.success) {
    redirect("/login");
  }

  const profile = profileResult.data;

  // Check if user has active access
  if (!hasActiveAccess(profile)) {
    redirect("/renew");
  }

  const daysLeft = getDaysUntilExpiry(profile);
  const showWarning = isExpiringSoon(profile, 14);

  return (
    <div>
      {showWarning && daysLeft !== null && (
        <ExpiryWarningBanner daysLeft={daysLeft} />
      )}

      {/* Rest of dashboard content */}
    </div>
  );
}
```

**Expiry Warning Banner Component:**

```typescript
// src/app/(application)/dashboard/components/expiry-warning-banner.tsx

import Link from "next/link";

interface ExpiryWarningBannerProps {
  daysLeft: number;
}

export function ExpiryWarningBanner({ daysLeft }: ExpiryWarningBannerProps) {
  return (
    <div className="bg-yellow-50 border-l-4 border-yellow-400 p-4 mb-6">
      <div className="flex items-center">
        <div className="flex-1">
          <p className="text-sm text-yellow-700">
            Your access expires in <strong>{daysLeft} days</strong>.
          </p>
        </div>
        <Link
          href="/renew"
          className="ml-4 px-4 py-2 bg-yellow-400 text-yellow-900 rounded-md text-sm font-medium hover:bg-yellow-500"
        >
          Renew Now
        </Link>
      </div>
    </div>
  );
}
```

---

### Phase 9: Renewal Page

**File:** `src/app/renew/page.tsx` (NEW FILE)

| # | Task | Details | Owner |
|---|------|---------|-------|
| 9.1 | Create `/renew` route | New page for expired users | Dev |
| 9.2 | Show renewal options | Purchase another 3 months | Dev |
| 9.3 | Handle checkout redirect | Same flow as initial purchase | Dev |

**Code:**

```typescript
// src/app/renew/page.tsx

import { redirect } from "next/navigation";
import { getUserProfile } from "@/app/onboarding/actions";
import { hasActiveAccess, hasExpired } from "@/lib/access";
import { RenewalForm } from "./components/renewal-form";

export default async function RenewPage() {
  const profileResult = await getUserProfile(/* get ID from session/cookie */);

  if (!profileResult.success) {
    redirect("/login");
  }

  const profile = profileResult.data;

  // If user still has access, redirect to dashboard
  if (hasActiveAccess(profile)) {
    redirect("/dashboard");
  }

  const expired = hasExpired(profile);

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-50">
      <div className="max-w-md w-full p-8 bg-white rounded-lg shadow-md">
        <h1 className="text-2xl font-bold text-center mb-4">
          {expired ? "Your Access Has Expired" : "Renew Your Access"}
        </h1>

        <p className="text-gray-600 text-center mb-8">
          Get another 3 months of access for $100.
        </p>

        <RenewalForm userProfileId={profile.id} email={profile.email} />
      </div>
    </div>
  );
}
```

```typescript
// src/app/renew/components/renewal-form.tsx

"use client";

import { useState } from "react";
import { Button } from "@/components/ui/button";

interface RenewalFormProps {
  userProfileId: string;
  email: string;
}

export function RenewalForm({ userProfileId, email }: RenewalFormProps) {
  const [loading, setLoading] = useState(false);

  const handleRenew = async () => {
    setLoading(true);

    try {
      const response = await fetch("/api/checkout/session", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          customerEmail: email,
          offerType: "one_time",
          metadata: { userProfileId },
        }),
      });

      const data = await response.json();

      if (data.url) {
        window.location.href = data.url;
      }
    } catch (error) {
      console.error("Failed to create checkout session:", error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <Button
      onClick={handleRenew}
      disabled={loading}
      className="w-full"
    >
      {loading ? "Loading..." : "Renew for $100"}
    </Button>
  );
}
```

---

### Phase 10: Frontend Payment Step Changes

**File:** `src/app/onboarding/step5.tsx`

| # | Task | Details | Owner |
|---|------|---------|-------|
| 10.1 | Check `NEXT_PUBLIC_OFFER_TYPE` | Determine UI to show | Dev |
| 10.2 | Pass `offerType` to checkout API | | Dev |
| 10.3 | Update UI copy for one-time | "Get 3 months access for $100" | Dev |

**Code Changes:**

```typescript
// In the payment handler

const handleSubscribe = async () => {
  setLoading(true);

  const offerType = process.env.NEXT_PUBLIC_OFFER_TYPE === "ONE_TIME"
    ? "one_time"
    : "subscription";

  try {
    const response = await fetch("/api/checkout/session", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        customerEmail: currentProfile.email,
        offerType,
        metadata: {
          userProfileId: currentProfile.id,
          firstName: currentProfile.firstName,
          lastName: currentProfile.lastName,
        },
      }),
    });

    const data = await response.json();

    if (data.url) {
      window.location.href = data.url;
    }
  } catch (error) {
    console.error("Checkout failed:", error);
  } finally {
    setLoading(false);
  }
};
```

---

### Phase 11: Testing

| # | Task | Details | Owner |
|---|------|---------|-------|
| 11.1 | Test one-time payment flow | Complete checkout in Stripe test mode | Dev |
| 11.2 | Verify webhook fires | Check logs for `checkout.session.completed` | Dev |
| 11.3 | Verify profile updated | `billingType: "one_time"`, `accessExpiresAt` set | Dev |
| 11.4 | Test `hasActiveAccess()` | Returns `true` before expiry | Dev |
| 11.5 | Test expiry logic | Mock date to test expired access | Dev |
| 11.6 | Test expiry banner | Shows when < 14 days left | Dev |
| 11.7 | Test expired redirect | User sent to `/renew` | Dev |
| 11.8 | Test renewal flow | Can purchase again after expiry | Dev |
| 11.9 | Test subscription flow | Ensure no regression | Dev |
| 11.10 | Update unit tests | Add tests for new webhook logic | Dev |

---

## Switching Between Offers

### Enable One-Time Offer

```bash
NEXT_PUBLIC_OFFER_TYPE=ONE_TIME
```

### Switch Back to Subscription

```bash
NEXT_PUBLIC_OFFER_TYPE=SUBSCRIPTION
```

Redeploy after changing. Existing customers keep their current access type.

---

## Customer Experience

### Checkout

Customer sees on Stripe Checkout:
```
3-Month Access          $100.00
─────────────────────────────────
Total                  $100.00
```

### Dashboard (Active)

- Normal access to all features
- If < 14 days left: Warning banner with "Renew Now" link

### After Expiry

- Redirected to `/renew` page
- Can purchase another 3 months
- New `accessExpiresAt` calculated from new purchase date

---

## Summary

| Component | Changes Required |
|-----------|------------------|
| Stripe Dashboard | Create one-time price |
| Database | Add 2 columns (`billing_type`, `access_expires_at`) |
| Types | Update `UserProfile` and `UserProfileUpdateInput` |
| Checkout route | Add `mode: "payment"` branch |
| Webhook | Calculate and store `accessExpiresAt` |
| Access control | New `src/lib/access.ts` utility |
| Protected routes | Check access, show warnings, redirect |
| Renewal page | New `/renew` route |
| Frontend | Pass `offerType`, update UI copy |

---

## Sources

- [Create Checkout Session API](https://docs.stripe.com/api/checkout/sessions/create)
- [How Checkout Works](https://docs.stripe.com/payments/checkout/how-checkout-works)
- [Fulfill Orders](https://docs.stripe.com/checkout/fulfillment)
- [Checkout Sessions Object](https://docs.stripe.com/api/checkout/sessions/object)
