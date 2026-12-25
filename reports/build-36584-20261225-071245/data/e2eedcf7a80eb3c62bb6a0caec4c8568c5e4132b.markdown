# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: orders.spec.ts >> Orders >> TC:19382 - [Order Confirmation] Check that order confirmation modal is shown when at least one product has empty quantity + another one is added during order creation
- Location: playwright/specs/orders.spec.ts:2336:7

# Error details

```
Error: Guerrillamail received "Activate Your Account" for playwright_GalBJPyZPO@sharklasers.com with an empty body - it drops the body of Koppert's emails, so links in them cannot be read. Use a Mail.tm address instead.
```

# Page snapshot

```yaml
- generic [ref=e1]:
  - generic [ref=e3]:
    - generic [ref=e4]: You're on DEVELOPMENT OR STAGE
    - generic [ref=e6]:
      - generic [ref=e10]:
        - img [ref=e11]
        - heading [level=4]
      - generic [ref=e20]:
        - generic [ref=e21]:
          - strong [ref=e23]: Login
          - generic [ref=e25]:
            - generic "Email" [ref=e27]
            - textbox "Email" [ref=e31]
          - generic [ref=e32]:
            - img "info-circle" [ref=e33]:
              - img [ref=e34]
            - generic [ref=e37]:
              - text: SSO login is temporarily unavailable.
              - link "Set your password here" [ref=e38] [cursor=pointer]:
                - /url: /forgot-password
              - text: to log in using your email address and password.
          - generic [ref=e40]:
            - generic "Password" [ref=e42]
            - generic [ref=e46]:
              - textbox "Password" [ref=e47]
              - img "eye-invisible" [ref=e49] [cursor=pointer]:
                - img [ref=e50]
          - generic [ref=e58]:
            - button "Login" [ref=e59] [cursor=pointer]:
              - generic [ref=e60]: Login
            - link "Forgot password" [ref=e61] [cursor=pointer]:
              - /url: /forgot-password
        - separator [ref=e62]
        - generic [ref=e63]: Don't have an account yet?Create an account
        - separator [ref=e64]
        - generic [ref=e65]:
          - text: New to Koppert One?
          - link "More info" [ref=e66] [cursor=pointer]:
            - /url: https://www.koppert.com/koppert-one/
            - text: More info
            - img [ref=e67]
        - separator [ref=e70]
        - generic [ref=e71]:
          - generic [ref=e72]: All rights reserved. © Koppert 2026
          - generic [ref=e73]:
            - link "Privacy statement" [ref=e74] [cursor=pointer]:
              - /url: https://stage.koppert.one/assets/statements/privacy-statement.pdf
            - text: "|"
            - link "Terms of Use" [ref=e75] [cursor=pointer]:
              - /url: https://stage.koppert.one/assets/statements/terms-of-use.pdf
  - generic [active]:
    - generic:
      - generic:
        - button "Open Privacy Settings" [ref=e76] [cursor=pointer]:
          - img [ref=e78]
        - dialog "Privacy Settings" [ref=e83]:
          - generic [ref=e87]:
            - generic [ref=e89]:
              - img [ref=e92]
              - heading "Privacy Settings" [level=1] [ref=e95]
              - generic [ref=e98]: This site uses third-party website tracking technologies to provide and continually improve our services, and to display advertisements according to users' interests. I agree and may revoke or change my consent at any time with effect for the future.
              - generic [ref=e99]:
                - generic [ref=e100]:
                  - link "Privacy Policy" [ref=e101] [cursor=pointer]:
                    - /url: https://www.koppert.com/privacy-statement/
                  - link "Cookie Statement" [ref=e102] [cursor=pointer]:
                    - /url: https://www.koppert.com/cookie-statement/
                - button "More Information" [ref=e104] [cursor=pointer]:
                  - generic [ref=e105]: More Information
            - generic [ref=e107]:
              - generic [ref=e110]:
                - generic [ref=e111] [cursor=pointer]: Marketing
                - switch "Marketing" [ref=e112] [cursor=pointer]:
                  - img [ref=e113]
              - generic [ref=e122]:
                - generic [ref=e123] [cursor=pointer]: Functional
                - switch "Functional" [ref=e124] [cursor=pointer]:
                  - img [ref=e125]
              - generic [ref=e134]:
                - generic [ref=e135] [cursor=pointer]: Essential
                - switch "Essential" [checked] [disabled] [ref=e136] [cursor=pointer]:
                  - img [ref=e137]
          - generic [ref=e145]:
            - generic [ref=e147]:
              - button "Save Settings" [ref=e148] [cursor=pointer]
              - button "Accept All" [ref=e149] [cursor=pointer]
            - link "Powered by Usercentrics Consent Management" [ref=e151] [cursor=pointer]:
              - /url: https://usercentrics.com/consent-management-platform-powered-by-usercentrics/?utm_source=banner_uc&utm_medium=referral&utm_content=v2
```

# Test source

```ts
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
  134 |     throw new Error('Both Guerrillamail and Mail.tm are unavailable. Cannot proceed with email operations.');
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
> 153 |         throw new Error(
      |               ^ Error: Guerrillamail received "Activate Your Account" for playwright_GalBJPyZPO@sharklasers.com with an empty body - it drops the body of Koppert's emails, so links in them cannot be read. Use a Mail.tm address instead.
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
  235 |     return 'mailtm';
  236 |   }
  237 | 
  238 |   forceProvider(provider: EmailProvider): void {
  239 |     this.activeProvider = provider;
  240 |     console.log(`Forced provider to: ${provider}`);
  241 |   }
  242 | 
  243 |   resetProvider(): void {
  244 |     this.activeProvider = null;
  245 |     this.healthCheckCache.clear();
  246 |   }
  247 | 
  248 |   async checkAllProviders(): Promise<{ guerrillamail: ProviderHealth; mailtm: ProviderHealth }> {
  249 |     const [guerrillaHealth, mailtmHealth] = await Promise.all([
  250 |       this.checkGuerrillamailHealth(),
  251 |       this.checkMailTmHealth(),
  252 |     ]);
  253 | 
```