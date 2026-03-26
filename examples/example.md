## Failure

Old Locator:
page.locator('.btn-login')

Error:
Element not found.

---

## DOM Change

<button data-testid="login-btn">Login</button>

---

## Healing Output

{
  "old_locator": ".btn-login",
  "new_locator": "page.getByTestId('login-btn')",
  "reason": "class name changed",
  "confidence": "high"
}