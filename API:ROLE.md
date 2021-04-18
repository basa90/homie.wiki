# **POST /role/search**

* **Headers**
  - `Authorization: Bearer <token>`

## Body:
```js
{
  "conditions": {
        // Can be any combination of the filters available.
      }
}
```
## Filters:
1. "**role**": "role_3c5a75f4e81c0"
2. "**name**": "admin"
3. "**description**": "admin"

## Response:
```js
{
    "results": [
        {
            "role_id": "role_9n00cPKfCQKwt",
            "name": "prueba",
            "description": "Hola es prueba"
        },
        {
            "role_id": "role_3c5a75f4e81c0",
            "name": "admin",
            "description": "admin"
        }
    ]
}
```

# **POST /role/**

* **Headers**
  - `Authorization: Bearer <token>`

## Body:
```js
{
	"name": "owner",        // Mandatory field
	"description": "Owner"  // Mandatory field
}
```

## Response:
```js
{
    "results": [
        {
            "role_id": "role_aY2psoOpUvaDm",
            "name": "owner",
            "description": "Owner"
        }
    ]
}
```


# **PUT /user/**

* **Headers**
  - `Authorization: Bearer <token>`

## Body:
You shall send only the fields that are going to be updated

```js
{
	"role_id": "role_aY2psoOpUvaDm",  // Mandatory field
	"name": "owner2",
	"description": "Owner 2"
}
```

## Response:

```js
{
    "results": [
        {
            "role_id": "role_aY2psoOpUvaDm",
            "name": "owner2",
            "description": "Owner 2"
        }
    ]
}
```


# **DELETE /role/**

* **Headers**
  - `Authorization: Bearer <token>`

## Body:

```js
{
	"role_id": "role_aY2psoOpUvaDm" // Mandatory field
}
```

## Response:

```js
{
    "results": [
        {
            "message": "Role deleted successfully"
        }
    ]
}
```