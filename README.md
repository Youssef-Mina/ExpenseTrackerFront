# Expense Tracker: Angular frontend

Responsive Angular web app for recording, editing and visualizing daily expenses and income. It talks to the REST API in [ExpenseTrackerBack](https://github.com/Youssef-Mina/ExpenseTrackerBack).

## Features

- Sign up and sign in against the API
- Add expenses and income, and view them in separate lists
- Dashboard with charts of your spending (Chart.js)
- Routes under `/mytracker` are protected by a route guard
- Contact page and a not-found page

## Tech stack

Angular 20, TypeScript, HTML/CSS, Chart.js with `ng2-charts` and `chartjs-plugin-datalabels`.

## Run it locally

1. Start the backend first (see the [backend README](https://github.com/Youssef-Mina/ExpenseTrackerBack#readme)). It listens on port 3000.
2. Then:
   ```bash
   git clone https://github.com/Youssef-Mina/ExpenseTrackerFront.git
   cd ExpenseTrackerFront
   git checkout master
   npm install
   ng serve
   ```
3. Open `http://localhost:4200`.

The API address is hard-coded as `http://localhost:3000` in the services under `src/app/services/` (`auth-services.ts`, `expense-service.ts`, `income-service.ts`, `user-service.ts`). Change it there if your backend runs elsewhere.

## Screenshots

Screenshots are not added yet.

## Author

Youssef Mina, [GitHub](https://github.com/Youssef-Mina), [LinkedIn](https://linkedin.com/in/youssef-mina)

---

# Angular CLI reference (original generated README)

This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 20.1.5.

## Development server

To start a local development server, run:

```bash
ng serve
```

Once the server is running, open your browser and navigate to `http://localhost:4200/`. The application will automatically reload whenever you modify any of the source files.

## Code scaffolding

Angular CLI includes powerful code scaffolding tools. To generate a new component, run:

```bash
ng generate component component-name
```

For a complete list of available schematics (such as `components`, `directives`, or `pipes`), run:

```bash
ng generate --help
```

## Building

To build the project run:

```bash
ng build
```

This will compile your project and store the build artifacts in the `dist/` directory. By default, the production build optimizes your application for performance and speed.

## Running unit tests

To execute unit tests with the [Karma](https://karma-runner.github.io) test runner, use the following command:

```bash
ng test
```

## Running end-to-end tests

For end-to-end (e2e) testing, run:

```bash
ng e2e
```

Angular CLI does not come with an end-to-end testing framework by default. You can choose one that suits your needs.

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.
