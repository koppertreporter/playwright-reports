# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: planner_2.spec.ts >> Planner - Week Navigation >> TC:13407 - [Order Note] Check user can add order note
- Location: playwright/specs/planner_2.spec.ts:1928:7

# Error details

```
TimeoutError: locator.waitFor: Timeout 5000ms exceeded.
Call log:
  - waiting for locator('[data-testid="orderable-cell:Halyosan/single bag of 2 traps:2026-12-21"] input').first()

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
          - text: Playwright DudeMgUlWCK
    - generic [ref=e21]:
      - generic [ref=e22]:
        - heading "Hi, Playwright DudeMgUlWCK!" [level=1] [ref=e23]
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
  2460 |     await page.waitForLoadState('networkidle', { timeout: 10000 }).catch(() => {});
  2461 |     await page.waitForLoadState('domcontentloaded').catch(() => {});
  2462 | 
  2463 |     const inputAfter = await this.getPlannerQtyInputByTestId(page, testId);
  2464 |     await expect(inputAfter).toBeVisible({ timeout: 30000 });
  2465 |     await expect(inputAfter).toBeEditable({ timeout: 10000 });
  2466 | 
  2467 |     const finalValue = await inputAfter.inputValue();
  2468 | 
  2469 |     return { input: inputAfter, testId, orderedValue: finalValue || qtyToSet };
  2470 |   },
  2471 | 
  2472 |   // Sets a quantity in any editable planner cell and clicks the Order button WITHOUT confirming or handling the
  2473 |   // mandatory-reference modal. Use when the test needs to assert what happens on ordering (e.g. Required blocks empty).
  2474 |   async beginOrderWithAnyQty(page: Page, preferredQty: string = '5'): Promise<boolean> {
  2475 |     const allInputs = page.locator('input[data-testid^="orderable-cell:"]');
  2476 |     const inputCount = await allInputs.count();
  2477 | 
  2478 |     let testId = '';
  2479 |     for (let i = 0; i < inputCount; i++) {
  2480 |       const input = allInputs.nth(i);
  2481 |       if ((await input.getAttribute('readonly')) !== null) continue;
  2482 |       if (!(await input.isEditable().catch(() => false))) continue;
  2483 |       const candidate = (await input.getAttribute('data-testid')) || '';
  2484 |       if (!candidate || !(await this.isOnlyCellWithTestId(page, candidate))) continue;
  2485 |       testId = candidate;
  2486 |       break;
  2487 |     }
  2488 |     if (!testId) return false;
  2489 | 
  2490 |     const input = page.locator(`input[data-testid="${testId}"]`);
  2491 |     await input.scrollIntoViewIfNeeded();
  2492 |     await expect(input).toBeEditable({ timeout: 10000 });
  2493 | 
  2494 |     const current = ((await input.inputValue().catch(() => '')) || '').trim();
  2495 |     let qtyToSet = String(preferredQty);
  2496 |     if (current === qtyToSet) {
  2497 |       const n = parseInt(qtyToSet, 10);
  2498 |       qtyToSet = Number.isFinite(n) ? String(n + 1) : `${qtyToSet}1`;
  2499 |     }
  2500 | 
  2501 |     await this.setPlannerQtyAndCommit(page, input, qtyToSet);
  2502 |     await this.expectOrderAndDiscardButtonsVisible(page);
  2503 |     await this.clickOrderButton(page);
  2504 |     return true;
  2505 |   },
  2506 | 
  2507 |   async getPlannerQtyInputByTestId(page: Page, testId: string) {
  2508 |     const direct = page.locator(`input[data-testid="${testId}"]`).first();
  2509 |     await direct.waitFor({ state: 'attached', timeout: 5000 }).catch(async () => {
  2510 |       const nested = page.locator(`[data-testid="${testId}"] input`).first();
> 2511 |       await nested.waitFor({ state: 'attached', timeout: 5000 });
       |                    ^ TimeoutError: locator.waitFor: Timeout 5000ms exceeded.
  2512 |       return nested;
  2513 |     });
  2514 | 
  2515 |     if ((await direct.count()) > 0) {
  2516 |       await direct.waitFor({ state: 'visible', timeout: 10000 });
  2517 |       return direct;
  2518 |     }
  2519 |     const nested = page.locator(`[data-testid="${testId}"] input`).first();
  2520 |     await nested.waitFor({ state: 'visible', timeout: 10000 });
  2521 |     return nested;
  2522 |   },
  2523 | 
  2524 |   async checkCellState(
  2525 |     page: Page,
  2526 |     productId: string,
  2527 |     dateStr: string,
  2528 |     expectedState: 'enabled' | 'disabled' | 'not-exists',
  2529 |   ) {
  2530 |     const testId = `orderable-cell:${productId}:${dateStr}`;
  2531 |     const cell = page.locator(`[data-testid="${testId}"]`).first();
  2532 | 
  2533 |     const cellExists = await cell.count();
  2534 | 
  2535 |     if (cellExists === 0) {
  2536 |       expect(expectedState, `Cell ${testId} does not exist`).toBe('not-exists');
  2537 |       return { exists: false, disabled: true };
  2538 |     }
  2539 | 
  2540 |     if (expectedState === 'not-exists') {
  2541 |       throw new Error(`Expected cell ${testId} to not exist, but it does`);
  2542 |     }
  2543 | 
  2544 |     const input = await this.getPlannerQtyInputByTestId(page, testId).catch(() => null);
  2545 | 
  2546 |     if (!input) {
  2547 |       expect(expectedState, `Cell ${testId} has no input (read-only)`).toBe('disabled');
  2548 |       return { exists: true, disabled: true };
  2549 |     }
  2550 | 
  2551 |     const isReadonly = await input.getAttribute('readonly');
  2552 |     const isDisabled = await input.isDisabled();
  2553 |     const actuallyDisabled = isReadonly !== null || isDisabled;
  2554 | 
  2555 |     if (expectedState === 'disabled') {
  2556 |       expect(actuallyDisabled, `Cell ${testId} should be disabled`).toBeTruthy();
  2557 |     } else {
  2558 |       expect(actuallyDisabled, `Cell ${testId} should be enabled`).toBeFalsy();
  2559 |     }
  2560 | 
  2561 |     return { exists: true, disabled: actuallyDisabled };
  2562 |   },
  2563 | 
  2564 |   async getCellBackgroundColor(page: Page, testId: string): Promise<string> {
  2565 |     const cell = page.locator(`[data-testid="${testId}"]`).first();
  2566 |     await expect(cell).toBeVisible({ timeout: 10000 });
  2567 | 
  2568 |     const bgColor = await cell.evaluate((el) => {
  2569 |       return window.getComputedStyle(el).backgroundColor;
  2570 |     });
  2571 | 
  2572 |     return bgColor;
  2573 |   },
  2574 | 
  2575 |   async getCurrentWeekRange(page: Page): Promise<{ start: string; end: string }> {
  2576 |     const planner = plannerSelectors(page);
  2577 | 
  2578 |     await expect(planner.startWeekPickerInput).toBeVisible({ timeout: 15000 });
  2579 |     await expect(planner.endWeekPickerInput).toBeVisible({ timeout: 15000 });
  2580 | 
  2581 |     const startValue = await planner.startWeekPickerInput.inputValue();
  2582 |     const endValue = await planner.endWeekPickerInput.inputValue();
  2583 | 
  2584 |     return { start: startValue, end: endValue };
  2585 |   },
  2586 | 
  2587 |   async parseWeekValue(weekString: string): Promise<{ week: number; year: number }> {
  2588 |     const match = weekString.match(/week (\d+) - (\d{4})/i);
  2589 |     if (!match) {
  2590 |       throw new Error(`Could not parse week string: ${weekString}`);
  2591 |     }
  2592 |     return { week: parseInt(match[1], 10), year: parseInt(match[2], 10) };
  2593 |   },
  2594 | 
  2595 |   async calculateWeekDifference(
  2596 |     start: { week: number; year: number },
  2597 |     end: { week: number; year: number },
  2598 |   ): Promise<number> {
  2599 |     // The picker shows ISO weeks, and an ISO year has 52 or 53 of them (2026 has 53): week 43-2026 to
  2600 |     // week 1-2027 is 12 weeks, not 11. December 28th always falls in the last ISO week of its year.
  2601 |     let weeks = end.week - start.week + 1;
  2602 |     for (let year = start.year; year < end.year; year++) {
  2603 |       weeks += isoWeekOf(new Date(year, 11, 28)).week;
  2604 |     }
  2605 |     return weeks;
  2606 |   },
  2607 | 
  2608 |   // The planner keys its column headers on DD-MM, so an ISO date coming back from the order API has to be
  2609 |   // converted before it can be matched against the grid.
  2610 |   toPlannerDateKey(isoDate: string): string {
  2611 |     const match = isoDate.match(/^(\d{4})-(\d{2})-(\d{2})/);
```