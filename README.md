# CareVault – Home Warranty Manager

CareVault is a responsive home inventory and warranty management web application. It helps users keep product information, purchase details, warranty expiry dates and service history in one place.

## Features

- Dashboard with total products and warranty status summary
- Add, edit and delete home products
- Store brand, category, model number and serial number
- Track purchase date, purchase price and seller
- Calculate warranty expiry from purchase date and warranty duration
- Enter a warranty expiry date manually
- Automatic warranty status: Active, Expiring soon, Expired and No warranty
- Alerts for warranties expiring within 30 days
- Product search, category filter, status filter and sorting
- Service and maintenance history with date, cost, provider and description
- Responsive layout for desktop, tablet and mobile
- Browser LocalStorage persistence

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript
- Browser LocalStorage

## Project Structure

```text
CareVault/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Run Locally

1. Download or clone this repository.
2. Open the `CareVault` folder in VS Code.
3. Open `index.html` in a browser, or use the VS Code Live Server extension.

No backend, database or package installation is required.

## Deploy with GitHub Pages

1. Create a public GitHub repository named `CareVault`.
2. Upload `index.html`, `style.css`, `script.js` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/(root)`, then click **Save**.
6. After deployment, open:

   `https://YOUR-GITHUB-USERNAME.github.io/CareVault/`

## Data and Privacy

CareVault stores information in the browser's LocalStorage. Data stays in that browser on that device and is not uploaded to a server. Clearing browser site data can remove saved records. Data does not automatically sync between devices or browsers.

Invoice links are saved as links only; files are not uploaded by this frontend-only version.

## Warranty Status Logic

- **Active:** Expiry date is more than 30 days away.
- **Expiring soon:** Expiry date is within the next 30 days, including today.
- **Expired:** Expiry date is before today.
- **No warranty:** No expiry date has been entered.

## Future Improvements

- Export and import inventory backups
- Attach invoice files
- Cloud sync and user accounts
- Email or push notifications
- Warranty document storage

## Author

**Dharshini Dhanushkodi**

- GitHub: https://github.com/Dharshinidhanushkodi
