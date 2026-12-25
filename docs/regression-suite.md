# Regression Test Suite — nopCommerce (IT 3006)

This suite defines **15 regression test cases** selected for the local nopCommerce instance (`http://localhost/`). It includes **11 positive** and **4 negative** scenarios covering account management, catalog and search, cart and wishlist, checkout, and profile updates.

| ID | Test Case Title | Type | Why It Is in the Regression Scope |
| :--- | :--- | :--- | :--- |
| TC-01 | Register a new customer account with valid details | Positive | Core onboarding flow required for registered customer actions and order tracking. |
| TC-02 | Attempt registration with an existing email or invalid password | Negative | Verifies input validation and prevents duplicate accounts or invalid credentials. |
| TC-03 | Log in with valid registered credentials | Positive | Primary authentication flow required to access personal data and order history. |
| TC-04 | Attempt login with wrong password or unknown email | Negative | Ensures invalid credentials are rejected cleanly without granting session access. |
| TC-05 | Browse a product category and open a product details page | Positive | Main storefront navigation path for inspecting product information, pricing, and options. |
| TC-06 | Search for an existing product by keyword | Positive | High-frequency discovery flow; changes to catalog or search can easily break results. |
| TC-07 | Search with a non-matching term or invalid/short query | Negative | Confirms graceful handling and clear feedback when no matching products exist. |
| TC-08 | Add a product to the shopping cart from the product page | Positive | Essential bridge between product browsing and checkout; updates cart state and totals. |
| TC-09 | Update product quantity in the shopping cart | Positive | Cart quantity changes frequently introduce subtotal or total calculation regressions. |
| TC-10 | Remove a product from the shopping cart | Positive | Verifies item deletion and accurate cart state updates, including returning to empty cart. |
| TC-11 | Attempt checkout with an empty cart or missing required checkout fields | Negative | Prevents invalid orders and guards against unhandled errors during checkout steps. |
| TC-12 | Complete a standard checkout order flow | Positive | Most business-critical end-to-end flow in an e-commerce application. |
| TC-13 | Add a product to the wishlist and view it | Positive | Tests secondary state-changing feature tied to user session and product availability. |
| TC-14 | Update customer profile or address information | Positive | Ensures user/address changes persist properly for future orders and account views. |
| TC-15 | Log out of the customer account and verify signed-out state | Positive | Confirms session termination so user is no longer treated as authenticated after logout. |
