# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: organisation-team.spec.ts >> Organisation/Team >> TC:20307 - [Team] Verify that Grower can't edit roles of Grower+Orderer, Admin, Local Admin, Advisor, Basic team members, own user
- Location: playwright/specs/organisation-team.spec.ts:157:7

# Error details

```
SyntaxError: Unexpected token '<', "<!DOCTYPE "... is not valid JSON
```

```
SyntaxError: Unexpected token '<', "<!DOCTYPE "... is not valid JSON
```

# Test source

```ts
  1   | import { api } from './apiContext';
  2   | import { test } from '../../pages/testExtender';
  3   | import { urls } from '../../fixtures/urls';
  4   | import { expect, Page, request } from '@playwright/test';
  5   | import { generalSelectors } from '../../selectors/general.selectors';
  6   | import { setEnterpriseSelectorInLocalStorage } from './enterprises';
  7   | 
  8   | let accessToken: string, refreshToken: string;
  9   | 
  10  | export interface AuthResponse {
  11  |   accessToken: string;
  12  |   refreshToken: string;
  13  |   expiresIn: number;
  14  |   expires: string;
  15  | }
  16  | // If you see blank screen after login, it is likely due to incorrect roles set. Look at createUser()
  17  | export async function login({
  18  |   page,
  19  |   acceptCookies = true,
  20  |   email,
  21  |   password,
  22  |   user,
  23  |   skipUI = false,
  24  | }: {
  25  |   page: Page;
  26  |   acceptCookies?: boolean;
  27  |   email?: string;
  28  |   password?: string;
  29  |   user?: { email: string; password: string; userId?: string; enterprises?: Array<{ id: string }> };
  30  |   skipUI?: boolean;
  31  | }): Promise<{
  32  |   accessToken: string;
  33  |   refreshToken: string;
  34  | }> {
  35  |   // If user object is provided, use it; otherwise use email/password (backward compatible)
  36  |   const loginEmail = user?.email || email || process.env.SUPERUSER_EMAIL;
  37  |   const loginPassword = user?.password || password || process.env.SUPERUSER_PASSWORD;
  38  |   const signInUrl = process.env.apiURL + urls.api.signIn;
  39  | 
  40  |   // Temporary workaround for bug where login fails with 401 immediately after activation
  41  |   // but succeeds after a few seconds: https://dev.azure.com/projectdisco/Digital-Services/_workitems/edit/19092
  42  |   let signInResponse;
  43  |   const maxRetries = 20; // 20 retries * 3 seconds = 60 seconds timeout
  44  |   // Sign-in regularly stalls for minutes at a time on stage (bug 24425). The default 30s action
  45  |   // timeout turned every such stall into a hard failure in whichever setup helper happened to be
  46  |   // logging in, so give the request its own budget and treat a stall the same way a 401 is treated -
  47  |   // retry it. This is a workaround for the latency, not a fix.
  48  |   // https://dev.azure.com/projectdisco/Digital-Services/_workitems/edit/24425/
  49  |   const signInTimeout = 60_000;
  50  | 
  51  |   for (let loginRetries = 0; loginRetries <= maxRetries; loginRetries++) {
  52  |     try {
  53  |       signInResponse = await page.request.post(signInUrl, {
  54  |         headers: {
  55  |           'Content-Type': 'application/json',
  56  |           Accept: 'application/json',
  57  |           Origin: process.env.baseURL,
  58  |           Referer: process.env.baseURL + '/',
  59  |         },
  60  |         data: {
  61  |           email: loginEmail,
  62  |           password: loginPassword,
  63  |         },
  64  |         timeout: signInTimeout,
  65  |       });
  66  |     } catch (error) {
  67  |       if (loginRetries < maxRetries) {
  68  |         console.log(
  69  |           `Login request failed (${error.message.split('\n')[0]}), retry ${loginRetries + 1}/${maxRetries}...`,
  70  |         );
  71  |         await page.waitForTimeout(3000);
  72  |         continue;
  73  |       }
  74  |       throw error;
  75  |     }
  76  | 
  77  |     if (signInResponse.status() === 401 && loginRetries < maxRetries) {
  78  |       console.log(`Login returned 401, waiting 3 seconds before retry ${loginRetries + 1}/${maxRetries}...`);
  79  |       await page.waitForTimeout(3000);
  80  |       continue;
  81  |     }
  82  | 
  83  |     if (signInResponse.status() === 401) {
  84  |       throw new Error(
  85  |         `Login failed: Received 401 Unauthorized after ${loginRetries + 1} attempts over ${(loginRetries + 1) * 3} seconds. Email: ${loginEmail}`,
  86  |       );
  87  |     }
  88  | 
  89  |     break;
  90  |   }
  91  | 
> 92  |   const loginData = await signInResponse.json();
      |                     ^ SyntaxError: Unexpected token '<', "<!DOCTYPE "... is not valid JSON
  93  | 
  94  |   if (!loginData.accessToken) {
  95  |     throw new Error(
  96  |       `Login failed: No access token received. Status: ${signInResponse.status()} Response: ${JSON.stringify(loginData)}`,
  97  |     );
  98  |   }
  99  | 
  100 |   accessToken = loginData.accessToken;
  101 |   refreshToken = loginData.refreshToken;
  102 | 
  103 |   if (!skipUI) {
  104 |     // Navigate first - ALWAYS navigate to ensure we have a page context
  105 |     if (acceptCookies) {
  106 |       await gotoHomepageAndAcceptCookies(page);
  107 |       // await page.goto(urls.homepage + '?cookies=accept', { waitUntil: 'load' });
  108 |       // const general = generalSelectors(page); // ensure selector is available
  109 |       // await expect(general.acceptCookiesBtn).not.toBeVisible();
  110 |     } else {
  111 |       await page.goto(urls.homepage, { waitUntil: 'load' });
  112 |       await page.waitForLoadState('domcontentloaded', { timeout: 5000 }).catch(() => {
  113 |         console.log('Page did not reach DOMContentLoaded within 5s, proceeding anyway');
  114 |       });
  115 |     }
  116 | 
  117 |     // Wait for network to be idle to ensure page is fully stable before setting tokens
  118 |     // This prevents race conditions where localStorage operations might fail
  119 |     await page.waitForLoadState('networkidle', { timeout: 3000 }).catch(() => {
  120 |       console.log('Network not idle after 3s, proceeding anyway');
  121 |     });
  122 | 
  123 |     // Set tokens in localStorage directly
  124 |     let retries = 3;
  125 |     while (retries > 0) {
  126 |       try {
  127 |         await page.evaluate(
  128 |           (authData) => {
  129 |             localStorage.setItem(
  130 |               'stores-portal/auth',
  131 |               JSON.stringify({
  132 |                 state: {
  133 |                   auth: {
  134 |                     accessToken: authData.accessToken,
  135 |                     refreshToken: authData.refreshToken,
  136 |                     expiresIn: authData.expiresIn,
  137 |                   },
  138 |                 },
  139 |                 version: 3,
  140 |               }),
  141 |             );
  142 |           },
  143 |           {
  144 |             accessToken: loginData.accessToken,
  145 |             refreshToken: loginData.refreshToken,
  146 |             expiresIn: loginData.expiresIn,
  147 |           },
  148 |         );
  149 |         break; // Success, exit retry loop
  150 |       } catch (error) {
  151 |         retries--;
  152 |         if (retries === 0) {
  153 |           console.error('Failed to set tokens in localStorage after 3 attempts:', error.message);
  154 |           throw error;
  155 |         }
  156 |         console.log(`localStorage set failed, retrying... (${retries} attempts left)`);
  157 |         await page.waitForTimeout(500);
  158 |       }
  159 |     }
  160 | 
  161 |     // If user object is provided and has enterprises, automatically set enterprise selector
  162 |     if (user?.enterprises && user.enterprises.length > 0) {
  163 |       const enterpriseId = user.enterprises[0].id;
  164 |       await setEnterpriseSelectorInLocalStorage(page, enterpriseId);
  165 |     }
  166 | 
  167 |     // After setting tokens in localStorage, React needs time to read them and initialize auth state
  168 |     // React does this synchronously during its next render/effect cycle, which happens quickly
  169 |     // A short wait (1s) is sufficient and more reliable than trying to detect React's internal state
  170 |     // This is a pragmatic solution that balances speed with reliability
  171 |     await page.waitForTimeout(1000);
  172 |   }
  173 | 
  174 |   return loginData;
  175 | }
  176 | 
  177 | export async function acceptCookiesUI(page: Page): Promise<void> {
  178 |   const general = generalSelectors(page);
  179 |   await test.step('Accept cookies', async () => {
  180 |     try {
  181 |       await general.acceptCookiesBtn.waitFor({ state: 'visible', timeout: 5000 });
  182 |       await general.acceptCookiesBtn.click();
  183 |       await general.acceptCookiesBtn.waitFor({ state: 'hidden', timeout: 5000 });
  184 |     } catch (e) {
  185 |       console.log('Accept cookies button not found or not visible, ignoring.');
  186 |     }
  187 |   });
  188 | }
  189 | 
  190 | export function getRefreshToken() {
  191 |   if (!refreshToken) {
  192 |     throw new Error('refreshToken token is not initialized. Please perform login first');
```