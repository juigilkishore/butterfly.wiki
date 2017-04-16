### Goal Activity APIs

1. GET ALL

    `METHOD: GET`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/user/<user_id>/activity/goal`

    `Example: http://localhost:8812/user/8328b077/activity/goal`

    `[{"user_id": "8328b077", "completed_on": "{'1': '2017-04-16 12:24:18'}", "last_updated_at": "2017-04-16 12:24:18", "url": "http://localhost:8812/user/8328b077/activity/goal/beb97682", "completed": false, "frequency": 1, "goal_id": "beb97682"}]`

2. GET

    `METHOD: GET`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/user/<user_id>/activity/goal/<goal_id>`

    `Example: http://localhost:8812/user/8328b077/activity/goal/beb97682`

    `{"user_id": "8328b077", "completed_on": "{'1': '2017-04-16 12:24:18'}", "last_updated_at": "2017-04-16 12:24:18", "completed": false, "frequency": 1, "goal_id": "beb97682"}`

3. POST

    `METHOD: POST`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/user/<user_id>/activity/goal`

    `Example: http://localhost:8812/user/8328b077/activity/goal`

    `Payload: '{"goal_id": "beb97682"}'`

    `{"user_id": "8328b077", "completed_on": "{'1': '2017-04-16 12:24:18'}", "last_updated_at": "2017-04-16 12:24:18", "completed": false, "frequency": 1, "goal_id": "beb97682"}`

4. PUT

    `METHOD: PUT`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/user/<user_id>/activity/goal/<goal_id>`

    `Example: http://localhost:8812/user/8328b077/activity/goal/beb97682`

    `Payload: Not required`

    `{"user_id": "8328b077", "completed_on": "{'1': '2017-04-16 12:24:18', '2': '2017-04-16 12:26:39'}", "last_updated_at": "2017-04-16 12:26:40", "completed": false, "frequency": 2, "goal_id": "beb97682"}`

    `{"user_id": "8328b077", "completed_on": "{'1': '2017-04-16 12:24:18', '3': '2017-04-16 12:27:00', '2': '2017-04-16 12:26:39'}", "last_updated_at": "2017-04-16 12:27:00", "completed": true, "frequency": 3, "goal_id": "beb97682"}`

5. DELETE

    `METHOD: DELETE`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/user/<user_id>/activity/goal/<goal_id>`

    `Example: http://localhost:8812/user/8328b077/activity/goal/`

    `Goal activity deleted successfully`