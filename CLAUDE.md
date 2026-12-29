# Rules for anyone working on this repo

This is a personal testimony blog: story and calling. It is not a place to sell products.

## Going live
- Never merge to `main` or publish anything live without the owner's explicit yes. Drafts, branches and pull requests are fine.
- If the owner puts writing on hold, the hold stays the answer. Don't re-ask until he lifts it.

## Content
- No calls to action and no selling. If the owner names a product in his own words, keep his words.
- Write "Arch API", never plain "Arch".
- The deacon in "The Deacon Who Kept Showing Up" is never named. Call him "the deacon" (the yellow bus, Knoxville) unless the owner explicitly asks otherwise.
- Don't rewrite posts the owner wrote verbatim, and don't generate stand-in hero images for them.
- Scripture: no "KJV" after a reference, and keep the whole reference on one line (for example "— Matthew 6:33"). Keep the existing footer credit for the King James Bible.
- Keep this site separate from the owner's other sites and businesses. Don't link or mix them in.

## Design
- Fonts: Bebas Neue for big titles, Merriweather for story text, Inter for interface text. No label smaller than 12px.
- Every page uses the shared header and footer. Check both on every page before asking for a merge.
- Check typography, contrast, mobile layout and links before every pull request.

## Tech
- Static HTML on GitHub Pages from `main`, with `.nojekyll`. Every file in the repo is public, so never commit secrets or private notes.
- Every new page needs a canonical URL, share image tags with dimensions, and an entry in `sitemap.xml`.
