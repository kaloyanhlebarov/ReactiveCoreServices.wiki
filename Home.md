## Installation:
Please run migrations and seeders

## Purpose:
Example REST API with personal token authentication based on Laravel Sanctum - new official package availble from Laravel 7.0. We can have multiple users in our database and we can issue a hashed personal access token for each user based on the user device. After authenticating we can use the API to perform CRUD operations, with some small perks on our customer model, using Laravel`s reource controllers and Elloquent:

1. Retrieve list of all of our customers with included filtering by name and city and pagination.
2. Register new customer. As a part of the registration we are passing the customer`s country name. As we have incomplete country information in our database (only country name and iso number), we must perform a third party API call to https://restcountries.eu to retrieve the missing country information. 3. Get a customer with its country information.
4. Edit a customer by getting it by "Route Model Binding".
5. Delete a customer by using "Soft Deletes".

We have basic error handling for 404, missing resource and unavailability of third party resources.

On our frontend we have blade templates, html and bootstrap.

## The request
Content-Type: application/json

Accept: application/json

Authorization: Bearer token

## Endpoints
Get all customers - GET: .../api/customers | Filters by 'name' and 'city' as GET params

Get a customer - GET: .../api/customers/{id} | With country

Register a customer - POST: .../api/customers | Req: 'email', 'password', 'name', 'city', 'address', 'country_name' | Opt: 'state', 'zip', 'phone', 'company_name'

Edit a customer - PUT: .../api/customers/{id}

Delete a customer - DELETE: .../api/customers/{id}

## Postman example request collection
[Get example request collection](https://www.getpostman.com/collections/aaa0d74cfdf3d401f799)