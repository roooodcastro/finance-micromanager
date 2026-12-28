[![Build Status][build-status-shield]][build-status-url]
[![Latest Release][release-shield]][release-url]
[![MIT License][license-shield]][license-url]

<div align="center">
  <a href="https://github.com/roooodcastro/finance-micromanager">
    <img src="app/javascript/images/monogram.svg" alt="Project Logo" width="256px" height="256px">
  </a>

  <h1 align="center">Finance MicroManager</h1>

  <p align="center">
    Finance MicroManager is a personal finance management tool designed to help users keep track of their day-to-day
    finances. With a user-friendly interface, you can record expenses and income, organize transactions, and see how
    your money moves over time. Finance MicroManager provides the tools you need to understand your spending and manage
    your budgets effectively.
  </p>
</div>

<hr>

## About The Project

### Features

#### Transaction tracking

<div align="center">
  <img src="app/javascript/images/screenshots/transactions_landscape.png" alt="Transactions page" height="450px">
</div>

Record income and expenses with a name, amount, date, and category. Transactions can also be assigned to a wallet, and
you can search and filter them by date, category, wallet, and transaction type. When you need to make the same change
to several transactions, bulk editing lets you update their category or wallet together.

#### Dashboard and spending overview

The dashboard brings together a summary of your transactions, a daily totals chart, category summaries, and recent
transactions. Choose a date range to explore activity over time, and see your current budget status alongside the rest
of your finances.

#### Categories and Subcategories

<div align="center">
  <img src="app/javascript/images/screenshots/category_car_landscape.png" alt="Category page for car" height="450px">
</div>

Our category system is designed for flexibility and precision. You can organize transactions into categories like
"Food" or "Transportation" and break them down further into subcategories like "Groceries" or "Dining Out". Categories
can be used for expenses or income, and can be marked as favourites for quick access. Category pages show transaction
activity, summaries, subcategories, and budget information where available.

#### Wallets and Profiles

Wallets help you track money across different accounts or purposes. Each wallet has a balance based on its
transactions, and you can assign transactions to a wallet when recording or importing them.

Profiles keep finances separate, with their own currency, wallets, categories, transactions, and budgets. You can
create multiple profiles and switch between them, or invite another user to share a profile and manage its finances
with you.

#### Budgets

Create a budget for a profile or for an individual category. Budgets can use fixed amounts or percentages, and
category budgets can also use the remaining profile budget. Track spending against each budget, review budget history,
and carry unused amounts forward when you choose.

#### Bank-statement imports

Import statements from N26, PTSB, and Revolut into a selected wallet. Before applying an import, review the
transactions and choose whether to import, skip, match, or block each one. The import process can match transactions
already in your profile, and saved import-name mappings help turn unclear bank descriptions into names that make sense
to you.

#### Reconciliations

Reconcile your profile by entering the balance you see for each wallet on a chosen date. Finance MicroManager compares
those amounts with the balances calculated from transactions and can create a correction transaction when there is a
difference. Once a reconciliation is finished, transactions before that date are protected from changes that would
alter the reconciled balance.

#### Transaction Automations

Set up recurring transactions to be created automatically on a daily, weekly, monthly, or custom schedule. Choose the
transaction details in advance, set when it should run, and decide how scheduled dates that fall on a weekend should
be handled.

#### Transaction Autofill

Create prediction rules with conditions and actions to fill in transaction details as you enter a transaction. For
example, a rule can recognize a matching transaction name and fill in its category or wallet. These rules can also
help categorize and name transactions during an import.

#### Other noteworthy features

- Support for English and Brazilian Portuguese languages
- Light and dark themes
- Responsive layout for mobile and desktop
- Progressive Web App support
- Keyboard shortcuts for common actions
- Account settings for your name, email, password, default profile, and language
- Email confirmation, password recovery, and account unlocking

<hr>

## Self-hosting

Finance MicroManager is packaged as a Docker image and deployed to Kubernetes. The release workflow builds and pushes
the image; see [DEPLOYMENT.md](./DEPLOYMENT.md) for the current deployment process. The deployment script is managed
outside this repository.

### Built With

* [![Kubernetes][kubernetes-shield]][kubernetes-url]
* [![Ruby on Rails][rails-shield]][rails-url]
* [![Vue][Vue.js]][Vue-url]
* [![Bootstrap][Bootstrap.com]][Bootstrap-url]
* [![Font Awesome][fontawesome-shield]][fontawesome-url]

### Prerequisites

* PostgreSQL
* Redis
* Ruby version specified in `.ruby-version`
* Node version specified in `.nvmrc`

### Installation

Install the JavaScript dependencies with `yarn install`, then run `bin/setup` to install the gems and prepare the
database. Make sure PostgreSQL and Redis are running, then start the application with `bin/dev`.

#### Credentials

To configure credentials, use `config/credentials/credentials.yml.example` as a reference for the values needed by the
application, then configure the credentials for your environment.

<hr>

## Contributing

Contributions are what make open source such an amazing place to learn, inspire, and create.
Any contributions you make are **greatly appreciated**.

If you want to report a bug, or if you have a suggestion for a feature, please fork the project and create
a pull request.
Don't forget to give the project a star! Thanks again!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b my-amazing-feature`)
3. Commit your Changes (`git commit -m 'Implement some AmazingFeature'`)
4. Push to the Branch (`git push origin my-amazing-feature`)
5. Open a Pull Request


## License

Distributed under the MIT License. See `LICENSE.txt` for more information.

[release-shield]: https://img.shields.io/github/v/release/roooodcastro/finance-micromanager?style=flat-square
[release-url]: https://github.com/roooodcastro/finance-micromanager/releases
[build-status-shield]: https://img.shields.io/github/actions/workflow/status/roooodcastro/finance-micromanager/rubyonrails.yml?style=flat-square
[build-status-url]: https://github.com/roooodcastro/finance-micromanager/actions
[license-shield]: https://img.shields.io/github/license/roooodcastro/finance-micromanager.svg?style=flat-square
[license-url]: https://github.com/roooodcastro/finance-micromanager/blob/master/LICENSE.txt
[rails-shield]: https://img.shields.io/badge/Ruby%20on%20Rails%208.1-D30100?style=flat-square&logo=rubyonrails&logoColor=FFFFFF
[rails-url]: https://rubyonrails.org/
[Vue.js]: https://img.shields.io/badge/Vue.js%203-35495E?style=flat-square&logo=vuedotjs&logoColor=4FC08D
[Vue-url]: https://vuejs.org/
[Bootstrap.com]: https://img.shields.io/badge/Bootstrap%205.3-563D7C?style=flat-square&logo=bootstrap&logoColor=white
[Bootstrap-url]: https://getbootstrap.com
[kubernetes-shield]: https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white
[kubernetes-url]: https://kubernetes.io/
[fontawesome-shield]: https://img.shields.io/badge/Font%20Awesome-528DD7?style=flat-square&logo=fontawesome&logoColor=white
[fontawesome-url]: https://fontawesome.com/
