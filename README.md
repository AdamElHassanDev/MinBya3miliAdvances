# MinBya3mili

A university project: a marketplace where people find tradesmen near them. A React front end (`APP/myapp`) and a Go API (`API/`) with the Chi router, JWT login and MySQL. "Near me" search uses MySQL's spatial distance functions, and coordinates are turned into city names with a geocoding API.

> **Heads up:** this is a university project from back when I was learning to code. The code is very much beginner level, and I left it as it was on purpose. It's here as a record of where I started, not as an example of how I write software today.

It has the mistakes you'd expect from a beginner: no tests, a JWT setup that's only safe if you set a strong key yourself, and a lot of rough edges.

## Run it

```bash
# database
mysql < APP/myapp/schema.sql

# API
cd API
cp .env.example .env     # fill in DB_ADDR, a long random JWT_KEY, GEOCODE_API_KEY
go run ./cmd/api

# front end
cd ../APP/myapp
npm install && npm start
```

## What I learned

Building a REST API in Go, auth with JWTs, spatial queries in MySQL, and wiring a React app to a real backend.
