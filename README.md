# Burger Shop

The front end of a food ordering site, built with React. You can browse a menu of 27 items, filter it by category and fill a cart.

https://github.com/ZeyadZakaria01/burger-shop/assets/71618822/60384188-4548-42bd-b8a4-ca1fdf1e7760

## Features

- Home page with an image slider and the full menu
- Menu filters: burgers, combos, pizza, appetizers and drinks
- A page for each product with its description and price
- Cart with the number of each item, a counter in the navigation bar and a reset button
- About and contact pages

Checkout, payment and an order total are not implemented.

**Built with:** React 18, React Router, React Bootstrap and Axios. [json-server](https://github.com/typicode/json-server) plays the role of the back end.

## Run it

You need Node.js. These steps work with version 22.

**1. Start the product API** from the repository root:

```bash
git clone https://github.com/ZeyadZakaria01/burger-shop.git
cd burger-shop
npx json-server@0.17.4 --watch DB/db.json --port 3000
```

**2. Start the site** in a second terminal, also from the repository root:

```bash
cd my-app
npm ci
PORT=3001 npm start
```

Open <http://localhost:3001>. The API must stay on port 3000, because the address is written in `App.jsx`. In Windows PowerShell, use `$env:PORT=3001; npm start` for the last command.
