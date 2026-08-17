# Deploying gfgmed.com (Netlify + GoDaddy DNS)

Goal: put the new site live and point **gfgmed.com** at it, **without breaking your email**.
You only change the *website* DNS records; your mail (MX) records stay untouched.

Files to deploy: everything in this `gfgmed-site` folder (currently just `index.html`).

---

## Step 1 — Put the site online (Netlify, free)
1. Go to **https://app.netlify.com/signup** and create a free account (sign up with email or GitHub).
2. Log in. On the **Sites** page, find the **"drag and drop"** area
   ("Want to deploy a new site without connecting to Git? Drag and drop your site output folder here").
3. Open your file explorer to `C:\Users\lloyd\gfgmed-site` and **drag the whole folder onto that area**.
4. Netlify deploys it in ~20 seconds and gives you a temporary address like
   `random-name-123.netlify.app`. **Open it** — that's your real site live on the internet. 🎉

## Step 2 — Turn on the contact form notifications
The form is already Netlify-ready. After the first deploy:
1. In Netlify: **Site configuration → Forms** (or **Forms** tab). You'll see a form named **"contact"**.
2. Go to **Form notifications → Add notification → Email notification**.
3. Set it to **lloydw@gfgmed.com**. Now every clinic inquiry emails you + is saved in the dashboard.
   (Tip: submit a test through your live site to confirm it arrives.)

## Step 3 — Connect your domain in Netlify
1. Netlify: **Domain management → Add a domain** → type **gfgmed.com** → Verify → Add.
2. Netlify will show you the DNS records to create. You'll typically get either:
   - an **A record** for `gfgmed.com` → Netlify's load-balancer IP **75.2.60.5**, and
   - a **CNAME** for `www` → `<your-site-name>.netlify.app`
   Use **exactly the values Netlify shows you** (they can change). Copy them down.

## Step 4 — Point GoDaddy at Netlify (this is the switch)
> Your domain/DNS is at GoDaddy (nameservers ns57/ns58.domaincontrol.com). Keep it there.
1. Log in at **https://dcc.godaddy.com/control/portfolio** → click **gfgmed.com** → **DNS / Manage DNS**.
2. **Before changing anything:** the current site runs on GoDaddy's website builder. If you see the domain
   "attached" to a Websites + Marketing site, you may need to **detach/unpublish** that first
   (Websites + Marketing → Settings → remove the connected domain) so you can edit the A record.
3. Edit the records to match what Netlify gave you:
   - **A record**, Name `@` → value **75.2.60.5** (or the IP Netlify showed). TTL 600.
   - **CNAME**, Name `www` → value `<your-site-name>.netlify.app`. TTL 600.
   - Delete any old/extra A records for `@` that point to the GoDaddy builder IPs
     (the old ones were `13.248.243.5` and `76.223.105.230`).
4. ⚠️ **Do NOT touch the `MX` records or any `TXT` records used for email** — leaving those alone keeps
   `lloydw@gfgmed.com` working.
5. Save. DNS changes take ~10 min to a few hours to propagate. Netlify auto-issues a free HTTPS
   certificate once it sees the records.

## Step 5 — Verify
- Visit **https://gfgmed.com** and **https://www.gfgmed.com** — both should show the new site with a padlock (SSL).
- Send a test through the contact form and confirm it reaches lloydw@gfgmed.com.
- Send yourself a test email to confirm mail still flows (it should — you didn't change MX).

---

## Updating the site later
Just edit `index.html` here, then **drag the folder onto Netlify again** (or, for auto-deploys,
later connect this folder to a GitHub repo). Each drag = a new deploy; you can roll back anytime.

## If you'd rather not do the DNS yourself
Send me a screenshot of the Netlify "Domain" instructions and your GoDaddy DNS page and I'll tell you
the exact value to type in each field. (I can't log into your accounts, but I'll guide every click.)

## Alternative host (equivalent, also free)
**Cloudflare Pages** works the same way (drag-and-drop or Git). Netlify is recommended here only because
its drag-and-drop + built-in forms are the least technical path.
