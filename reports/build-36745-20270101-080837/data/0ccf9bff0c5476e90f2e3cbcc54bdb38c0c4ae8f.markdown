# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: emailNotifications.spec.ts >> Email Notifications >> TC:13668 - [Ordering Emails Opt-out] Check that other users linked to the enterprise are not affected with unsubscription
- Location: playwright/specs/emailNotifications.spec.ts:245:7

# Error details

```
Error: expect(locator).toHaveCount(expected) failed

Locator:  locator('.rc-select-dropdown.kp-select-dropdown:visible .rc-select-item-option[aria-selected="true"]')
Expected: 0
Received: 2
Timeout:  40000ms

Call log:
  - Expect "toHaveCount" with timeout 40000ms
  - waiting for locator('.rc-select-dropdown.kp-select-dropdown:visible .rc-select-item-option[aria-selected="true"]')
    83 × locator resolved to 2 elements
       - unexpected value "2"

```

# Page snapshot

```yaml
- generic [active] [ref=e1]:
  - generic [ref=e3]:
    - generic [ref=e4]: You're on DEVELOPMENT OR STAGE
    - generic [ref=e6]:
      - img [ref=e7] [cursor=pointer]
      - generic [ref=e14]:
        - generic [ref=e15]: BIOTEC WATER SOLUTIONS SAPI DE CV
        - generic [ref=e16] [cursor=pointer]:
          - img "user" [ref=e17]:
            - img [ref=e18]
          - text: Playwright DudeMXQFJjo
    - generic [ref=e21]:
      - generic [ref=e22]:
        - heading "Hi, Playwright DudeMXQFJjo!" [level=1] [ref=e23]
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
          - generic [ref=e56]: Overview
          - generic [ref=e58]: Spot trends and access your advisor's insights
          - img [ref=e60]
        - generic [ref=e62] [cursor=pointer]:
          - img [ref=e64]
          - generic [ref=e67]: Order
          - generic [ref=e69]: View, place and manage orders
          - img [ref=e71]
        - generic [ref=e73] [cursor=pointer]:
          - img [ref=e75]
          - generic [ref=e79]: Knowledge
          - generic [ref=e81]: Explore chemical compatibility with Koppert's natural enemies and bumblebees
          - img [ref=e83]
        - generic [ref=e85] [cursor=pointer]:
          - img [ref=e87]
          - generic [ref=e89]: Scout
          - generic [ref=e91]: Discover trends in pest development and beneficial insect counts to know when to act
          - img [ref=e93]
        - generic [ref=e95] [cursor=pointer]:
          - img [ref=e97]
          - generic [ref=e99]: Organization
          - generic [ref=e101]: Manage team members and their access to locations
          - img [ref=e103]
        - generic [ref=e105] [cursor=pointer]:
          - img [ref=e107]
          - generic [ref=e112]: Admin
          - generic [ref=e114]: Manage user access, settings and Koppert One configurations
          - img [ref=e116]
  - button "Feedback" [ref=e118] [cursor=pointer]:
    - generic [ref=e120]: Feedback
```

# Test source

