# **POST /property/search**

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
1. "**property_id**": "prop_Uh9ekIgmXiD0K", 
1. "**user_email**": "brayan@homie.com", 
2. "**property_status_id**": "published",  Possible values are "published", "available", "deleted"
3. "**rental_price**": [1000, 5000] 

## Response:
```js
{
{
    "total": 1,
    "results": [
        {
            "property_id": "prt_12345655",
            "name": "Apartamento",
            "description": "Bello departamento a dos cuadras del WTC",
            "rental_price": "12500.00",
            "property_status": {
                "name": "published",
                "description": "Published",
                "created_at": "2021-04-18T03:49:09.707Z",
                "updated_at": "2021-04-18T03:49:09.707Z"
            },
            "user": {
                "name": "Alexander B",
                "lastname": "Salas A",
                "username": "basa90",
                "email": "brayan@recaudia.com",
                "avatar": "https://e7.pngegg.com/pngimages/778/849/png-clipart-computer-icons-user-login-avatar-small-icons-angle-heroes.png",
                "active": true,
                "phone": "5583372907",
                "days_availability": {
                    "days": [
                        1,
                        2,
                        3,
                        4
                    ]
                },
                "hour_init": "11:00",
                "hour_end": "17:00",
                "created_at": "2021-04-17T23:37:12.680Z",
                "updated_at": "2021-04-18T21:11:15.042Z"
            }
        }
    ]
}
```

# **POST /property/**

* **Headers**
  - `Authorization: Bearer <token>`

## Body:
```js
{
    "user_email": "brayan@recaudia.com",      // Mandatory field
    "name": "Hermosa casa 2",                 // Mandatory field
    "description": "Casa con vista al mar 2", // Mandatory field
    "rental_price": 25500,                    // Mandatory field
    "property_status_id": "available"         // Mandatory field
} 
```

## Response:
```js
{
    "results": [
        {
            "property_id": "prop_HM1FiJLylNB02",
            "name": "Bonito y pequeño departamento, Olivar del Conde",
            "description": "Disfruta de este pequeño espacio, es ideal para una persona, no niños y mascotas, tendrás un super mercado, tienda departamental, farmacias y la Plaza de las Rosas que cuenta con diversos comercios y bancos. Ven, conócelo y Renta sin Aval!",
            "rental_price": "5000.00",
            "property_status": {
                "name": "available",
                "description": "Available",
                "created_at": "2021-04-18T03:49:24.596Z",
                "updated_at": "2021-04-18T03:49:24.596Z"
            },
            "user": {
                "name": "Alexander B",
                "lastname": "Salas A",
                "username": "basa90",
                "email": "brayan@recaudia.com",
                "avatar": "https://e7.pngegg.com/pngimages/778/849/png-clipart-computer-icons-user-login-avatar-small-icons-angle-heroes.png",
                "active": true,
                "phone": "5583372907",
                "days_availability": {
                    "days": [
                        1,
                        2,
                        3,
                        4
                    ]
                },
                "hour_init": "11:00",
                "hour_end": "17:00",
                "created_at": "2021-04-17T23:37:12.680Z",
                "updated_at": "2021-04-18T21:11:15.042Z"
            }
        }
    ]
}
```


# **PUT /property/**

* **Headers**
  - `Authorization: Bearer <token>`

## Body:
You shall send only the fields that are going to be updated

```js
{
           "property_id": "prop_HM1FiJLylNB02",      // Mandatory field
           "name": "Hermosa casa 3",
           "description": "Casa con vista al mar 3",
           "rental_price": 5500,
           "property_status_id": "availa"
}
```

## Body:

```js
{
    "results": [
        {
            "property_id": "prop_HM1FiJLylNB02",
            "name": "Bonito y pequeño departamento, Olivar del Conde",
            "description": "Disfruta de este pequeño espacio, es ideal para una persona, no niños y mascotas, tendrás un super mercado, tienda departamental, farmacias y la Plaza de las Rosas que cuenta con diversos comercios y bancos. Ven, conócelo y Renta sin Aval!",
            "rental_price": "5500.00",
            "property_status": {
                "name": "available",
                "description": "Available",
                "created_at": "2021-04-18T03:49:24.596Z",
                "updated_at": "2021-04-18T03:49:24.596Z"
            },
            "user": {
                "name": "Alexander B",
                "lastname": "Salas A",
                "username": "basa90",
                "email": "brayan@recaudia.com",
                "avatar": "https://e7.pngegg.com/pngimages/778/849/png-clipart-computer-icons-user-login-avatar-small-icons-angle-heroes.png",
                "active": true,
                "phone": "5583372907",
                "days_availability": {
                    "days": [
                        1,
                        2,
                        3,
                        4
                    ]
                },
                "hour_init": "11:00",
                "hour_end": "17:00",
                "created_at": "2021-04-17T23:37:12.680Z",
                "updated_at": "2021-04-18T21:11:15.042Z"
            }
        }
    ]
}
```