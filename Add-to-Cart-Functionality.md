Overview:
Add to cart is an option which allows the customers to buy multiple types of product at once the way we do it at a physical store. Add to cart allows the customer to vary the quantities as per requirements without completing the payments.

Test Strategy:
QA Entry Criteria:
- QA will be sharing a Code Drop Template with dev to share details of the feature/web lab etc Link
- Unit test report should be shared by DEV with greater than 90% pass percentage
- Sing-off on test cases by stake holders
QA Exit Criteria:
- Functional Blockers are resolved and regressed
- All defects opened should be fixed and closed
- No bugs should remain marked QA BLOCKER or LAUNCH BLOCKER
- All E2E test cases are executed by QA team and signed off
- All stake holders signed off the E2E test scenarios

Test Cases – Functional Testing:
Positive Test cases:
1.	Verify the add to cart button is clickable or not.
2.	Verify that user can add/remove the products to/from cart.
3.	Verify if the product quantity can be increased/decreased.
4.	Verify if the same product with variations (colors or size) can be added to cart.
5.	Verify if the products from different categories can be added to cart.
6.	Verify if the items in the cart are displayed with correct names, images, and prices
7.	Verify if the items in the cart are clickable, and the links lead to corresponding product pages.
8.	Verify if the order price updates when a user adds/removes an item to/from the cart.
9.	Verify if user can save items for later purchase. 
10.	Verify the cart page by adding/removing the discounts by coupons.
11.	Verify by adding the multiple products and check the calculations total and subtotal are being displayed correctly.

12.	Verify if price alterations, like vouchers, discounts, special offers, etc. are automatically updates into the total price.
13.	Verify the check box of gift wrapping the product is clickable or not for applicable items.
14.	Verify by refreshing the cart page.
15.	Verify by clicking on the checkout button whether it takes to order/payment page.

Negative Test cases:
1.	Verify if user closes a tab with a shopping cart, the items should remain in the cart.
2.	Verify if an item is out of stock and user cannot add it to the cart.
3.	Verify the cart for the out of stock scenarios by increasing products until it reaches out of stock.
4.	Verify if user removes all items from the cart, nothing is displayed and the total price equated to zero. 
5.	Verify if the user closes the payment portal or on unsuccessful payment the user has to be redirected to cart and the selected items should remain in the cart.
6.	Verify if the cart is empty when the order is placed/purchased.