```ts
  1   | import { Page, expect } from '@playwright/test';
  2   | import { userProfileSelectors } from '../selectors/userProfile.selectors';
  3   | import { syncTokensFromLocalStorage } from '../helpers/api/auth';
  4   | import { urls } from '../fixtures/urls';
  5   | import { isSelectOptionChecked, selectOptionTick } from '../helpers/select.helpers';
  6   | 
  7   | type ProfileSelectors = ReturnType<typeof userProfileSelectors>;
  8   | 
  9   | /**
  10  |  * Helpers for the redesigned My Profile > Email preferences panel.
  11  |  *
  12  |  * Order updates are controlled by a per-location "Receive order updates for:" multiselect and visit
  13  |  * reports by a single checkbox. Neither auto-saves - a Save button commits the change (order prefs POST
  14  |  * to /email-preferences/order; the visit-report pref PATCHes /users/me and invalidates the access token).
  15  |  */
  16  | // The panel remounts once the per-location multiselect has loaded its options, which detaches the Save
  17  | // button. A click that lands in that window fails with "element was detached from the DOM" and Playwright
  18  | // cannot recover on its own, so wait for the multiselect first and then retry the click itself.
  19  | async function clickSave(page: Page, prefs: ProfileSelectors['emailPreferences']) {
  20  |   await expect(prefs.orderUpdatesControl).toBeVisible({ timeout: 20000 });
  21  |   await expect(prefs.saveButton).toBeVisible({ timeout: 20000 });
  22  |   await expect(async () => {
  23  |     await prefs.saveButton.click({ timeout: 10000 });
  24  |   }).toPass({ timeout: 60000, intervals: [500, 1000, 2000, 5000] });
  25  | }
  26  | 
  27  | // Save only renders while a change is staged, so the remount does not just detach Save - it discards the
  28  | // staged change with it and Save never comes back. Re-stage until the change survives long enough to save.
  29  | async function stageAndSave(page: Page, prefs: ProfileSelectors['emailPreferences'], stageChange: () => Promise<void>) {
  30  |   await expect(prefs.orderUpdatesControl).toBeVisible({ timeout: 20000 });
  31  |   await expect(async () => {
  32  |     await stageChange();
  33  |     await expect(prefs.saveButton).toBeVisible({ timeout: 5000 });
  34  |     await prefs.saveButton.click({ timeout: 5000 });
  35  |   }).toPass({ timeout: 90000, intervals: [500, 1000, 2000, 5000] });
  36  | }
  37  | 
  38  | export const emailPreferencesPage = {
  39  |   // subscribed=true selects every location (opt in); subscribed=false deselects all (opt out).
  40  |   async setOrderUpdatesSubscribed(page: Page, selectors: ProfileSelectors, subscribed: boolean) {
  41  |     const prefs = selectors.emailPreferences;
  42  |     await expect(prefs.orderUpdatesControl).toBeVisible({ timeout: 20000 });
  43  |     await prefs.orderUpdatesControl.click();
  44  |     await expect(prefs.orderUpdatesDropdownSelectAll).toBeVisible();
  45  | 
  46  |     const selectAllChecked = await isSelectOptionChecked(prefs.orderUpdatesDropdownSelectAll);
  47  |     const selectedCount = await prefs.orderUpdatesDropdownSelectedOptions.count();
  48  | 
  49  |     if (subscribed && !selectAllChecked) {
  50  |       await prefs.orderUpdatesDropdownSelectAll.click();
  51  |     } else if (!subscribed && selectedCount > 0) {
  52  |       // "Select all" toggles between everything and nothing, so clearing a partial selection needs two
  53  |       // clicks. Wait for the first to apply - back to back, the second lands on stale state and leaves
  54  |       // locations selected.
  55  |       if (!selectAllChecked) {
  56  |         await prefs.orderUpdatesDropdownSelectAll.click();
  57  |         await expect(selectOptionTick(prefs.orderUpdatesDropdownSelectAll)).toBeVisible({ timeout: 10000 });
  58  |       }
  59  |       await prefs.orderUpdatesDropdownSelectAll.click();
  60  |       // Clear anything the toggle left behind one option at a time.
  61  |       await expect(async () => {
  62  |         const remaining = await prefs.orderUpdatesDropdownSelectedOptions.count();
  63  |         if (remaining > 0) {
  64  |           await prefs.orderUpdatesDropdownSelectedOptions.first().click();
  65  |         }
  66  |         expect(await prefs.orderUpdatesDropdownSelectedOptions.count()).toBe(0);
  67  |       }).toPass({ timeout: 30000, intervals: [500, 1000, 2000] });
  68  |     }
  69  | 
  70  |     if (subscribed) {
  71  |       await expect(prefs.orderUpdatesDropdownSelectedOptions.first()).toBeVisible();
  72  |     } else {
> 73  |       await expect(prefs.orderUpdatesDropdownSelectedOptions).toHaveCount(0);
      |                                                               ^ Error: expect(locator).toHaveCount(expected) failed
  74  |     }
  75  |     await page.keyboard.press('Escape');
  76  | 
  77  |     const savePromise = page
  78  |       .waitForResponse(
  79  |         (response) =>
  80  |           response.url().includes('/email-preferences/order') &&
  81  |           response.request().method() === 'POST' &&
  82  |           response.status() >= 200 &&
  83  |           response.status() < 300,
  84  |         { timeout: 15000 },
  85  |       )
  86  |       .catch(() => console.log('No order email-preferences save response detected'));
  87  |     await clickSave(page, prefs);
  88  |     await savePromise;
  89  |     await syncTokensFromLocalStorage(page);
  90  |   },
  91  | 
  92  |   async setVisitReportSubscribed(page: Page, selectors: ProfileSelectors, subscribed: boolean) {
  93  |     const prefs = selectors.emailPreferences;
  94  |     await expect(prefs.visitReportCheckbox).toBeVisible();
  95  |     if ((await prefs.visitReportCheckbox.isChecked()) === subscribed) {
  96  |       return;
  97  |     }
  98  |     const savePromise = page
  99  |       .waitForResponse(
  100 |         (response) =>
  101 |           response.url().includes(urls.api.me) && response.request().method() === 'PATCH' && response.status() === 200,
  102 |         { timeout: 15000 },
  103 |       )
  104 |       .catch(() => console.log('No /me PATCH detected after visit-report change'));
  105 |     await stageAndSave(page, prefs, async () => {
  106 |       if ((await prefs.visitReportCheckbox.isChecked()) !== subscribed) {
  107 |         await prefs.visitReportCheckbox.click();
  108 |       }
  109 |       await expect(prefs.visitReportCheckbox).toBeChecked({ checked: subscribed, timeout: 5000 });
  110 |     });
  111 |     await savePromise;
  112 |     await page.waitForTimeout(1000);
  113 |     await syncTokensFromLocalStorage(page);
  114 |   },
  115 | 
  116 |   // The Info language dropdown is a virtual list, so options below the fold (e.g. Polski,
  117 |   // Português (Brasil)) are not in the DOM until scrolled into view.
  118 |   async selectLanguage(page: Page, selectors: ProfileSelectors, languageName: string) {
  119 |     await selectors.info.tab.click();
  120 |     await expect(selectors.info.languageDropdown).toBeVisible();
  121 |     await selectors.info.languageDropdown.click();
  122 |     await expect(selectors.info.languageDropdownContainer).toBeVisible();
  123 | 
  124 |     const holder = page.locator('.rc-select-dropdown:not(.rc-select-dropdown-hidden) .rc-virtual-list-holder').first();
  125 |     const option = page
  126 |       .locator('.rc-select-dropdown:not(.rc-select-dropdown-hidden) .rc-select-item-option')
  127 |       .filter({ hasText: languageName })
  128 |       .first();
  129 | 
  130 |     for (let i = 0; i < 15; i++) {
  131 |       if ((await option.count()) > 0 && (await option.isVisible().catch(() => false))) break;
  132 |       await holder.evaluate((el) => el.scrollBy(0, el.clientHeight));
  133 |       await page.waitForTimeout(150);
  134 |     }
  135 | 
  136 |     await option.scrollIntoViewIfNeeded();
  137 |     const savePromise = page
  138 |       .waitForResponse(
  139 |         (response) =>
  140 |           response.url().includes(urls.api.me) && response.request().method() === 'PATCH' && response.status() === 200,
  141 |         { timeout: 10000 },
  142 |       )
  143 |       .catch(() => console.log('No /me PATCH detected after language change'));
  144 |     await option.click();
  145 |     await savePromise;
  146 |     await syncTokensFromLocalStorage(page);
  147 |   },
  148 | };
  149 | 
```