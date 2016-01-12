#### Basic Authentication
### Register a User

1.  **POST - http://localhost:3000/auth**

    Request Header should specify ContentType: Application/json

    Body of the POST request should contain:

        {
            "email" : "email@something.com",
            "password" : "password-here",
            "password_confirmation" : "password-here",
            "optional_parameter" : "value",
            "config_name":"default",
            "confirm_success_url":"http:localhost:3000"
        }

    Optional parameters in the sign_up form can be configured using reference - https://github.com/plataformatec/devise#strong-parameters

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

3. **POST - http://localhost:3000/auth/sign_in** - After email confirmed

    Request Header should specify ContentType: Application/json

    Body of the POST request should contain:

        {
            "email" : "email@something.com",
            "password" : "password-here",
        }

    Response: The whole user object is returned.

        {
            "data": {
                "id": 1,
                "provider": "email",
                "uid": "rox.rachit@gmail.com",
                "name": null,
                "nickname": null,
                "image": null,
                "email": "rox.rachit@gmail.com",
                "address": null
            }
        }