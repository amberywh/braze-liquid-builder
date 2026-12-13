# Braze Schema Configuration (Example Template)

> **How to use (Bring Your Own Schema):**
> Copy this file to `schema.md` in the same folder and replace the example tables below with your workspace's actual Braze Custom Attributes, Custom Events, deprecated fields, and regional currency rules. `SKILL.md` will automatically ground all Liquid generation in your `schema.md`.

---

## 1. Banned / Deprecated Attributes (Never Use)

List any fields that are unpopulated, deprecated, or unsafe for personalization:

- `first_name`, `last_name`, `gender`, `dob` *(example: unpopulated in this workspace; personalize with behavioral or account attributes instead)*
- `legacy_trial_promo_code` *(example: historical attribute not rolled back on renewal; do not use to infer active trial status)*

---

## 2. Custom Attributes

| Attribute | Type | Allowed Values / Shape | Typical Lifecycle Use |
|---|---|---|---|
| `user_items` | Array of objects (max 3) | `[{ id, name, category, created_at }]` | Dynamic item/profile names, category-specific copy |
| `service_region` | String | `US`, `CA`, `UK`, `EU`, `AU`, `JP`, `SG` | Regional pricing and offer branching |
| `account_locale` | String | `en_US`, `en_GB`, `ja_JP`, `de_DE` | Language and tone branching |
| `account_create_date` | Date | ISO date (`YYYY-MM-DD`) | Tenure and onboarding journeys |
| `subscription_type` | String | `TRIAL`, `PAID` | Trial vs. paid messaging |
| `subscription_plan` | String | `basic_monthly`, `pro_yearly` | Plan tier and upgrade targeting |
| `subscription_status` | String | `Active`, `Cancelled`, `Expired`, `GracePeriod`, `PastDue` | Retention, dunning, and win-back flows |
| `expiration_date` | Date | ISO date (`YYYY-MM-DD`) | Renewal and trial-ending countdowns |
| `billing_cycle` | String | `MONTH`, `QUARTER`, `YEAR` | Monthly-to-annual upsell framing |
| `intro_offer_used_count` | Integer | `null` or `>= 1` | Suppressing repeat intro-offer eligibility |
| `referral_code` | String | e.g., `REF-ABCD1234` | Referral and advocate campaigns |
| `email_subscribe` | String | `Subscribed`, `Opted In`, `Unsubscribed` | Email eligibility checks |
| `push_subscribe` | String | `Subscribed`, `Opted In`, `Unsubscribed` | Push eligibility checks |

**Workspace attribute rules:**
- Always guard array attributes with `| default:` and check `.size` before looping.
- Never infer active status from promo-code history attributes.

---

## 3. Custom Events

| Event Name | Key Properties (`event_properties`) | Trigger Use Case |
|---|---|---|
| `trial_started` | `plan_id`, `trial_days`, `source_channel` | Onboarding and trial-activation Canvas |
| `subscription_cancelled` | `plan_id`, `cancel_reason`, `expiry_date` | Immediate after-click win-back Canvas |
| `subscription_renewed` | `plan_id`, `billing_cycle`, `amount`, `currency` | Renewal confirmation and loyalty upsell |
| `feature_activated` | `feature_name`, `device_type` | Feature adoption and cross-sell nudges |

---

## 4. Region & Currency Mapping

| Region Codes | Currency Symbol | Tone / Copy Notes |
|---|---|---|
| `US`, `CA`, `AU`, `SG` | `$` | Warm, direct, action-oriented English |
| `UK` | `£` | British English spelling where applicable |
| `EU` | `€` | Group countries sharing language/pricing; split only when offers differ |
| `JP` | `¥` | More formal register in email; concise and emoji-friendly in Push |
| *Default (`else`)* | `$` | Always required so no user receives blank copy |
