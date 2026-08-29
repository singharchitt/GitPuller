# GitPuller

A Spring Boot web app for browsing a GitHub repo's file tree and downloading individual files or entire folders as a zip — no cloning required.

**Stack:** Java 21, Spring Boot, GitHub Contents API, JSP, zt-zip

**Setup:**
```bash
export GITHUB_TOKEN=your_token
./mvnw spring-boot:run
```
Open `http://localhost:4000`, paste a repo URL, browse, and download.

**License:** MIT
