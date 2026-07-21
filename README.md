# raygen-links-site

A SvelteKit-based linktree-like site running on Cloudflare Workers, using Cloudflare D1 for data storage and Better Auth for authentication.

## Project Architecture

- **Frontend/Backend**: [SvelteKit](https://kit.svelte.dev/) deployed on Cloudflare Workers.
- **Database**: [Cloudflare D1](https://developers.cloudflare.com/d1/), a serverless SQL database.
- **Authentication**: [Better Auth](https://www.better-auth.com/) for user management and session handling.
- **Styling**: Tailwind CSS for a responsive, modern UI.

## SQL Schema (D1)

The following schema defines the tables for users, links, and analytics.

```sql
-- Users table (managed largely by Better Auth)
CREATE TABLE user (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT NOT NULL UNIQUE,
    email_verified BOOLEAN NOT NULL,
    image TEXT,
    created_at DATETIME NOT NULL,
    updated_at DATETIME NOT NULL
);

-- Sessions table (managed by Better Auth)
CREATE TABLE session (
    id TEXT PRIMARY KEY,
    expires_at DATETIME NOT NULL,
    token TEXT NOT NULL UNIQUE,
    created_at DATETIME NOT NULL,
    updated_at DATETIME NOT NULL,
    ip_address TEXT,
    user_agent TEXT,
    user_id TEXT NOT NULL REFERENCES user(id)
);

-- Links table
CREATE TABLE links (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL REFERENCES user(id),
    title TEXT NOT NULL,
    url TEXT NOT NULL,
    icon TEXT,
    is_active BOOLEAN DEFAULT TRUE,
    display_order INTEGER DEFAULT 0,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Analytics table
CREATE TABLE analytics (
    id TEXT PRIMARY KEY,
    link_id TEXT NOT NULL REFERENCES links(id),
    clicked_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    referer TEXT,
    country TEXT
);
```

## wrangler.toml Configuration

Example configuration for deploying to Cloudflare Workers with D1 bindings.

```toml
#:schema node_modules/wrangler/config-schema.json
name = "raygen-links-site"
compatibility_date = "2024-04-01"
pages_build_output_dir = ".svelte-kit/cloudflare"

[[d1_databases]]
binding = "DB"
database_name = "raygen-links-db"
database_id = "your-database-id-here"

[vars]
BETTER_AUTH_URL = "https://links.raygen.me"
# BETTER_AUTH_SECRET and other sensitive vars should be set via 'wrangler secret put'
```

## Setup & Deployment

1. **Clone the repo**: `git clone https://github.com/lordbagel42/raygen-links-site`
2. **Install dependencies**: `npm install`
3. **Create D1 Database**: `npx wrangler d1 create raygen-links-db`
4. **Apply Migrations**: `npx wrangler d1 execute raygen-links-db --file=./schema.sql`
5. **Run Locally**: `npm run dev`
6. **Deploy**: `npm run deploy`
