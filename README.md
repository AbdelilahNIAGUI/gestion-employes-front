# Gestion Employes Front

A responsive Angular web application for managing employee records. It provides a paginated employee table and supports adding, editing, and deleting employees through a remote REST API.

## Features

- View all employees in an Angular Material table
- Add an employee through guided dialogs
- Edit employee information
- Delete an employee after confirmation
- Paginate and sort employee records
- Use Bootstrap, Angular Material, Font Awesome, and SweetAlert for the interface

## Technology

- Angular 8
- Angular CLI 8
- Angular Material 8
- RxJS 6
- Bootstrap 4
- Font Awesome
- SweetAlert 2
- TypeScript 3.4

## Employee Data

Each employee record contains:

| Field | Description |
| --- | --- |
| `id` | Unique employee identifier |
| `nom` | Last name |
| `prenom` | First name |
| `numPoste` | Employee workstation number |
| `departement` | Employee department |

## API Integration

The frontend sends requests to the REST API configured in `src/environments/environment.ts`:

```text
https://gestion-employes.herokuapp.com/gestion-employes
```

The API operations used by the application are:

| Action | HTTP method | Endpoint |
| --- | --- | --- |
| List employees | `GET` | `/liste` |
| Add an employee | `POST` | `/` |
| Edit an employee | `PUT` | `/` |
| Delete an employee | `DELETE` | `/{id}` |

The API base URL is defined by `environment.apiUrl` and is the same for development and production builds in the current configuration.

## Getting Started

### Requirements

- Node.js compatible with Angular CLI 8
- npm
- The employee REST API must be accessible

Because this is an Angular 8 project, an older Node.js release may be required if the application fails to start with a modern Node.js version.

### Installation

```bash
npm install
```

### Development Server

```bash
npm start
```

Open <http://localhost:4200/employe>.

The development server reloads the application whenever source files change.

## Available Commands

| Command | Description |
| --- | --- |
| `npm start` | Start the Angular development server |
| `npm run build` | Build the application |
| `npm run build -- --prod` | Create an optimized production build |
| `npm test` | Run Karma unit tests |
| `npm run lint` | Run TSLint |
| `npm run e2e` | Run Protractor end-to-end tests |

## Project Structure

```text
src/
  app/
    components/
      employe/
        employe.component.ts     # Employee page behavior
        employe.component.html   # Employee table and actions
        employe.component.scss   # Employee page styles
        employe.component.spec.ts
    services/
      employe.service.ts         # HTTP API integration
      employe.service.spec.ts
    app-routing.module.ts        # Application routes
    app.module.ts                # Angular module configuration
    app.component.ts             # Root application component
  environments/
    environment.ts               # Development API configuration
    environment.prod.ts          # Production API configuration
  assets/                        # Static application assets
  styles.scss                    # Global styles
  main.ts                        # Application entry point
```

## Application Flow

1. Angular bootstraps `AppModule` from `src/main.ts`.
2. The router opens `EmployeComponent` for the `/employe` route.
3. `EmployeComponent` calls `EmployeService.getAllData()`.
4. `EmployeService` uses Angular `HttpClient` to request the employee list.
5. The response is assigned to a `MatTableDataSource`.
6. Employee actions call the corresponding service methods and reload the table after success.

## Routing

The application has one configured route:

```text
/employe
```

The `src/_redirects` file contains a Netlify-compatible fallback rule that redirects requests to `index.html`, allowing direct navigation to Angular routes in deployed environments.

## Tests

Unit tests use Jasmine and Karma. End-to-end tests use Protractor.

```bash
npm test
npm run e2e
```

The current test suite contains basic project scaffolding. API integration and employee CRUD workflows can be covered further with HTTP mocking and component tests.

## Production Build

```bash
npm run build -- --prod
```

The compiled files are written to:

```text
dist/gestion-employes-front
```
