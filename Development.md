Follow these steps to set up a development environment for the application.

## Prerequisites
* Ensure that [Node.js (version 20)](https://nodejs.org/) and npm are installed on your machine.
* Optionally, you can use [Bun.sh](https://bun.sh/) as an alternative runtime for improved performance.
## Steps to Set Up

### 1. Clone the GitHub Repository
Clone the project repository from GitHub to your local machine:
```bash
git clone https://github.com/cardano2vn/cip68generator.git
cd cip68generator
```

### 2. Install Dependencies
Install all necessary dependencies:
```bash
npm install -f
## or 
bun install
```

### 3. Configure Environment Variables
Copy the example environment file and modify it to set up your local environment:
```bash
cp .env.example .env
```
- **Database URL:**
  Ensure the `DATABASE_URL` points to a running PostgreSQL server. For example:
  ```env
  DATABASE_URL=postgresql://user:password@localhost:5432/dbname
  ```
- **IPFS Endpoint:**
  Ensure the `IPFS_ENDPOINT` points to a running [kubo server](https://github.com/ipfs/kubo).
  ```env
  IPFS_ENDPOINT="http://kubo.example"
  ```

### 4. Run Database Migrations
Set up the database schema using Prisma:
```bash
npx prisma migrate dev
## or
bunx prisma migrate dev
```

### 5. Start the Development Server
Run the application in development mode:
```bash
npm run dev
## or
bun dev
```

### 6. Access the Application
Open your browser and navigate to:
```
http://localhost:3000
```

## Tips
- Use `npm run lint` to check code quality.
- Restart the server after making significant changes to the `.env` file or dependencies.
- Upload storage function requires a kubo server to work.