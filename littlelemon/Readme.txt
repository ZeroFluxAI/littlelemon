Little Lemon Back-End Developer Capstone API

Test these endpoints in Insomnia or Postman:

Static HTML page:
- GET /restaurant/

User Registration & Authentication (Djoser & DRF Token Auth):
- POST /auth/users/
- POST /auth/token/login/
- POST /restaurant/api-token-auth/

Menu API:
- GET /restaurant/menu/
- POST /restaurant/menu/
- GET /restaurant/menu/<id>
- PUT /restaurant/menu/<id>
- DELETE /restaurant/menu/<id>

Table Booking API (Requires Authorization: Token <your_token>):
- GET /restaurant/booking/tables/
- POST /restaurant/booking/tables/
- GET /restaurant/booking/tables/<id>/
- PUT /restaurant/booking/tables/<id>/
- DELETE /restaurant/booking/tables/<id>/
