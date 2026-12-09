# Nodedr OrderRestro

Free, open-source restaurant management that runs entirely on your own server.

- Point of sale with split bills, tips, discounts and refunds
- Live kitchen display (KDS) split by station
- Tables, QR-code table ordering, reservations and waitlist
- Inventory with automatic ingredient deduction
- Customer CRM with loyalty points and gift cards

## First run

Open the app and go to `/signup`. It asks for a one-time setup token: find it in the `backend` container logs or in `data/state/setup-token` inside the app data folder. Sign-up closes for good once an owner exists.

Source: https://github.com/Raktim94/orderrestro
