# Smoke Test Cases — SauceDemo (Swag Labs)

**URL:** https://www.saucedemo.com/  
**Tester:** Anupam Tripathi  
**Date:** 2026-12-28  
**Environment:** Linux Mint, Google Chrome

| TC ID | Scenario | Steps | Expected Result | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TC-001 | Sort products by Price (low to high) | 1. Log in as `standard_user` <br> 2. Open sort dropdown <br> 3. Select `Price (low to high)` | Products reorder from lowest price ($7.99) to highest ($49.99) | Prices sorted in ascending order ($7.99 → $9.99 → $15.99 → $15.99 → $29.99 → $49.99) | Pass |
| TC-002 | Add item to cart | 1. Click `Add to cart` on `Sauce Labs Onesie` ($7.99) | Button changes to `Remove` (red) and cart icon shows badge `1` | Button changed to red `Remove` and cart badge updated to `1` | Pass |
| TC-003 | Verify cart contents | 1. Click shopping cart icon in top-right corner | Cart page displays `Sauce Labs Onesie` ($7.99, qty 1) with `Remove` and `Continue Shopping` buttons | Item appeared in cart with `Remove` and `Continue Shopping` buttons visible | Pass |
| TC-004 | Remove item from cart | 1. Click `Remove` next to `Sauce Labs Onesie` inside the cart | Item is removed from the list and the `1` badge disappears from the cart icon | Item disappeared and cart badge `1` cleared | Pass |
