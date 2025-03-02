## Installing Bun & Repo Setup

1. Install Bun by running one of the following commands:

```
curl -fsSL https://bun.sh/install | bash # macOS, Linux, or WSL
```

```
powershell -c "irm bun.sh/install.ps1|iex" # Windows
```

2. Clone the HiveMind repository

3. Open a terminal at the cloned repository and run the following commands:

```
bun install
bun run start
```

4. Visit http://localhost:3000 for a surprise!

## Postgres Database Setup

(On MacOS, assuming Brew is installed)

1. Run the following commands to install & run the Postgres service:
```
brew install postgresql # install PostgreSQL
brew services start postgresql # start the PostgreSQL service
```

2. Create the `rag_db` PostgreSQL database by entering the interactive shell:
```
psql postgres
CREATE DATABASE rag_db;
\q
```

3. Verify that you can interact with this new database from the command line:
```
psql rag_db
\q
```
