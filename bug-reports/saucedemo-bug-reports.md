# SauceDemo — Bug Reports

## Bug Summary

| Bug ID | Title | Account | Severity | Priority | Status |
|---|---|---|---|---|---|
| BUG-001 | All product images display the same placeholder dog photo | `problem_user` | Medium | High | Open |
| BUG-002 | Clicking Sauce Labs Backpack opens Sauce Labs Fleece Jacket | `problem_user` | High | High | Open |
| BUG-003 | Product sorting dropdown does not reorder items | `problem_user` | Medium | Medium | Open |
| BUG-004 | Three products cannot be added to cart from inventory page | `problem_user` | High | High | Open |
| BUG-005 | Last Name input overwrites First Name on Checkout, blocking purchase | `problem_user` | Critical | High | Open |

---

## Detailed Bug Reports

### BUG-001: All product images display the same placeholder dog photo
- **Environment:** Linux Mint, Google Chrome, `https://www.saucedemo.com/inventory.html`
- **Account:** `problem_user`
- **Severity:** Medium | **Priority:** High | **Status:** Open
- **Steps to Reproduce:**
  1. Log in with `problem_user` / `secret_sauce`.
  2. Observe the product images on the inventory page.
- **Expected Result:** Each product displays its own matching photo.
- **Actual Result:** All 6 products display the same dog-with-tennis-ball image.
- **Screenshot:**
  ![BUG-001 Wrong Product Images](../screenshots/bug-001-wrong-images.png)

### BUG-002: Clicking Sauce Labs Backpack opens Sauce Labs Fleece Jacket
- **Environment:** Linux Mint, Google Chrome, `https://www.saucedemo.com/inventory.html`
- **Account:** `problem_user`
- **Severity:** High | **Priority:** High | **Status:** Open
- **Steps to Reproduce:**
  1. Log in with `problem_user` / `secret_sauce`.
  2. Click on the **Sauce Labs Backpack** product title.
- **Expected Result:** The product detail page for **Sauce Labs Backpack** ($29.99) opens.
- **Actual Result:** The app redirects to `inventory-item.html?id=5` and displays **Sauce Labs Fleece Jacket** ($49.99).
- **Screenshot:**
  ![BUG-002 Wrong Product Detail Page](../screenshots/bug-002-wrong-product-detail.png)

### BUG-003: Product sorting dropdown does not reorder items
- **Environment:** Linux Mint, Google Chrome, `https://www.saucedemo.com/inventory.html`
- **Account:** `problem_user`
- **Severity:** Medium | **Priority:** Medium | **Status:** Open
- **Steps to Reproduce:**
  1. Log in with `problem_user` / `secret_sauce`.
  2. Click the sort dropdown in the top-right corner of the inventory page.
  3. Select `Name (Z to A)`, `Price (low to high)`, or `Price (high to low)`.
- **Expected Result:** The product list reorders according to the selected sort option, and the dropdown label updates.
- **Actual Result:** The dropdown remains stuck on `Name (A to Z)` and the product order never changes.
- **Screenshot:** N/A (functional/state issue verified manually).

### BUG-004: Three products cannot be added to cart from inventory page
- **Environment:** Linux Mint, Google Chrome, `https://www.saucedemo.com/inventory.html`
- **Account:** `problem_user`
- **Severity:** High | **Priority:** High | **Status:** Open
- **Steps to Reproduce:**
  1. Log in with `problem_user` / `secret_sauce`.
  2. Click **Add to cart** on all 6 products on the inventory page.
- **Expected Result:** All 6 products are added to the cart, buttons change to **Remove**, and the cart badge shows `6`.
- **Actual Result:** Only 3 products (*Sauce Labs Backpack*, *Sauce Labs Bike Light*, and *Sauce Labs Onesie*) are added. The other 3 (*Sauce Labs Bolt T-Shirt*, *Sauce Labs Fleece Jacket*, and *Test.allTheThings() T-Shirt (Red)*) remain stuck on **Add to cart**.
- **Screenshot:**
  ![BUG-004 Broken Add to Cart Buttons](../screenshots/bug-004-broken-cart-buttons.png)

### BUG-005: Last Name input overwrites First Name on Checkout, blocking purchase
- **Environment:** Linux Mint, Google Chrome, `https://www.saucedemo.com/checkout-step-one.html`
- **Account:** `problem_user`
- **Severity:** Critical | **Priority:** High | **Status:** Open
- **Steps to Reproduce:**
  1. Log in with `problem_user` / `secret_sauce`.
  2. Add an available item to the cart and navigate to **Cart → Checkout**.
  3. Type a value into **First Name**.
  4. Click into **Last Name** and type a value.
  5. Enter a **Zip/Postal Code** and click **Continue**.
- **Expected Result:** Text entered into **Last Name** populates the Last Name field, and clicking **Continue** proceeds to Checkout Step Two.
- **Actual Result:** Text typed into **Last Name** overwrites the **First Name** field, leaving **Last Name** empty. Clicking **Continue** fails with `Error: Last Name is required`.
- **Screenshot:**
  ![BUG-005 Checkout Last Name Overwrites First Name](../screenshots/bug-005-checkout-lastname.png)
