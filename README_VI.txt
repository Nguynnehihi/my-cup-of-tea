# My Cup of Tea – Website prototype (updated)

## Run locally
1. Extract the ZIP.
2. Open the `My_Cup_of_Tea_Updated` folder in Visual Studio Code.
3. Open `index.html` with Live Server (right-click → **Open with Live Server**).
4. The site is static HTML/CSS/JavaScript. Do not open `script.js` as a page.

## Pages
- `index.html` – Home
- `kham-pha.html` – Discover (4 shared vibes)
- `chi-tiet-dia-diem.html?id=...` – Place Details
- `voucher.html` – Voucher Shop
- `chi-tiet-voucher.html?id=...` – Voucher Details
- `gio-hang.html` – Cart & Checkout (prototype)
- `xac-nhan.html` – Order Confirmation (prototype)
- `my-vouchers.html` – My Vouchers
- `dang-nhap.html` – Google/Facebook sign-in + Continue as Guest
- `trainghiem.html` – Experiences

## Updates in this version
- Home Featured Vouchers now shows Cafe Solo, Cộng Cà Phê and ChaGo Tea & Café.
- Voucher Shop uses separate cafe/workshop banner tiles and a searchable/filterable voucher catalog.
- Added voucher detail information blocks: image gallery, voucher/brand/type/price, What's Included, How to Use, Terms & Conditions, quantity and Add to Cart.
- Added 15 prototype vouchers for The Goo Cafe, Cộng Cà Phê, Saint-Honoré, ChaGo, Novotel Suites Hanoi, Holiday Workshop, Tròn Art Studio and Creative Gift Box Workshop.
- Discover uses four common vibes: Cozy & Relaxed, Minimal & Modern, Creative & Artistic, Outdoor & Garden.
- Login has Google and Facebook provider buttons and keeps Continue as Guest.
- Responsive styling for desktop, tablet and phone.
- Added high-resolution WebP versions of key voucher/banner photos. These are resized to 4K display dimensions from source photos; upscaling increases pixel dimensions but cannot create original photographic detail.

## Activate Google / Facebook sign-in (Firebase)
The sign-in page is wired to Firebase Authentication, but OAuth cannot work until you connect your own Firebase project and provider credentials.

1. Create a Firebase project and add a **Web App**.
2. Copy the Firebase Web App config into `js/firebase-config.js`, replacing all `PASTE_...` values.
3. In Firebase Console → **Authentication** → **Sign-in method**, enable **Google**.
4. To enable Facebook, create a Facebook app, add its App ID and App Secret in Firebase Authentication → Facebook, and configure the Facebook OAuth redirect URL shown by Firebase.
5. Firebase Authentication → **Settings** → **Authorized domains**: add your Vercel domain (for example, `your-project.vercel.app`) and your local development domain if needed.
6. Deploy to Vercel and test sign-in on the deployed HTTPS domain. Firebase creates the account on a user's first successful provider sign-in.

The Firebase API key in the web config is a public client identifier; protect access with Firebase Authentication and appropriate Firebase Security Rules if you later connect a database. Never put Facebook App Secret or other server secrets in frontend files.

## Data and price notes
- Cafe/workshop/hotel voucher prices follow the project edit sheet and are **prototype suggestions**, not confirmed offers from those businesses.
- Cộng Cà Phê and ChaGo detail galleries use only images of their respective brands.
- Validity, participating branches, products, taxes, booking, cancellation and redemption conditions must be confirmed with each venue before real sale.
- Novotel price is displayed as `299.000đ++` in the prototype; `++` indicates service charge/VAT may apply.
- Checkout, order confirmation and generated voucher codes are still a local demo. No real payment or redemption is processed. Cart and My Vouchers data are stored in browser `localStorage`.
- Some venue information in Discover is still marked as unconfirmed where the project materials did not provide verified details.

## Quick edits in VS Code
- `js/script.js`: `IMG` image paths, `places` location data and `vouchers` product/price/terms data.
- `css/style.css`: layout, colors, responsive behavior and card sizing.
- `images/`: local image assets.
- `js/firebase-config.js`: Firebase web config only (no private secrets).

## Image sources
- Cafe and workshop photos included in the user's website-edit PDF were extracted and placed in `images/`.
- Novotel Suites Hanoi imagery uses official hotel/Accor image URLs. Check the hotel's current media-use terms before publishing commercially.
