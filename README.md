# -Simulacro-API-de-Libros
Contexto: El equipo anterior dejó la API a medias. La autenticación de usuarios está completa. Vos tenés que implementar la parte de libros.
La colección books en MongoDB tiene estos campos:
json{
  "_id": "...",
  "title": "string",
  "author": "string",
  "genre": "string",
  "year": 1999,
  "rating": 8.5,
  "awards": {
    "wins": 3
  }
}
Tus tareas en orden:

GET /api/books?page=1&limit=10 — listado con paginación
GET /api/books/:id — detalle de un libro
GET /api/books?genre=Fiction — filtro por género (modificación del ejercicio 1)
GET /api/books/winners — top 10 libros con más premios
GET /api/books/latest — los 5 libros más recientes por año

Misma arquitectura: data → service → controller → routes
