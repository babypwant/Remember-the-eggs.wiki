- API-Routes

    - This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

        - Homepage
            - A logged in user may delete one of their own lists and tasks, removing it from the lists without causing a refresh/redirect.
                    - ```POST /api/lists/:id```
                    - ```DELETE /api//lists/:id```
                    - ```POST /api/tasks/:id```
                    - ```DELETE /api/tasks/:id```

        - Lists
            - A logged in user may delete one of their own lists, removing it from the lists without causing a refresh/redirect.
                    - ```POST /api/lists/:id```
                    - ```DELETE /api//lists/:id```
        - Tasks
            - A logged in user can FauxLike or tasks with visible confirmation without causing a refresh/redirect.
                    - ```POST /api/tasks/:id```
                    - ```DELETE /api/tasks/:id```