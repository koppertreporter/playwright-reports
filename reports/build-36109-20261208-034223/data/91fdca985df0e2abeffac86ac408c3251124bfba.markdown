# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: orders_reference_setting.spec.ts >> Order Reference setting - Optional/Required >> TC:20793 - [Order reference] Order can NOT be created with empty Order Reference when the setting is Required (Order list)
- Location: playwright/specs/orders_reference_setting.spec.ts:156:7

# Error details

```
SyntaxError: Unexpected token '<', "<!DOCTYPE "... is not valid JSON
```

```
Error: Failed to sign in as superuser: 503 <!DOCTYPE html><html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>503 Service Unavailable</title><style>*{box-sizing:border-box}body{margin:0;font-family:"Segoe UI",Roboto,Arial,sans-serif;background:#fff;color:#1f2937;min-height:100vh;display:flex;align-items:center;justify-content:center;padding:32px}.wrap{width:min(680px,100%);display:flex;flex-direction:column}h1{margin:0 0 14px;font-size:38px;line-height:1.1;letter-spacing:-.02em}.lead{margin:0 0 32px;font-size:17px;line-height:1.65;color:#6b7280;max-width:90ch}.lead p{margin:0 0 14px}.lead p:last-child{margin-bottom:0}.controls{display:flex;align-items:center;justify-content:space-between;gap:16px;flex-wrap:wrap}.timestamp{margin:0;font-size:13px;color:#9ca3af}.actions{display:flex;flex-wrap:wrap;gap:12px;justify-content:flex-end}.btn{border:1px solid #dbe3ee;background:#fff;color:#1f2937;border-radius:12px;padding:12px 18px;font-size:14px;font-weight:600;cursor:pointer;text-decoration:none;display:inline-flex;align-items:center;justify-content:center;min-height:44px;transition:.2s ease}.btn:hover{transform:translateY(-1px)}.btn.primary{background:#2563eb;color:#fff;border-color:#2563eb}.troubleshoot{align-self:flex-end;margin-top:12px;margin-right:4px;font-size:13px;color:#6b7280;text-decoration:underline;cursor:pointer}.troubleshoot:hover{color:#2563eb}@media (max-width:720px){h1{font-size:30px}}@media (prefers-color-scheme:dark){body{background:#0f172a;color:#e5e7eb}.lead{color:#9ca3af}.timestamp{color:#6b7280}.btn{background:#1e293b;color:#e5e7eb;border-color:#334155}.btn.primary{background:#3b82f6;color:#fff;border-color:#3b82f6}.troubleshoot{color:#94a3b8}.troubleshoot:hover{color:#60a5fa}}</style><noscript><style>.timestamp{display:none}</style></noscript></head><body><main class="wrap" aria-labelledby="error-title"><h1 id="error-title">503 Service Unavailable</h1><div class="lead"><p>The server is unable to handle your request right now. This is usually temporary, so please try again in a few minutes.</p></div><div class="controls"><p class="timestamp">UTC time: <span id="utc-time"></span></p><div class="actions"><button class="btn primary" onclick="location.reload()">Try again</button></div></div><a class="troubleshoot" href="https://webapp-dev-westeurope-006-stage.scm.azurewebsites.net/detectors">Troubleshoot (site owners only)</a></main><script>(function(){var t=new Date().toLocaleString(undefined,{year:"numeric",month:"2-digit",day:"2-digit",hour:"2-digit",minute:"2-digit",second:"2-digit",timeZone:"UTC",timeZoneName:"short"}),e=document.getElementById("utc-time");e&&(e.textContent=t)})();</script></body></html>

```

