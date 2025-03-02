## Installing Bun & Repo Setup

1. Install Bun by running one of the following commands:

```
curl -fsSL https://bun.sh/install | bash # macOS, Linux, or WSL
```

```
powershell -c "irm bun.sh/install.ps1|iex" # Windows
```

2. Clone the HiveMind repository

Before installing dependencies and running the app, we must ensure that a PostgreSQL database called `rag_db` is set up locally, and that environment variables are properly set.

## PostgreSQL Database Setup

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

4. Add the following key-value pair to your repo's `.env`:
```
PG_CONNECTION_STRING=postgresql+asyncpg://localhost:5432/rag_db
```
If you do not yet have a `.env` file, simply create one at the root of the repository.

## OpenAI

1. Retrieve an API key from the [OpenAI developer platform](http://platform.openai.com/).
2. Insert your key into the repo's `.env` file as follows:
```
OPENAI_API_KEY=<your-key-here>
```

## Tying Everything Together

1. At the root of the repository, run the following commands
```
bun install
bun run start
```

2. In a separate terminal, run the following commands to test the server, setup/populate an example embeddings table, and query the example table like you would in a RAG application, respectively.

To test that the server is responsive:
```
curl -X GET http://localhost:3000
```

To create a `vectors` table and to populate it with chunks from `assets/hayao-miyazaki-chunks.json` (automatically embedded using OpenAI's embeddings API):
```
curl -X POST http://localhost:3000/setup
```

To ask a question about Hayao Miyazaki and to see from what context (embedding) the answer came from:
```
curl -X POST http://localhost:3000/query \
  -H "Content-Type: application/json" \
  -d '{"query":"In what year did Miyazaki began writing a manga called Kaze Tachinu"}'
```
