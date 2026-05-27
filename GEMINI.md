# CodePath WEB103: Creatorverse Project Rules

## ⚠️ Global Context Override

- **Backend:** This project uses **Supabase** as a Backend-as-a-Service (BaaS). Do NOT generate any Express.js, Node.js backend controllers, or raw SQL. All database interactions must happen on the client-side via the Supabase JS client.
- **Build Tool:** Vite.
- **Styling:** PicoCSS (minimalist semantic CSS). Do not generate Tailwind or custom CSS unless absolutely necessary.

## Frontend Architecture & Routing

- **Framework:** React with Functional Components and Hooks (`useState`, `useEffect`).
- **Routing:** Use `react-router-dom` v6+. All internal navigation must use React Router's `<Link>` or `useNavigate` instead of standard `<a>` tags.
- **List Rendering & Filtering:** Strictly use JavaScript's `.map()` to render the creator lists and `.filter()` for search or deletion logic.

## Database & CRUD Constraints

- **Model Context:** The primary entity is a `Creator` containing: `name` (string), `url` (string), `description` (string), and an optional `imageURL` (string).
- **Fetching & Mutating:** \* All Supabase API calls must utilize `async/await` syntax.
  - Never use `.then().catch()` chains.
  - Wrap all data fetching and mutations in `try/catch/finally` blocks to gracefully handle loading states and error UI.

## Code Style

- Continue enforcing human-readable variable names (avoid `payload`, `data`, `item`).
- Use plain JavaScript (ES6+). Do not use TypeScript.
