## API Calls


[/reset](API-Calls#reset)  
[/doctors](API-Calls#doctors)  
[/authorizations](API-Calls#authorizations)  

## /reset
### POST /reset
## /authorizations
### POST /authorizations
Params:  
```php
{
  email: String  
  password: Bool
}
```

Mock data:  
```php
{
  email: 'tomasz@tomys.pl'  
  password: 'tomasz'
}
```

Response:  
```php
{  
  login: Bool  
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
      pesel: String,
      type: 'doctor'
      specialization: String
    }
]
```

### DELETE /doctors/{id}
arg:  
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
{
  error: "Doctor not found"
}
```