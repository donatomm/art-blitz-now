# Allow one menu item to point to a full web address

## What I found
- The admin Menu tab already accepts any text in the link field, so you can type a full address like `https://example.com` today. No admin change is needed.
- The problem is on the website: the menu treats every link as a page inside your site. A full address would be turned into a broken internal page (e.g. `octowonders.com/https://example.com`).

## Change
- Only `src/components/Navigation.tsx`.
- If a menu link starts with `http://` or `https://`, show it as a normal external link (desktop and phone menu). Opening behaviour (same tab or new tab) as you choose.
- Every link that starts with `/` keeps working exactly as today. Existing menu items, admin panel, database, slugs and SEO tags are untouched.

## After the change
- You type the full address in the admin Menu tab, save, then Sync & Deploy so the live menu updates.

## Technical details
- Add `const isExternal = (h: string) => /^https?:\/\//i.test(h);`
- In both `navItems.map` blocks: external → `<a href>` (with `target="_blank" rel="noopener noreferrer"` if new tab chosen), else existing `<Link>` unchanged. Mobile external link also closes the menu on click.
- No changes to MenuTabContent, MenuItemRow, prebuild, vercel.json or database.
