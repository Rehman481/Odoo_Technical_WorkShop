# Real Estate Management — Odoo Custom Module

A custom Odoo addon built during an 8-hour technical workshop to demonstrate core Odoo development concepts, including ORM modeling, XML views, menus, model/view inheritance, and access control.

## Features

- **Property Management:** Define and track real estate listings (`estate.property`).
- **Property Offers:** Manage and record buyer offers (`estate.property.offer`).
- **Types & Tags:** Categorize properties using custom types and tags.
- **User Integration:** Extend `res.users` to associate properties with salespeople.
- **Security:** Role-based access rules configured via `ir.model.access.csv`.

## Module Structure

```text
Real_Estate/
├── __init__.py
├── __manifest__.py
├── models/
│   ├── __init__.py
│   ├── estate_property.py
│   └── estate_property_offer.py
├── security/
│   └── ir.model.access.csv
└── views/
    ├── estate_menus.xml
    ├── estate_property_offer_views.xml
    ├── estate_property_tag_views.xml
    ├── estate_property_type_views.xml
    ├── estate_property_views.xml
    └── res_users_views.xml
