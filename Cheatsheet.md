# Locations
1. [localhost supabase](http://localhost:54323/project/default)
1. [localhost app](http://localhost:5173)

# [supabase](https://github.com/supabase/)
Supabase is a value add to a postgresql data store. 
* There are multiple repositories for [Supabase|https://github.com/supabase/]
* https://github.com/supabase/cli has the instructions to install the `supabase` command.
* **Usage**: There are a couple of ways to install supabase. If you are installing supabase locally to node with `npx` then all `supabase` command need to be prefixed with `npx` e.g., `npx supabase start`. If you installed directly with an '.deb' file or with `brew` then call the `supabase` commands as described.


# The Bingo application
## Updating the baseline
1. `supabase stop` Ensure supabase is stopped
1. Upgrade supabase cli to latest: probably via `brew upgrade` or `npm install supabase`
1. Update node to latest lts: `nvm install --lts`
1. `corepack enable` (enable `pnpm` and `yarn` binaries delivered with node)
1. `pnpm i`

## Starting the application
1. `supabase start` start the database

1. Update `.env` with the keys from the output of `supabase start`
   ```
   PUBLIC_SUPABASE_URL=http://localhost:54321
   PUBLIC_SUPABASE_ANON_KEY=<captured from `supabase start`>
   PGHOST=localhost
   PGPORT=54322
   PGDATABASE=postgres
   PGUSER=postgres
   PGPASSWORD=<...>
   ```
1. `scripts/data.sh load` loads the seed data. Requires PGHOST, PGPORT, PGDATABASE, PGUSER, PGPASSWORD in .env
   * Note: The seed data needs to be reloaded each time. The migrations only create the base tables.
   * Alternatively: `psql 'postgresql://postgres:postgres@localhost:54322/postgres' < supabase/seed_data/data.sql` load the seed data. Use 
1. `pnpm dev` to start the application

## Reload the data
1. `supabase db reset` recreates the database
[postgresql-client](https://www.postgresql.org/download/linux/ubuntu/)
1. `scripts/data.sh load` loads the seed data.

# Users
1. Test users - Password is `password`
   1. admin@email.com
   1. joe@email.com
   1. jane@email.com

# Database

## schemas
* **public** Bingo schema that contains the user data
* **system** Bingo schema that the permissions for a user that is only accessible by the system
* **auth**   Supabase schema that controls users. There are some triggers that get added to some elements in this schema.
## navigation

- `\?` : help
- `\dt` : list tables, views, sequences
- `SET search_path TO auth;` : set schema to auth
- `\dn` : list schemas

## databackup

- Commit the changes `supabase db commit 'migration_name'`
  ```bash
  export MIGRATION_NAME="example_migration_name"
  npx supabase db diff --schema public system --use-migra --file "$MIGRATION_NAME"
  ```

- Dump the data `scripts/data.sh dump`

## logs
```bash
# Follow the docker log
docker logs -f supabase_db_bingo

# Tail the postgres log inside of the container. The log rotates by the hour so you need to use a `*` wildcard so you have to start a shell in the container and then run the command.
docker exec -t supabase_db_bingo sh -c "tail -f /var/log/postgresql/*"
```

## Simulating a logged in user in psql
```sql
--SET request.jwt.claim.sub = 'MY USER ID';
SET request.jwt.claim.sub = 'be7dd07d-47dd-4118-b28f-9a9709a9c779';
SET ROLE authenticated;
select auth.uid();
select profile_id();
select is_member_of('408957cc-06bc-42a6-a005-4d48693ce578');
```

# Trivia
## Clone the wiki from github.com
  ```bash
  git clone https://github.com/wwall3r/bingo.wiki.git
  git clone git@github.com:wwall3r/bingo.wiki.git
  ```


