/api

    /login POST

    /register POST

    /logout POST
    
    /events GET POST

        /{id} GET POST

            /invite POST

            /tags GET PUT DEL

    /todo GET POST

        /{id} GET PUT DEL

            /complete PUT

            /reopen PUT

            /subtasks GET POST

                /{id} GET PUT DEL

                    /complete PUT

                    /reopen PUT

            /tags GET PUT DEL

    /users GET

***

/api

    /login    POST

        username

        password

        Return: session token

    /register    POST

        username

        password

        email

        Return: session token

    /logout    POST

        username

    /events

        GET - Get all events

        POST - Create new event for user

            name - string

            description - string

            start_time - Datetime

            end_time - Datetime

            email_reminder - Bool

            tags - Array

        /{id}/tag

            PUT - add a tag

                tag_id

            DEL - Remove a tag

                tag_id

        /{id}/invite

            user

        /{id}/

            GET, DEL, PUT