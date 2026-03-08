
```bash
# Build the image
docker build -t opentopomap .

# Run the container
docker run -it --rm \
  -p 8080:80 \
  --name opentopomap_server \
  opentopomap
```


http://octoprobe4.local:8080/
