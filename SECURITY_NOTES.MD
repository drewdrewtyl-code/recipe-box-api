

Date: 2026-12-21

- GET /recipes - 200 OK; anonymous requester read all stored recipes, including recipe 3 with `is_public: false`.
- GET /recipes/3 - 200 OK; anonymous requester read the non-public recipe.
- POST /recipes - 201 CREATED; anonymous requester created recipe 4.
- PATCH /recipes/4 - 200 OK; anonymous requester changed recipe 4's title.
- DELETE /recipes/4 - 204 NO CONTENT; anonymous requester deleted recipe 4.
- GET /recipes/4 - 404 NOT FOUND afterward; the deleted recipe was no longer stored.
