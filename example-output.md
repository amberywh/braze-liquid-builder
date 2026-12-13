# Example: Raw Copy Input → Deployment-Ready Braze Liquid

This example shows how **Braze Liquid Builder** transforms a short marketing brief into multi-region, schema-grounded Braze Liquid using [`schema.example.md`](./schema.example.md).

---

## 1. Input (Raw Marketing Brief)

> - **Channels:** Push + Email
> - **Audience:** Day-30 churned subscribers (`subscription_status == 'Expired'`), excluding users who already used an intro offer (`intro_offer_used_count >= 1`)
> - **Goal:** Retention (Win-back)
> - **Copy:**
>   - Headline: *"Come back to Pro for just $9.99 for 3 months"*
>   - Body: *"Reconnect with [device/item name] and keep your alerts running. Offer ends in 7 days."*
>   - CTA: *"Restart Pro"*
> - **Localization:** Yes — `US / CA / AU` (`$9.99`), `UK` (`£7.99`), `EU` (`€8.99`)

---

## 2. Generated Output

> **Schema Guardrail Notice:** `first_name` is listed under **Banned / Deprecated Attributes** in `schema.example.md`. Personalization uses `user_items` with the length-safe `items_phrase` fallback instead.

### Shared Liquid Prelude (Paste at Top of Template)

```liquid
{% assign region = custom_attribute.${service_region} | default: 'US' %}
{% assign items = custom_attribute.${user_items} %}
{% assign item_count = items.size | default: 0 %}
{% assign item_names = '' %}

{% if item_count > 0 %}
  {% for item in items limit:3 %}
    {% assign name = item.name | default: 'your account' %}
    {% if forloop.first %}
      {% assign item_names = name %}
    {% elsif forloop.last %}
      {% if item_count > 2 %}
        {% assign item_names = item_names | append: ', and ' | append: name %}
      {% else %}
        {% assign item_names = item_names | append: ' and ' | append: name %}
      {% endif %}
    {% else %}
      {% assign item_names = item_names | append: ', ' | append: name %}
    {% endif %}
  {% endfor %}
{% else %}
  {% assign item_names = 'your account' %}
{% endif %}

{% if item_names.size > 18 %}
  {% if item_count > 1 %}
    {% assign items_phrase = 'your devices' %}
  {% else %}
    {% assign items_phrase = 'your device' %}
  {% endif %}
{% else %}
  {% assign items_phrase = item_names %}
{% endif %}

{% if region == 'UK' %}
  {% assign price_text = '£7.99' %}
{% elsif region == 'EU' %}
  {% assign price_text = '€8.99' %}
{% else %}
  {% assign price_text = '$9.99' %}
{% endif %}
```

---

### Channel 1: Push Notification

* **`[Title]`** *(Uses `price_text` with `{% else %}` fallback; worst-case 37 chars <= 50 limit)*
```liquid
Come back to Pro for {{price_text}} / 3 mos
```

* **`[Body]`** *(Uses length-safe `items_phrase` capped at 18 chars; worst-case 76 chars <= 85 limit)*
```liquid
Keep alerts running on {{items_phrase}}. Restart today—offer ends in 7 days.
```

---

### Channel 2: Email

* **`[Subject line]`** *(Direct price framing with multi-region currency)*
```liquid
Restart Pro for {{price_text}} for 3 months
```

* **`[Preheader]`** *(Reinforces urgency without exceeding inbox preview)*
```liquid
Reconnect {{items_phrase}} before this 7-day win-back offer expires.
```

* **`[Title]`** *(Personalized headline with safe fallback)*
```liquid
Keep {{items_phrase}} protected with Pro
```

* **`[Paragraph]`** *(Region-grouped pricing + behavioral context)*
```liquid
Your Pro features are waiting. Restart today for just {{price_text}} for your first 3 months and keep real-time alerts active for {{items_phrase}}. This offer ends in 7 days.
```

* **`[Button]`** *(Concise action CTA)*
```liquid
Restart Pro for {{price_text}}
```

---

## 3. Built-In Copy QA & Worst-Case Limit Check

| Check | Result | Notes |
|---|---|---|
| **Schema Grounding** | PASS | Uses only `service_region` and `user_items`; avoided banned `first_name` |
| **Syntax & Fallbacks** | PASS | No `{{ }}` inside `{% %}`; `| default:` and `{% else %}` present on all branches |
| **Worst-Case Push Length** | PASS | Title max `37 chars` (limit 50); Body max `76 chars` with 18-char `items_phrase` (limit 85) |
| **Audience Suppression Note** | CHECK | Ensure segment excludes `intro_offer_used_count >= 1` in Canvas Entry Audience |

---

## 4. Braze Preview & Test Checklist

Test the template in Braze **Preview & Test** against these 4 edge-case profiles before launch:

1. **Named item (`user_items = [{name: "Studio Cam"}]`, `service_region = "UK"`):** Renders `"Studio Cam"` and `"£7.99"`.
2. **Long item name (`user_items = [{name: "Living Room Main Camera"}]`):** `item_names.size > 18` triggers fallback `"your device"` so Push stays under 85 chars.
3. **Empty / null array (`user_items = []` or `null`):** Safely renders `"your account"` with zero blank spaces.
4. **Unlisted region (`service_region = "JP"` or `null`):** Falls through to `{% else %}` and renders `"$9.99"`.

---

## 5. More Personalization Ideas

- **Plan-Tier Branching:** Use `subscription_plan` (`basic_monthly` vs. `pro_yearly`) to tailor feature highlights for returning Pro users.
- **Tenure Recognition:** Reference `account_create_date` to acknowledge returning long-term members (*"As a member since 2024..."*).
- **Urgency Countdown:** Calculate days remaining from `expiration_date` on D3 / D6 follow-up steps in the same Canvas.
