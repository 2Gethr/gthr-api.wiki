# API RESTful schema

**This is a draft**, thanks.

<p align="center">
  <img src="https://cloud.githubusercontent.com/assets/1422403/6173270/e08369ee-b2e6-11e4-8f46-e51c1348b64c.jpg"/>
</p>

## Ressources

### Users :monkey:

#### What's inside ?

| Name          | Description              | Type            |
|---------------|--------------------------|-----------------|
| id            | Identifier               | int             |
| name          | Friendly identifier      | string          |

#### List all users

`GET /users`

#### Get a user

`GET /users/:id`

#### Get user' subscriptions

`GET /users/:id/subscriptions`

#### Get user's events

`GET /users/:id/events`

*Those are events in which the user participates*

### Locations

### Subscriptions
