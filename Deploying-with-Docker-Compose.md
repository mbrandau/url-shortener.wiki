# Deploying with Docker Compose

```yaml
version: '3'
services:
  app:
    image: mbrandau/url-shortener
    ports:
    - 8081:80
    environment:
      POSTGRES: postgres://urlshortener@postgres/urlshortener
    links:
    - postgres
    depends_on:
    - postgres
  postgres:
    image: postgres
    environment:
      POSTGRES_USER: urlshortener
    volumes:
    - postgres:/var/lib/postgresql/data
volumes:
  postgres: {}
```

