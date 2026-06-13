# Adobe Tags setup — Aramark ACDL → XDM → Web SDK

The page (`index.html`) now pushes **business-semantic** events to `window.adobeDataLayer`
(Adobe Client Data Layer). All XDM mapping happens here in Tags — not in the page.

## What the page pushes

```js
// View Product
{ event: 'productView',
  product: { id, name, category, price, currency, inventory },
  page: { type:'productDetail', url } }

// Add to Cart / Learn More
{ event: 'ctaClick',
  product: { id, name, category, price, currency, inventory },
  cta: { label }, channel }

// Simulate Conversion
{ event: 'conversion',
  product: { id, name, category, price, currency },
  order: { id, value, currency, items:[{ id, quantity, price }] } }
```

---

## 1. Web SDK extension
Extensions → **Adobe Experience Platform Web SDK** → Configure:
- **Datastream**: select your sandbox19 datastream for the **Production** environment
  (set Dev/Staging too if you use them).
- Leave Edge domain default. Save.

> The datastream must point at an AEP dataset whose schema has the **Commerce** and
> **productListItems** field groups (standard XDM ExperienceEvent). Adjust the paths
> below if your schema differs.

## 2. Data Elements  (type = "Adobe Client Data Layer → Computed State", give the Path)

| Data Element name        | Path              |
|--------------------------|-------------------|
| `DL - product.id`        | `product.id`      |
| `DL - product.name`      | `product.name`    |
| `DL - product.category`  | `product.category`|
| `DL - product.price`     | `product.price`   |
| `DL - product.currency`  | `product.currency`|
| `DL - cta.label`         | `cta.label`       |
| `DL - order.id`          | `order.id`        |
| `DL - order.value`       | `order.value`     |
| `DL - order.currency`    | `order.currency`  |

Then create **XDM Object** data elements (type = "Variable / XDM Object", bound to your schema):

**`XDM - productView`**
- `eventType` = `commerce.productViews`
- `commerce.productViews.value` = `1`
- `productListItems[0].SKU` = `%DL - product.id%`
- `productListItems[0].name` = `%DL - product.name%`
- `productListItems[0].priceTotal` = `%DL - product.price%`

**`XDM - ctaClick`**
- `eventType` = `web.webinteraction.linkClicks`
- `web.webInteraction.name` = `%DL - cta.label%`
- `web.webInteraction.type` = `other`
- `web.webInteraction.linkClicks.value` = `1`
- `productListItems[0].SKU` = `%DL - product.id%`  *(optional)*

**`XDM - conversion`**
- `eventType` = `commerce.purchases`
- `commerce.purchases.value` = `1`
- `commerce.order.priceTotal` = `%DL - order.value%`
- `commerce.order.currencyCode` = `%DL - order.currency%`
- `commerce.order.purchaseID` = `%DL - order.id%`
- `productListItems[0].SKU` = `%DL - product.id%`

## 3. Rules (one per event)

| Rule name           | Event (Adobe Client Data Layer) | Action (AEP Web SDK → Send Event) |
|---------------------|---------------------------------|-----------------------------------|
| `ACDL - productView`| Event Type = `productView`      | XDM data = `%XDM - productView%`  |
| `ACDL - ctaClick`   | Event Type = `ctaClick`         | XDM data = `%XDM - ctaClick%`     |
| `ACDL - conversion` | Event Type = `conversion`       | XDM data = `%XDM - conversion%`   |

For each rule: **Event** → Extension "Adobe Client Data Layer", Event Type = the event name above.
**Action** → Extension "Adobe Experience Platform Web SDK", Action Type "Send Event", set **XDM** to the matching data element.

## 4. Build & publish
Publishing Flow → add the 3 rules + extension changes to a library → **build & publish to Production**
(the GitHub page loads the Production library).

## 5. Validate
Reload https://shravanbac.github.io/aep-training/ → click **View Product**.
- **Omnibug / AEP Debugger**: a new **"AEP Web SDK – Event"** row hits `edge.adobedc.net/ee/v2/interact`.
- In AEP: check the dataset's **Monitoring / Preview** for incoming `commerce.productViews` events.
