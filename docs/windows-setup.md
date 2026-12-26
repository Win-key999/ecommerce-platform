# Windows 11 setup and verification

Run in PowerShell:

```powershell
java -version        # expect 17.x
mvn -v               # expect Java 17 in the output
git --version
docker version
docker compose version
wsl --status
minikube version
```

Recommended WSL2 limits (Kafka + Postgres + RabbitMQ + Redis + services need memory).
Create `%UserProfile%\.wslconfig`:

```
[wsl2]
memory=8GB
processors=4
```
Then run `wsl --shutdown` and restart Docker Desktop.

Initialise the repository:

```powershell
cd C:\dev\ecommerce-platform
git init -b main
git add .
git commit -m "chore: phase 1 repository skeleton"
git remote add origin https://github.com/<your-username>/ecommerce-platform.git
git push -u origin main
mvn -q -N validate
mvn clean verify
```

Eclipse: File > Import > Maven > Existing Maven Projects, select the repo root.
