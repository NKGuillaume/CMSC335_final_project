3. Folder structure
project/
├── server.js              # app setup, DB connection, mounts routers
├── .env                   # MONGO_URI, PORT (never commit)
├── .gitignore             # node_modules, .env
├── package.json
├── models/
│   └── Portfolio.js       # Mongoose schema and model
├── routes/
│   ├── accounts.js        # home, sign-up, log-in
│   └── portfolio.js       # create, buy, view
├── services/
│   └── prices.js          # all Yahoo Finance calls live here
├── views/
│   ├── home.ejs
│   ├── createPortfolio.ejs
│   ├── confirmation.ejs
│   └── viewPortfolio.ejs
└── public/
    └── styles.css

Keeping the API calls in one file (services/prices.js) means if Yahoo breaks, only that file changes.

4. Data model (Mongoose)

One collection: Portfolio.

Field	Type	Notes
username	String	required, unique (the database enforces no duplicates)
password	String	required, stores the bcrypt hash, never plain text
cash	Number	starts at 1000, reduced as stocks are bought
holdings	Array	each entry: { symbol, shares, purchasePrice }
createdAt	Date	optional, default now

Why purchasePrice matters: gain or loss = (current price - purchase price) x shares. It cannot be computed later unless the price paid is saved at purchase time.

5. Pages and what each one must do
5.1 home.ejs (landing / sign-up / log-in)
Shows the app title and a short description
Create Portfolio form: username + password. Submitting goes toward the create flow
Log In form (button): username + password. Submitting goes to the view page
Home button (shared nav link, appears on every page)
Shows error messages passed from the server:
Username already taken (blocks moving on to the buy page)
Wrong username or password on log-in
5.2 createPortfolio.ejs (buy stocks with $1,000)
Reached only after a new, unused username passes the duplicate check
Displays the available cash ($1,000)
Buy form: stock ticker symbol + number of shares (allow adding more than one stock, or buy one at a time. Decide as a team)
Server must:
Look up the current price from Yahoo Finance
Reject an invalid ticker with a clear message
Reject a purchase whose total cost exceeds remaining cash (validate on the server, since the browser can be bypassed)
Save the holding (symbol, shares, price paid) and the new cash balance to MongoDB
Home button
5.3 confirmation.ejs (what you bought)
Shows the username, each stock bought (symbol, shares, price paid, cost), total spent and cash remaining
Home button
5.4 viewPortfolio.ejs (log in and see gain or loss)
Reached by the log-in button on the home page, after the username/password check passes
Server fetches the user's portfolio from MongoDB, then gets the current price for each symbol from Yahoo
Table per holding: symbol, shares, purchase price, current price, gain or loss
Summary: total invested, current value, overall gain or loss (amount and percent), and cash left over
Make gain and loss visually distinct (e.g., green vs red text, which also uses the CSS color requirement)
Home button
6. Routes
Method	Path	Router file	Purpose
GET	/	accounts	Render home
POST	/portfolio/create	portfolio	Check username unused, create the account, render createPortfolio. If taken, re-render home with an error
POST	/portfolio/buy	portfolio	Validate and save purchase, render confirmation
POST	/portfolio/login	portfolio	Verify credentials, fetch prices, render viewPortfolio

Mount routers in server.js with app.use(...). Final paths are up to the team. Just keep form action URLs matching the routes.

Flow: Home -> (new user) create -> buy -> confirmation. Home -> (returning user) log in -> view.

7. API usage (Yahoo Finance)
All calls go through services/prices.js
Needed: current price for a ticker symbol
Handle: invalid symbol, no response, and rate limiting
When viewing a portfolio, request prices for all holdings (can run in parallel)
Yahoo is unofficial and can change without notice. Test early and keep the backup APIs above in mind
Avoid unnecessary repeat calls to stay under rate limits
8. CSS requirements (public/styles.css)
Serve with express.static on the public folder
Link it from every EJS page (a shared header partial avoids repeating this)
Must use: background-color, color, font-size
Must use a Google Font: add the <link> from Google Fonts in each page head, then reference it with font-family in the CSS
Style the nav/home button, forms, tables, and gain/loss colors
9. Environment variables

.env (local only, listed in .gitignore):

MONGO_URI=your Atlas connection string
PORT=3000
Read the port from process.env.PORT (hosting services assign their own)
Set the same variables in the hosting dashboard
If a backup API key is used, add it here too
10. Deployment
Create a MongoDB Atlas cluster, a database user, and allow network access (0.0.0.0/0 works for a class project)
Push the project to GitHub (without .env or node_modules)
Create a web service on Render (or similar), set the build command to npm install and the start command to node server.js
Add environment variables in the dashboard
Test the live URL end to end, including sign-up, buy and log-in
11. Testing checklist
[ ] Sign up with a new username works
[ ] Sign up with an existing username is blocked with an error
[ ] Wrong password on log-in shows an error
[ ] Valid purchase saves and appears on the confirmation page
[ ] Purchase over $1,000 is rejected
[ ] Invalid ticker is handled without crashing
[ ] Log-in shows correct gain/loss with current prices
[ ] Home button works on every page
[ ] Data is visible in Atlas after each step
[ ] Everything also works on the deployed site
12. Suggested build order
Set up Express, EJS, and the MongoDB connection (confirm it connects)
Define the Mongoose model
Test the Yahoo price call on its own
Home page and the shared nav/CSS
Sign-up flow with duplicate check
Buy form, validation and saving
Confirmation page
Log-in and the view page with gain/loss
Polish CSS, test everything, deploy
Record the demo video and add the links at the top of this file