```
Error: Failed to sign in as superuser: 503 <!DOCTYPE html><html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>503 Service Unavailable</title><style>*{box-sizing:border-box}body{margin:0;font-family:"Segoe UI",Roboto,Arial,sans-serif;background:#fff;color:#1f2937;min-height:100vh;display:flex;align-items:center;justify-content:center;padding:32px}.wrap{width:min(680px,100%);display:flex;flex-direction:column}h1{margin:0 0 14px;font-size:38px;line-height:1.1;letter-spacing:-.02em}.lead{margin:0 0 32px;font-size:17px;line-height:1.65;color:#6b7280;max-width:90ch}.lead p{margin:0 0 14px}.lead p:last-child{margin-bottom:0}.controls{display:flex;align-items:center;justify-content:space-between;gap:16px;flex-wrap:wrap}.timestamp{margin:0;font-size:13px;color:#9ca3af}.actions{display:flex;flex-wrap:wrap;gap:12px;justify-content:flex-end}.btn{border:1px solid #dbe3ee;background:#fff;color:#1f2937;border-radius:12px;padding:12px 18px;font-size:14px;font-weight:600;cursor:pointer;text-decoration:none;display:inline-flex;align-items:center;justify-content:center;min-height:44px;transition:.2s ease}.btn:hover{transform:translateY(-1px)}.btn.primary{background:#2563eb;color:#fff;border-color:#2563eb}.troubleshoot{align-self:flex-end;margin-top:12px;margin-right:4px;font-size:13px;color:#6b7280;text-decoration:underline;cursor:pointer}.troubleshoot:hover{color:#2563eb}@media (max-width:720px){h1{font-size:30px}}@media (prefers-color-scheme:dark){body{background:#0f172a;color:#e5e7eb}.lead{color:#9ca3af}.timestamp{color:#6b7280}.btn{background:#1e293b;color:#e5e7eb;border-color:#334155}.btn.primary{background:#3b82f6;color:#fff;border-color:#3b82f6}.troubleshoot{color:#94a3b8}.troubleshoot:hover{color:#60a5fa}}</style><noscript><style>.timestamp{display:none}</style></noscript></head><body><main class="wrap" aria-labelledby="error-title"><h1 id="error-title">503 Service Unavailable</h1><div class="lead"><p>The server is unable to handle your request right now. This is usually temporary, so please try again in a few minutes.</p></div><div class="controls"><p class="timestamp">UTC time: <span id="utc-time"></span></p><div class="actions"><button class="btn primary" onclick="location.reload()">Try again</button></div></div><a class="troubleshoot" href="https://webapp-dev-westeurope-006-stage.scm.azurewebsites.net/detectors">Troubleshoot (site owners only)</a></main><script>(function(){var t=new Date().toLocaleString(undefined,{year:"numeric",month:"2-digit",day:"2-digit",hour:"2-digit",minute:"2-digit",second:"2-digit",timeZone:"UTC",timeZoneName:"short"}),e=document.getElementById("utc-time");e&&(e.textContent=t)})();</script></body></html>

```

# Test source

