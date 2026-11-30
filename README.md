# Gusto Recipe Finder

Gusto is an early-stage recipe-finder web application repository. The current source tree contains a React frontend scaffold, Firebase and React Router dependencies, and a Python backend scaffold.

## Repository status

The repository is a work in progress. The frontend is based on Create React App and React 18. The backend directory contains placeholder Python modules and a requirements file, while the SQL schema and seed script are currently empty. A complete recipe-search or profile-management workflow cannot yet be verified from the committed implementation.

## Technology

| Area | Current repository components |
|---|---|
| Frontend | React 18, Create React App, React Icons |
| Routing | React Router DOM |
| Firebase | Firebase JavaScript SDK |
| Backend scaffold | Python |
| Data layer scaffold | SQL schema and seed-script placeholders |

## Repository layout

```text
gusto-recipe-finder/
└── recipe-website/
    ├── backend/
    │   ├── app/
    │   ├── requirements.txt
    │   └── run.py
    ├── database/
    │   ├── schema.sql
    │   └── seed.py
    ├── frontend/
    │   ├── public/
    │   ├── src/
    │   └── package.json
    └── package.json
```

## Run the frontend

1. Clone the repository:

   ```bash
   git clone https://github.com/LousyCake/gusto-recipe-finder.git
   cd gusto-recipe-finder/recipe-website/frontend
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm start
   ```

Create React App serves the frontend at [http://localhost:3000](http://localhost:3000) by default.

## Backend status

The Python backend is currently scaffolded rather than implemented. Its modules and dependency manifest should be completed before backend setup or API usage instructions are added.

## Recommended next steps

- Implement the recipe data model and backend routes.
- Define the Firebase integration and document its configuration.
- Complete the frontend screens and application flows.
- Add environment-variable examples without real credentials.
- Add meaningful tests and reproducible setup instructions.
- Remove committed virtual-environment and dependency-installation directories; manage dependencies through manifests and lockfiles instead.

## Security and configuration

Never commit Firebase service credentials, API keys, or other secrets. Use environment-specific configuration and validate all data received by backend endpoints.

## License

See [LICENSE](./LICENSE) for license terms.
