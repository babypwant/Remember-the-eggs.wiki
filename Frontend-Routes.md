- User-facing routes
    - /login
        - Log in page (This page displays a log in form)
            - ```GET /login```
            - ```POST /login```

    - /signup
        - This page displays a signup form.
            - ```GET /signup```
            - ```POST /signup```

    - /
        - This page displays the ten most recent lists, as well as a navigation bar with login/signup or logout buttons. Each list has an update and delete button if it belongs to the currently logged in user.
            - ```GET /```

    - /tasks
        - This page displays a form with which a logged in user can craft a new task, as well as a navigation bar with login/signup or logout buttons.
            - ```POST /tasks```

    - /tasks/:id
        - This page displays individual task with associated list, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the task, this page also displays an update and delete button. The logged in owners of those tasks can update or delete them.
            - ```GET /tasks/:id```
            - ```POST /tasks/:id```
            - ```DELETE /tasks/:id```

    - /lists
        - This page displays a form with which a logged in user can craft a new list, as well as a navigation bar with login/signup or logout buttons.
            - ```POST /lists```

    - /lists/:id
        - This page displays individual lists with associated tasks, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the lists, this page also displays an update and delete button. The logged in owners of those lists can update or delete them.
            - ```GET /lists/:id```
            - ```POST /lists/:id```
            - ```DELETE /lists/:id```