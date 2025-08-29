## types de routes
### Pizzas
- GET /pizzas ,List all pizzas
- GET /pizzas/:id
- POST /pizzas add a new pizza
- PUT /pizzas/:id ,Update a pizza
- DELETE /pizzas/:id ,Delete a pizza


### Ingredients
- GET /ingredients
- POST /ingredients
- DELETE /ingredients/:id

### Categories
- GET /categories
- POST /categories
- DELETE /categories/:id

# Modélisation de la base de données
### trois entités principales :

- Pizza : représente chaque pizza proposée (nom, prix).
- Ingrédient : liste tous les ingrédients disponibles.
- Pizza_Ingrédient : fait le lien entre les pizzas et leurs ingrédients