# Manual QA Test Report – SauceDemo (Swag Labs)

- *Application URL:* https://www.saucedemo.com
- *Test Type:* Exploratory & Functional Manual Testing
- *Environment:* Desktop Browser (Windows 11)
- *Tester:* Zeynep Kucukkeskin

---

## 1. Confirmed Bugs (Reproducible)

### BUG-001: Dynamic Catalog items cannot be opened or added to cart (no product detail navigation or "Add to cart" button)
- *Severity:* High
- *Priority:* High
- *Area:* Navigation Menu > Dynamic Catalog / Deep Lazy Load (dynamic-catalog-lazy-load.html)
- *Steps to Reproduce:*
  1. Log in to Swag Labs (standard_user).
  2. Open the menu and select *Dynamic Catalog* (and *Deep Lazy Load*).
  3. Click on a product card, image, or title (such as Sauce Labs Bolt T-Shirt (XS) or Sauce Labs Fleece Jacket variants) and check for an *Add to cart* button.
- *Expected Result:* Users should be able to open product details or click an *Add to cart* button to purchase items (including specific size variants like XS or XL).
- *Actual Result:* Clicking product cards or images does not open a product page (browser treats them as static images/cards), and no *Add to cart* button is displayed on Dynamic Catalog items.
- *Evidence:* ![BUG-001 Dynamic Catalog](screenshot1-bug01-dynamic-catalog.png)

---

### BUG-002: Product quantity (QTY) cannot be updated in the Shopping Cart
- *Severity:* Medium
- *Priority:* Medium
- *Area:* Your Cart (cart.html)
- *Steps to Reproduce:*
  1. From *All Items, click **Add to cart* on a product (e.g., Sauce Labs Fleece Jacket).
  2. Navigate to *Your Cart*.
  3. Try to change the quantity (1) under *QTY* or add another unit of the same item.
- *Expected Result:* Users should be able to update item quantity in the cart or add multiple units.
- *Actual Result:* *QTY* remains fixed at 1 with no editable input or quantity controls, and the product button only shows *Remove*.
- *Evidence:* ![BUG-002 Cart Quantity](screenshot2-bug02-cart-qty.png)

---

### BUG-003: Product size options missing for apparel items in the main catalog ("All Items")
- *Severity:* Medium
- *Priority:* Low
- *Area:* Inventory / Product Listing (inventory.html)
- *Steps to Reproduce:*
  1. Log in and open *All Items*.
  2. Add an apparel item such as *Sauce Labs Fleece Jacket* to the cart and proceed through checkout.
- *Expected Result:* Apparel items should allow users to select or view a size (e.g., XS, S, M, L, XL, XXL) similar to the variants listed in Dynamic Catalog.
- *Actual Result:* No size selection or size information is shown in the main catalog, cart, or checkout flow.
- *Evidence:* ![BUG-003 Missing Size](screenshot3-bug03-missing-size.png)

---

### BUG-004: Login error message text overflows outside the red alert container
- *Severity:* Low
- *Priority:* Low
- *Area:* Login Page (index.html)
- *Steps to Reproduce:*
  1. Open the login page and enter invalid credentials.
  2. Click *Login* and inspect the red error banner.
- *Expected Result:* Error text should fit cleanly inside the red alert container.
- *Actual Result:* The top line of the error text overflows above the top edge of the red container.
- *Evidence:* ![BUG-004 Login Error UI](screenshot4-bug04-login-error-ui.png)

---

### BUG-005: Raw code function text displayed in "Sauce Labs Backpack" product description
- *Severity:* Low
- *Priority:* Low
- *Area:* Inventory / Cart / Checkout Overview
- *Steps to Reproduce:*
  1. View *Sauce Labs Backpack* in *All Items, **Your Cart, or **Checkout Overview*.
- *Expected Result:* Clean, natural product copy without raw code syntax.
- *Actual Result:* Description starts with carry.allTheThings()....
- *Evidence:* ![BUG-005 Description Text](screenshot5-bug05-description-text.png)

---

### BUG-006: Ordered apparel size is missing from the generated Order PDF
- *Severity:* Low
- *Priority:* Low
- *Area:* Order Confirmation / Generated Order PDF
- *Steps to Reproduce:*
  1. Complete checkout for an item (e.g., Sauce Labs Fleece Jacket).
  2. Click *Generate PDF order* on the confirmation screen and open the downloaded PDF.
- *Expected Result:* Order summary/PDF should include clear item details (and size information where applicable).
- *Actual Result:* The generated PDF lists only the item name (e.g., Sauce Labs Fleece Jacket) and price without size details.
- *Evidence:* ![BUG-006 Order PDF](screenshot6-bug06-order-pdf.png)

---

## 2. UX & Improvement Suggestions

### UX-001: Display tax-excluded notice before Checkout Overview
- *Area:* Inventory & Cart Pages
- *Observation:* Pre-tax prices are shown initially while tax is added on the checkout overview screen; adding a "Prices exclude tax" note earlier would improve clarity.

### UX-002: Add a show/hide password toggle (eye icon) on the login password field
- *Area:* Login Page (index.html)
- *Observation:* There is currently no show/hide password icon in the password input field. Adding a toggle button would let users check typed or long passwords before submitting.

---

## 3. Positive Observations & Intermittent Notes

- *Cart Persistence (Passed):* Navigating away from the cart and returning keeps added items in the cart (cart.html), which works reliably.
- *Last Name Input (checkout-step-one.html):* Failed to accept autofill/input on the first attempt, then worked on retry.
- *Finish Button (checkout-step-two.html):* Did not respond on the first attempt, then completed the order (Thank you for your order!) and generated the order PDF after re-entering the flow.
