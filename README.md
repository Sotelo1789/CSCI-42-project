# Business bidding platform

A CSCI 42 team web project. Customers publish requests and businesses respond. The marketplace also models listings, transactions, favorites and reviews.

Explore the [marketplace models](marketplace/models.py), [purchase-request workflows](purchase_requests) and [dashboard](dashboard).

## Run the working course version

From a fresh clone, use the published course revision below. Its purchase-request routes and views match, and the database migrations pass on Python 3.12.

```sh
git switch --detach 098aae7
python3 -m venv .venv
source .venv/bin/activate
python -m pip install Django==5.2.8 Pillow
python manage.py migrate
python manage.py runserver
```
