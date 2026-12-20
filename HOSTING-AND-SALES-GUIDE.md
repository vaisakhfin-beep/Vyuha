# Vyuha website: hosting on GitHub and running sales

This folder is the whole website: `index.html` (one page, no build step) and `.nojekyll`. Nothing here is secret, so it is safe in a public repository.

## 1. Edit your settings (5 minutes)
Open `index.html` in Notepad (or VS Code) and find the block that starts `const CONFIG = {` near the top of the body. Change only the values inside it:

| Setting | What to put |
|---|---|
| `whatsapp`, `whatsappShown`, `email` | Already set to 9656840794 and vaisakh.fin@gmail.com |
| `plans` | Name, days, price, note. Keep `days` the same as the period you choose in the Key Generator. Set `popular: true` on one plan to highlight it |
| `priceNote` | Say whether GST is added. Remove the GST sentence if you are not registered |
| `downloadUrl` | The link to the app zip (section 3). Leave `""` to send the link yourself to each buyer |
| `upiId` | Your UPI ID. The page then shows pay-by-UPI steps after the order. Leave `""` to share payment details on WhatsApp |
| `payLinks` | Optional Razorpay or similar payment links, one per plan id (`w1`, `m1`, `m3`, `m6`, `y1`) |
| `orderEndpoint` | Optional. Create a free form at formspree.io and paste its URL: each order is then emailed to you too |
| `keyDelivery` | The wording about when keys arrive. Only promise what you can keep |

Also read the "Terms, refunds and risk" section at the bottom of the page. It is a plain-language draft to start from. Have a lawyer or CA review it, change anything that does not match how you work, and add your business or legal name and address if you have one.

## 2. Put the website on GitHub Pages
1. Sign in at github.com and press **New repository**. Name it, for example, `vyuha`. Choose **Public** (GitHub Pages on a private repository needs a paid plan).
2. Press **uploading an existing file**, drag in `index.html` and `.nojekyll`, and press **Commit changes**.
3. Open **Settings > Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**, Branch **main**, folder **/ (root)**, and Save.
4. After a minute the site is live at `https://YOUR-USERNAME.github.io/vyuha/`. The Settings > Pages screen shows the exact link.
5. Optional custom domain (for example vyuha.in): buy the domain, add it under Settings > Pages > Custom domain, and add the DNS records GitHub lists. Tick *Enforce HTTPS*.

To change prices later: open `index.html` on GitHub, press the pencil icon, edit, and commit. The site updates in a minute or two.

## 3. Publish the download
1. In the same repository press **Releases > Create a new release**.
2. Give it a tag such as `v1.0`, attach the customer app zip, and publish.
3. Right-click the zip name under *Assets*, copy the link, and paste it as `downloadUrl` in `index.html`.

**Before you upload, check what is in the zip.** The customer build must never contain `keys.txt`, `db.txt`, `license.key`, `license.state`, the Key Generator, `private_key.pem` or `issued_keys.csv`. Anything in a public release can be downloaded by anyone. The licence check stops the app from running without a key, but if you ship the Python source, someone with technical skill can remove that check. Ship a compiled build (PyInstaller or Nuitka) when you start selling at scale. If you do not want a public link at all, leave `downloadUrl` empty and send the zip link to each buyer after payment.

## 4. What to do when an order arrives
The order reaches you as a WhatsApp or email message with the plan, amount, Client ID, name, number and email.
1. **Check the Client ID** with the buyer if it looks unusual (it is letters and digits, for example AB1234). The key only works for that account.
2. **Confirm payment** in your bank or UPI app. Do not issue a key on a screenshot alone.
3. **Make the key**: run `run_keygen.bat`, enter the Client ID, pick the period (1 week, 30, 90, 180 or 365 days), and read the expiry date shown before you copy the key. Days count from the day you issue the key.
4. **Send the key** (starts with `VYUHA-`) on WhatsApp or email, with the download link and a short reminder: unzip, run `setup.bat`, run `run.bat`, paste the key on the Licence page.
5. **Keep a record**: the Key Generator writes every key to `issued_keys.csv`. Add the buyer's name, number, amount and payment reference in your own sheet. Keep both files private and backed up.
6. **Renewals**: when a customer writes before expiry, issue a new key for the same Client ID. A new key's days start on the day you issue it, so decide whether to add the days they have left.

## 5. Before you start selling, a short checklist
- Rotate the key pair once (`python keygen.py new-keypair --app-folder D:\Vyuha`), rebuild the customer app, and keep `private_key.pem` safe. Never put it in the website repository.
- Check whether SEBI, exchange or Upstox rules on API and algorithmic trading, and any registration they require for selling such software, apply to you. A lawyer who knows Indian securities rules can answer this quickly.
- If your sales cross the GST threshold, register for GST and show it in your prices.
- Try the whole path yourself once with the 1-week plan: order, pay, key, install on a clean Windows PC, activate, log in.
