# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: planner_4.spec.ts >> Planner - Add Product Modal >> TC:18589 - [Preserved order details] Check if order details draft is preserved in Order Note
- Location: playwright/specs/planner_4.spec.ts:2032:7

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: locator('[data-testid="orderable-cell:Halyosan/single bag of 2 traps:2027-01-14"]')
Expected: visible
Error: strict mode violation: locator('[data-testid="orderable-cell:Halyosan/single bag of 2 traps:2027-01-14"]') resolved to 2 elements:
    1) <input readonly value="104" type="number" class="sc-ePDLzJ gIMjyu" data-testid="orderable-cell:Halyosan/single bag of 2 traps:2027-01-14"/> aka getByTestId('orderable-cell:Halyosan/single bag of 2 traps:2027-01-14').first()
    2) <input value="" type="text" inputmode="numeric" class="sc-ePDLzJ hXDelN" data-testid="orderable-cell:Halyosan/single bag of 2 traps:2027-01-14"/> aka getByTestId('orderable-cell:Halyosan/single bag of 2 traps:2027-01-14').nth(1)

Call log:
  - Expect "toBeVisible" with timeout 10000ms
  - waiting for locator('[data-testid="orderable-cell:Halyosan/single bag of 2 traps:2027-01-14"]')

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
          - text: Playwright DudeAErgioN
    - generic [ref=e21]:
      - generic [ref=e22]:
        - heading "Hi, Playwright DudeAErgioN!" [level=1] [ref=e23]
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
  1981 |       if (popupVisible2) {
  1982 |         const openButtons = planner.dateHeaderPopup.getByRole('button', { name: /^Open$/i });
  1983 |         const buttonCount = await openButtons.count();
  1984 |         if (buttonCount > 0) {
  1985 |           await openButtons.first().click();
  1986 |         }
  1987 |       }
  1988 |     }
  1989 | 
  1990 |     await expect(planner.orderDetailsModal).toBeVisible({ timeout: 10000 });
  1991 | 
  1992 |     await expect(orderReferenceInput).toBeVisible({ timeout: 10000 });
  1993 |     const orderReferenceValue = await orderReferenceInput.inputValue();
  1994 |     expect(orderReferenceValue, 'Order Reference should be preserved for Product 2').toBe(uniqueOrderReference);
  1995 | 
  1996 |     await planner.orderDetailsModalCloseIcon.click();
  1997 |     await expect(planner.orderDetailsModal).not.toBeVisible({ timeout: 10000 });
  1998 | 
  1999 |     await plannerPage.clickOrderButton(page);
  2000 | 
  2001 |     const confirmModalVisible = await planner.orderConfirmationModal.isVisible({ timeout: 5000 }).catch(() => false);
  2002 |     if (confirmModalVisible) {
  2003 |       await planner.orderConfirmationModalConfirmButton.click();
  2004 |       await expect(planner.orderConfirmationModal).not.toBeVisible({ timeout: 10000 });
  2005 |     }
  2006 | 
  2007 |     const isCongratsVisible = await planner.successModal.isVisible({ timeout: 10000 }).catch(() => false);
  2008 |     if (isCongratsVisible) {
  2009 |       const closeButtonExists = await planner.successModalCloseButton.isVisible().catch(() => false);
  2010 |       if (closeButtonExists) {
  2011 |         await planner.successModalCloseButton.click();
  2012 |       } else {
  2013 |         await planner.successModalCloseIcon.click();
  2014 |       }
  2015 |       await expect(planner.successModal).not.toBeVisible({ timeout: 10000 });
  2016 |     }
  2017 | 
  2018 |     // The planner cell's testid carries the delivery date, which is what the order list search matches.
  2019 |     await ordersPage.findProcessedOrderInList(page, {
  2020 |       orderReference: uniqueOrderReference,
  2021 |       deliveryDate: targetTestId.match(/\d{4}-\d{2}-\d{2}/)?.[0],
  2022 |     });
  2023 | 
  2024 |     const orderReferenceInputOnOrderPage = orders.orderReferenceInput;
  2025 |     await expect(orderReferenceInputOnOrderPage).toBeVisible({ timeout: 10000 });
  2026 |     const finalOrderReferenceValue = await orderReferenceInputOnOrderPage.inputValue();
  2027 |     expect(finalOrderReferenceValue, 'Order Reference should be preserved after order is created').toBe(
  2028 |       uniqueOrderReference,
  2029 |     );
  2030 |   });
  2031 | 
  2032 |   test(`TC:18589 - [Preserved order details] Check if order details draft is preserved in Order Note`, async ({
  2033 |     page,
  2034 |   }) => {
  2035 |     const user = await ordersPage.setupOrdererUserWithEnterpriseAccess(page, corpnav, ENTERPRISE_WITH_DATA_ID);
  2036 |     userIdsToDelete.push(user.userId);
  2037 | 
  2038 |     const uniqueOrderReference = `TEST-${Date.now()}-${Math.random().toString(36).substring(2, 9)}`;
  2039 | 
  2040 |     await page.goto(urls.orderPlanner);
  2041 |     await plannerPage.switchOrderMode(page, true);
  2042 |     await plannerPage.ensureMatrixHasOrderableProducts(page);
  2043 |     await expect(planner.weekHeaders.first()).toBeVisible({ timeout: 30000 });
  2044 | 
  2045 |     let targetTestId = '';
  2046 |     let targetDate = '';
  2047 |     let productName1 = '';
  2048 |     const allInputs = planner.orderableInputs;
  2049 |     const inputCount = await allInputs.count();
  2050 | 
  2051 |     for (let i = 0; i < inputCount; i++) {
  2052 |       const input = allInputs.nth(i);
  2053 |       const isReadonly = await input.getAttribute('readonly');
  2054 |       if (isReadonly !== null) continue;
  2055 | 
  2056 |       const value = await input.inputValue();
  2057 |       if (!value || value === '' || value === '0') {
  2058 |         const testId = (await input.getAttribute('data-testid')) || '';
  2059 |         const dateMatch = testId.match(/(\d{4})-(\d{2})-(\d{2})/);
  2060 |         if (dateMatch) {
  2061 |           const day = dateMatch[3];
  2062 |           const month = dateMatch[2];
  2063 |           targetDate = `${day}-${month}`;
  2064 |         }
  2065 |         const productMatch = testId.match(/orderable-cell:([^:]+):/);
  2066 |         if (productMatch) {
  2067 |           productName1 = productMatch[1];
  2068 |         }
  2069 |         if (testId && targetDate && productName1) {
  2070 |           targetTestId = testId;
  2071 |           break;
  2072 |         }
  2073 |       }
  2074 |     }
  2075 | 
  2076 |     expect(targetTestId, 'Expected to find an empty orderable input').toBeTruthy();
  2077 |     expect(targetDate, 'Expected to extract date from input').toBeTruthy();
  2078 |     expect(productName1, 'Expected to extract product name from input').toBeTruthy();
  2079 | 
  2080 |     const targetInput = page.locator(`[data-testid="${targetTestId}"]`);
> 2081 |     await expect(targetInput).toBeVisible({ timeout: 10000 });
       |                               ^ Error: expect(locator).toBeVisible() failed
  2082 |     await targetInput.click();
  2083 |     await targetInput.fill('5');
  2084 |     await targetInput.press('Enter');
  2085 | 
  2086 |     await plannerPage.waitForOrderProcessingToComplete(page);
  2087 | 
  2088 |     await plannerPage.waitForOrderProcessingToComplete(page);
  2089 | 
  2090 |     const dateHeader = planner.dateHeaderByKey(targetDate);
  2091 |     await dateHeader.scrollIntoViewIfNeeded();
  2092 |     await expect(dateHeader).toBeVisible({ timeout: 10000 });
  2093 |     const orderIcon = dateHeader.locator('svg').first();
  2094 |     await expect(orderIcon, 'Green order box should appear after entering quantity').toBeVisible({ timeout: 30000 });
  2095 | 
  2096 |     await orderIcon.click();
  2097 | 
  2098 |     const popupVisible1 = await planner.dateHeaderPopup.isVisible({ timeout: 3000 }).catch(() => false);
  2099 |     if (popupVisible1) {
  2100 |       const openButtons = planner.dateHeaderPopup.getByRole('button', { name: /^Open$/i });
  2101 |       const buttonCount = await openButtons.count();
  2102 |       if (buttonCount > 0) {
  2103 |         await openButtons.first().click();
  2104 |       }
  2105 |     }
  2106 | 
  2107 |     await expect(planner.orderDetailsModal).toBeVisible({ timeout: 10000 });
  2108 | 
  2109 |     const orderReferenceInput = planner.orderDetailsModalOrderReferenceInput;
  2110 |     await expect(orderReferenceInput).toBeVisible({ timeout: 10000 });
  2111 |     await orderReferenceInput.fill(uniqueOrderReference);
  2112 | 
  2113 |     await expect(planner.orderDetailsModalSaveButton).toBeEnabled({ timeout: 10000 });
  2114 |     await planner.orderDetailsModalSaveButton.click();
  2115 | 
  2116 |     await expect(planner.orderDetailsModal).not.toBeVisible({ timeout: 10000 });
  2117 | 
  2118 |     await page.waitForTimeout(2000);
  2119 | 
  2120 |     await dateHeader.scrollIntoViewIfNeeded();
  2121 |     await expect(dateHeader).toBeVisible({ timeout: 10000 });
  2122 |     await orderIcon.click();
  2123 | 
  2124 |     const popupVisible2 = await planner.dateHeaderPopup.isVisible({ timeout: 3000 }).catch(() => false);
  2125 |     if (popupVisible2) {
  2126 |       const openButtons = planner.dateHeaderPopup.getByRole('button', { name: /^Open$/i });
  2127 |       const buttonCount = await openButtons.count();
  2128 |       if (buttonCount > 0) {
  2129 |         await openButtons.first().click();
  2130 |       }
  2131 |     }
  2132 | 
  2133 |     await expect(planner.orderDetailsModal).toBeVisible({ timeout: 10000 });
  2134 | 
  2135 |     await expect(orderReferenceInput).toBeVisible({ timeout: 10000 });
  2136 |     const orderReferenceValue = await orderReferenceInput.inputValue();
  2137 |     expect(orderReferenceValue, 'Order Reference should be preserved when reopening the order').toBe(
  2138 |       uniqueOrderReference,
  2139 |     );
  2140 |   });
  2141 | 
  2142 |   test(`TC:18592 - [Preserved order details] Check if order details draft is cleaned after 'Your changes were discarded' modal appears`, async ({
  2143 |     page,
  2144 |     browser,
  2145 |   }) => {
  2146 |     const user1 = await ordersPage.setupOrdererUserWithEnterpriseAccess(
  2147 |       page,
  2148 |       corpnav,
  2149 |       ENTERPRISE_WITH_SHIPPING_METHODS,
  2150 |     );
  2151 |     userIdsToDelete.push(user1.userId);
  2152 |     await cleanupOrdersIfNeeded(ENTERPRISE_WITH_SHIPPING_METHODS);
  2153 | 
  2154 |     await page.goto(urls.orderPlanner);
  2155 |     await plannerPage.switchOrderMode(page, true);
  2156 |     await plannerPage.ensureMatrixHasProducts(page, 2);
  2157 |     await expect(planner.weekHeaders.first()).toBeVisible({ timeout: 30000 });
  2158 | 
  2159 |     await page.evaluate(() => {
  2160 |       const keysToRemove = [];
  2161 |       for (let i = 0; i < localStorage.length; i++) {
  2162 |         const key = localStorage.key(i);
  2163 |         if (key && (key.includes('order') || key.includes('draft') || key.includes('planner'))) {
  2164 |           keysToRemove.push(key);
  2165 |         }
  2166 |       }
  2167 |       keysToRemove.forEach((key) => localStorage.removeItem(key));
  2168 | 
  2169 |       for (let i = 0; i < sessionStorage.length; i++) {
  2170 |         const key = sessionStorage.key(i);
  2171 |         if (key && (key.includes('order') || key.includes('draft') || key.includes('planner'))) {
  2172 |           sessionStorage.removeItem(key);
  2173 |         }
  2174 |       }
  2175 |     });
  2176 | 
  2177 |     await page.reload();
  2178 |     await plannerPage.switchOrderMode(page, true);
  2179 |     // The localStorage purge above also clears the client-side matrix-product store
  2180 |     // (order/stores/orders-store), so the added products are gone after reload. Re-seed the
  2181 |     // matrix before asserting the grid rendered.
```