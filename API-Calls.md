## API Calls


[/reset](API-Calls#reset)  
[/authorizations](API-Calls#authorizations)  
[/doctors](API-Calls#doctors)  

## /reset
### POST /reset

Reset DB to default state.

## /authorizations
### POST /authorizations
Params:  
```php
{
  email: String  
  password: String
}
```

Responses:  
```php
{  
  login: true
  user: Doctor/Patient/Admin-Entity (see e.g. GET /doctors/{id} ) 
}
```
  
```php
422
{  
  login: false
}
```

## /user
### GET /user
Params:  
```php
{
}
```

Response:  
```php
{  
  id: Int,
  name: String,
  surname: String,
  email: String,
  pesel: String,
  type: String ['patient', 'doctor', 'admin']
  ?specialization: String
}
```

## /doctors
### GET /doctors
Params:  
```php
{
  ?specialization: String
}
```

Response:  
```php
[ 
    {  
      id: Int,
      name: String,
      surname: String,
      email: String,
      type: 'doctor'
      specialization: String
    }
]
```

### GET /doctors/{id}
Params:  
```php
{
  id: Int
}
```

Responses:  
```php
Doctor-Entity
```

```php
422
{
  error: "Doctor not found"
}
```

### DELETE /doctors/{id}
Params:  
```php
{
  id: Int
}
```

Responses:  
```php
[]
```

```php
422
{
  error: "Doctor not found"
}
```

### PUT /doctors/{id}
Params:  
```php
{
  id: Int
}
```

Body:
```php
  Doctor-Entity
```

Responses:  
```php
[]
```

```php
422
{
  error: "Doctor not found"
}
```

### POST /doctors
Body:  
```php
{
  Doctor-Entity (without id)
}
```

Responses:  
```php
[]
```

## /patients

The same as /doctors, but Patient-Entity is:
```php
    {  
      id: Int,
      name: String,
      surname: String,
      email: String,
      pesel: String,
      type: 'patient'
    }
```