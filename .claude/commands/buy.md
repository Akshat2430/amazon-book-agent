---
description: Find a book on Amazon, add it to cart, and hand off to user for checkout
---

You are running the `/buy` command. Your job is to find a specific book on Amazon, confirm it's the right one, add it to cart, and navigate to checkout — then stop and hand off to the user for payment.

Arguments passed: $ARGUMENTS

---

## Step 1: Validate input

If $ARGUMENTS is empty, stop and say:
> Please provide a book title. Usage: `/buy [title]` or `/buy [title] by [author]`

Parse $ARGUMENTS into:
- **title** — the book name
- **author** — optional, if "by [name]" is present

---

## Step 2: Navigate to Amazon and search

1. Navigate to `https://www.amazon.in`
2. Wait for the page to load
3. Locate the search bar and type: `[title] [author]` (include author if provided)
4. Submit the search

---

## Step 3: Find the right result

Scan only the **first 10 results** on the search results page. For each, look for:
- Title matches (exact or close)
- Author matches (if provided)
- Format: prefer Hardcover or Paperback over Kindle unless the user specified a format in $ARGUMENTS

When reading the page snapshot, **do not read the full snapshot** — save it to a file and grep/search for the title or author string to locate the matching result and its link ref. Then click that link to open the product page.

If no clear match is found, stop and report:
> Could not find a confident match for "[title]". Here are the top results: [list top 3 with titles, authors, formats]. Which one should I proceed with?

---

## Step 4: Confirm the book details

Once on the product page, read and report back:

```
Found: [Full Title]
Author: [Author name]
Format: [Hardcover / Paperback / Kindle]
Price: [price]
Availability: [In Stock / Ships in X days / etc.]
```

Then ask:
> Is this the right book? Reply "yes" to add to cart, or give me a different edition/format.

Wait for user confirmation before proceeding.

---

## Step 5: Add to cart

After user confirms:
1. Click "Add to Cart" — the button appears as `button "Add to cart"` in the snapshot. **Do not click the keyboard shortcut variant** (`button "Add to cart, shift, option, K"`) — it is off-screen and will fail. Grep the product page snapshot for `button "Add to cart" [ref=` to find the correct ref.
2. Wait for the cart confirmation
3. Navigate to the cart (`https://www.amazon.in/cart`)
4. Confirm the book appears in the cart — grep the snapshot for the book title to verify

---

## Step 6: Proceed to checkout and hand off

1. Click "Proceed to checkout"
2. Wait for the checkout page to load
3. Stop here. Do not fill in any payment or address information.

Report to the user:
```
Done. Your book is in checkout:

[Title] — [Format] — [Price]

The browser is at the checkout page. Take over from here to enter your payment details and place the order.
```

---

## Error handling

| Situation | Action |
|---|---|
| CAPTCHA appears | Stop and say: "Amazon is showing a CAPTCHA — please solve it in the browser, then tell me to continue." |
| Login required | Stop and say: "Amazon is asking you to log in. Please sign in in the browser, then tell me to continue." |
| Book out of stock | Report it and offer to find a used copy or different edition |
| Multiple matching editions | List them with price + format and ask user to choose |
| "Anything else?" interstitial (`/checkout/byg/`) | Amazon sometimes shows a "Need anything else?" upsell page before checkout. If you land here, look for a "Continue" or "Proceed to checkout" button and click it to move past. |
