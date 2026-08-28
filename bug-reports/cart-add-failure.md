# Bug Report - Cart Add Failure

Title:
In-stock product cannot be added to cart

Steps to Reproduce:
1. Login with a valid user account.
2. Open an in-stock product.
3. Click "Add to Cart".
4. Open the cart.

Expected Result:
The product should be added to the cart and should be visible in the cart.

Actual Result:
The product is not added to the cart.

Status:
Fail

Severity:
High

Priority:
High

Environment:
- Device: Laptop
- OS: Windows 11
- Browser: Chrome
- Environment: Staging

Evidence:
POST /cart -> 500 Internal Server Error

Finding:
The request reaches the backend, but the API returns HTTP 500.
The issue appears to be on the backend/API side.
The exact root cause has not been proven yet.
