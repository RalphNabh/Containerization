# Lab 10 runbook (Q1–Q6)

Run every command from the folder named in each section. Take each screenshot
right after the command it belongs to.

## 0. One-time setup (macOS, Apple Silicon)

```bash
brew install --cask docker        # Docker Desktop, then open it once and wait for "Engine running"
brew install minikube kubectl
docker version && minikube version && kubectl version --client
```

---

## Part 1: plain Docker commands (Q1, Q2)

### Build the server image (folder `books-rest-api`)

```bash
cd books-rest-api
docker image build --network=host -t books-rest-api:latest .
docker image ls
```

### Network, MySQL and server containers

```bash
docker network create mysql-network
docker network ls

docker container run -d --name mysqldb \
  --network mysql-network \
  -v mysql-data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=booksDb \
  mysql:9

# wait ~20 s for MySQL to finish starting, then:
docker container run -d --network mysql-network \
  --name booksserver \
  -e MYSQL_USER=root \
  -e MYSQL_PASSWORD=root \
  -e MYSQL_DB=booksDb \
  -e MYSQL_HOST=mysqldb \
  -p 8080:8080 \
  books-rest-api:latest

docker container ls          # <-- Q1 screenshot
```

Quick check: `curl http://localhost:8080/books-api/books`.
If `booksserver` exited because MySQL was not ready yet, run
`docker container start booksserver`.

### Client image and container (folder `bookstore-client`)

```bash
cd ../bookstore-client
docker image build -t books-api-client:latest .

docker container run -d \
  --name booksclient \
  -e API_URL='http://localhost:8080/books-api/' \
  -p 4100:80 \
  books-api-client:latest

docker container ls          # <-- Q2 screenshot (3 containers)
```

Open http://localhost:4100 and check the bookstore loads.

### Clean up before Compose (the ports would clash)

```bash
docker container stop booksclient booksserver mysqldb
docker container rm booksclient booksserver mysqldb
docker network rm mysql-network
```

---

## Part 2: Docker Compose (Q3), folder `docker`

```bash
cd ../docker
docker compose up -d --build   # <-- Q3 screenshot
docker compose ps
```

Open http://localhost:4100. The server waits for the MySQL health check, so
the first start can take about 30 s.

```bash
docker compose down
```

---

## Part 3: Kubernetes with Minikube (Q4–Q6), folder `k8s`

The images built above must still be in your local Docker (`docker image ls`).

```bash
minikube start
minikube image load books-rest-api:latest
minikube image load books-api-client:latest

cd ../k8s
kubectl apply -f .             # <-- Q4 screenshot
kubectl get deployments        # <-- Q5 screenshot (wait until READY is 1/1, 2/2, 2/2)
```

`booksserver` pods may restart once or twice while MySQL starts. That is
normal; wait until all deployments show READY.

Port forwarding: each command blocks, so run each one in its own terminal tab:

```bash
kubectl port-forward service/booksserver 8080:8080
```

```bash
kubectl port-forward service/booksapp 4100:4100
```

Open http://localhost:4100 and check the bookstore works.

```bash
kubectl get pods               # <-- Q6 screenshot (1 mysql, 2 booksserver, 2 booksapp)
```

### Show that Kubernetes replaces a deleted pod

```bash
kubectl get pods -l app=booksserver
kubectl delete pod <one-booksserver-pod-name>
kubectl get pods -l app=booksserver   # a new pod with a new name and low AGE appears
```

Take a screenshot of the before and after lists for the report.

### Clean up

```bash
kubectl delete -f .
minikube stop
```

---

## What was changed from the starter repo

| File | Change | Why |
|---|---|---|
| `books-rest-api/Dockerfile` | `chmod +x gradlew` + `./gradlew bootJar` (was `chmod +x gradle` / `gradle bootJar`) | Use the project's Gradle 8.8 wrapper like the lab says, not whatever Gradle version the base image ships |
| `bookstore-client/angular.json` | Added `src/assets` to the build assets | `env.json` is now also in the build, so `ng serve` works outside Docker too |
| `k8s/booksserver-deployment.yaml` | `replicas: 2` | The lab needs two server pods for the delete-pod demo |
| `k8s/booksclient-deployment.yaml` | `replicas: 2` | Matches the lab spec |
| `k8s/mysql-deployment.yaml` | `mysql:9` | Same MySQL version as Docker Compose |
| `README.md` | Server port-forward uses `service/booksserver` | It pointed at `booksapp` by mistake |
