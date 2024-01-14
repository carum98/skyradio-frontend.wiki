Up docker image
```bash
docker run --detach -e PORT=3000 -e NUXT_API_BASE_URL=<url> -p 3000:3000 <container-name>
```

Get network names
```bash
docker inspect -f '{{.Name}}: {{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' $(docker ps -q)
```