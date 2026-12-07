## How the App Works
1. **Login page** (`templates/login.ejs`): username and password form. A new username creates an account with a $1000 balance. An existing username logs in.
2. **Buy page** (`templates/buy.ejs`): shows the user's cash balance and a form to buy shares by ticker and quantity. Submitting saves the purchase to MongoDB through Mongoose.
3. **Portfolio page** (`templates/portfolio.ejs`): loads the user's holdings from MongoDB, fetches current prices from Yahoo Finance, and shows a table of purchase price vs. current price, gain/loss, and total value.

## Division of Work
**Member 1: Accounts and login**
- `templates/login.ejs`
- `User` Mongoose model (username, hashed password, cash balance)
- Router: `routes/auth.js` (GET/POST login, create account, logout)
- CSS: shared stylesheet, Google font, base layout

**Member 2: Buying stocks**
- `templates/buy.ejs`
- `Holding` Mongoose model (user, ticker, shares, price paid)
- Router: `routes/buy.js` (GET buy page, POST purchase, deduct from balance)
- Looks up the current price for the ticker at purchase time

**Member 3: Portfolio and API**
- `templates/portfolio.ejs`
- Router: `routes/portfolio.js` (reads holdings, calls the API, builds the results table)
- Yahoo Finance integration and gain/loss calculations
- Deployment on Render and final README/video

## Template Format
Like our Supermarket project, each template contains only simple placeholders (for example `<%- ordersTable %>`). The route builds the HTML table as a string and passes it to `response.render()`.

## Running Locally
1. `npm install`
2. Create a `.env` file with `MONGO_CONNECTION_STRING=...` (not committed)
3. `node app.js`
