# CloudBank frontend

The website for CloudBank, a practice banking app. Customers can open accounts, transfer money and use an ATM. Employees approve new customers and set their limits.

Built with Vue 3 by a team of four at Inholland University of Applied Sciences. It uses the team's [Java Spring Boot backend](https://github.com/Riecoco/backend-generation).

**[Try the live demo](https://riecoco.github.io/frontend-generation/)**. The demo logins are on the sign-in page. The backend goes to sleep when nobody uses it, so the first login can take a while. Please don't enter real personal details.

## What you can do

**As a customer**

- Register, then wait for an employee to approve you
- See your checking and savings accounts
- Transfer money to another account
- Deposit and withdraw cash at the ATM
- Filter your transactions by date, amount and IBAN

**As an employee**

- Approve new customers and set their account limits
- Look up customers and their accounts
- Change an account's daily and absolute limits
- Transfer money between customer accounts
- See all transactions

## Nana Yaa's part

[Nana Yaa](https://github.com/Riecoco) built:

- the ATM screen
- the first version of the customer page, where employees change account limits
- the Vue version of the team's Figma Make designs
- the project setup and its automatic deployment with GitHub Actions
- the connection between the live site and the backend

## Built with

- **Vue 3** and **Vue Router** for the pages
- **Pinia** for shared data, like the signed-in user and their accounts
- **Axios** for calls to the backend
- **Tailwind CSS** for styling
- **Storybook** for building and checking components on their own

## Run it yourself

You need Node.js 20.19 or newer in version 20, or 22.12 and up.

```sh
npm install
npm run dev
```

This uses the live backend. To use your own, create a `.env` file in the main folder:

```sh
VITE_API_DOMAIN=http://localhost:8080
```

To see the components in Storybook:

```sh
npm run storybook
```

## Where things are

```
src/
├── components/
│   ├── atoms/       small parts, like buttons and inputs
│   ├── molecules/   small groups, like a labelled input
│   ├── organisms/   bigger parts, like the transaction table
│   ├── pages/       full screens, like the ATM
│   └── ui/          base parts, like tabs and pop-ups
├── router/          which address opens which page
├── stores/          shared data (Pinia)
└── utils/           the connection to the backend
```
