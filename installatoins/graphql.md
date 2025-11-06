# graphql:
 
 ```
In Evolve, we define GraphQL queries that interact with the backend.
The EVC Dashboard runs inside a Docker container, and the GraphQL API schema is served from that container (typically at http://localhost:8000/graphql).
So, we are using the schema exposed from the containerized backend in our local Docker environment.
 
```
## For authentication login :
 ```
mutation{
  tokenCreate(email: "ansah@standardsolutions.tech", password: "getgoing") {
    token
    user {
      email
      isStaff
    }
    errors {
      field
      message
    }
  }
}
``` 
You've successfully authenticated and received your admin token.
 
In header  add the token 
``` 
{
  "Authorization": "Bearer YOUR_TOKEN_HERE"
}
```
run the  queries from evolves