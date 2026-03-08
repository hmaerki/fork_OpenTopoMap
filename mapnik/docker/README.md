
```bash
# Build the image
docker build -t opentopomap .

# Run the container
docker run -d \
  -p 8080:80 \
  --name opentopomap_server \
  opentopomap
```
