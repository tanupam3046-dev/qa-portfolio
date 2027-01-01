# SauceDemo (`visual_user`) Visual Bug Reports

**Environment:** Linux Mint, Google Chrome
**URL:** `https://www.saucedemo.com/`
**Account:** `visual_user` / `secret_sauce`

## Summary Table

| ID | Issue | Severity | Priority | Status |
| :--- | :--- | :--- | :--- | :--- |
| **BUG-006** | Multiple UI layout defects on Products inventory page (cart icon, button overflow, shifted titles, wrong image, and scrambled prices) | Medium | Medium | Open |
| **BUG-007** | Header shopping cart icon misaligned on Checkout: Your Information page | Low | Medium | Open |

## Detailed Bug Reports

### BUG-006: Multiple visual and layout glitches on inventory page
* **Steps to Reproduce:**
  1. Log in with `visual_user` / `secret_sauce`.
  2. Inspect the Products inventory page (`inventory.html`).
* **Expected Result:** All product images, titles, prices, buttons, and the header cart icon render cleanly aligned inside their containers.
* **Actual Result:** Shopping cart icon sits misaligned near the sort dropdown, Sauce Labs Backpack shows a dog photo, the Add to cart button on Test.allTheThings() T-Shirt (Red) overflows its card, Bolt T-Shirt and Fleece Jacket titles are indented, and prices are scrambled.
* **Screenshot:**
  ![BUG-006 Visual User Inventory Page](../screenshots/bug-006-visual-inventory.webp)

### BUG-007: Header shopping cart icon misaligned on checkout page
* **Steps to Reproduce:**
  1. Log in with `visual_user` / `secret_sauce`, add items to the cart, open the cart, and click Checkout (`checkout-step-one.html`).
  2. Inspect the top-right header bar.
* **Expected Result:** The shopping cart icon and badge align cleanly inside the top navigation bar without touching the bottom border.
* **Actual Result:** The cart icon (`4`) drops down and overlaps the bottom border of the header bar.
* **Screenshot:**
  ![BUG-007 Visual User Checkout Page](../screenshots/bug-007-visual-checkout.png)
