Follow these steps to deploy your application using Docker Compose.

---

### Step 1: Install Docker and Docker Compose  
Ensure Docker and Docker Compose are installed on your system.  
- [Install Docker](https://docs.docker.com/get-docker/)  
- [Install Docker Compose](https://docs.docker.com/compose/install/)

---

### Step 2: Clone the Repository  
Clone the CIP68Generator's repository:  
```bash
git clone https://github.com/cardano2vn/cip68generator.git
cd cip68generator
```

---

### Step 3: Configure the Environment Variables  
1. Copy the provided example `.env` file:  
   ```bash
   cp .env.example .env
   ```  
2. Open the `.env` file and edit it to match your configuration.

---

### Step 4: Start the Application  
Run the following command to start the application using Docker Compose:  
```bash
docker-compose up -d
```

The `-d` flag runs the containers in detached mode.

---

### Step 5: Verify the Deployment  
1. Check running containers:  
   ```bash
   docker ps
   ```
2. Access your application in a browser at `http://localhost:3785` (or the port specified in `docker-compose.yml`).

---

### Step 6: Manage the Application  
- **Stop the application**:  
  ```bash
  docker-compose down
  ```
- **View logs**:  
  ```bash
  docker-compose logs -f
  ```
- **Update the application**:  
  Pull the latest changes, then restart the services:
  ```bash
  git pull origin main
  docker-compose down
  docker-compose up -d
  ```

---

### **Tips**

- Always keep a backup of your `.env` file before making changes.
- For production, ensure secure configurations, such as SSL and proper firewall settings.
- Use tools like `docker-compose restart` to restart individual services if needed.
- For the first deployment, you need to create the tables in the database , run the following command to apply the Prisma schema to your database:  
   ```bash
   npx prisma db push
   ```
