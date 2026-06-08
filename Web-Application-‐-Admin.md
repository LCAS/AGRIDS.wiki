# Web Application - Admin

This page describes administration features present in this checkout and separates them from features that may exist only in a public hosted deployment.

## Local Admin Utility: Delete Entities

Route:

```text
/delete_entity
```

## Public Deployment Admin Screens

Some hosted AGRIDS deployments include user-registration and administration screens. The screenshots below show that public deployment interface, not routes provided by the local Flask-only checkout.

![Register user screen](https://github.com/user-attachments/assets/6d75fbb6-64c9-45c4-8e0d-53dd94a108c2)

![Admin menu](https://github.com/user-attachments/assets/0056788f-caa6-4355-a9af-d29c82af4859)

![Assign users to vineyards](https://github.com/user-attachments/assets/78e68f1b-7674-437d-b990-d062fcb4d721)

The local Flask app includes a delete-entity utility. It queries up to 1000 Orion entities, displays them in a dropdown, and deletes the selected entity from Orion.

Use this route carefully:

1. Open `/delete_entity`.
2. Select the entity to remove.
3. Check the displayed entity type, vineyard ID, user-defined ID, and name.
4. Click `Delete`.

Deletion is permanent for the current Orion database unless you have backups.

## Public Deployment Features

Some AGRIDS documentation and deployments refer to:

- User registration.
- Admin and normal-user roles.
- Assigning users to vineyards.
- API-key generation.
- Secure Orion proxy URLs such as `/v2_secure/entities`.

Those features are not implemented as local Flask routes in this checkout. Treat them as public deployment or wrapper-service features unless your deployment includes the additional authentication/API-key layer.

If your deployment includes those features, document the deployment-specific URLs, role model, and API-key generation process alongside this page.

## Local Data Access Without the Admin UI

Administrators can inspect and manage local data directly through Orion:

```bash
curl "http://localhost:1026/v2/entities?limit=1000"
curl "http://localhost:1026/v2/entities?type=Vineyard&limit=1000"
curl -X DELETE "http://localhost:1026/v2/entities/<entity_id>"
```

Use `limit=1000` when checking large vineyards because Orion returns only 20 entities by default.
