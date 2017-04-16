### Lesson Activity APIs
1. GET ALL

    `METHOD: GET`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/user/<user_id>/activity/lesson`

    `Example: http://localhost:8812/user/8328b077/activity/lesson`

    `[{"user_id": "8328b077", "url": "http://localhost:8812/user/8328b077/activity/lesson/a8ceb68b", "completed": false, "completed_at": null, "opened_at": "2017-04-16 12:10:08", "lesson_id": "a8ceb68b"}]`

2. GET

    `METHOD: GET`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/user/<user_id>/activity/lesson/<lesson_id>`

    `Example: http://localhost:8812/user/8328b077/activity/lesson/a8ceb68b`

    `{"user_id": "8328b077", "completed": false, "completed_at": null, "opened_at": "2017-04-16 12:10:08", "lesson_id": "a8ceb68b"}`

3. POST

    `METHOD: POST`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/user/<user_id>/activity/lesson`

    `Example: http://localhost:8812/user/8328b077/activity/lesson`

    `Payload: '{"lesson_id": "a8ceb68b"}'`

    `{"user_id": "8328b077", "completed": false, "completed_at": null, "opened_at": "2017-04-16 12:10:08", "lesson_id": "a8ceb68b"}`

4. PUT

    `METHOD: PUT`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/user/<user_id>/activity/lesson/<lesson_id>`

    `Example: http://localhost:8812/user/8328b077/activity/lesson/a8ceb68b`

    `Payload: Not required`

    `{"user_id": "8328b077", "completed": true, "completed_at": "2017-04-16 12:17:38", "opened_at": "2017-04-16 12:10:08", "lesson_id": "a8ceb68b"}`

5. DELETE

    `METHOD: DELETE`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/user/<user_id>/activity/lesson/<lesson_id>`

    `Example: http://localhost:8812/user/8328b077/activity/lesson/a8ceb68b`

    `Lesson activity deleted successfully`