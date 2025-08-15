# Unpoly performance issue reproduction

Steps:
1. Load the page `index.html`. It loads with unpoly enabled. Notice how the page chugs.
2. COmment out unpoly imports inside the `head` element in `index.html`.
3. Reload the page. Notice how the page load is now instant.
