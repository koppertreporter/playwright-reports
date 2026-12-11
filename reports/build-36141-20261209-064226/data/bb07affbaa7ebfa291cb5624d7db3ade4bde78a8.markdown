# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: planner_2.spec.ts >> Planner - Week Navigation >> TC:16757 - [Order confirmation] Check 'Order confirmation' modal after order deleting
- Location: playwright/specs/planner_2.spec.ts:675:7

# Error details

```
Error: Planner qty input should be visible

expect(locator).toBeVisible() failed

Locator: locator('[data-testid="orderable-cell:Halyosan/single bag of 2 traps:2026-12-24"]')
Expected: visible
Error: strict mode violation: locator('[data-testid="orderable-cell:Halyosan/single bag of 2 traps:2026-12-24"]') resolved to 2 elements:
    1) <input type="text" value="333" inputmode="numeric" class="sc-ePDLzJ hXDelN" data-testid="orderable-cell:Halyosan/single bag of 2 traps:2026-12-24"/> aka getByTestId('orderable-cell:Halyosan/single bag of 2 traps:2026-12-24').first()
    2) <input value="" type="text" inputmode="numeric" class="sc-ePDLzJ hXDelN" data-testid="orderable-cell:Halyosan/single bag of 2 traps:2026-12-24"/> aka getByTestId('orderable-cell:Halyosan/single bag of 2 traps:2026-12-24').nth(1)

Call log:
  - Planner qty input should be visible with timeout 30000ms
  - waiting for locator('[data-testid="orderable-cell:Halyosan/single bag of 2 traps:2026-12-24"]')

```

# Page snapshot

