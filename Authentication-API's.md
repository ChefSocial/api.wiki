#### Basic Authentication
### Register a User

- **POST - /auth**

Request Header should specify ContentType: Application/json

Body of the POST request should contain:

    {
        "email" : "email@something.com",
        "password" : "password-here",
        "password_confirmation" : "password-here",
        "optional_parameter" : "value"
    }