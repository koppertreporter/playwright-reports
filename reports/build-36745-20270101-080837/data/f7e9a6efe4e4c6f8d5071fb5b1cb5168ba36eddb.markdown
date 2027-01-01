# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: planner_4.spec.ts >> Planner - Add Product Modal >> TC:18595 - [Preserved order details] Check if order details draft is NOT preserved after refreshing/page leaving
- Location: playwright/specs/planner_4.spec.ts:2791:7

# Error details

```
Error: Expected to find an empty orderable cell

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
          - text: Playwright DudeCoHLwsd
    - generic [ref=e21]:
      - generic [ref=e22]:
        - heading "Hi, Playwright DudeCoHLwsd!" [level=1] [ref=e23]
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
  2772 |     await expect(orderReferenceInput2).toBeVisible({ timeout: 10000 });
  2773 |     await orderReferenceInput2.fill('CHANGES');
  2774 | 
  2775 |     await page.click('body', { position: { x: 10, y: 10 }, force: true });
  2776 |     await page.waitForTimeout(1000);
  2777 | 
  2778 |     const leaveGuardAfterClickOutside = await planner.leaveGuardModal.isVisible({ timeout: 5000 }).catch(() => false);
  2779 |     expect(leaveGuardAfterClickOutside, 'Leave guard SHOULD appear after clicking outside modal').toBe(true);
  2780 | 
  2781 |     const modalStillVisible = await planner.orderDetailsModal.isVisible({ timeout: 1000 }).catch(() => false);
  2782 |     expect(modalStillVisible, 'Order details modal should continue displaying').toBe(true);
  2783 | 
  2784 |     await planner.leaveGuardCancelButton.click();
  2785 |     await expect(planner.leaveGuardModal).not.toBeVisible({ timeout: 5000 });
  2786 | 
  2787 |     await planner.orderDetailsModalCancelButton.click();
  2788 |     await expect(planner.orderDetailsModal).not.toBeVisible({ timeout: 10000 });
  2789 |   });
  2790 | 
  2791 |   test(`TC:18595 - [Preserved order details] Check if order details draft is NOT preserved after refreshing/page leaving`, async ({
  2792 |     page,
  2793 |   }) => {
  2794 |     const user = await ordersPage.setupOrdererUserWithEnterpriseAccess(page, corpnav, ENTERPRISE_WITH_DATA_ID);
  2795 |     userIdsToDelete.push(user.userId);
  2796 | 
  2797 |     await page.goto(urls.orderPlanner);
  2798 |     await plannerPage.switchOrderMode(page, true);
  2799 |     await plannerPage.ensureMatrixHasOrderableProducts(page);
  2800 |     await expect(planner.weekHeaders.first()).toBeVisible({ timeout: 30000 });
  2801 | 
  2802 |     await page.evaluate(() => {
  2803 |       const keysToRemove = [];
  2804 |       for (let i = 0; i < localStorage.length; i++) {
  2805 |         const key = localStorage.key(i);
  2806 |         if (key && (key.includes('order') || key.includes('draft') || key.includes('planner'))) {
  2807 |           keysToRemove.push(key);
  2808 |         }
  2809 |       }
  2810 |       keysToRemove.forEach((key) => localStorage.removeItem(key));
  2811 | 
  2812 |       for (let i = 0; i < sessionStorage.length; i++) {
  2813 |         const key = sessionStorage.key(i);
  2814 |         if (key && (key.includes('order') || key.includes('draft') || key.includes('planner'))) {
  2815 |           sessionStorage.removeItem(key);
  2816 |         }
  2817 |       }
  2818 |     });
  2819 | 
  2820 |     await page.reload();
  2821 |     await plannerPage.switchOrderMode(page, true);
  2822 | 
  2823 |     await plannerPage.openLocationsDropdown(page);
  2824 |     const locationTexts = await planner.locationsOptionsExcludingSelectAll.allTextContents();
  2825 |     const firstLocationName = locationTexts
  2826 |       .map((text) => text.replace(/✓/g, '').trim())
  2827 |       .find((name) => name && !name.toLowerCase().includes('select all'));
  2828 |     expect(firstLocationName, 'Expected at least one location for this enterprise').toBeTruthy();
  2829 |     await page.keyboard.press('Escape');
  2830 |     await expect(planner.locationsDropdownPanel).toBeHidden({ timeout: 10000 });
  2831 | 
  2832 |     // The reload drops rows added on the client. Other tests wipe this enterprise's orders, which leaves the
  2833 |     // first location with "No order data", so give it an orderable product row of its own.
  2834 |     await plannerPage.ensureLocationHasOrderableProducts(page, firstLocationName!);
  2835 | 
  2836 |     // Work in the first location's block: a cell's data-testid carries no location, so a product shown in two
  2837 |     // locations matches two cells. dateHeaderByKey below also resolves to the first block's header.
  2838 |     const firstLocationBlock = plannerPage.locationBlock(page, firstLocationName!);
  2839 |     const allInputs = firstLocationBlock.locator('input[data-testid^="orderable-cell:"]');
  2840 |     const inputCount = await allInputs.count();
  2841 |     expect(inputCount, 'Expected to have orderable inputs on planner').toBeGreaterThan(0);
  2842 | 
  2843 |     let targetTestId = '';
  2844 |     let targetDate = '';
  2845 | 
  2846 |     for (let i = 0; i < inputCount; i++) {
  2847 |       const input = allInputs.nth(i);
  2848 |       const isReadonly = await input.getAttribute('readonly');
  2849 |       if (isReadonly !== null) continue;
  2850 | 
  2851 |       const isEditable = await input.isEditable().catch(() => false);
  2852 |       if (!isEditable) continue;
  2853 | 
  2854 |       const value = await input.inputValue();
  2855 |       if (!value || value === '' || value === '0') {
  2856 |         const testId = (await input.getAttribute('data-testid')) || '';
  2857 |         const dateMatch = testId.match(/(\d{4})-(\d{2})-(\d{2})/);
  2858 | 
  2859 |         if (testId && dateMatch) {
  2860 |           const day = dateMatch[3];
  2861 |           const month = dateMatch[2];
  2862 |           // Step 4 expects the date's order box to disappear once this test removes its quantity, so the
  2863 |           // date must not already hold another order of this shared enterprise.
  2864 |           if ((await planner.dateHeaderByKey(`${day}-${month}`).locator('svg').count()) > 0) continue;
  2865 |           targetDate = `${day}-${month}`;
  2866 |           targetTestId = testId;
  2867 |           break;
  2868 |         }
  2869 |       }
  2870 |     }
  2871 | 
> 2872 |     expect(targetTestId, 'Expected to find an empty orderable cell').toBeTruthy();
       |                                                                      ^ Error: Expected to find an empty orderable cell
  2873 |     expect(targetDate, 'Expected to extract date from cell').toBeTruthy();
  2874 | 
  2875 |     const targetInput = firstLocationBlock.locator(`[data-testid="${targetTestId}"]`);
  2876 | 
  2877 |     const firstOrderRef = `TC18595-${Date.now()}`;
  2878 | 
  2879 |     await targetInput.scrollIntoViewIfNeeded();
  2880 |     await expect(targetInput).toBeEditable({ timeout: 10000 });
  2881 |     await targetInput.click();
  2882 |     await targetInput.fill('5');
  2883 |     await targetInput.press('Enter');
  2884 | 
  2885 |     await plannerPage.waitForOrderProcessingToComplete(page);
  2886 |     await plannerPage.waitForOrderProcessingToComplete(page);
  2887 | 
  2888 |     const dateHeader = planner.dateHeaderByKey(targetDate);
  2889 |     await dateHeader.scrollIntoViewIfNeeded();
  2890 |     await expect(dateHeader.locator('svg')).toBeVisible({ timeout: 30000 });
  2891 | 
  2892 |     const orderIcon = dateHeader.locator('svg').first();
  2893 |     await orderIcon.click();
  2894 |     await expect(planner.orderDetailsModal).toBeVisible({ timeout: 10000 });
  2895 | 
  2896 |     // Step 3: select a shipping method (if the enterprise exposes a selectable one),
  2897 |     // enter Order Reference + Note, then Save.
  2898 |     const orderReferenceInput = planner.orderDetailsModalOrderReferenceInput;
  2899 |     const orderNotesTextarea = planner.orderDetailsModalOrderNotesTextarea;
  2900 | 
  2901 |     let selectedShippingMethod = '';
  2902 |     const shippingSelectVisible = await planner.shippingMethodSelect.isVisible({ timeout: 5000 }).catch(() => false);
  2903 |     if (shippingSelectVisible) {
  2904 |       await planner.shippingMethodSelect.click();
  2905 |       const optionCount = await planner.shippingMethodOptions.count();
  2906 |       if (optionCount > 0) {
  2907 |         await planner.shippingMethodOptions.first().click();
  2908 |         selectedShippingMethod = (await planner.shippingMethodSelectedValue.textContent())?.trim() || '';
  2909 |       }
  2910 |     }
  2911 | 
  2912 |     await expect(orderReferenceInput).toBeVisible({ timeout: 10000 });
  2913 |     await orderReferenceInput.click();
  2914 |     await page.keyboard.press('Control+A');
  2915 |     await page.keyboard.type(firstOrderRef);
  2916 | 
  2917 |     await expect(orderNotesTextarea).toBeVisible({ timeout: 10000 });
  2918 |     await orderNotesTextarea.click();
  2919 |     await page.keyboard.press('Control+A');
  2920 |     await page.keyboard.type('test-notes-1');
  2921 |     await page.keyboard.press('Tab');
  2922 |     await page.waitForTimeout(500);
  2923 | 
  2924 |     await expect(planner.orderDetailsModalSaveButton).toBeEnabled({ timeout: 30000 });
  2925 |     await planner.orderDetailsModalSaveButton.click();
  2926 |     await expect(planner.orderDetailsModal).not.toBeVisible({ timeout: 10000 });
  2927 | 
  2928 |     await targetInput!.click();
  2929 |     await targetInput!.fill('');
  2930 |     await targetInput!.press('Tab');
  2931 | 
  2932 |     const deletingModalVisible = await planner.deletingQuantitiesModal
  2933 |       .waitFor({ state: 'visible', timeout: 3000 })
  2934 |       .then(() => true)
  2935 |       .catch(() => false);
  2936 |     if (deletingModalVisible) {
  2937 |       const responsePromise = page.waitForResponse(
  2938 |         (response) =>
  2939 |           (response.url().includes('/orders') || response.url().includes('/draft')) &&
  2940 |           (response.request().method() === 'DELETE' || response.request().method() === 'PATCH') &&
  2941 |           response.status() < 400,
  2942 |         { timeout: 60000 },
  2943 |       );
  2944 | 
  2945 |       await planner.deletingQuantitiesModalConfirmButton.click();
  2946 |       await expect(planner.deletingQuantitiesModal).not.toBeVisible({ timeout: 5000 });
  2947 | 
  2948 |       await responsePromise.catch(() => {});
  2949 |     }
  2950 | 
  2951 |     // Step 4 expected: green order box disappears after removing the quantity.
  2952 |     await expect(orderIcon).toBeHidden({ timeout: 30000 });
  2953 | 
  2954 |     const orders = ordersSelectors(page);
  2955 |     await orders.ordersMenuItem.click();
  2956 | 
  2957 |     const leaveGuardVisible = await planner.leaveGuardModal.isVisible({ timeout: 3000 }).catch(() => false);
  2958 |     expect(leaveGuardVisible, 'Leave guard should not appear').toBe(false);
  2959 | 
  2960 |     const ordersTitleVisible = await orders.pageTitle.isVisible({ timeout: 5000 }).catch(() => false);
  2961 |     if (!ordersTitleVisible) {
  2962 |       console.log('Orders page not visible, may still be on Planner page - continuing test');
  2963 |       await page.goto(urls.orderList);
  2964 |       await page.waitForTimeout(1000);
  2965 |     }
  2966 | 
  2967 |     await expect(orders.pageTitle).toBeVisible({ timeout: 15000 });
  2968 | 
  2969 |     await orders.plannerMenuItem.click();
  2970 |     await plannerPage.switchOrderMode(page, true);
  2971 |     // With its only order deleted, the product row is gone again unless another order keeps it.
  2972 |     await plannerPage.ensureLocationHasOrderableProducts(page, firstLocationName!);
```