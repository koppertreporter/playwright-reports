# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: lagBuster.spec.ts >> Planner - Lag Buster >> TC:14329 - Check if 'Your changes were discarded' modal appears after order Deleting for the SAME location
- Location: playwright/specs/lagBuster.spec.ts:1042:7

# Error details

```
Error: expect(locator).not.toHaveValue(expected) failed

Locator:  locator('input[data-testid="orderable-cell:Pherodis Halyomorpha halys (bag with 2 capsules):2027-01-15"]')
Expected: not "7"
Received: "7"
Timeout:  30000ms

Call log:
  - Expect "not toHaveValue" with timeout 30000ms
  - waiting for locator('input[data-testid="orderable-cell:Pherodis Halyomorpha halys (bag with 2 capsules):2027-01-15"]')
    64 × locator resolved to <input value="7" type="text" inputmode="numeric" class="sc-ePDLzJ hXDelN" data-testid="orderable-cell:Pherodis Halyomorpha halys (bag with 2 capsules):2027-01-15"/>
       - unexpected value "7"

```

```yaml
- textbox: "7"
```

# Test source

```ts
  1086 |       // Dismiss any leftover modal (success / congratulations / first-order tutorial) that may
  1087 |       // have been triggered by the previous interaction — these intercept clicks on planner cells.
  1088 |       const visibleModal = page.locator('.ant-modal-wrap:visible').first();
  1089 |       if (await visibleModal.isVisible({ timeout: 500 }).catch(() => false)) {
  1090 |         const closeBtn = visibleModal
  1091 |           .locator('button.ant-btn-circle, button.ant-modal-close, button:has-text("Close")')
  1092 |           .first();
  1093 |         await closeBtn.click({ timeout: 2000 }).catch(() => {});
  1094 |         await visibleModal.waitFor({ state: 'hidden', timeout: 5000 }).catch(() => {});
  1095 |       }
  1096 | 
  1097 |       const inp = page.locator(`input[data-testid="${testId}"]`);
  1098 |       await inp.scrollIntoViewIfNeeded();
  1099 |       await inp.click();
  1100 |       await inp.fill(String(createdCells.length === 0 ? 7 : 9));
  1101 |       await inp.press('Tab');
  1102 |       await page.waitForTimeout(500);
  1103 |       createdCells.push(testId);
  1104 |       if (createdCells.length >= 2) break;
  1105 |     }
  1106 |     expect(createdCells.length, 'Expected at least 2 empty cells for same product').toBeGreaterThanOrEqual(2);
  1107 | 
  1108 |     await plannerPage.clickOrderButton(page);
  1109 |     await page.waitForTimeout(1000);
  1110 |     await expect(planner.orderConfirmationModal).toBeVisible({ timeout: 10000 });
  1111 |     await planner.orderConfirmationModalConfirmButton.click();
  1112 |     await expect(planner.orderConfirmationModal).not.toBeVisible({ timeout: 10000 });
  1113 |     await page.waitForTimeout(3000);
  1114 |     await plannerPage.closeFirstOrderCongratulationsModalIfVisible(page);
  1115 |     await page.waitForTimeout(2000);
  1116 | 
  1117 |     const targetTestId = createdCells[0];
  1118 |     const targetTestId2 = createdCells[1];
  1119 | 
  1120 |     const { context2, page2, planner2 } = await setupClient2(browser, user1, locationName);
  1121 | 
  1122 |     // Scroll Client 2 planner to show both target date cells (may be in future weeks)
  1123 |     const scrollRight = page2.locator('[data-testid^="scroll-right"]').first();
  1124 |     for (let scrollAttempt = 0; scrollAttempt < 15; scrollAttempt++) {
  1125 |       const cell1 = await page2.locator(`input[data-testid="${targetTestId}"]`).count();
  1126 |       const cell2 = await page2.locator(`input[data-testid="${targetTestId2}"]`).count();
  1127 |       if (cell1 > 0 && cell2 > 0) break;
  1128 |       const arrowVisible = await scrollRight
  1129 |         .waitFor({ state: 'visible', timeout: 3000 })
  1130 |         .then(() => true)
  1131 |         .catch(() => false);
  1132 |       if (!arrowVisible) break;
  1133 |       await scrollRight.click({ timeout: 5000 }).catch(() => {});
  1134 |       await page2.waitForTimeout(1000);
  1135 |     }
  1136 | 
  1137 |     // Step 3: Client 1 deletes the first cell by setting qty to 0
  1138 |     await scrollPlannerToCells(page, [targetTestId, targetTestId2]);
  1139 |     const targetInput = page.locator(`input[data-testid="${targetTestId}"]`);
  1140 |     await targetInput.scrollIntoViewIfNeeded();
  1141 |     await targetInput.click();
  1142 |     const savedVal = (await targetInput.inputValue()).trim();
  1143 |     expect(savedVal, 'Cell should have saved value 7 before deletion').toBe('7');
  1144 |     await targetInput.fill('0');
  1145 |     await targetInput.press('Tab');
  1146 |     await page.waitForTimeout(2000);
  1147 | 
  1148 |     const deletingModal = planner.deletingQuantitiesModal;
  1149 |     let deletionModalAppeared = false;
  1150 |     try {
  1151 |       await expect(deletingModal).toBeVisible({ timeout: 5000 });
  1152 |       deletionModalAppeared = true;
  1153 |     } catch {
  1154 |       // Modal may appear after clicking Order instead
  1155 |     }
  1156 | 
  1157 |     if (deletionModalAppeared) {
  1158 |       await planner.deletingQuantitiesModalConfirmButton.click();
  1159 |       await expect(deletingModal).not.toBeVisible({ timeout: 10000 });
  1160 |       await page.waitForTimeout(2000);
  1161 |     } else {
  1162 |       await plannerPage.clickOrderButton(page);
  1163 |       await page.waitForTimeout(1000);
  1164 |       try {
  1165 |         await expect(deletingModal).toBeVisible({ timeout: 5000 });
  1166 |         await planner.deletingQuantitiesModalConfirmButton.click();
  1167 |         await expect(deletingModal).not.toBeVisible({ timeout: 10000 });
  1168 |         await page.waitForTimeout(1000);
  1169 |       } catch {
  1170 |         // No deletion modal after Order click either
  1171 |       }
  1172 |       const confirmModal = planner.orderConfirmationModal;
  1173 |       try {
  1174 |         await expect(confirmModal).toBeVisible({ timeout: 5000 });
  1175 |         await planner.orderConfirmationModalConfirmButton.click();
  1176 |         await expect(confirmModal).not.toBeVisible({ timeout: 10000 });
  1177 |       } catch {
  1178 |         // No confirmation modal
  1179 |       }
  1180 |       await plannerPage.closeFirstOrderCongratulationsModalIfVisible(page);
  1181 |       await page.waitForTimeout(2000);
  1182 |     }
  1183 | 
  1184 |     // Wait for client 2 to sync the deletion
  1185 |     const syncCell = page2.locator(`input[data-testid="${targetTestId}"]`);
> 1186 |     await expect(syncCell).not.toHaveValue('7', { timeout: 30000 });
       |                                ^ Error: expect(locator).not.toHaveValue(expected) failed
  1187 |     const modalVisibleAfterStep3 = await planner2.changesDiscardedModal.isVisible({ timeout: 5000 }).catch(() => false);
  1188 |     expect(modalVisibleAfterStep3, 'Step 3: Modal should NOT appear when Client 2 has no changes').toBe(false);
  1189 | 
  1190 |     // Step 5: Client 2 edits the second cell (unsaved), Client 1 deletes same cell
  1191 |     const targetInputClient2 = page2.locator(`input[data-testid="${targetTestId2}"]`);
  1192 |     await targetInputClient2.scrollIntoViewIfNeeded();
  1193 |     await targetInputClient2.click();
  1194 |     await targetInputClient2.fill('5');
  1195 |     await page2.waitForTimeout(1000);
  1196 | 
  1197 |     const targetInput2Client1 = page.locator(`input[data-testid="${targetTestId2}"]`);
  1198 |     await page.waitForTimeout(2000);
  1199 |     await scrollPlannerToCells(page, [targetTestId2]);
  1200 |     await targetInput2Client1.scrollIntoViewIfNeeded();
  1201 |     await targetInput2Client1.click({ force: true });
  1202 |     await targetInput2Client1.fill('0', { force: true });
  1203 |     await targetInput2Client1.press('Tab');
  1204 |     await page.waitForTimeout(2000);
  1205 | 
  1206 |     const deletingModal2 = planner.deletingQuantitiesModal;
  1207 |     let deletion2ModalAppeared = false;
  1208 |     try {
  1209 |       await expect(deletingModal2).toBeVisible({ timeout: 5000 });
  1210 |       deletion2ModalAppeared = true;
  1211 |     } catch {
  1212 |       // Modal may appear after clicking Order
  1213 |     }
  1214 | 
  1215 |     if (deletion2ModalAppeared) {
  1216 |       await planner.deletingQuantitiesModalConfirmButton.click();
  1217 |       await expect(deletingModal2).not.toBeVisible({ timeout: 10000 });
  1218 |       await page.waitForTimeout(2000);
  1219 |     } else {
  1220 |       await plannerPage.clickOrderButton(page);
  1221 |       await page.waitForTimeout(1000);
  1222 |       try {
  1223 |         await expect(deletingModal2).toBeVisible({ timeout: 5000 });
  1224 |         await planner.deletingQuantitiesModalConfirmButton.click();
  1225 |         await expect(deletingModal2).not.toBeVisible({ timeout: 10000 });
  1226 |         await page.waitForTimeout(1000);
  1227 |       } catch {
  1228 |         // No deletion modal
  1229 |       }
  1230 |       const confirmModal2 = planner.orderConfirmationModal;
  1231 |       try {
  1232 |         await expect(confirmModal2).toBeVisible({ timeout: 5000 });
  1233 |         await planner.orderConfirmationModalConfirmButton.click();
  1234 |         await expect(confirmModal2).not.toBeVisible({ timeout: 10000 });
  1235 |       } catch {
  1236 |         // No confirmation modal
  1237 |       }
  1238 |       await plannerPage.closeFirstOrderCongratulationsModalIfVisible(page);
  1239 |       await page.waitForTimeout(2000);
  1240 |     }
  1241 | 
  1242 |     await verifyDiscardedModal(page2, planner2, locationName);
  1243 | 
  1244 |     // The row stays with an empty cell. Client 2 opened the planner after the order was placed, which is when stage
  1245 |     // removes the row instead (bug 25878), so this fails until that is fixed.
  1246 |     await expect(targetInputClient2, 'Step 5: the row should stay with an empty cell (bug 25878)').toBeVisible();
  1247 |     const client2ValueAfterDiscard = await targetInputClient2.inputValue();
  1248 |     expect(client2ValueAfterDiscard, 'Step 5: qty=5 should disappear from Client 2 input after modal').not.toBe('5');
  1249 | 
  1250 |     // Multi-context trace recording can surface ENOENT errors when closing context2 mid-test
  1251 |     // (Playwright tries to copy per-context trace files that have already been cleaned). The
  1252 |     // assertions are complete; swallow any close-time errors so they don't mark the test failed.
  1253 |     try {
  1254 |       await Promise.race([context2.close(), new Promise((resolve) => setTimeout(resolve, 5000))]);
  1255 |     } catch {
  1256 |       // Ignore; the test's assertions have already passed.
  1257 |     }
  1258 |   });
  1259 | 
  1260 |   test(`TC:14342 - Check 'Your changes were discarded' modal after order Creating + Order Details for the DIFFERENT locations`, async ({
  1261 |     page,
  1262 |     browser,
  1263 |   }) => {
  1264 |     const user1 = await ordersPage.setupOrdererUserWithEnterpriseAccess(page, corpnav, ENTERPRISE_WITH_DATA_ID);
  1265 |     userIdsToDelete.push(user1.userId);
  1266 |     // This test needs a free cell in each of two locations, so it cannot reuse the once-per-file cleanup.
  1267 |     await cleanupOrdersIfNeeded(ENTERPRISE_WITH_DATA_ID, true);
  1268 | 
  1269 |     await page.goto(urls.orderPlanner);
  1270 |     await expect(planner.orderModeToggle).toBeVisible({ timeout: 30000 });
  1271 |     await page.waitForTimeout(3000);
  1272 | 
  1273 |     // Discover two distinct locations for this enterprise.
  1274 |     await planner.locationsDropdown.click();
  1275 |     await expect(planner.locationsDropdownPanel).toBeVisible({ timeout: 10000 });
  1276 |     const allOptions = planner.locationsOptions;
  1277 |     const optionsCount = await allOptions.count();
  1278 |     const locationNames: string[] = [];
  1279 |     for (let i = 0; i < optionsCount; i++) {
  1280 |       const label = await allOptions.nth(i).getAttribute('label');
  1281 |       const text = (label || (await allOptions.nth(i).textContent()) || '').replace(/✓/g, '').trim();
  1282 |       if (text && text.toLowerCase() !== 'select all') {
  1283 |         locationNames.push(text);
  1284 |         if (locationNames.length === 2) break;
  1285 |       }
  1286 |     }
```