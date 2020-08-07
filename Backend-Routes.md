
## HTML
    * GET / StaticPagesController#root

## API Endpoints
### users
 * GET / api / users - returns the user information for the User Search feature
 * GET / api / users /: user_id - user's show page (profile)
 * POST / api / users - sign up
 * PATCH / api / users /:id - edit a user profile
 * DELETE / api / users /:id - remove a user profile


## lessons 
* GET / api / lessons returns relevant lessons (filtered by data / params)
* GET / api / lessons /:id - returns a lesson
* POST / api / lessons - creates a lesson
* PATCH / api / lessons /:id - edit a lesson
* DELETE / api / lessons /:id - remove a lesson

## schedules
* GET / api / schedules - show all schedules of a user
* GET / api / schedules /:id - show a schedule
* POST / api / lessons - creates a lesson
* PATCH / api / lessons /:id - edit a lesson
* DELETE / api / schedules /:id - delete (cancel) a schedule

## reviews
    * GET / api / reviews - returns relevant reviews
        * GET / api / reviews /:id - returns a review
            * POST / api / reviews - creates a review
                * PATCH / api / reviews /:id - edit a review
                    * DELETE / api / reviews /:id - remove a review

## session
    * POST / api / session - log in
* DELETE / api / session - log out
