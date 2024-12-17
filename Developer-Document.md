# Developer Document

Under Construction.

## Debug

### How to Retrieve Logs from Docker Containers

If you encounter errors or unexpected behaviors, you can inspect the raw logs using the `docker logs` command.

```bash
docker container ls  # List running containers to find the container names related to ChatChemTS
docker logs [CONTAINER_NAME]  # Example: chatchemts-chatbot-1 or chatchemts-api_chemtsv2-1
```

