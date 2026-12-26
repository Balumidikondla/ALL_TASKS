
# 🐳 Task 4.6: Keep Your Data with a Docker Volume

**Level:** Intermediate  
**Technology:** Docker, PostgreSQL 16

## 📌 Objective

Understand how Docker volumes provide persistent storage and prevent data loss when containers are deleted or recreated.

## 📖 What is a Docker Volume?

A Docker volume is a storage location managed by Docker.

It stores data separately from containers, allowing the data to remain available even after a container is deleted.

## 🌍 Real-Time Scenario

A developer accidentally deletes a database container, causing the application to lose access to its records.

To prevent this problem, we use Docker volumes to store database files independently of the container.

---

## 🛠️ Practical Implementation

### Step 1: Start PostgreSQL Without a Named Volume

```bash
docker run -d --name db -e POSTGRES_PASSWORD=lab123 postgres:16
```

This command creates and starts a PostgreSQL container.

Verify:

```bash
docker ps
```

### Step 2: Create a Table and Insert Data

```bash
docker exec -it db psql -U postgres -c "create table t(id int); insert into t values (1);"
```

Expected output:

```text
CREATE TABLE
INSERT 0 1
```

Verify the records:

```bash
docker exec -it db psql -U postgres -c "select * from t;"
```

Expected result:

```text
 id
----
  1
(1 row)
```

### Step 3: Delete the Container

```bash
docker rm -f db
```

The container is removed. Its database files are no longer automatically available to a newly created container.

**Note:** PostgreSQL may leave an anonymous Docker volume behind, but a new container will not automatically reuse it.

### Step 4: Create a Named Docker Volume

```bash
docker volume create pgdata
```

Expected output:

```text
pgdata
```

This creates a persistent volume named `pgdata`.

### Step 5: Start PostgreSQL with the Volume

```bash
docker run -d --name db -e POSTGRES_PASSWORD=lab123 -v pgdata:/var/lib/postgresql/data postgres:16
```

Explanation:

- `-d`: Runs the container in the background.
- `--name db`: Sets the container name.
- `-e`: Sets the database password.
- `-v`: Attaches the Docker volume.
- `postgres:16`: Uses PostgreSQL version 16.

### Step 6: Insert Data into PostgreSQL

```bash
docker exec -it db psql -U postgres -c "create table t(id int); insert into t values (1);"
```

The database records are now stored in the named volume.

### Step 7: Delete the Container

```bash
docker rm -f db
```

The container is deleted, but the `pgdata` volume remains.

### Step 8: Recreate the Container

```bash
docker run -d --name db -e POSTGRES_PASSWORD=lab123 -v pgdata:/var/lib/postgresql/data postgres:16
```

The new container uses the same volume.

### Step 9: Verify Data Persistence

```bash
docker exec -it db psql -U postgres -c "select * from t;"
```

Expected output:

```text
 id
----
  1
(1 row)
```

**Result:** The database record is still available after deleting and recreating the container.

### Step 10: List Docker Volumes

```bash
docker volume ls
```

Expected output includes:

```text
DRIVER    VOLUME NAME
local     pgdata
```

---

## 📸 Screenshots

Add your screenshots inside the `screenshots` folder.

### 1. PostgreSQL Container Running
![Container Running](screenshots/container_running.png)

### 2. Table Created and Data Inserted
![Data Inserted](screenshots/data_inserted.png)

### 3. Data Verification
![Data Verification](screenshots/data_verification.png)

### 4. Container Deleted
![Container Deleted](screenshots/container_deleted.png)

### 5. Docker Volume Created
![Volume Created](screenshots/volume_Inserted into Volume
screenshots/volume_data_inserted.png

### 8. Container Deleted Again
screenshots/container_removed.png

### 9. Container Recreated
screenshots/container_recreated.png

### 10. Data Recovered Successfully
screenshots/data_recovered.png

### 11. Docker Volumes Listed
screenshots/volume_list.png

---

## 🎯 Interview Questions

### Q1. What is a Docker volume?

A Docker volume is persistent storage managed by Docker. It stores data independently of the container lifecycle.

### Q2. Why do we use Docker volumes?

We use Docker volumes to prevent data loss when containers are deleted or recreated.

### Q3. What is the difference between a Docker volume and a bind mount?

| Docker Volume | Bind Mount |
|---|---|
| Managed by Docker | Uses a host filesystem path |
| Created using Docker commands | Uses a host directory or file |
| Suitable for database storage | Useful for sharing configuration and source code |
| Independent of container lifecycle | Independent of container lifecycle |

### Q4. What happens when a container using a named volume is deleted?

The container is removed, but the named volume and its data remain available.

---

## ✅ Final Result

Successfully demonstrated Docker data persistence using a named volume.

- Created a PostgreSQL database.
- Inserted records into a table.
- Created and attached a Docker volume.
- Deleted and recreated the database container.
- Verified that the original records were preserved.

## 🏁 Conclusion

This task helped me understand how Docker volumes provide persistent storage.

I learned how to protect database records from container deletion and reuse the same volume with a new container.
