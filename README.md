Little Lemon Restaurant API TemplateA clean, modular Django & Django REST Framework starter template built for the Little Lemon Restaurant back-end system. It provides a ready-to-extend foundation for serving static HTML pages, managing restaurant menu items, handling authenticated table bookings, and running unit tests against a MySQL database.Use as a TemplateThis repository is structured as a reusable project template for building RESTful back-end services with Django, DRF, Djoser token authentication, and MySQL. You can clone, fork, or enable GitHub's Template repository setting to adapt the models, serializers, and permissions to fit your own domain.Tech StackBack-End Framework: Django & Django REST Framework (DRF)Authentication: Djoser + DRF TokenAuthenticationDatabase: MySQL (mysqlclient)Testing: Django TestCase & DRF APIClientEnvironment Management: pipenv (Pipfile) / requirements.txtFeaturesStatic Web Page: Serves a styled HTML landing page via Django templates and static assets.Menu API: Full CRUD operations (GET, POST, PUT, PATCH, DELETE) for menu items.Table Booking API: Token-protected ViewSet supporting full booking management.User Registration & Auth: User signup and token login powered by Djoser and DRF authtoken.Automated Unit Tests: Verifies model string representations and API endpoint responses.Getting Started1. Clone the repositorygit clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
2. Set up the virtual environment & install dependenciesUsing Pipenv:pipenv install
pipenv shell
Or using pip:python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
3. Configure MySQLCreate a MySQL database named littlelemon, then update DATABASES in littlelemon/settings.py with your local MySQL credentials:DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.mysql",
        "NAME": "littlelemon",
        "USER": "root",
        "PASSWORD": "<your_mysql_password>",
        "HOST": "127.0.0.1",
        "PORT": "3306",
    }
}
4. Run migrations and start the serverpython manage.py makemigrations
python manage.py migrate
python manage.py runserver
API EndpointsWeb & Static ContentMethodEndpointDescriptionAuth RequiredGET/restaurant/Restaurant home pageNoAuthentication & RegistrationMethodEndpointDescriptionAuth RequiredPOST/auth/users/Register a new userNoPOST/auth/token/login/Obtain an auth token (Djoser)NoPOST/restaurant/api-token-auth/Obtain an auth token (DRF)NoMenu ItemsMethodEndpointDescriptionAuth RequiredGET/restaurant/menu/List all menu itemsNoPOST/restaurant/menu/Create a new menu itemNoGET/restaurant/menu/<id>Retrieve a single menu itemNoPUT / PATCH/restaurant/menu/<id>Update a menu itemNoDELETE/restaurant/menu/<id>Delete a menu itemNoTable Bookings(Include Authorization: Token <your_token> in the request header)MethodEndpointDescriptionAuth RequiredGET/restaurant/booking/tables/List all bookingsYesPOST/restaurant/booking/tables/Create a bookingYesGET/restaurant/booking/tables/<id>/Retrieve a bookingYesPUT / PATCH/restaurant/booking/tables/<id>/Update a bookingYesDELETE/restaurant/booking/tables/<id>/Cancel a bookingYesRunning Unit Testspython manage.py test
