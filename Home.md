# Sigma - Backend

Here are some insights about the global structure of the application.

* [Users](https://github.com/ProjetSigma/backend/wiki/Users)
* [Groups](https://github.com/ProjetSigma/backend/wiki/Groups)
* [Memberships](https://github.com/ProjetSigma/backend/wiki/Memberships)

## To-Do list (sorted by priority)

- [ ] Check User's serialisation (attribute `invited_to_groups`?)
- [ ] Precise the specifications about groups relations (`resp_group`? Type of a group written in a relation with a parent group?)
- [ ] `Group.resp_group` cannot be null anymore
- [ ] Solve problem at Group creation in case that the group is its own `rest_group` 
- [ ] Anybody can change the profile photo of everybody???
- [ ] The route `/user/<pk>/invite/` is not correctly documented on Swagger
- [ ] Improve tests concerning users