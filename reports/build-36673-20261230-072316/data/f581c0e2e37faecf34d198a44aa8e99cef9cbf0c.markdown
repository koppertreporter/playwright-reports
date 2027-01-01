# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: orders.spec.ts >> Orders >> TC:17840 - [Order Status & amount] verify status and amount in Order details
- Location: playwright/specs/orders.spec.ts:1233:7

# Error details

```
Error: Expected amount to be N/A when zero/missing. Got "€ 0,00"

expect(received).toBeTruthy()

Received: false
```

```
Error: Expected amount to be N/A when zero/missing. Got "€ 0,00"

expect(received).toBeTruthy()

Received: false
```

```
Error: Expected amount to be N/A when zero/missing. Got "€ 0,00"

expect(received).toBeTruthy()

Received: false
```

# Page snapshot

```yaml
- generic [active] [ref=e1]:
  - generic [ref=e3]:
    - generic [ref=e4]: You're on DEVELOPMENT OR STAGE
    - generic [ref=e6]:
      - img [ref=e7] [cursor=pointer]
      - generic [ref=e14]:
        - generic [ref=e15]: 4Innovations Horti B.V.
        - generic [ref=e16] [cursor=pointer]:
          - img "user" [ref=e17]:
            - img [ref=e18]
          - text: Playwright DudeuygbjQq
    - generic [ref=e21]:
      - generic [ref=e22]:
        - heading "Hi, Playwright DudeuygbjQq!" [level=1] [ref=e23]
        - strong [ref=e25]: Welcome to Koppert One
        - generic [ref=e26]:
          - heading "Need help ?" [level=5] [ref=e27]
          - separator [ref=e28]
          - generic [ref=e29]:
            - img [ref=e31]
            - generic [ref=e32]:
              - heading "Koppert One support" [level=5] [ref=e33]
              - link "mail support@koppert.one" [ref=e35] [cursor=pointer]:
                - /url: mailto:support@koppert.one
                - img "mail" [ref=e36]:
                  - img [ref=e37]
                - text: support@koppert.one
                - img [ref=e39]
              - link "phone +31 1 051 405 17" [ref=e43] [cursor=pointer]:
                - /url: tel:+31105140517
                - img "phone" [ref=e44]:
                  - img [ref=e45]
                - text: +31 1 051 405 17
                - img [ref=e47]
      - generic [ref=e51]:
        - generic [ref=e52] [cursor=pointer]:
          - img [ref=e54]
          - generic [ref=e57]: Order
          - generic [ref=e59]: View, place and manage orders
          - img [ref=e61]
        - generic [ref=e63] [cursor=pointer]:
          - img [ref=e65]
          - generic [ref=e69]: Knowledge
          - generic [ref=e71]: Explore chemical compatibility with Koppert's natural enemies and bumblebees
          - img [ref=e73]
        - generic [ref=e75] [cursor=pointer]:
          - img [ref=e77]
          - generic [ref=e79]: Scout
          - generic [ref=e81]: Discover trends in pest development and beneficial insect counts to know when to act
          - img [ref=e83]
        - generic [ref=e85] [cursor=pointer]:
          - img [ref=e87]
          - generic [ref=e89]: Organization
          - generic [ref=e91]: Manage team members and their access to locations
          - img [ref=e93]
  - button "Feedback" [ref=e95] [cursor=pointer]:
    - generic [ref=e97]: Feedback
```

# Test source

