# Data Analytics Platform

A React + TypeScript web application for exploring datasets and presenting information through interactive visualizations.

> **Note:** The repository's installed dependencies include CSV parsing, Excel workbook handling, Plotly visualizations, and Supabase client support. AI-powered analysis should only be described as available when a working AI service or backend is configured and included in this repository.

## Technology Stack

| Technology | Purpose |
|---|---|
| React | User interface |
| TypeScript | Type-safe application code |
| Vite | Development server and build tool |
| Plotly.js | Interactive charts |
| Papa Parse | CSV parsing |
| SheetJS (xlsx) | Excel workbook parsing |
| Supabase JS | Supabase client integration |
| Lucide React | Icon components |

## Getting Started

### Prerequisites

- Node.js (LTS recommended)
- npm

### 1. Clone the repository

```bash
git clone https://github.com/iamsudeeprathod-sudo/data_analyzing_tool.git
```

### 2. Open the project folder

```bash
cd data_analyzing_tool
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

Open the local URL printed by Vite in your terminal (usually `http://localhost:5173`).

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the local development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Run the TypeScript project type check |

## Environment Configuration

If the application uses Supabase or any external service, configure its public project URL and public client key using the environment variable names expected by the application. Keep private service-role keys and other secrets out of browser code and out of Git.

Do not commit your local `.env` files.

## Project Structure

The source directory is expected to contain the React application. Refer to the actual repository tree for the current component and module layout; this README intentionally avoids documenting folders that have not been verified.

## Production Build

```bash
npm run build
npm run preview
```

## Developer

**Sudeep Rathod**  
Aspiring Data Analyst | Developer

## Contributions

Suggestions and improvements are welcome. Please open an issue to discuss a significant change before submitting a pull request.

## License

No license file is currently documented in this repository. Add a `LICENSE` file if you intend to grant others permission to reuse, modify, or distribute this project.
