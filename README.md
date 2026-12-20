# AzureCloudLab — Azure Bonus Submission

## Project
A small Flask web application deployed in a Docker container on an Azure Linux VM.

## Application endpoints
- `/` — application landing page.
- `/health` — JSON health check.

## Source layout
- `app/app.py` — Flask application.
- `app/requirements.txt` — Python dependencies.
- `app/Dockerfile` — Docker image definition.
- `scripts/azure-cli-commands.sh` — representative Azure CLI commands used for the lab.

## Build and run locally
From the `app` directory:

```bash
docker build -t azurecloudlab:v1 .
docker run -d --name azurecloudlab -p 5000:5000 azurecloudlab:v1
```

Open `http://localhost:5000/health`.

## Azure deployment notes
The lab deployment used an Ubuntu 24.04 LTS Azure VM in Austria East. The container listened on port 5000. The VM Network Security Group allowed TCP/5000 only from the student's public IP address (not from all Internet addresses).

Persistent application data was mounted from an Azure Managed Disk at `/mnt/azurecloudlab-data` into the container at `/data`. The disk was formatted as ext4 and configured in `/etc/fstab` by UUID.

## Security
- Do not commit private SSH keys, passwords, account tokens, or SAS URLs.
- SAS URLs are temporary credentials. Generate a fresh, short-lived read-only SAS when demonstrating access.
- Restrict administrative access and application ports to trusted source IPs.
