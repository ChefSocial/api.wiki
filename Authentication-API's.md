#### Basic Authentication
### Register a User

1.  **POST - http://localhost:3000/auth**

    Request Header should specify ContentType: Application/json

    Body of the POST request should contain:

        {
            "email" : "email@something.com",
            "password" : "password-here",
            "password_confirmation" : "password-here",
            "optional_parameter" : "value"
        }

2. **POST - http://localhost:3000/auth/sign_in** - If email is not confirmed

    Request Header should specify ContentType: Application/json

    Body of the POST request should contain:

        {
            "email" : "email@something.com",
            "password" : "password-here",
        }

    Response:

        {
            "success": false,
            "errors": : ["A confirmation email was sent to your account at rox.rachit@gmail.com. You must follow the instructions in the email before your account can be activated"]
        }