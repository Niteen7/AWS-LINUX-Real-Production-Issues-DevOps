# Docker Scenario-Based Interview Questions & Answers (0–3 Years Experience)

## SECTION 1: Docker Basics Scenarios (1–10)

**1. Container exits immediately after starting**

Answer: The main process inside the container has completed. A container runs only as primary process is active.

**2. Works locally but fails in production**

Answer: Possible causes include missing environment variables, incorrect port mappings, dependency differences, volume path issues, or architecture mismatch.

**3. Code updated but container runs old version**

Answer: The image was not rebuilt. Rebuild using: `docker build --no-cache -t app .`

**4. Port not accessible from browser**

Answer: Port mapping missing. Use: `docker run -p 8080:8080 image_name`

**5. Container cannot connect to database**

Answer: Check network configuration, service name, database readiness, credentials, or firewall/security group rules.

**6. Data lost after container deletion**

Answer: Use volumes for persistence: `docker run -v myvolume:/data image`

**7. Container consuming too much memory**

Answer: Limit memory usage: `docker run -m 512m image`

**8. Multiple containers need communication**

Answer: Create and use a custom network: `docker network create mynet`

**9. Different configurations for dev and prod**

Answer: Use environment variables or separate compose files.

**10. Secret accidentally pushed in image**

Answer: Immediately rotate credentials and rebuild image without secrets.

## SECTION 2: Dockerfile Scenarios (11–20)

**11. Build is very slow**

Answer: Optimize layer caching and place frequently changing layers at the bottom of the Dockerfile.

**12. Image size too large**

Answer: Use Alpine base images, remove unnecessary packages, and apply multi-stage builds.

**13. Missing dependency error**

Answer: Install required dependencies inside Dockerfile.

**14. Reduce attack surface**

Answer: Use minimal base image and run container as non-root user.

**15. Container runs as root**

Answer: Add a non-root user in Dockerfile using `USER appuser`.

**16. Faster CI/CD builds**

Answer: Use layer caching and a proper `.dockerignore` file.

**17. Runtime configuration needed**

Answer: Use environment variables instead of hardcoding values.

**18. Logs not visible**

Answer: Ensure application logs to STDOUT/STDERR.

**19. Too many RUN commands**

Answer: Combine RUN commands to reduce image layers.

**20. Debug build failure**

Answer: Use verbose build output: `docker build --progress=plain`

## SECTION 3: Networking Scenarios (21–30)

**21. Containers cannot ping each other**

Answer: They are on different Docker networks.

**22. Container cannot access internet**

Answer: Network misconfiguration, DNS issue, or proxy restrictions.

**23. Container needs to access host service**

Answer: Use `host.docker.internal`.

**24. Need fixed IP for container**

Answer: Use a custom bridge network with defined IP range.

**25. Microservices architecture setup**

Answer: Use Docker Compose and refer to services by name.

**26. High latency between containers**

Answer: Check network driver and resource constraints.

**27. Isolate environments**

Answer: Create separate Docker networks.

**28. Port conflict error**

Answer: The host port is already in use.

**29. Internal-only container**

Answer: Do not expose ports to host.

**30. Inspect Docker network**

Answer: Use `docker network inspect network_name`.

## SECTION 4: Docker Compose Scenarios (31–40)

**31. App starts before DB**

Answer: Use `depends_on` and `healthcheck` configuration.

**32. Restart policy required**

Answer: In compose file use: `restart: always`

**33. Different staging config**

Answer: Use multiple compose files (e.g., `docker-compose.override.yml`).

**34. Scale service**

Answer: `docker compose up --scale app=3`

**35. Shared volume across services**

Answer: Define named volume in compose file.

**36. Logs for specific service**

Answer: `docker compose logs service_name`

**37. Service crashes repeatedly**

Answer: Inspect logs and verify health checks.

**38. Environment variables in compose**

Answer: Use `.env` file.

**39. Rebuild only one service**

Answer: `docker compose build service_name`

**40. Clean unused resources**

Answer: `docker system prune`

## SECTION 5: Production & Advanced Scenarios (41–50)

**41. Zero downtime deployment**

Answer: Use rolling updates via orchestration tools like Docker Swarm or Kubernetes.

**42. Container keeps restarting**

Answer: Application crash or failing health check.

**43. CPU spike inside container**

Answer: Limit CPU usage: `docker run --cpus="1.0" image`

**44. Image version control**

Answer: Use tagged versions (v1.0, v1.1).

**45. Scan image for vulnerabilities**

Answer: Use tools like Docker scan or Trivy.

**46. Logs filling disk**

Answer: Configure log driver and log rotation.

**47. CI/CD integration flow**

Answer: Build → Push to registry → Deploy.

**48. Registry authentication**

Answer: `docker login`

**49. Manage secrets securely**

Answer: Use Docker secrets or secure environment injection via CI/CD.

**50. Why containerization improves DevOps**

Answer: Provides consistency, portability, scalability, and faster deployments.
