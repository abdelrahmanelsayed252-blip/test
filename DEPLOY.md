# How company pages are served (Dec 2026)

Company pages now live at https://worldofabdelrahman.com/apply/<slug>, rendered by the Cloudflare Worker "apply-pages" (route worldofabdelrahman.com/apply/*) in the same look as the portfolio site. The Worker reads apply/<slug>.json from THIS repo's main branch (raw.githubusercontent.com), so a push is live in about a minute. No deploy for new pages or expiries.

- Use https://worldofabdelrahman.com/apply/<slug> in every message. Do NOT use abdelrahmanelsayed.vercel.app links anymore (old pages there keep working for links already sent).
- Check a new page with WebFetch on https://worldofabdelrahman.com/apply/<slug>: it must show the company name. A missing page shows "This page is no longer here." (404).
- Pages never show a photo of Abdelrahman. Images come from /w/<name>.jpg on worldofabdelrahman.com (the same names as the w/ folder here).
- apply.html, index.html and vercel.json below are the OLD Vercel setup; never edit them.

---

# Old setup (Vercel, kept only for links already sent)

Domain: https://abdelrahmanelsayed.vercel.app (Vercel project abdelrahman-elsayed, team_X4ldoYphcuyvyC50EY0oIJzB, prj_yzDBjujg302EeDSDe7erAQ9RUl3l)

- Static assets (images /w, CVs /cv, CSS + GE SS fonts /assets) are served through jsDelivr at a fixed commit. Page data (apply/<slug>.json) is served live from the main branch via raw.githubusercontent.com. Both via the rewrites in vercel.json.
- Every company page is rendered by ONE shell, apply.html, at /apply/<slug>. It loads /data/<slug>.json. Pages always open in English; the top button switches the whole page to Arabic (GE SS fonts).

## Templates
Start every new page from a file in templates/ (job-web-event, job-ai-realestate, job-uiux-brand, job-marketing-design, client-generic, client-gym, client-realestate, client-food, client-retail). templates/ is never served and never deleted. Copy to apply/<slug>.json and rewrite every string.

## Add a company page (NO Vercel deploy needed)
1. Copy a file from templates/ to apply/<slug>.json and rewrite every "en" and "ar" string for that company. No CV anywhere on pages.
2. Validate the JSON, commit, `git pull --rebase origin main`, push to main. That's it.
3. /data/<slug>.json is served live from GitHub (raw.githubusercontent.com, main branch) through the vercel.json rewrite, and it is live at https://worldofabdelrahman.com/apply/<slug> within about a minute. Check it with WebFetch (it must show the company name) before using the link.
4. Do NOT call Vercel create_deployment and do NOT edit vercel.json for new pages or expiries.

## When a Vercel deploy IS needed
Only when apply.html, index.html or vercel.json change (done manually in a chat, not by the daily agent): create_deployment with vercel.json inline and apply.html/index.html by {file, sha1, size}. The /w, /cv, /assets rewrites point to jsDelivr at a fixed commit; bump that sha only when images, CSS or fonts change.

Never proxy HTML through jsDelivr (it serves text/plain). Bump ?v= on the CSS link in apply.html when style.css changes.


## Expiry (30 days)
Each run: for every apply/<slug>.json except client-template, find its start date = the Sent date, or else the Date found, of the Jobs/Clients row whose page link ends with /apply/<slug> (or the To Send row date). If there is no sheet row, use the date of the commit that added the file (run `git fetch --unshallow` first if the clone is shallow). If that date is 30+ days ago AND the row status is not "Replied" AND its Notes do not contain "keep": `git rm apply/<slug>.json`. Commit "Expire old pages" and push (no deploy needed; the page 404s within ~5 minutes). In the sheet, change that row's page link cell to "expired <date>". The page then shows "Page not found" with a link to the portfolio.
