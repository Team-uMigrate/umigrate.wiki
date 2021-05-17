# Django Rest Framework
Django Rest Framework (DRF) is a package that can be added to the Django web framework to build RESTful web APIs. Endpoints are composed of 4 main parts: Models, Model Serializers, Api Views, and URL paths.

## Models
Models are classes that represent the tables in a SQL database. Every Model.Field property of a Model class represents a column in the corresponding table, and every instance of a Model class (AKA a Model object) represents a row in the corresponding table. In order to update the tables in a database to match the Models in the models.py files, you must: 1) Create the migration scripts that will tell the database how to change, and 2) Execute the migration scripts. To do 1), you can run the 'makemigrations' command, and for 2), you can run the command 'migrate'. With Models, you can perform CRUD (Create, Retrieve, Update, and Destroy) operations in python, which get converted to SQL operations such as INSERT, SELECT, UPDATE, and DELETE.