```yaml
- generic [active] [ref=e1]:
  - generic [ref=e3]:
    - generic [ref=e4]: You're on DEVELOPMENT OR STAGE
    - generic [ref=e6]:
      - img [ref=e7] [cursor=pointer]
      - generic [ref=e14]:
        - generic [ref=e15]: Plkw P. van Geest Maasland B.V.
        - generic [ref=e16] [cursor=pointer]:
          - img "user" [ref=e17]:
            - img [ref=e18]
          - text: Playwright DudetsjgDJc
    - generic [ref=e21]:
      - generic [ref=e22]:
        - heading "Hi, Playwright DudetsjgDJc!" [level=1] [ref=e23]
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
  2259 |       const openBtn = row.getByRole('button', { name: /^Open$/i }).first();
  2260 | 
  2261 |       if (!(await openBtn.isVisible({ timeout: 5000 }).catch(() => false))) {
  2262 |         lastReason = `no Open action for order ${normalized} in the popover`;
  2263 |         continue;
  2264 |       }
  2265 | 
  2266 |       const navigated = page.waitForURL(ORDER_URL, { timeout: 15000 }).then(
  2267 |         () => true,
  2268 |         () => false,
  2269 |       );
  2270 |       await openBtn.click({ force: true, noWaitAfter: true }).catch(() => {});
  2271 |       if (await navigated) return;
  2272 | 
  2273 |       lastReason = 'clicking Open did not navigate to the order details page';
  2274 |       await page.keyboard.press('Escape').catch(() => {});
  2275 |     }
  2276 | 
  2277 |     throw new Error(`Could not open order ${normalized} from the ${dateKey} popover: ${lastReason}`);
  2278 |   },
  2279 | 
  2280 |   async openOrderDetailsPageFromDatePopover(page: Page, dateKey: string) {
  2281 |     const planner = plannerSelectors(page);
  2282 | 
  2283 |     const headerBlock = page.locator(`div:has([data-testid="date-header:${dateKey}"])`).first();
  2284 |     await expect(headerBlock, `date header block not found for ${dateKey}`).toBeVisible({ timeout: 30000 });
  2285 | 
  2286 |     const cubeIcon = headerBlock.locator('div:has(> svg[viewBox="0 0 48 48"])').first();
  2287 |     await expect(cubeIcon, 'cube icon not found').toBeVisible({ timeout: 30000 });
  2288 |     await cubeIcon.click({ force: true });
  2289 | 
  2290 |     const popover = page
  2291 |       .locator(
  2292 |         '.ant-popover:visible .ant-popover-inner, .ant-tooltip:visible .ant-tooltip-inner, .ant-popover-inner, .ant-tooltip-inner',
  2293 |       )
  2294 |       .filter({ has: page.locator('button.ant-btn-sm, button').filter({ hasText: /^Open$/i }) })
  2295 |       .first();
  2296 | 
  2297 |     await expect(popover, 'popover with Open buttons did not appear').toBeVisible({ timeout: 30000 });
  2298 | 
  2299 |     const openBtn = popover
  2300 |       .locator('button')
  2301 |       .filter({ hasText: /^Open$/i })
  2302 |       .first();
  2303 |     await expect(openBtn, 'Open button not found in popover').toBeVisible({ timeout: 15000 });
  2304 |     await openBtn.click({ force: true });
  2305 | 
  2306 |     const detailsUrlRe = /\/apps\/order\/(order-list|orders)\/[A-Z0-9]+-SO\d+/i;
  2307 | 
  2308 |     const orderDetailsModal = page
  2309 |       .locator('.ant-modal:visible .ant-modal-content')
  2310 |       .filter({ hasText: /Order details/i })
  2311 |       .first();
  2312 | 
  2313 |     const navigated = (await page.url().match(detailsUrlRe)) ? true : false;
  2314 | 
  2315 |     if (!navigated) {
  2316 |       const got = await Promise.race([
  2317 |         page
  2318 |           .waitForURL(detailsUrlRe, { timeout: 15000 })
  2319 |           .then(() => 'url' as const)
  2320 |           .catch(() => null),
  2321 |         orderDetailsModal
  2322 |           .waitFor({ state: 'visible', timeout: 15000 })
  2323 |           .then(() => 'modal' as const)
  2324 |           .catch(() => null),
  2325 |       ]);
  2326 | 
  2327 |       if (got !== 'url') {
  2328 |         await expect(orderDetailsModal, 'Order details modal did not appear').toBeVisible({ timeout: 30000 });
  2329 | 
  2330 |         const viewDetails = orderDetailsModal
  2331 |           .locator('a')
  2332 |           .filter({ hasText: /View details/i })
  2333 |           .first();
  2334 | 
  2335 |         await expect(viewDetails, '"View details" link not found in Order details modal').toBeVisible({
  2336 |           timeout: 15000,
  2337 |         });
  2338 |         await viewDetails.click({ force: true });
  2339 | 
  2340 |         const unsaved = page
  2341 |           .locator('.ant-modal:visible .ant-modal-content')
  2342 |           .filter({ hasText: /Are you sure\?/i })
  2343 |           .first();
  2344 | 
  2345 |         if (await unsaved.isVisible().catch(() => false)) {
  2346 |           await unsaved
  2347 |             .locator('button')
  2348 |             .filter({ hasText: /^Discard$/i })
  2349 |             .first()
  2350 |             .click({ force: true });
  2351 |         }
  2352 | 
  2353 |         await page.waitForURL(detailsUrlRe, { timeout: 60000 });
  2354 |       }
  2355 |     }
  2356 |   },
  2357 | 
  2358 |   async setPlannerQtyAndCommit(page: Page, input: any, value: string) {
> 2359 |     await expect(input, 'Planner qty input should be visible').toBeVisible({ timeout: 30000 });
       |                                                                ^ Error: Planner qty input should be visible
  2360 |     await expect(input, 'Planner qty input should be editable').toBeEditable({ timeout: 30000 });
  2361 | 
  2362 |     await input.scrollIntoViewIfNeeded().catch(() => {});
  2363 |     await input.click({ force: true });
  2364 | 
  2365 |     await input.press('Control+A').catch(() => {});
  2366 |     await input.press('Meta+A').catch(() => {});
  2367 |     await input.press('Backspace').catch(() => {});
  2368 |     await input.fill('').catch(() => {});
  2369 | 
  2370 |     if (value !== '') {
  2371 |       await input.type(String(value), { delay: 20 }).catch(async () => {
  2372 |         await input.fill(String(value));
  2373 |       });
  2374 |     }
  2375 | 
  2376 |     await input.press('Enter').catch(() => {});
  2377 |     await input.press('Tab').catch(() => {});
  2378 | 
  2379 |     await page.waitForTimeout(150);
  2380 |   },
  2381 | 
  2382 |   // Drops every location's pending edit. Order and Discard are per-location, and both the click and the
  2383 |   // "buttons are gone again" check below work page-wide, so a draft left behind on another location -
  2384 |   // by an earlier test on the same shared enterprise, or by live-sync - makes this helper order the
  2385 |   // wrong location and then wait out the timeout on an Order button that was never ours.
  2386 |   async discardAllPendingPlannerChanges(page: Page) {
  2387 |     const discardButtons = page.getByRole('button', { name: /^Discard changes?$/i });
  2388 | 
  2389 |     for (let i = 0; i < 10; i++) {
  2390 |       const button = discardButtons.first();
  2391 |       if (!(await button.isVisible({ timeout: 1000 }).catch(() => false))) return;
  2392 |       await button.click({ force: true }).catch(() => {});
  2393 |       await page.waitForTimeout(500);
  2394 |       await this.dismissPostOrderModals(page);
  2395 |     }
  2396 |   },
  2397 | 
  2398 |   // A cell's test id is "orderable-cell:<product>:<date>" and names no location, while the planner shows one section
  2399 |   // per selected location - a product listed under two locations gives two cells with the same id. Callers find the
  2400 |   // cell again by its id (and the order's date header from it), so they must pick one whose id is unambiguous.
  2401 |   async isOnlyCellWithTestId(page: Page, testId: string): Promise<boolean> {
  2402 |     return (await page.locator(`input[data-testid="${testId}"]`).count()) === 1;
  2403 |   },
  2404 | 
  2405 |   async createOrderFromPlannerBySettingAnyQty(
  2406 |     page: Page,
  2407 |     preferredQty: string = '5',
  2408 |   ): Promise<{ input: any; testId: string; orderedValue: string }> {
  2409 |     await this.discardAllPendingPlannerChanges(page);
  2410 | 
  2411 |     const allInputs = page.locator('input[data-testid^="orderable-cell:"]');
  2412 |     const inputCount = await allInputs.count();
  2413 | 
  2414 |     let testId = '';
  2415 |     for (let i = 0; i < inputCount; i++) {
  2416 |       const input = allInputs.nth(i);
  2417 |       const isReadonly = await input.getAttribute('readonly');
  2418 |       if (isReadonly !== null) continue;
  2419 | 
  2420 |       const isEditable = await input.isEditable().catch(() => false);
  2421 |       if (!isEditable) continue;
  2422 | 
  2423 |       const candidate = (await input.getAttribute('data-testid')) || '';
  2424 |       if (!candidate || !(await this.isOnlyCellWithTestId(page, candidate))) continue;
  2425 |       testId = candidate;
  2426 |       break;
  2427 |     }
  2428 | 
  2429 |     expect(testId, 'Could not find an editable planner qty input to create an order').toBeTruthy();
  2430 | 
  2431 |     const input = page.locator(`input[data-testid="${testId}"]`);
  2432 |     await input.scrollIntoViewIfNeeded();
  2433 |     await expect(input).toBeVisible({ timeout: 30000 });
  2434 |     await expect(input).toBeEditable({ timeout: 10000 });
  2435 | 
  2436 |     const current = ((await input.inputValue().catch(() => '')) || '').trim();
  2437 |     // The cell may belong to a product with a minimum and a step ("Acadian LSC Conventional/bottle" on e2d37b13 is
  2438 |     // 180/180, nightly 36058): a quantity that breaks them turns the cell red and Order then sends nothing.
  2439 |     const productName = testId.replace(/^orderable-cell:/, '').replace(/:\d{4}-\d{2}-\d{2}$/, '');
  2440 |     const preferred = parseInt(preferredQty, 10) || 5;
  2441 |     let qtyToSet = await this.validQuantityFor(page, productName, preferred);
  2442 | 
  2443 |     if (current === qtyToSet) {
  2444 |       // Twice a valid quantity is valid too.
  2445 |       qtyToSet = await this.validQuantityFor(page, productName, Number(qtyToSet) * 2);
  2446 |     }
  2447 | 
  2448 |     await this.setPlannerQtyAndCommit(page, input, qtyToSet);
  2449 |     await expect(input).toHaveValue(qtyToSet, { timeout: 20000 });
  2450 | 
  2451 |     await this.expectOrderAndDiscardButtonsVisible(page);
  2452 | 
  2453 |     await this.clickOrderButton(page);
  2454 | 
  2455 |     await this.confirmOrderIfModalAppears(page);
  2456 |     await this.closeFirstOrderCongratulationsModalIfVisible(page);
  2457 | 
  2458 |     await this.expectOrderAndDiscardButtonsHidden(page);
  2459 | 
```