```ts
  1  | import { request } from '@playwright/test';
  2  | import { urls } from '../../fixtures/urls';
  3  | 
  4  | let cachedSuperuserId: string | null = null;
  5  | 
  6  | /**
  7  |  * Signs in as the superuser and returns a fresh access token, independent of the global token that
  8  |  * `login`/`restoreSession` keep.
  9  |  *
  10 |  * Teardown hooks that restore shared stage configuration run after the session has been swapped to a
  11 |  * throwaway user - and usually after that user has just been deleted, which revokes their token. The
  12 |  * global token is therefore worthless there, and the restore silently 403s, leaving the shared
  13 |  * enterprise mis-configured for every later spec. Hooks must pass this token explicitly.
  14 |  */
  15 | export async function getSuperuserToken(): Promise<string> {
  16 |   const context = await request.newContext({
  17 |     baseURL: process.env.apiURL,
  18 |     extraHTTPHeaders: {
  19 |       'Content-Type': 'application/json; charset=utf-8',
  20 |       Referer: `${process.env.baseURL}/`,
  21 |     },
  22 |   });
  23 | 
  24 |   const signIn = await context.post(urls.api.signIn, {
  25 |     data: { email: process.env.SUPERUSER_EMAIL, password: process.env.SUPERUSER_PASSWORD },
  26 |   });
  27 |   if (!signIn.ok()) {
> 28 |     throw new Error(`Failed to sign in as superuser: ${signIn.status()} ${await signIn.text()}`);
     |           ^ Error: Failed to sign in as superuser: 503 <!DOCTYPE html><html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>503 Service Unavailable</title><style>*{box-sizing:border-box}body{margin:0;font-family:"Segoe UI",Roboto,Arial,sans-serif;background:#fff;color:#1f2937;min-height:100vh;display:flex;align-items:center;justify-content:center;padding:32px}.wrap{width:min(680px,100%);display:flex;flex-direction:column}h1{margin:0 0 14px;font-size:38px;line-height:1.1;letter-spacing:-.02em}.lead{margin:0 0 32px;font-size:17px;line-height:1.65;color:#6b7280;max-width:90ch}.lead p{margin:0 0 14px}.lead p:last-child{margin-bottom:0}.controls{display:flex;align-items:center;justify-content:space-between;gap:16px;flex-wrap:wrap}.timestamp{margin:0;font-size:13px;color:#9ca3af}.actions{display:flex;flex-wrap:wrap;gap:12px;justify-content:flex-end}.btn{border:1px solid #dbe3ee;background:#fff;color:#1f2937;border-radius:12px;padding:12px 18px;font-size:14px;font-weight:600;cursor:pointer;text-decoration:none;display:inline-flex;align-items:center;justify-content:center;min-height:44px;transition:.2s ease}.btn:hover{transform:translateY(-1px)}.btn.primary{background:#2563eb;color:#fff;border-color:#2563eb}.troubleshoot{align-self:flex-end;margin-top:12px;margin-right:4px;font-size:13px;color:#6b7280;text-decoration:underline;cursor:pointer}.troubleshoot:hover{color:#2563eb}@media (max-width:720px){h1{font-size:30px}}@media (prefers-color-scheme:dark){body{background:#0f172a;color:#e5e7eb}.lead{color:#9ca3af}.timestamp{color:#6b7280}.btn{background:#1e293b;color:#e5e7eb;border-color:#334155}.btn.primary{background:#3b82f6;color:#fff;border-color:#3b82f6}.troubleshoot{color:#94a3b8}.troubleshoot:hover{color:#60a5fa}}</style><noscript><style>.timestamp{display:none}</style></noscript></head><body><main class="wrap" aria-labelledby="error-title"><h1 id="error-title">503 Service Unavailable</h1><div class="lead"><p>The server is unable to handle your request right now. This is usually temporary, so please try again in a few minutes.</p></div><div class="controls"><p class="timestamp">UTC time: <span id="utc-time"></span></p><div class="actions"><button class="btn primary" onclick="location.reload()">Try again</button></div></div><a class="troubleshoot" href="https://webapp-dev-westeurope-006-stage.scm.azurewebsites.net/detectors">Troubleshoot (site owners only)</a></main><script>(function(){var t=new Date().toLocaleString(undefined,{year:"numeric",month:"2-digit",day:"2-digit",hour:"2-digit",minute:"2-digit",second:"2-digit",timeZone:"UTC",timeZoneName:"short"}),e=document.getElementById("utc-time");e&&(e.textContent=t)})();</script></body></html>
  29 |   }
  30 | 
  31 |   return (await signIn.json()).accessToken as string;
  32 | }
  33 | 
  34 | /**
  35 |  * Resolves the id of the account behind SUPERUSER_EMAIL/SUPERUSER_PASSWORD.
  36 |  *
  37 |  * The SUPERUSER_ID environment variable drifts from the credentials whenever the shared test
  38 |  * account is recreated, which silently disables the "don't touch the superuser" guards. Deriving
  39 |  * the id from the credentials keeps those guards correct. Cached for the lifetime of the worker.
  40 |  */
  41 | export async function getSuperuserId(): Promise<string> {
  42 |   if (cachedSuperuserId) return cachedSuperuserId;
  43 | 
  44 |   const context = await request.newContext({
  45 |     baseURL: process.env.apiURL,
  46 |     extraHTTPHeaders: {
  47 |       'Content-Type': 'application/json; charset=utf-8',
  48 |       Referer: `${process.env.baseURL}/`,
  49 |     },
  50 |   });
  51 | 
  52 |   const signIn = await context.post(urls.api.signIn, {
  53 |     data: { email: process.env.SUPERUSER_EMAIL, password: process.env.SUPERUSER_PASSWORD },
  54 |   });
  55 |   if (!signIn.ok()) {
  56 |     throw new Error(`Failed to sign in as superuser: ${signIn.status()} ${await signIn.text()}`);
  57 |   }
  58 |   const { accessToken } = await signIn.json();
  59 | 
  60 |   const me = await context.get(urls.api.me, { headers: { Authorization: `Bearer ${accessToken}` } });
  61 |   if (!me.ok()) {
  62 |     throw new Error(`Failed to read superuser profile: ${me.status()} ${await me.text()}`);
  63 |   }
  64 | 
  65 |   cachedSuperuserId = (await me.json()).id;
  66 |   return cachedSuperuserId as string;
  67 | }
  68 | 
```