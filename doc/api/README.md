[← Back to the README](../../README.md)

# API Documentation

- [Geolocation](geolocation.md)
- [Places](places.md)
- [Places List](placeslist.md)
- [Streets](streets.md)


## General information

- Base address of a local installation: `http://localhost:3000/api/geocoding`.
- All the endpoints use the method `GET` and return a JSON.
- There is no authentication.
- Requests from any origin are accepted (CORS is enabled), so the API can be called directly from a web page.
- Where an example shows `http://localhost:3000`, replace it with the address where the API is running.
- Spaces in the URL must be written as `%20` (for example `rua%20araujo`).


## Which endpoint should I use?

| I want to... | Endpoint |
|---|---|
| Get the geographic point of an address (street, number and year) | [Geolocation](geolocation.md) |
| Get all the registered addresses, with number, period and point | [Places](places.md) |
| Get all the registered addresses as simple text | [Places List](placeslist.md) |
| Get the streets with the line that draws each one | [Streets](streets.md) |
