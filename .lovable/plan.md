# Allow one menu item to point to a full web address

## What I found
- The admin Menu tab already accepts any text in the link field, so you can type a full address like `https://example.com` today. No admin change is needed.
- The problem is on the website: the menu treats every link as a page inside your site. A full address would be turned into a broken internal page (e.g. `octowonders.com/https://example.com`).

## Change
- Only `src/components/Navigation.tsx`.
- If a menu link starts with `http://` or `https://`, show it as a normal external link (desktop and phone menu). It opens in a new tab, so your site stays open.
- Every link that starts with `/` keeps working exactly as today. Existing menu items, admin panel, database, slugs and SEO tags are untouched.

## After the change
- You type the full address in the admin Menu tab, save, then Sync & Deploy so the live menu updates.

## Technical details
- Add `const isExternal = (h: string) => /^https?:\/\//i.test(h);`
- In both `navItems.map` blocks: external → `<a href>` with `target="_blank" rel="noopener noreferrer"`, else existing `<Link>` unchanged. Mobile external link also closes the menu on click.
- No changes to MenuTabContent, MenuItemRow, prebuild, vercel.json or database.

## Safety check
| Area | Status | Notes |
|---|---|---|
| Static pages | OK | Menu data still comes from the same saved settings; no new pages or routes. The live menu updates only after you save in admin and run Sync & Deploy. |
| SEO | OK | No titles, tags, sitemap, robots, addresses or slugs change. The sitemap does not read menu items. |
| Speed | OK | No new requests or loading; one simple text check per menu item. |
| Images | OK | None added or changed. |
| Hosting | OK | `vercel.json`, deploy function and workflows untouched. |
| Risk | Low | Internal `/` links use the exact same code as today. |
