# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: planner_4.spec.ts >> Planner - Add Product Modal >> TC:18595 - [Preserved order details] Check if order details draft is NOT preserved after refreshing/page leaving
- Location: playwright/specs/planner_4.spec.ts:2791:7

# Error details

```
Error: Both Guerrillamail and Mail.tm are unavailable. Cannot proceed with email operations.
```

# Page snapshot

```yaml
- generic [ref=e1]:
  - generic [ref=e3]:
    - generic [ref=e4]: You're on DEVELOPMENT OR STAGE
    - generic [ref=e6]:
      - img [ref=e7] [cursor=pointer]
      - menu [ref=e14]:
        - menuitem "Overview" [ref=e15] [cursor=pointer]:
          - link "Overview" [ref=e17]:
            - /url: /apps/overview
        - menuitem "Order" [ref=e18] [cursor=pointer]:
          - link "Order" [ref=e20]:
            - /url: /apps/order
        - menuitem "Scout" [ref=e21] [cursor=pointer]:
          - link "Scout" [ref=e23]:
            - /url: https://www.natutecscout.com/apps/scout
        - menuitem "Organization" [ref=e24] [cursor=pointer]:
          - link "Organization" [ref=e26]:
            - /url: /apps/organization
        - menuitem "Admin" [ref=e27] [cursor=pointer]:
          - link "Admin" [ref=e29]:
            - /url: /apps/admin
      - generic [ref=e30]:
        - generic [ref=e31]: AGRICOLA SUAGO, S.L.
        - generic [ref=e32] [cursor=pointer]:
          - img "user" [ref=e33]:
            - img [ref=e34]
          - text: Superuser for autotests
    - generic [ref=e36]:
      - complementary [ref=e38]:
        - menu [ref=e40]:
          - menuitem "swap Side Effects" [ref=e41] [cursor=pointer]:
            - img "swap" [ref=e42]:
              - img [ref=e43]
            - link "Side Effects" [ref=e46]:
              - /url: /apps/protect/side-effects
          - menuitem "Visit reports" [ref=e47] [cursor=pointer]:
            - img [ref=e48]
            - link "Visit reports" [ref=e54]:
              - /url: /apps/protect/visit-reports
          - menuitem "search Solution finder" [ref=e55] [cursor=pointer]:
            - img "search" [ref=e56]:
              - img [ref=e57]
            - link "Solution finder" [ref=e60]:
              - /url: /apps/protect/solution-finder
        - generic [ref=e61] [cursor=pointer]:
          - menu [ref=e62]:
            - menuitem "Info center" [ref=e63]:
              - img [ref=e65]
              - link "Info center" [ref=e72]:
                - /url: https://koppertone.productfruits.help/en
                - generic [ref=e73]: Info center
                - img [ref=e74]
          - img "left" [ref=e77]:
            - img [ref=e78]
      - main [ref=e80]:
        - generic [ref=e81]:
          - generic [ref=e82]:
            - generic [ref=e83]:
              - generic [ref=e85]: Beneficial
              - button "Select product" [ref=e86] [cursor=pointer]:
                - generic [ref=e87]: Select product
            - generic [ref=e88]:
              - generic [ref=e90]: Active ingredient
              - button "Select product" [ref=e91] [cursor=pointer]:
                - generic [ref=e92]: Select product
          - generic [ref=e93]:
            - generic "Side Effects" [ref=e97]
            - generic [ref=e98]:
              - generic [ref=e100]:
                - img [ref=e103]
                - generic [ref=e105]: Nothing has been selected yet
                - generic [ref=e106]: Select one or more beneficials and active ingredients to show side effects.
              - button "Digital Assistant" [ref=e108] [cursor=pointer]:
                - img [ref=e109]
                - generic [ref=e114]: Digital Assistant
            - generic [ref=e117]: All rights reserved. © Koppert 2026
  - generic [active]:
    - generic:
      - generic:
        - button "Open Privacy Settings" [ref=e118] [cursor=pointer]:
          - img [ref=e120]
        - dialog "Privacy Settings" [ref=e125]:
          - generic [ref=e129]:
            - generic [ref=e131]:
              - img [ref=e134]
              - heading "Privacy Settings" [level=1] [ref=e137]
              - generic [ref=e140]: This site uses third-party website tracking technologies to provide and continually improve our services, and to display advertisements according to users' interests. I agree and may revoke or change my consent at any time with effect for the future.
              - generic [ref=e141]:
                - generic [ref=e142]:
                  - link "Privacy Policy" [ref=e143] [cursor=pointer]:
                    - /url: https://www.koppert.com/privacy-statement/
                  - link "Cookie Statement" [ref=e144] [cursor=pointer]:
                    - /url: https://www.koppert.com/cookie-statement/
                - button "More Information" [ref=e146] [cursor=pointer]:
                  - generic [ref=e147]: More Information
            - generic [ref=e149]:
              - generic [ref=e152]:
                - generic [ref=e153] [cursor=pointer]: Marketing
                - switch "Marketing" [ref=e154] [cursor=pointer]:
                  - img [ref=e155]
              - generic [ref=e164]:
                - generic [ref=e165] [cursor=pointer]: Functional
                - switch "Functional" [ref=e166] [cursor=pointer]:
                  - img [ref=e167]
              - generic [ref=e176]:
                - generic [ref=e177] [cursor=pointer]: Essential
                - switch "Essential" [checked] [disabled] [ref=e178] [cursor=pointer]:
                  - img [ref=e179]
          - generic [ref=e187]:
            - generic [ref=e189]:
              - button "Save Settings" [ref=e190] [cursor=pointer]
              - button "Accept All" [ref=e191] [cursor=pointer]
            - link "Powered by Usercentrics Consent Management" [ref=e193] [cursor=pointer]:
              - /url: https://usercentrics.com/consent-management-platform-powered-by-usercentrics/?utm_source=banner_uc&utm_medium=referral&utm_content=v2
```