```ts
  374 |     await expect(ordersSel.orderRows.first()).toBeVisible({ timeout: 20000 });
  375 | 
  376 |     const rows = await ordersSel.orderRows.all();
  377 |     expect(rows.length).toBeGreaterThan(0);
  378 | 
  379 |     // Rows still on a temporary #NSO- id carry no F&O order number and no "View details" action -
  380 |     // see firstProcessedOrderRow. Scanning them asserts columns the app deliberately leaves empty.
  381 |     const scan: Locator[] = [];
  382 |     for (const row of rows) {
  383 |       if (scan.length >= scanMaxRows) break;
  384 |       if (!/#NSO-/.test((await row.textContent()) || '')) scan.push(row);
  385 |     }
  386 |     expect(scan.length, 'Expected at least one F&O-processed order in the list').toBeGreaterThan(0);
  387 | 
  388 |     for (const row of scan) {
  389 |       await expect(ordersSel.deliveryDateCell(row)).toBeVisible();
  390 |       await expect(ordersSel.orderNrCell(row)).toBeVisible();
  391 |       await expect(ordersSel.locationCell(row)).toBeVisible();
  392 |       await expect(ordersSel.viewDetailsButtonInRow(row)).toBeVisible();
  393 | 
  394 |       const orderNr = ((await ordersSel.orderNrCell(row).textContent()) || '').trim();
  395 | 
  396 |       const dateText = ((await ordersSel.deliveryDateCell(row).textContent()) || '').trim();
  397 |       expect(dateText, `Shipping date missing on ${orderNr}`).toMatch(/^\d+\s+\w+\s+\d{4}$|^\d{1,2}\/\d{1,2}\/\d{4}$/);
  398 | 
  399 |       const locationText = ((await ordersSel.locationCell(row).textContent()) || '').trim();
  400 |       expect(locationText, `Location missing on ${orderNr}`).toBeTruthy();
  401 | 
  402 |       const refText = ((await ordersSel.referenceCell(row).textContent()) || '').trim();
  403 |       expect(
  404 |         isDashPlaceholder(refText) || refText.length > 0,
  405 |         `Order reference on ${orderNr} must be a value or the "-" placeholder. Got "${refText}"`,
  406 |       ).toBe(true);
  407 | 
  408 |       const amountText = ((await ordersSel.amountCell(row).textContent()) || '').trim();
  409 |       // Since bug 25882 (portal PR 4819) the list leaves the amount of a cancelled order empty.
  410 |       const isCancelled = /^Cancelled$/i.test(((await ordersSel.statusCell(row).textContent()) || '').trim());
  411 |       if (isCancelled) {
  412 |         expect(amountText, `Amount on cancelled ${orderNr} must be hidden`).toBe('');
  413 |       } else {
  414 |         expect(amountText, `Amount missing on ${orderNr}`).toBeTruthy();
  415 |         if (looksLikeZeroAmount(amountText)) {
  416 |           expect(
  417 |             looksLikeNA(amountText),
  418 |             `Amount on ${orderNr} is zero but is not shown as N/A ("${amountText}")`,
  419 |           ).toBe(true);
  420 |         } else {
  421 |           expect(
  422 |             looksLikeNA(amountText) || /\d/.test(amountText),
  423 |             `Amount on ${orderNr} must be N/A or a numeric value. Got "${amountText}"`,
  424 |           ).toBe(true);
  425 |         }
  426 |       }
  427 | 
  428 |       const statusText = ((await ordersSel.statusCell(row).textContent()) || '').trim();
  429 |       expect(statusText, `Unexpected status "${statusText}" on ${orderNr}`).toMatch(
  430 |         /^(Open|Delivered|Invoiced|Cancelled|Released|Draft|N\/A)$/i,
  431 |       );
  432 | 
  433 |       if (locationText.length > 30) {
  434 |         await ordersVerification.expectTruncatedCellExposesFullText(ordersSel, page, ordersSel.locationCell(row));
  435 |       }
  436 |     }
  437 |   },
  438 | 
  439 |   async verifyStatusAndAmountForFirstNOrders(
  440 |     ordersSel: ReturnType<typeof ordersSelectors>,
  441 |     page: Page,
  442 |     opts?: { maxToCheck?: number },
  443 |   ) {
  444 |     const maxToCheck = opts?.maxToCheck ?? 3;
  445 | 
  446 |     // Rows still on a temporary #NSO- id render no "View details" action, so walking the list by
  447 |     // position just waits out the click timeout - see firstProcessedOrderRow. Take the first
  448 |     // maxToCheck orders F&O has processed instead.
  449 |     const allRows = await ordersSel.orderRows.all();
  450 |     const rows: Locator[] = [];
  451 |     for (const row of allRows) {
  452 |       if (rows.length >= maxToCheck) break;
  453 |       if (!/#NSO-/.test((await row.textContent()) || '')) rows.push(row);
  454 |     }
  455 |     expect(rows.length, 'Expected at least one F&O-processed order in the list').toBeGreaterThan(0);
  456 | 
  457 |     for (let i = 0; i < rows.length; i++) {
  458 |       const row = rows[i];
  459 | 
  460 |       await ordersSel.viewDetailsButtonInRow(row).click();
  461 |       await expect(ordersSel.orderDetailsPageTitle).toBeVisible({ timeout: 20000 });
  462 | 
  463 |       await expect(ordersSel.statusValue).toBeVisible({ timeout: 20000 });
  464 |       const statusText = ((await ordersSel.statusValue.textContent()) || '').trim();
  465 |       expect(statusText).toBeTruthy();
  466 | 
  467 |       await expect(ordersSel.amountValue).toBeVisible({ timeout: 20000 });
  468 |       const amountText = ((await ordersSel.amountValue.textContent()) || '').trim();
  469 |       expect(amountText).toBeTruthy();
  470 | 
  471 |       if (looksLikeZeroAmount(amountText)) {
  472 |         expect
  473 |           .soft(looksLikeNA(amountText), `Expected amount to be N/A when zero/missing. Got "${amountText}"`)
> 474 |           .toBeTruthy();
      |            ^ Error: Expected amount to be N/A when zero/missing. Got "€ 0,00"
  475 |       }
  476 | 
  477 |       if (i < rows.length - 1) {
  478 |         await ordersSel.backArrow.click();
  479 |         await expect(ordersSel.pageTitle).toBeVisible({ timeout: 20000 });
  480 |       }
  481 |     }
  482 |   },
  483 | };
  484 | 
```