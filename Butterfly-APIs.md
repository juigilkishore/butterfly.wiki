# Butterfly APIs

### User APIs
1. GET ALL

    `METHOD: GET`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/user`

    `[{"name": "admin", "last_updated_at": "2017-04-16 05:50:34", "url": "http://localhost:8812/user/6f562d4b", "gender": "male", "age": 25, "joined_at": "2017-04-16 05:50:34", "id": "6f562d4b", "phone": "8008008001", "email": "admin@convex.com"}, {"name": "testuser", "last_updated_at": "2017-04-16 05:50:34", "url": "http://localhost:8812/user/8328b077", "gender": "male", "age": 35, "joined_at": "2017-04-16 05:50:34", "id": "8328b077", "phone": "8008008002", "email": "testuser@convex.com"}]`

2. GET

    `METHOD: GET`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/user/<user_id>`

    `Example: http://localhost:8812/user/6f562d4b`

    `{"name": "admin", "last_updated_at": "2017-04-16 05:50:34", "gender": "male", "age": 25, "joined_at": "2017-04-16 05:50:34", "id": "6f562d4b", "phone": "8008008001", "email": "admin@convex.com"}`

3. POST

    `METHOD: POST`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/user`

    `Payload: '{"name": "tester", "gender": "female", "age": 30, "email": "tester@convex.com", "phone": "9898989898"}'`

    `{"name": "tester", "last_updated_at": "2017-04-16 06:10:57", "gender": "female", "age": 30, "joined_at": "2017-04-16 06:10:57", "id": "b92651b7", "phone": "9898989898", "email": "tester@convex.com"}`

4. PUT

    `METHOD: PUT`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/user/<user_id>`

    `Example: http://localhost:8812/user/b92651b7`

    `Payload: '{"age": 32, "gender": "male", "phone": "800080003"}'`

    `{"name": "tester", "last_updated_at": "2017-04-16 06:19:16", "gender": "male", "age": 32, "joined_at": "2017-04-16 06:10:57", "id": "b92651b7", "phone": "800080003", "email": "tester@convex.com"}`

5. DELETE

    `METHOD: DELETE`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/user/<user_id>`

    `Example: http://localhost:8812/user/b92651b7`

    `user (b92651b7: tester) deleted successfully`