# Test source

```ts
  34  |         const timeout = setTimeout(() => {
  35  |           reject(new Error('Guerrillamail health check timeout'));
  36  |         }, 5000);
  37  | 
  38  |         testInstance.on('emailAddress', () => {
  39  |           clearTimeout(timeout);
  40  |           testInstance.forgetMe();
  41  |           resolve();
  42  |         });
  43  | 
  44  |         testInstance.on('get_email_addressError', (error: any) => {
  45  |           clearTimeout(timeout);
  46  |           reject(error);
  47  |         });
  48  |       });
  49  | 
  50  |       const latency = Date.now() - startTime;
  51  |       return { provider: 'guerrillamail', isHealthy: true, latency };
  52  |     } catch (error: any) {
  53  |       const latency = Date.now() - startTime;
  54  |       console.log(`Guerrillamail health check failed: ${error.message || error}`);
  55  |       return {
  56  |         provider: 'guerrillamail',
  57  |         isHealthy: false,
  58  |         latency,
  59  |         error: error.message || 'Unknown error',
  60  |       };
  61  |     }
  62  |   }
  63  | 
  64  |   // A bare domains request: a MailTm instance would create a throwaway account, and account creation is what Mail.tm
  65  |   // rate-limits. A 429 means the service is up but throttling us - the client retries those - so it counts as healthy.
  66  |   private async checkMailTmHealth(): Promise<ProviderHealth> {
  67  |     const startTime = Date.now();
  68  |     try {
  69  |       const response = await axios.get('https://api.mail.tm/domains', { timeout: 10000, validateStatus: () => true });
  70  |       const latency = Date.now() - startTime;
  71  |       if (response.status === 429) {
  72  |         return { provider: 'mailtm', isHealthy: true, latency };
  73  |       }
  74  |       const domains = (response.data?.['hydra:member'] ?? []).filter((domain: any) => domain.isActive);
  75  |       if (response.status !== 200 || domains.length === 0) {
  76  |         throw new Error(`domains request returned ${response.status} with ${domains.length} active domains`);
  77  |       }
  78  |       return { provider: 'mailtm', isHealthy: true, latency };
  79  |     } catch (error: any) {
  80  |       const latency = Date.now() - startTime;
  81  |       console.log(`Mail.tm health check failed: ${error.message || error}`);
  82  |       return {
  83  |         provider: 'mailtm',
  84  |         isHealthy: false,
  85  |         latency,
  86  |         error: error.message || 'Unknown error',
  87  |       };
  88  |     }
  89  |   }
  90  | 
  91  |   private async getCachedHealth(provider: EmailProvider): Promise<boolean> {
  92  |     const cached = this.healthCheckCache.get(provider);
  93  |     const now = Date.now();
  94  | 
  95  |     if (cached && now - cached.timestamp < this.healthCheckTTL) {
  96  |       return cached.isHealthy;
  97  |     }
  98  | 
  99  |     const health =
  100 |       provider === 'guerrillamail' ? await this.checkGuerrillamailHealth() : await this.checkMailTmHealth();
  101 | 
  102 |     this.healthCheckCache.set(provider, {
  103 |       isHealthy: health.isHealthy,
  104 |       timestamp: now,
  105 |     });
  106 | 
  107 |     return health.isHealthy;
  108 |   }
  109 | 
  110 |   private async selectWorkingProvider(): Promise<EmailProvider> {
  111 |     if (this.activeProvider) {
  112 |       return this.activeProvider;
  113 |     }
  114 | 
  115 |     console.log('Checking provider health...');
  116 | 
  117 |     // Mail.tm goes first: since November 2026 Guerrillamail stores Koppert's emails (sent through SendGrid) with an
  118 |     // empty body, while its API stays up, so its health check passes and every activation link is lost.
  119 |     const mailtmHealthy = await this.getCachedHealth('mailtm');
  120 |     if (mailtmHealthy) {
  121 |       console.log('Mail.tm is healthy - using it');
  122 |       this.activeProvider = 'mailtm';
  123 |       return 'mailtm';
  124 |     }
  125 | 
  126 |     console.log('Mail.tm is down, checking Guerrillamail...');
  127 |     const guerrillaHealthy = await this.getCachedHealth('guerrillamail');
  128 |     if (guerrillaHealthy) {
  129 |       console.log('Guerrillamail is healthy - using it');
  130 |       this.activeProvider = 'guerrillamail';
  131 |       return 'guerrillamail';
  132 |     }
  133 | 
> 134 |     throw new Error('Both Guerrillamail and Mail.tm are unavailable. Cannot proceed with email operations.');
      |           ^ Error: Both Guerrillamail and Mail.tm are unavailable. Cannot proceed with email operations.
  135 |   }
  136 | 
  137 |   async generateUniqEmail(): Promise<string> {
  138 |     const provider = await this.selectWorkingProvider();
  139 | 
  140 |     if (provider === 'guerrillamail') {
  141 |       return guerrillaEmailHelper.generateUniqEmail();
  142 |     } else {
  143 |       return await mailTmEmailHelper.generateUniqEmail();
  144 |     }
  145 |   }
  146 | 
  147 |   async getLetter(emailUser: string, subject: EmailSubject = 'Activate Your Account'): Promise<string | null> {
  148 |     const provider = this.detectProvider(emailUser);
  149 | 
  150 |     if (provider === 'guerrillamail') {
  151 |       const letter = await guerrillaEmailHelper.getLetter(emailUser, subject);
  152 |       if (letter !== null && letter.replace(/<\/?pre>/g, '').trim() === '') {
  153 |         throw new Error(
  154 |           `Guerrillamail received "${subject}" for ${emailUser} with an empty body - it drops the body of Koppert's ` +
  155 |             'emails, so links in them cannot be read. Use a Mail.tm address instead.',
  156 |         );
  157 |       }
  158 |       return letter;
  159 |     } else {
  160 |       return await mailTmEmailHelper.getLetter(emailUser, subject);
  161 |     }
  162 |   }
  163 | 
  164 |   async getEmailCountBySubject(emailUser: string, subject: EmailSubject): Promise<number> {
  165 |     const provider = this.detectProvider(emailUser);
  166 | 
  167 |     if (provider === 'guerrillamail') {
  168 |       return await guerrillaEmailHelper.getEmailCountBySubject(emailUser, subject);
  169 |     } else {
  170 |       return await mailTmEmailHelper.getEmailCountBySubject(emailUser, subject);
  171 |     }
  172 |   }
  173 | 
  174 |   async getAllEmailSubjects(emailUser: string): Promise<string[]> {
  175 |     const provider = this.detectProvider(emailUser);
  176 | 
  177 |     if (provider === 'guerrillamail') {
  178 |       return await guerrillaEmailHelper.getAllEmailSubjects(emailUser);
  179 |     } else {
  180 |       return await mailTmEmailHelper.getAllEmailSubjects(emailUser);
  181 |     }
  182 |   }
  183 | 
  184 |   async verifyEmailCountBySubject(
  185 |     emailUser: string,
  186 |     subject: EmailSubject,
  187 |     expectedCount: number,
  188 |     timeoutMs: number = 60000,
  189 |   ): Promise<number> {
  190 |     const provider = this.detectProvider(emailUser);
  191 | 
  192 |     if (provider === 'guerrillamail') {
  193 |       return await guerrillaEmailHelper.verifyEmailCountBySubject(emailUser, subject, expectedCount, timeoutMs);
  194 |     } else {
  195 |       return await mailTmEmailHelper.verifyEmailCountBySubject(emailUser, subject, expectedCount, timeoutMs);
  196 |     }
  197 |   }
  198 | 
  199 |   getVerificationLink(emailResponse: string): string | null {
  200 |     if (this.activeProvider === 'guerrillamail') {
  201 |       return guerrillaEmailHelper.getVerificationLink(emailResponse);
  202 |     } else {
  203 |       return mailTmEmailHelper.getVerificationLink(emailResponse);
  204 |     }
  205 |   }
  206 | 
  207 |   getResetPasswordLink(emailHtmlText: string): string | null {
  208 |     if (this.activeProvider === 'guerrillamail') {
  209 |       return guerrillaEmailHelper.getResetPasswordLink(emailHtmlText);
  210 |     } else {
  211 |       return mailTmEmailHelper.getResetPasswordLink(emailHtmlText);
  212 |     }
  213 |   }
  214 | 
  215 |   getUnsubscribeLink(emailHtmlText: string): string | null {
  216 |     if (this.activeProvider === 'guerrillamail') {
  217 |       return guerrillaEmailHelper.getUnsubscribeLink(emailHtmlText);
  218 |     } else {
  219 |       return mailTmEmailHelper.getUnsubscribeLink(emailHtmlText);
  220 |     }
  221 |   }
  222 | 
  223 |   extractUserIdAndToken(verificationLink: string): { userId: string; token: string } | null {
  224 |     if (this.activeProvider === 'guerrillamail') {
  225 |       return guerrillaEmailHelper.extractUserIdAndToken(verificationLink);
  226 |     } else {
  227 |       return mailTmEmailHelper.extractUserIdAndToken(verificationLink);
  228 |     }
  229 |   }
  230 | 
  231 |   private detectProvider(email: string): EmailProvider {
  232 |     if (email.includes('@sharklasers.com') || email.includes('@guerrillamail')) {
  233 |       return 'guerrillamail';
  234 |     }
```