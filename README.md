# RV2Invoice

An offline Android point-of-sale app for one food counter. The footer holds the available screens for the signed-in role. The header shows the shop, signed-in user, and device clock. Settings includes read-only RV2 Tech Innovation details and support links. Upgrade the previous test APK in place to retain your SQLite database, shop and staff PINs. Export a backup first.

## Set up the counter

1. Sign in as admin. Open **Menu** to select a category such as Food, Snacks or Drinks, then add the item name and price. Use the cuisine and menu section dropdowns to organize items. Drinks ask for stock quantity by default. Stock tracking is off by default for made-to-order food and snacks. Cashiers can enter the number of servings for every item.
2. Open **Team** to create counter, kitchen, or combined staff accounts. Admin has access to both workflows. Sign-in persists on this device until **Settings → Sign out**.
3. Enter your shop UPI ID during admin setup or later in **Settings**, where you can also choose a receipt width and print method.

## Take and serve an order

- On **Bill**, add menu items, quantities, item notes, and a dine-in, takeaway, or delivery label. Add a table or pickup name if useful.
- Save an unfinished order with **Save draft**. Find it under **Drafts** by table, customer, or draft reference. Edit it and save again, or review it for checkout. Drafts do not reduce stock or receive an invoice number.
- Select **Review final bill**, check the summary, then choose **Confirm and issue bill**. This assigns the next RV2 bill number and removes the saved draft in the same transaction. Numbering starts at RV2-00001 for a new shop. Existing issued bills retain their numbers.
- Find issued bills under **Sales** by bill number or table. Use **Copy items to draft** from a receipt to prepare a separate order without editing the original sale or copying the original payment.
- Record cash, UPI, card, another method, or a cash/UPI split. Cash shows change. Confirmed bills appear in **Sales**. Choose **Pay later** to issue the bill and collect from **Orders**.
- If the shop UPI ID is configured, selecting **UPI** opens a QR for the exact bill amount after confirmation. It encodes the shop's UPI address, amount and bill reference. The customer checks the recipient and approves the transfer in their UPI app. Verify receipt in the shop's UPI or bank app before choosing **Record UPI payment** in RV2Invoice. The bill remains unpaid until staff do so. No network request is needed to generate the QR.
- **Orders** filters current, queued, preparing, ready, completed and cancelled orders. Staff can update progress from **Orders** or **Kitchen** and print kitchen tickets. Admins can cancel and remove finished or cancelled orders from the Orders list. Their issued bills remain in **Sales**.
- On the paid receipt, ask the customer about WhatsApp. For a text bill to their number, select **WhatsApp**, enter the number, and open the chat. Review the draft and tap Send in WhatsApp. Select **Share PDF via WhatsApp** for an attachment and choose a recipient there. Use **Print** or **Save PDF** when appropriate. RV2Invoice does not store the WhatsApp number.

## Printers

- **Android print service** opens the system print panel.
- **Wi-Fi ESC/POS** sends a raw ticket to the printer's IPv4 address and port, usually 9100. Connect the Android device to the same network as the printer.
- **Bluetooth ESC/POS** requires a classic Bluetooth Serial Port Profile printer. Pair it in Android settings, allow Nearby devices if prompted, and choose it under **Settings**.
- Direct print provides plain-text 58 mm and 80 mm layouts. For scripts or symbols unsupported by the printer, use the PDF and Android print service. Confirm output on your printer model.

## Reports and data

Reports show paid totals, payment-method breakdown, outstanding orders and top items, with date filtering and CSV export. An admin can void orders with a reason and choose whether to restock. Voiding the local bill does not reverse an external transaction.

SQLite stores bills, drafts, menu items, stock and accounts on this device. Orders and stock update in one transaction. Back up from **Settings** and keep the JSON private. Restoring replaces the current database. Backups made before drafts were added still restore. The counter and kitchen roles use a shared database on one device, without cross-device sync.

## Build

Open this folder in Android Studio with JDK 17 or newer and Android SDK Platform 36, or run `gradle :app:assembleDebug`. For Google Play, use version code 7 and sign the release bundle with your Play upload key. The package ID remains `com.rv2techinnovation.billing`.

The manual script uses Android SDK Build Tools 36.0.0 and a JDK. Set `ANDROID_SDK_ROOT` and run `scripts/build-android.sh`. It uses a local test key. Set `BUNDLETOOL_JAR` to build and validate an unsigned AAB.

For browser UI development, run `python3 -m http.server 8765 --directory app/src/main/assets` and open `http://localhost:8765`. This mode uses IndexedDB and browser printing.

The bundled QR Code Generator (Kazuhiko Arase, v1.4.4) is distributed under the MIT license in `licenses/qrcode-generator.txt`.

## Privacy Policy

The policy is bundled at `app/src/main/assets/privacy-policy.html` and is available from Settings and the sign-in screen. The public [RV2Invoice Privacy Policy](https://rajnishsinh2003.github.io/rv2invoice/privacy-policy.html) is hosted on GitHub Pages for Play Console. Update the bundled file and the public page together when the policy changes.
