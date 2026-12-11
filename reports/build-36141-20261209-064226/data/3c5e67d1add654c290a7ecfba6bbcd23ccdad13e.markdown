# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: lagBuster.spec.ts >> Planner - Lag Buster >> TC:14338 - Check 'Your changes were discarded' modal after saving Order details + Ordering for the SAME location
- Location: playwright/specs/lagBuster.spec.ts:2218:7

# Error details

```
Error: Expected to find an empty editable cell for creating another order

expect(received).toBeTruthy()

Received: ""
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
          - text: Playwright DudeuqTIXqv
    - generic [ref=e21]:
      - generic [ref=e22]:
        - heading "Hi, Playwright DudeuqTIXqv!" [level=1] [ref=e23]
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
  2254 |       const productMatch = testId.match(/orderable-cell:([^:]+):/);
  2255 |       if (!productMatch) continue;
  2256 |       if (!productNameFromTestId) productNameFromTestId = productMatch[1];
  2257 |       if (testId.includes(productNameFromTestId)) {
  2258 |         orderCells.push(testId);
  2259 |         if (orderCells.length >= 2) break;
  2260 |       }
  2261 |     }
  2262 |     expect(orderCells.length, 'Expected to find at least 2 editable cells for Product 1').toBeGreaterThanOrEqual(2);
  2263 | 
  2264 |     const input1 = page.locator(`input[data-testid="${orderCells[0]}"]`);
  2265 |     await input1.scrollIntoViewIfNeeded();
  2266 |     const currentValue1 = (await input1.inputValue()).trim();
  2267 |     const newValue1 = currentValue1 === '3' ? '10' : '3';
  2268 |     await input1.click();
  2269 |     await input1.fill(newValue1);
  2270 |     await input1.press('Tab');
  2271 |     await page.waitForTimeout(1000);
  2272 | 
  2273 |     await confirmOrderOnClient1(page);
  2274 | 
  2275 |     const input2 = page.locator(`input[data-testid="${orderCells[1]}"]`);
  2276 |     await input2.scrollIntoViewIfNeeded();
  2277 |     const currentValue2 = (await input2.inputValue()).trim();
  2278 |     const newValue2 = currentValue2 === '5' ? '15' : '5';
  2279 |     await input2.click();
  2280 |     await input2.fill(newValue2);
  2281 |     await input2.press('Tab');
  2282 |     await page.waitForTimeout(1000);
  2283 | 
  2284 |     await confirmOrderOnClient1(page);
  2285 | 
  2286 |     const { context2, page2, planner2 } = await setupClient2(browser, user1, locationName);
  2287 | 
  2288 |     const dateMatch0 = orderCells[0].match(/orderable-cell:[^:]+:(\d{4})-(\d{2})-(\d{2})/);
  2289 |     expect(dateMatch0, 'Expected to extract date from cell 0 testid').toBeTruthy();
  2290 |     const orderDate0 = `${dateMatch0![3]}-${dateMatch0![2]}`;
  2291 | 
  2292 |     const dateMatch1 = orderCells[1].match(/orderable-cell:[^:]+:(\d{4})-(\d{2})-(\d{2})/);
  2293 |     expect(dateMatch1, 'Expected to extract date from cell 1 testid').toBeTruthy();
  2294 |     const orderDate1 = `${dateMatch1![3]}-${dateMatch1![2]}`;
  2295 | 
  2296 |     await openOrderDetailsModal(page2, planner2, orderDate0);
  2297 |     await openOrderDetailsModal(page, planner, orderDate0);
  2298 | 
  2299 |     const orderRefInput = planner.orderDetailsModalOrderReferenceInput;
  2300 |     await expect(orderRefInput).toBeVisible({ timeout: 10000 });
  2301 |     await expect(orderRefInput).toBeEditable({ timeout: 5000 });
  2302 | 
  2303 |     const testRef1 = `REF-${Date.now()}`;
  2304 |     await orderRefInput.scrollIntoViewIfNeeded();
  2305 |     await orderRefInput.click();
  2306 |     await orderRefInput.fill(testRef1);
  2307 |     await page.waitForTimeout(500);
  2308 | 
  2309 |     await expect(planner.orderDetailsModalSaveButton).toBeEnabled({ timeout: 10000 });
  2310 |     await planner.orderDetailsModalSaveButton.click();
  2311 |     await page.waitForTimeout(3000);
  2312 | 
  2313 |     const modalVisible1 = await planner2.changesDiscardedModal.isVisible({ timeout: 5000 }).catch(() => false);
  2314 |     expect(modalVisible1, 'Step 5: "Your changes were discarded" modal should NOT appear after saving').toBe(false);
  2315 | 
  2316 |     await expect(planner2.orderDetailsModal, 'Order details should still be opened for Client 2').toBeVisible({
  2317 |       timeout: 5000,
  2318 |     });
  2319 | 
  2320 |     const orderRefInputClient2 = planner2.orderDetailsModalOrderReferenceInput;
  2321 |     await expect(orderRefInputClient2, 'Order reference should change in real time for Client 2').toHaveValue(
  2322 |       testRef1,
  2323 |       {
  2324 |         timeout: 15000,
  2325 |       },
  2326 |     );
  2327 | 
  2328 |     if (await planner.orderDetailsModal.isVisible().catch(() => false)) {
  2329 |       await planner.orderDetailsModalCloseIcon.click();
  2330 |       await expect(planner.orderDetailsModal).not.toBeVisible({ timeout: 5000 });
  2331 |     }
  2332 |     if (await planner2.orderDetailsModal.isVisible().catch(() => false)) {
  2333 |       await planner2.orderDetailsModalCloseIcon.click();
  2334 |       await expect(planner2.orderDetailsModal).not.toBeVisible({ timeout: 5000 });
  2335 |     }
  2336 |     await page.waitForTimeout(2000);
  2337 | 
  2338 |     const allInputsAfter = planner.orderableInputs;
  2339 |     let newOrderTestId = '';
  2340 |     for (let i = 0; i < Math.min(await allInputsAfter.count(), 200); i++) {
  2341 |       const tempInput = allInputsAfter.nth(i);
  2342 |       const isEditable = await tempInput.isEditable().catch(() => false);
  2343 |       if (!isEditable) continue;
  2344 |       const isDisabled = await tempInput.isDisabled().catch(() => true);
  2345 |       if (isDisabled) continue;
  2346 |       const testId = (await tempInput.getAttribute('data-testid')) || '';
  2347 |       if (!testId || !testId.includes(productNameFromTestId)) continue;
  2348 |       if (orderCells.includes(testId)) continue;
  2349 |       const currentVal = (await tempInput.inputValue()).trim();
  2350 |       if (currentVal !== '') continue;
  2351 |       newOrderTestId = testId;
  2352 |       break;
  2353 |     }
> 2354 |     expect(newOrderTestId, 'Expected to find an empty editable cell for creating another order').toBeTruthy();
       |                                                                                                  ^ Error: Expected to find an empty editable cell for creating another order
  2355 | 
  2356 |     // Client 2 dirties the cell Client 1 orders next: since portal PR 4258 (v1.19.0) an update discards only the
  2357 |     // unsaved cells whose server value moved, so an edit in a cell Client 1 leaves alone is kept, with no modal.
  2358 |     await scrollPlannerToCells(page2, [newOrderTestId]);
  2359 |     const client2DirtyInput = page2.locator(`input[data-testid="${newOrderTestId}"]`);
  2360 |     await client2DirtyInput.scrollIntoViewIfNeeded();
  2361 |     await client2DirtyInput.click();
  2362 |     await client2DirtyInput.fill('999');
  2363 |     await page2.waitForTimeout(1000);
  2364 | 
  2365 |     const newOrderInput = page.locator(`input[data-testid="${newOrderTestId}"]`);
  2366 |     await newOrderInput.scrollIntoViewIfNeeded();
  2367 |     await newOrderInput.click();
  2368 |     await newOrderInput.fill('8');
  2369 |     await newOrderInput.press('Tab');
  2370 |     await page.waitForTimeout(1000);
  2371 | 
  2372 |     await plannerPage.clickOrderButton(page);
  2373 |     await page.waitForTimeout(1000);
  2374 |     await expect(planner.orderConfirmationModal).toBeVisible({ timeout: 10000 });
  2375 |     await planner.orderConfirmationModalConfirmButton.click();
  2376 |     await expect(planner.orderConfirmationModal).not.toBeVisible({ timeout: 10000 });
  2377 |     await page.waitForTimeout(3000);
  2378 |     await plannerPage.closeFirstOrderCongratulationsModalIfVisible(page);
  2379 |     await page.waitForTimeout(2000);
  2380 | 
  2381 |     await verifyDiscardedModal(page2, planner2, locationName);
  2382 | 
  2383 |     await openOrderDetailsModal(page2, planner2, orderDate1);
  2384 |     await openOrderDetailsModal(page, planner, orderDate1);
  2385 | 
  2386 |     const orderNoteTextarea = planner.orderDetailsModalOrderNotesTextarea;
  2387 |     await expect(orderNoteTextarea).toBeVisible({ timeout: 10000 });
  2388 |     await expect(orderNoteTextarea).toBeEditable({ timeout: 5000 });
  2389 | 
  2390 |     const testNote1 = `Note ${Date.now()}`;
  2391 |     await orderNoteTextarea.scrollIntoViewIfNeeded();
  2392 |     await orderNoteTextarea.click();
  2393 |     await orderNoteTextarea.fill(testNote1);
  2394 |     await page.waitForTimeout(500);
  2395 | 
  2396 |     await expect(planner.orderDetailsModalSaveButton).toBeEnabled({ timeout: 10000 });
  2397 |     await planner.orderDetailsModalSaveButton.click();
  2398 |     await page.waitForTimeout(3000);
  2399 | 
  2400 |     const modalVisible2 = await planner2.changesDiscardedModal.isVisible({ timeout: 5000 }).catch(() => false);
  2401 |     expect(modalVisible2, 'Step 7: "Your changes were discarded" modal should NOT appear after saving').toBe(false);
  2402 | 
  2403 |     await expect(planner2.orderDetailsModal, 'Order details should still be opened for Client 2').toBeVisible({
  2404 |       timeout: 5000,
  2405 |     });
  2406 | 
  2407 |     await expect(
  2408 |       planner2.orderDetailsModalOrderNotesTextarea,
  2409 |       'Order note should change in real time for Client 2',
  2410 |     ).toHaveValue(testNote1, { timeout: 15000 });
  2411 | 
  2412 |     if (await planner.orderDetailsModal.isVisible().catch(() => false)) {
  2413 |       await planner.orderDetailsModalCloseIcon.click();
  2414 |       await expect(planner.orderDetailsModal).not.toBeVisible({ timeout: 5000 });
  2415 |     }
  2416 |     if (await planner2.orderDetailsModal.isVisible().catch(() => false)) {
  2417 |       await planner2.orderDetailsModalCloseIcon.click();
  2418 |       await expect(planner2.orderDetailsModal).not.toBeVisible({ timeout: 5000 });
  2419 |     }
  2420 |     await page.waitForTimeout(2000);
  2421 | 
  2422 |     const allInputsFinal = planner.orderableInputs;
  2423 |     let finalOrderTestId = '';
  2424 |     for (let i = 0; i < Math.min(await allInputsFinal.count(), 200); i++) {
  2425 |       const tempInput = allInputsFinal.nth(i);
  2426 |       const isEditable = await tempInput.isEditable().catch(() => false);
  2427 |       if (!isEditable) continue;
  2428 |       const isDisabled = await tempInput.isDisabled().catch(() => true);
  2429 |       if (isDisabled) continue;
  2430 |       const testId = (await tempInput.getAttribute('data-testid')) || '';
  2431 |       if (!testId || !testId.includes(productNameFromTestId)) continue;
  2432 |       if (orderCells.includes(testId) || testId === newOrderTestId) continue;
  2433 |       const currentVal = (await tempInput.inputValue()).trim();
  2434 |       if (currentVal !== '') continue;
  2435 |       finalOrderTestId = testId;
  2436 |       break;
  2437 |     }
  2438 |     expect(finalOrderTestId, 'Expected to find an empty editable cell for final order').toBeTruthy();
  2439 | 
  2440 |     // Again the cell Client 1 orders next (PR 4258, see above).
  2441 |     await scrollPlannerToCells(page2, [finalOrderTestId]);
  2442 |     const client2DirtyInputFinal = page2.locator(`input[data-testid="${finalOrderTestId}"]`);
  2443 |     await client2DirtyInputFinal.scrollIntoViewIfNeeded();
  2444 |     await client2DirtyInputFinal.click();
  2445 |     await client2DirtyInputFinal.fill('999');
  2446 |     await page2.waitForTimeout(1000);
  2447 | 
  2448 |     const finalOrderInput = page.locator(`input[data-testid="${finalOrderTestId}"]`);
  2449 |     await finalOrderInput.scrollIntoViewIfNeeded();
  2450 |     await finalOrderInput.click();
  2451 |     await finalOrderInput.fill('12');
  2452 |     await finalOrderInput.press('Tab');
  2453 |     await page.waitForTimeout(1000);
  2454 | 
```