# PostgreSQL Connection Refused: Quick Troubleshooting Guide

Getting a `connection refused` error when connecting to PostgreSQL?

This usually means your application cannot establish a network connection with the database server. Common causes include a stopped PostgreSQL service, incorrect host settings, or an unavailable database port.

Here are a few basic checks.

## 1. Check PostgreSQL Service Status

On Linux systems using systemd:

```bash
sudo systemctl status postgresql
```

If the service is inactive, start it:

```bash
sudo systemctl start postgresql
```

## 2. Verify the Database Port

PostgreSQL commonly uses port `5432`.

On Linux, check whether anything is listening on it:

```bash
sudo ss -ltnp | grep 5432
```

On macOS:

```bash
sudo lsof -i :5432
```

## 3. Review Your Connection Settings

Check your application's database configuration:

```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=mydatabase
```

Make sure the hostname and port match your PostgreSQL setup.

If your application and database run in separate Docker Compose containers, use the database service name instead of `localhost`.

## 4. Inspect Docker Database Logs

If PostgreSQL runs inside Docker, check active containers:

```bash
docker ps
```

Inspect the database container logs:

```bash
docker logs CONTAINER_NAME
```

Look for startup errors or configuration problems.

## More Troubleshooting Resources

Database connectivity and Docker networking issues can sometimes overlap.

- [PostgreSQL Connection Refused: Complete Troubleshooting Guide](https://biztechpulsehub.com/postgresql-connection-refused-fix/)
- [Docker Compose Port Already in Use: Port Conflict Solutions](https://biztechpulsehub.com/docker-compose-port-already-in-use/)

Visit BizTechPulseHub for additional troubleshooting methods, configuration explanations, and practical solutions.

**Note:** Check service status, network settings, and database logs before changing authentication or firewall configurations.
