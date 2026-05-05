
# Quick run instructions

Short commands (PowerShell) to clone, build and run this project. No extra explanation — just the commands.

1) Clone

```powershell
git clone <repo-url>
cd ResumeIQ
```

2) Backend: build and run (Windows PowerShell)

```powershell
# Build (skip tests):
.\mvnw.cmd clean package -DskipTests

# Run (dev):
.\mvnw.cmd spring-boot:run

# Or run the packaged jar:
java -jar target\*.jar
```

3) Frontend (development)

```powershell
cd frontend
npm install
npm start
```

4) Build frontend for production and serve from backend (optional)

```powershell
cd frontend
npm install
npm run build
# Copy the production build into backend resources (PowerShell):
Copy-Item -Path .\build\* -Destination ..\src\main\resources\static -Recurse -Force
cd ..
.\mvnw.cmd clean package -DskipTests
java -jar target\*.jar
```

5) Push to GitHub

Option A (GitHub CLI):

```powershell
gh repo create <your-username>/<repo-name> --public --source=. --remote=origin --push
```

Option B (manual):

```powershell
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin git@github.com:<your-username>/<repo-name>.git
git push -u origin main
```

That's it.
