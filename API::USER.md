# **POST /user/search**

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
1. "**name**": "Brayan", 
1. "**username**": "basa90", 
2. "**lastname**": "Salas", 
3. "**email**": "brayan@homie.com" 
4. "**active**": true
4. "**role_id**": "role_3c5a75f4e81c0"

## Response:
```js
{
    "results": [
        {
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
            "hour_init": "10:00",
            "hour_end": "18:00",
            "created_at": "2021-04-17T23:37:12.680Z",
            "updated_at": "2021-04-18T12:23:47.929Z",
            "role": {
                "role_id": "role_3c5a75f4e81c0",
                "name": "admin",
                "description": "admin"
            }
        }
    ]
}
```

# **POST /user/**

* **Headers**
  - `Authorization: Bearer <token>`

## Body:
```js
{
    "name": "Gustavo",                       // Mandatory field
    "lastname": "Perez",                     // Mandatory field
    "username": "gustavo",                   // Mandatory field
    "email": "gustavo@homie.com",            // Mandatory field
    "password": "12345",                     // Mandatory field
    "avatar": "https://e7.pngegg.com/pngimages/778/849/png-clipart-computer-icons-user-login-avatar-small-icons-angle-heroes.png", // Mandatory field
    "phone": "5599867548",                   // Mandatory field
    "role_id": "role_3c5a75f4e81c0",         // Mandatory field
    "days_availability": {                   // Mandatory field
    	"days": [1,2,3,4,5,6,0]	
    },
    "hour_init": "08:00",                    // Mandatory field
    "hour_end": "19:00"                      // Mandatory field
} 
```

## Response:
```js
{
    "results": [
        {
            "name": "Gustavo",
            "lastname": "Perez",
            "username": "gustavo",
            "email": "gustavo@homie.com",
            "avatar": "https://e7.pngegg.com/pngimages/778/849/png-clipart-computer-icons-user-login-avatar-small-icons-angle-heroes.png",
            "active": true,
            "phone": "5599867548",
            "days_availability": {
                "days": [
                    1,
                    2,
                    3,
                    4,
                    5
                ]
            },
            "hour_init": "08:00",
            "hour_end": "19:00",
            "created_at": "2021-04-18T21:05:39.402Z",
            "updated_at": "2021-04-18T21:05:39.402Z",
            "role": {
                "role_id": "role_3c5a75f4e81c0",
                "name": "admin",
                "description": "admin"
            }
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
            "email": "brayan@recaudia.com",   //Mandatory field
            "name": "Alexander B",
            "lastname": "Salas A",
            "avatar": "https://e7.pngegg.com/pngimages/778/849/png-clipart-computer-icons-user-login-avatar-small-icons-angle-heroes.png",
            "active": true,
            "phone": "5583372907",
            "role_id": "role_3c5a75f4e81c0",
                "days_availability": {
		    	"days": [1,2,3,4]	
		    },
		    "hour_init": "10:00",
		    "hour_end": "20:01"
}
```

## Body:

```js
{
    "results": [
        {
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
            "updated_at": "2021-04-18T21:11:15.042Z",
            "role": {
                "role_id": "role_3c5a75f4e81c0",
                "name": "admin",
                "description": "admin"
            }
        }
    ]
}
```