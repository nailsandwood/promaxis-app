PROMAXIS v4.10.5
================

Files (upload ALL of them into the same folder, e.g. your GitHub Pages repo):
  index.html               the app
  sw.js                    makes the app work with no internet
  manifest.webmanifest     lets you "Install" it on PC / phone
  icon-192.png, icon-512.png, icon-maskable-512.png

If you only upload index.html, the app still works — you just won't get offline mode / install.
Offline mode and install need an https:// address (GitHub Pages is fine) or localhost; they do not work when index.html is opened straight from a folder.
Your existing data is NOT touched — open v4.6.0 in the same browser/address and everything is there.

FIRST OPEN
  1. Sign in with your usual password. If you were still on the old starter password you will be asked to set your own, and you get a personal recovery key (shown once - write it down).
  2. Old password/recovery key that were visible in the source code are retired.

GOOGLE DRIVE SYNC (multi-PC)  -  Back Up page
  The Client ID and Gmail are already filled in. Just open the app from its https address, go to Back Up and press the green Connect & Sync / Reconnect button.
  Before that, in Google Cloud (project promaxis-510712) make sure: Google Drive API is enabled, the Gmail is a Test user, and your site address is under Authorized JavaScript origins.
  (Only needed if you ever create a new Client ID:)
  1. console.cloud.google.com -> new project -> enable "Google Drive API"
  2. OAuth consent screen: External, add your Google account under Test users
  3. Credentials -> OAuth client ID -> Web application -> Authorized JavaScript origins = the address where the app lives (e.g. https://yourname.github.io)
  4. Paste the Client ID on the Back Up page, press Connect & Sync.
  Connect your main PC first. On other PCs connect BEFORE entering new data.
  Google gives the app a key that lasts 1 hour; since 4.9.3 the app renews it by itself (see NEW IN 4.9.3).

SETTINGS TO CHECK
  Settings -> Incentive slabs : sample rates (80% -> 0.5%, 100% -> 1%, 120% -> 1.5%) are placeholders. Enter your real rates, then switch it ON.
  Settings -> Stock           : auto-deduct is ON; default low-stock level is 10.
  Product Details             : "Promo ৳/unit (Contractor)" is a per-unit amount, credited to the contractor chosen on each memo.
  Accounts                    : add each salesman's WhatsApp number (📞 button).


NEW IN 4.7.0
  Sync speed      : a change on one PC reaches the others in about 2-5 seconds (checked every 2 seconds; sent 1 second after you stop typing).
                    Google asks for a fresh sign-in about once an hour - the top-bar badge turns amber and the next click renews it.
                    The sync file in Drive is compressed (it will not open as readable text in Drive - that is normal).
  Back Up page    : "Save backup to Google Drive" - JSON, Excel and PDF go to a folder called "PROMAXIS Backups".
                    A JSON backup is also saved once a day automatically (newest 14 kept). Restore any JSON backup from the list.
                    The PDF is created by Google from the complete-data report; if your data is very large use JSON/Excel.
  Analytics       : three print/PDF buttons: (1) Target pace + Month-wise trend + Salesman ranking together, (2) Product-wise sales, (3) Products not sold; plus Excel; Product-wise sales lists every sold product with its total amount (best first) and a separate
                    "Products not sold" list; optional date range.
  Product Details : the Low/Out badge is gone. Dashboard low-stock list can be switched off in Settings -> Stock.
  Messages        : default WhatsApp templates are English (edit them in Settings).

FIXES IN 4.7.2
  Analytics -> Product-wise sales : products are listed exactly as typed on the memos. A memo that names a product without a model is no longer
                    matched to "the first model with that name". Models are not shown by default ("By name + model" switch shows them).
                    Total amount = the memo total (shared between products when one memo has several).
  Stock auto-minus : only moves stock when the memo line points at exactly one product (exact model, or a name that has a single model).
  Chrome          : the hidden login password box is removed after sign-in and search boxes have autocomplete off, so Chrome stops offering
                    to "Save password" while you search for a memo.

NEW IN 4.7.3
  Filter on the account list pages (Promotional Sales and Sales Target, every business):
                    a new "Filter" button above the top cards. Date from/to, memo range, product, status, total and promo amount.
                    The four top cards, every salesman card and the All Accounts Summary (screen + Print PDF) change automatically with the filter.
                    A "Filtered" tag and a "Clear filter" button show while it is on. Pace / incentive lines are hidden in a filtered view.
  Filter inside a salesman's account:
                    the four top cards now follow the Filter and the Search box (and the Summary button, as before).
                    Filter fields apply as you type or pick - pressing Apply is no longer required.

NEW IN 4.7.4
  WhatsApp for Promotional Sales (all business accounts + each salesman's account):
                    "📲 WhatsApp Messages" on every Promotional Sales list page, "📲 WhatsApp" inside every salesman's account.
                    Same system as Sales Target (number remembered, message editable, "Sent ✓" ticks) but with promotional wording:
                    Promotional sales update / No sales yet (reminder) / Top seller (congratulations). The right one is suggested automatically.
                    When a Filter is on, the numbers and ranking in the message follow it. Edit the wording in Settings > WhatsApp message templates.
  Analytics:
                    Product-wise sales has a new "By name (A-Z)" sort (click again for Z-A).
                    Products not sold has a "By name" button to flip A-Z / Z-A.
                    A business with TK 0 achieved in its target period is no longer listed in Target pace (screen, Print/PDF and Excel).

NEW IN 4.7.6
  Analytics - Sales Target and Promotional Sales are completely separate:
                    Two buttons at the top of the Analytics page: "Sales Target" and "Promotional Sales". The whole page follows the one you pick -
                    Target pace / Promotional sales pace, Month-wise trend, Salesman ranking, Product-wise sales, Products not sold, Print / PDF and Excel.
                    Sales Target      = only memos entered on the Sales Target side.
                    Promotional Sales = only memos entered on the Promotional Sales side (older memos with no side recorded count here).
                    Pace uses each business's Session Period (Settings) and the sum of its salesman targets; a business with TK 0 on that side is not listed;
                    with no Session Period set the card shows the total so far and "Set a session period to see pace".
                    Note: the Sales Target account pages still pull Promotional memos in when a Session Period is set (the old rule), so their numbers can be
                    higher than the Sales Target figures in Analytics. The Dashboard "Last months" chart still shows both together.
                    Print file names and the Excel file name include the side. Products not sold = products with no sale on the selected side.
  WhatsApp - six new default messages (English), for both Sales Target and Promotional Sales:
                    Memo reminder - send pending memos / Memo reminder - little time left / Memo reminder - send every day /
                    Memo - mark promotional products correctly / Memo - correct missing or unclear details / Memo - thank you for sending on time.
                    Single message: choose them in "Message type". Bulk window: new "Message to send" list - pick one memo message and Send on every row
                    (the "below 100%" / "hide no sales" filters are not applied to memo messages, so everyone gets it).
                    Edit the wording in Settings > WhatsApp message templates > Memo messages.

NEW IN 4.8.2 (duplicate memos, first built in 4.8.0)
  Duplicate memos (individual salesman accounts - Promotional Sales and Sales Target):
                    New rule: a memo is a duplicate only when its DATE (day / month / year) AND its MEMO NUMBER are both the same,
                    e.g. 14/02/2026 + 1234 and 14/02/2026 + 1234. The same memo number on a different date is NOT a duplicate.
                    The rule is used everywhere: red "Duplicate" tag, Find Duplicate Memo, the Status filter, print / Excel and the All Accounts summaries.
                    Auto delete: when a salesman's account is opened, its duplicate memos are deleted automatically. It works on both sides, each on its own:
                    the Promotional Sales page cleans Promotional duplicates, the Sales Target page cleans Sales Target duplicates. The first memo is kept,
                    the extra copies go to the Recycle Bin with their stock added back, and the message has an Undo button - an undone memo stays in the list
                    shown as Duplicate and is not deleted again. Memos are never deleted across the two sides.
                    While entering memos: as you type the Date and Memo Number a red notice appears if the same date + memo number is already in the account or
                    in the Add to List (staged) entries; such a memo is not added. Add / Add to List / Save Changes all check it, and the final Add skips anything
                    that became a duplicate meanwhile.
                    Settings > Duplicate memos: switch the automatic deletion ON / OFF (ON by default).

NEW IN 4.9.0
  Filter on the salesman accounts page (Promotional Sales / Sales Target):
                    the dates (and every other filter field) are now remembered. Close the software and open it again - the filter is still on, with the
                    "Filtered" badge showing the dates. Press "Clear filter" or "Reset" to remove it. It is remembered per business and per side
                    (Promotional Sales and Sales Target keep their own filter), on this device only.
  Duplicate memos, more detail:
                    Find Duplicate Memo now shows a table: Sl No - Date - Memo - Amount (duplicate groups shaded, click a row to jump to it, Delete per row).
                    While adding memos, the red duplicate warning shows the memo that already exists as Sl No - Date - Memo - Amount, and says whether it is
                    saved in the account or in the Add to List (staged) list. The Add to List table now has a Sl No column and shows the date as dd/mm/yyyy.
  Audit Log:        click any record (or its View button) to open the full details: who/when/which PC, and the complete memo or product -
                    date, memo no, salesman, side, amount, contractor and the product list. For an edit it shows Before / After with the changed fields marked.
                    Records for Clear Account Data, transfers and restores list the memos involved. Records written by older versions only keep their summary line.
  Recycle Bin:      click any item (or its View button) to see everything in it: deleted date and PC, reason (for example "Auto-deleted duplicate memo"),
                    stock note, days left, and a table of every memo (Sl No, date, memo, salesman, side, amount, products) or product. Restore and
                    Delete forever are also available inside the details window.


FIX IN 4.9.1
  Google sign-in: when the Google window closes early the message now says exactly what to check, and the Back Up page shows this page's own address
                    (it must be listed under Authorized JavaScript origins). Google's sign-in script is loaded in advance so the pop-up opens straight from the click.

NEW IN 4.9.2  -  "Connect without pop-up" (Back Up page)
  If the small Google window keeps closing (popup_closed), press "Connect without pop-up". The whole tab goes to Google, you choose the Gmail,
  press Continue / Allow, and you come straight back to the Back Up page, connected. No pop-up is used.
  Google Cloud: the page address (for example https://nailsandwood.github.io/promaxis-app/) must ALSO be under Authorized redirect URIs
  (with the slash at the end, exactly as shown on the Back Up page). Authorized JavaScript origins stays as it is.
  About once an hour Google asks again: the top badge turns amber, click it and you go to Google and come straight back (usually without any question).
  "Connect & Sync" goes back to the pop-up method.


NEW IN 4.9.3  -  automatic reconnect, one button, no pop-up anywhere
  One button      : the Back Up page now has ONE main green button (Connect & Sync, or Reconnect once connected). It always goes to a full Google page and
                    comes straight back. "Connect without pop-up" and the old pop-up are gone; the Google pop-up script is not even loaded any more.
  Auto reconnect  : Google only gives a web page a key that lasts 1 hour. Before it runs out the app renews it BY ITSELF. It does this only at a safe moment:
                    you are signed in to the app, no window (memo form, dialog) is open, nobody has typed or clicked for 8 seconds, nothing was saved in the
                    last 8 seconds, and no sync is running. The page goes to Google and is back in about a second, on the SAME screen you were on.
                    You are not asked for the PROMAXIS password again (the tab stays unlocked). Your data is not touched - it is saved on this PC before and after.
  If Google needs you : (signed out of Google, or access withdrawn) the top badge turns amber "Click to reconnect". Press the green button once.
                    After a refusal like that the app does NOT keep trying by itself for 6 hours (so it can never loop); a good sign-in clears that at once.
  First time      : the automatic renewal switches on after ONE normal sign-in with the green button on this browser (it needs to know the redirect works).
  Google Cloud    : nothing new to set. The redirect address (https://nailsandwood.github.io/promaxis-app/ , slash at the end) must be under
                    Authorized redirect URIs, as in 4.9.2.
  Data safety     : nothing in how memos, products, accounts, stock, backups, snapshots or the Drive merge work was changed - only the Google sign-in part.


NEW IN 4.10.0  -  separate Product Details for Promotional Sales and for Sales Target
  Sidebar         : "Product Details" is now two groups:  PROMO PRODUCT DETAILS (for Promotional Sales)  and  TARGET PRODUCT DETAILS (for Sales Target),
                    each with the same four businesses. Every screen has a coloured chip at the top telling you which list you are in.
  Two lists       : each business now has two separate product lists. Adding, editing, deleting, importing, Data Transfer, Print/PDF and Excel on one list never touches the other.
  First start     : the Sales Target list starts as an exact COPY of your current list (same products, prices, stock, promo amounts) so nothing is empty and no old memo loses its product.
                    The Promotional list is exactly what you had before. From then on they are independent - delete or edit what you do not need in each.
                    (The copies get fixed ids, so if you open the app on two PCs the cloud sync never doubles them.)
  Memos           : a Promotional Sales memo uses the Promo list; a Sales Target memo uses the Target list. This decides:
                    - the product choices when you add/edit a memo, and the price used for the memo total
                    - which list's stock goes down when a memo is saved (and comes back if the memo is deleted)
                    - the Promo ৳/unit (Salesperson) and (Contractor) amounts used in all reports
                    - "Achieved": Promo list = promotional memos; Target list = the memos that count toward the target (same rule as the Sales Target account, i.e. the session period)
  So a rate changed in the Target list no longer changes any Promotional Sales memo, and the other way round.
  Analytics       : "Products not sold" follows the Promotional / Target switch. Dashboard low-stock shows both lists ("(Target)" is marked).
  Back Up         : JSON backup, Drive sync and "Save backup to Drive" include the Target lists. Excel backup has a new sheet "Target Products".
                    Restore from Excel: choose "Sales Target Product Details (Excel)" to fill the Target list.
  Recycle Bin / Audit : a deleted product goes back to the list it came from; Audit Log marks Target-list changes with [Sales Target list].
  Not changed     : memos, salesmen, targets, sessions, accounts and the Google sign-in are untouched.
  Note            : stock is now counted per list, so the same item has one quantity in each list.


NEW IN 4.10.1  -  Promotional memos pulled into Sales Target use the TARGET Product Details
  When a Session Period is set (Settings), the Promotional Sales memos dated inside it are counted by Sales Target automatically (as before).
  Now, for Sales Target, those memos take their per-unit amounts (Salesperson and Contractor promo) from TARGET PRODUCT DETAILS (green list),
  not from PROMO PRODUCT DETAILS (yellow list). The amounts are SAVED on the memo the first time it is pulled in (a hidden "tsnap" note on the memo),
  so changing a rate in the Target list later never changes a memo that was already pulled in.
  - Promotional Sales screens/reports keep using the Promo list for the same memo (nothing changes there).
  - Memos entered directly on the Sales Target side keep following the live Target list, as in 4.10.0.
  - The memo itself is not copied or duplicated, its total and stock are untouched, and nothing is written to the Audit Log for this.
  - It happens by itself: when the app starts, when you set or change a Session Period, and when memos or Target products are saved.
  - If a memo's Model No. is not in the Target list yet, Sales Target counts 0 promo for that line until you add it; it is saved automatically as soon as it exists.
  - Affects: Sales Target account screens, Report (Sales Target), Summary (Sales Target), Print/PDF/Excel from those screens, Analytics (Sales Target), incentive slabs.


NEW IN 4.10.2  -  date-wise rates (Price, Promo Salesperson, Promo Contractor)
  Problem solved : changing a rate in Product Details used to change OLD memos too. Now a rate can start on a date.
  Change a rate  : Product Details -> Edit -> change Price / Promo, then fill "Rate effective from". Memos dated on or after that day use the new rate,
                   earlier memos keep the old rate. Leave the date EMPTY only if you want the old behaviour (change for all dates).
  Rate history   : the new "📅" button on each product opens its rate rows (From date, Price, Promo Salesperson, Promo Contractor).
                   Add / edit / delete rows there. The first row covers every earlier date. A number next to 📅 = how many rate rows the product has.
                   If your old rate was already overwritten: open 📅, set the first row to the OLD rate, press "+ Add rate row", set the date the new rate began and the NEW rate.
  See old rates  : Product Details -> Filter -> "Show rates on date". The table (and Print/PDF/Excel) show Price and Promo as they were on that date.
                   Press Reset to return to today's rates.
  Used by        : Promotional Sales, Sales Target (Target list), reports, summaries, Print/PDF/Excel, Analytics, WhatsApp messages, incentive slabs and the
                   memo total (price x qty) all follow the memo date, so screen, print and Excel agree.
  Sales Target   : a Promotional memo pulled into Sales Target uses the Target list's dated rates when that product has them.
  Memo form      : the "Products value" check follows the memo date; changing the date updates it.
  Backups        : JSON backup and Drive sync keep the rate history. The Excel Product sheet shows the latest rate only.
  Not changed    : memo totals typed on memos, stock, targets, accounts, Google sign-in.


NEW IN 4.10.3  -  Bulk Rate Update (one date for ALL products)
  Where          : Product Details -> "📅 Bulk Rate Update" (works on the list you are in: Promotional or Sales Target).
  How            : 1. Press "⇩ Convert Excel", change the Price / Promo columns in Excel (keep Model No.).   2. Open Bulk Rate Update, choose ONE date and the Excel file.
                   3. It shows how many products will change (with examples). Press "Apply to all".
  NEW rates      : the Excel holds the new rates. They start on the chosen date; memos before it keep the current rate.
  OLD rates      : use this if the products already show the new rates. The Excel holds the OLD rates (a full Excel backup from before the change also works).
                   The old rates are used before the chosen date; today's rates start on the chosen date.
  Matching       : by Model No. Only products whose rate really differs are changed. Products that already have dated rates are skipped in OLD mode (use their 📅 button).
  Safety         : take a JSON backup first. The Audit Log gets one line for the whole update.


NEW IN 4.10.4  -  "Set Rate Date" replaces the Excel step of Bulk Rate Update
  Where          : Product Details -> "📅 Set Rate Date" (works on the list you are in: Promotional or Sales Target).
  How            : 1. BEFORE changing any rate: choose ONE date, press Apply. Every product keeps its current rates for memos before that date.
                   2. Now update Price / Promo as usual (Edit form, or Back Up -> Import Excel). The new rates run from that date onward only. Old memos do not change.
  Next month     : repeat step 1 with the next date, then update the rates again.
  Edit rule      : a product with dated rates changes only its LATEST rate when you edit it (or import Excel). Older rates stay. 📅 on a product shows all its rates.
  See old rates  : Filter -> "Show rates on date".


NEW IN 4.10.5  -  memo product list + duplicate products
  Memo product list : Product Details -> tick the products you want -> "✔ Show Selected in Memo". Memo Add Entry then shows ONLY those products
                      (Product Name and Model No. lists). The other products stay in Product Details with a "Hidden in memo" tag. "↺ Show All in Memo" brings all back.
                      Old memos do not change, and an old memo being edited still shows its own product. Works separately for the Promotional list and the Sales Target list.
                      Filter -> "In Memo product list" shows Shown / Hidden products.
  Duplicate products: products with the same Product Name AND the same Model No. (capital letters / extra spaces ignored) are shown in red with a "Duplicate" tag,
                      and a warning line appears above the table. Filter -> "Duplicate status" lists them side by side. "🧹 Remove Duplicates" keeps the first copy of
                      each group and moves the extra copies to the Recycle Bin (Undo is shown right after). You can also delete a single row with its own Delete button.
