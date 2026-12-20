# Lab 14 Git : Pipeline CI/CD Complet (GitHub Actions + SonarQube + Docker)

Dépôt : `https://github.com/lahsainiyassine/lab14-git`

Pipeline complet orchestrant Maven (`compile` + `test` + surefire artifacts), analyse `SonarQube` (Quality Gate), build Docker multi-stage (`Dockerfile`) et push de l'image via `.github/workflows/ci-cd.yml`.

## Commandes principales

```bash
.\mvnw.cmd clean package
java -jar target\my-app-0.0.1-SNAPSHOT.jar  # http://localhost:8080/hello
```

## Captures d'écran d'exécution

### 1. Build Maven, tests JUnit et packaging JAR
![Build Maven, tests JUnit et packaging JAR](screenshots/01-maven-build-et-tests.png)

### 2. Vérification HTTP live `GET http://localhost:8080/hello`
![Vérification HTTP live `GET http://localhost:8080/hello`](screenshots/02-hello-endpoint-live.png)

### 3. Pipeline complet `.github/workflows/ci-cd.yml`
![Pipeline complet `.github/workflows/ci-cd.yml`](screenshots/03-pipeline-ci-cd-et-dockerfile.png)
