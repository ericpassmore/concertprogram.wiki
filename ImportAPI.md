Quick Command line example of updating a composer?
```
curl -X PUT https://concertprogram.vercel.app/api/composer/47 \
-H "Authorization: Bearer ffffff" \
-H "Content-Type: application/json" \
-d '{"id":47,"full_name":"NewNewNew","years_active":"1970 - 1999","notes":"updates cmd line"}'
```

Why am I getting `401: No Authorization header ` error?
You need to include the Authorization Header for PUT, POST, and DELETE requests
```
method: 'PUT',
headers: {
	'Content-Type': 'application/json',
	'Authorization': `Bearer ffffffff`
}
```

Why am I getting `403: Bearer token not authorized or not correctly formatted`?
The value of the Authorization token is not correct. It must match what is configured on the production `.env` file. 

I don't know what to put in for Composers Years Active. What should I do?
When importing data, the service searches the DB for a composer with a matching name. If a match is found it will use that composer. So chances are the composer already exists, and the Years Active field provided will be ignored. For most situation `years_active = 'None'` is recommended. If you have a new composer the DB lookup will fail to find matches and the composer will be created. When creating a new composer the `years_active` will be set to the string you provide. Remember the values can always be updated later using the web-UI.


How can use the API to update multiple composers for a single title?
Add new elements to the composer array. Here is some example JSON.
```json
{
  "class_name": "CC.P-4.A",
  "performer": "ursjwqQugBsquguxAlyU",
  "age": 6,
  "lottery": 286320,
  "email": "v7 CL4MUXl4tNsmslMhT",
  "phone": "999-555-4444",
  "accompanist": "Zhi, Zhou",
  "instrument": "Cello",
  "musical_piece": [
    {
      "title": "Concerto in C minor 3rd movement",
      "composers": [
        {
          "name": "Johann Christian Bach",
          "yearsActive": "None"
        },
        {
          "name": "Another Composer",
          "yearsActive": "None"
        }
      ]
    }
  ],
  "concert_series": "Eastside"
}
```

How can use the API to update multiple titles for a single performance?
Here is some example JSON.
```json
{
  "class_name": "CC.P-4.A",
  "performer": "ursjwqQugBsquguxAlyU",
  "age": 6,
  "lottery": 286320,
  "email": "v7 CL4MUXl4tNsmslMhT",
  "phone": "999-555-4444",
  "accompanist": "Zhi, Zhou",
  "instrument": "Cello",
  "musical_piece": [
    {
      "title": "Concerto in C minor 3rd movement",
      "composers": [
        {
          "name": "Johann Christian Bach",
          "yearsActive": "None"
        },
        {
          "name": "Another Composer",
          "yearsActive": "None"
        }
      ]
    },
    {
      "title": "Scherzo no.2 in B Flat Minor, op.31",
      "composers": [
        {
          "name": "Frédéric Chopin",
          "yearsActive": "None"
        }
      ]
    }
  ],
  "concert_series": "Eastside"
}