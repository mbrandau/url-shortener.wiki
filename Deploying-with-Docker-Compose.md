# Deploying with Docker Compose

```yaml
version: '3'
services:
  app:
    image: mbrandau/url-shortener
    ports:
    - 80:80
    environment:
    - POSTGRES="postgres://postgres/urlshortener"
    links:
    - postgres
    depends_on:
    - postgres
  postgres:
    image: postgres
    environment:
    - POSTGRES_DB="urlshortener"
    volumes:
    - postgres:/var/lib/postgresql/data
volumes:
  postgres: {}
```

