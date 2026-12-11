# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: orders.spec.ts >> Orders >> TC:17664 - [Cancellation] zero cannot be entered during order editing when adding a new product
- Location: playwright/specs/orders.spec.ts:1159:7

# Error details

```
Error: expect(locator).toBeHidden() failed

Locator:  getByText('Addit/2,5l/NL').first().locator('xpath=ancestor::*[.//input[@inputmode="numeric" or @type="number" or (@type="text" and @inputmode="numeric")] and .//*[@aria-label="delete"]][1]')
Expected: hidden
Received: visible
Timeout:  10000ms

Call log:
  - Expect "toBeHidden" with timeout 10000ms
  - waiting for getByText('Addit/2,5l/NL').first().locator('xpath=ancestor::*[.//input[@inputmode="numeric" or @type="number" or (@type="text" and @inputmode="numeric")] and .//*[@aria-label="delete"]][1]')
    24 × locator resolved to <div class="sc-kMribo ffLAG">…</div>
       - unexpected value "visible"

```

```yaml
- text: Addit/2,5l/NL
- textbox: "5"
- img "delete"
```

# Test source

```ts
  1   | import { expect, Page } from '@playwright/test';
  2   | import { ordersSelectors } from '../../selectors/orders.selectors';
  3   | import {
  4   |   getProductRowByName,
  5   |   getQtyInputInRow,
  6   |   getShortProductName,
  7   |   isElementVisible,
  8   |   escapeRegExp,
  9   |   getProductImageUrlFromApiItem,
  10  |   getProductNameFromApiItem,
  11  |   extractProductNameFromRowText,
  12  | } from '../../helpers/orders.helpers';
  13  | 
  14  | export const ordersProducts = {
  15  |   async deleteProductsFromOrderKeepingMin(
  16  |     ordersSel: ReturnType<typeof ordersSelectors>,
  17  |     page: Page,
  18  |     minProductsToKeep = 1,
  19  |   ) {
  20  |     minProductsToKeep = Math.max(0, minProductsToKeep);
  21  |     const deleteIcons = page.locator('span[aria-label="delete"]');
  22  | 
  23  |     while (true) {
  24  |       const before = await deleteIcons.count();
  25  | 
  26  |       if (before <= minProductsToKeep) break;
  27  | 
  28  |       await deleteIcons.nth(before - 1).click();
  29  | 
  30  |       await expect(ordersSel.deleteOrderLineModal).toBeVisible({ timeout: 10000 });
  31  |       await ordersSel.deleteOrderLineConfirmButton.click();
  32  |       await expect(ordersSel.deleteOrderLineModal).toBeHidden({ timeout: 10000 });
  33  | 
  34  |       await expect.poll(async () => await deleteIcons.count(), { timeout: 10000 }).toBeLessThan(before);
  35  |     }
  36  |   },
  37  | 
  38  |   async deleteProductLineByName(ordersSel: ReturnType<typeof ordersSelectors>, page: Page, productName: string) {
  39  |     const row = getProductRowByName(ordersSel, page, productName);
  40  |     await expect(row).toBeVisible({ timeout: 10000 });
  41  | 
  42  |     await row.locator('[aria-label="delete"]').click();
  43  |     await expect(ordersSel.deleteOrderLineModal).toBeVisible({ timeout: 10000 });
  44  |     await ordersSel.deleteOrderLineConfirmButton.click();
  45  |     await expect(ordersSel.deleteOrderLineModal).toBeHidden({ timeout: 10000 });
  46  | 
> 47  |     await expect(row).toBeHidden({ timeout: 10000 });
      |                       ^ Error: expect(locator).toBeHidden() failed
  48  |   },
  49  | 
  50  |   async setQtyInExistingProductRowByName(
  51  |     ordersSel: ReturnType<typeof ordersSelectors>,
  52  |     page: Page,
  53  |     productName: string,
  54  |     qty: string,
  55  |   ) {
  56  |     const row = getProductRowByName(ordersSel, page, productName);
  57  |     await expect(row).toBeVisible({ timeout: 10000 });
  58  | 
  59  |     const qtyInput = getQtyInputInRow(row);
  60  |     await expect(qtyInput).toBeVisible();
  61  | 
  62  |     await qtyInput.fill(qty);
  63  |     await qtyInput.blur();
  64  |   },
  65  | 
  66  |   async clearQtyInExistingProductRowByName(
  67  |     ordersSel: ReturnType<typeof ordersSelectors>,
  68  |     page: Page,
  69  |     productName: string,
  70  |   ) {
  71  |     await ordersProducts.setQtyInExistingProductRowByName(ordersSel, page, productName, '');
  72  |   },
  73  | 
  74  |   async captureQuantityByProductName(
  75  |     ordersSel: ReturnType<typeof ordersSelectors>,
  76  |     page: Page,
  77  |     productName: string,
  78  |   ): Promise<string> {
  79  |     const row = getProductRowByName(ordersSel, page, productName);
  80  |     await expect(row).toBeVisible({ timeout: 10000 });
  81  | 
  82  |     const qtyInput = getQtyInputInRow(row);
  83  |     await expect(qtyInput).toBeVisible();
  84  | 
  85  |     return await qtyInput.inputValue();
  86  |   },
  87  | 
  88  |   async changeQuantityByProductName(
  89  |     ordersSel: ReturnType<typeof ordersSelectors>,
  90  |     page: Page,
  91  |     productName: string,
  92  |     originalQty: string,
  93  |   ) {
  94  |     const row = getProductRowByName(ordersSel, page, productName);
  95  |     await expect(row).toBeVisible({ timeout: 10000 });
  96  | 
  97  |     const qtyInput = getQtyInputInRow(row);
  98  |     await expect(qtyInput).toBeVisible();
  99  | 
  100 |     const newQty = String(Math.floor(Math.random() * 20) + 1);
  101 | 
  102 |     await qtyInput.fill(newQty);
  103 |     await qtyInput.blur();
  104 |   },
  105 | 
  106 |   async fillQtyInProductRowByName(
  107 |     ordersSel: ReturnType<typeof ordersSelectors>,
  108 |     page: Page,
  109 |     productName: string,
  110 |     qty: string,
  111 |     previousQtyInputsCount: number,
  112 |   ) {
  113 |     await page.waitForTimeout(500);
  114 |     await expect
  115 |       .poll(async () => await ordersSel.productQtyInputs.count(), { timeout: 10000 })
  116 |       .toBeGreaterThan(previousQtyInputsCount);
  117 | 
  118 |     const row = getProductRowByName(ordersSel, page, productName);
  119 |     await expect(row).toBeVisible({ timeout: 10000 });
  120 | 
  121 |     const qtyInput = getQtyInputInRow(row);
  122 |     await expect(qtyInput).toBeVisible();
  123 | 
  124 |     await qtyInput.fill(qty);
  125 |     await qtyInput.blur();
  126 |   },
  127 | 
  128 |   async addFirstProductFromModalAndReturnMeta(
  129 |     ordersSel: ReturnType<typeof ordersSelectors>,
  130 |     page: Page,
  131 |   ): Promise<{ value: string; labelText: string }> {
  132 |     await ordersSel.addProductButton.click();
  133 |     await expect(ordersSel.productModal).toBeVisible();
  134 | 
  135 |     const firstLabel = ordersSel.productModalFirstProductLabel;
  136 |     await expect(firstLabel).toBeVisible();
  137 | 
  138 |     const checkbox = ordersSel.productModalCheckboxInputInLabel(firstLabel);
  139 |     const value = (await checkbox.getAttribute('value')) || '';
  140 |     const labelText = (await firstLabel.textContent())?.trim() || '';
  141 | 
  142 |     expect(value, 'Expected checkbox value to exist').toBeTruthy();
  143 |     expect(labelText, 'Expected product label text to exist').toBeTruthy();
  144 | 
  145 |     await firstLabel.click();
  146 |     await ordersSel.productAddButton.click();
  147 |     await ordersSel.productModal.waitFor({ state: 'hidden', timeout: 5000 });
```