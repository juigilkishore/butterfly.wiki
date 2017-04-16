### Goal APIs

1. GET ALL

    `METHOD: GET`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/goal`

    `[{"count": 2, "week": 1, "description": "Don't consume refined flour or maida foods for 2 days this week", "url": "http://localhost:8812/goal/55b23056", "is_active": true, "reason": "419aa618", "effects": "{u'unhealthy_calories_avoided': 250, u'healthy_calories_consumed': None, u'calories_burnt': None}", "id": "55b23056", "name": "No Refined Flour Foods"}, {"count": 3, "week": 2, "description": "Walk for 30 minutes for at least 3 days", "url": "http://localhost:8812/goal/72260ce5", "is_active": true, "reason": "98ebb27a", "effects": "{u'unhealthy_calories_avoided': None, u'healthy_calories_consumed': None, u'calories_burnt': 150}", "id": "72260ce5", "name": "Walk"}, {"count": 3, "week": 1, "description": "Walk for 15 minutes for at least 3 days", "url": "http://localhost:8812/goal/beb97682", "is_active": true, "reason": null, "effects": "{u'unhealthy_calories_avoided': None, u'healthy_calories_consumed': None, u'calories_burnt': 75}", "id": "beb97682", "name": "Walk"}]`

2. GET

    `METHOD: GET`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/goal/<goal_id>`

    `Example: http://localhost:8812/goal/beb97682`

    `{"count": 3, "week": 1, "description": "Walk for 15 minutes for at least 3 days", "is_active": true, "reason": null, "effects": "{u'unhealthy_calories_avoided': None, u'healthy_calories_consumed': None, u'calories_burnt': 75}", "id": "beb97682", "name": "Walk"}`

3. POST

    `METHOD: POST`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/goal`

    `Payload: '{"count": 2, "week": 2, "description": "Run for 10 mins", "effects": "{'unhealthy_calories_avoided': None, 'healthy_calories_consumed': None, 'calories_burnt': 100}", "name": "Run"}'`

    `{"count": 2, "week": 2, "description": "Run for 10 mins", "is_active": true, "reason": null, "effects": "{unhealthy_calories_avoided: None, healthy_calories_consumed: None, calories_burnt: 100}", "id": "1a4a4bfd", "name": "Run"}`

4. PUT

    `METHOD: PUT`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/goal/<goal_id>`

    `Example: http://localhost:8812/goal/1a4a4bfd`

    `Payload: '{"description": "Run for 20 mins", "name": "Run fast"}'`

    `{"count": 2, "week": 2, "description": "Run for 20 mins", "is_active": true, "reason": null, "effects": "{unhealthy_calories_avoided: None, healthy_calories_consumed: None, calories_burnt: 100}", "id": "1a4a4bfd", "name": "Run fast"}`

5. DELETE

    `METHOD: DELETE`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/goal/<goal_id>`

    `Example: http://localhost:8812/goal/1a4a4bfd`

    `Goal (1a4a4bfd: Run fast) deleted successfully`

