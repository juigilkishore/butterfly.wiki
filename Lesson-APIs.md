### Lesson APIs

1. GET ALL

    `METHOD: GET`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/lesson`

    
    [lesson_get_all_output](https://pastebin.com/Hhn9uqiH)

2. GET

    `METHOD: GET`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/lesson/<lesson_id>`

    `Example: http://localhost:8812/lesson/a8ceb68b`

    `{"week": 1, "name": "Refined Carbohydrates", "is_active": true, "number": 6, "content": "Common carbohydrate-rich foods are rice, roti, breads, pasta, noodles, etc. There are unrefined and refined carbohydrates. What are the characteristics of refined carbohydrates? Refined carbohydrates are processed carbohydrates. They are low in fibre, vitamins, and minerals. The glycemic index of refined carbohydrates is high. Polished rice, maida, white bread, noodles, pasta, etc. are some of the refined carbohydrates which are consumed widely. High glycemic index of refined carbohydrates causes a quick raise in blood sugar. Chronic consumption of refined carbohydrates causes insulin resistance which in turn may lead to diabetes. Check the food label for any packed food that you buy. The most common name used is refined flour.", "meta_data": null, "id": "a8ceb68b"}`

3. POST

    `METHOD: POST`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/lesson`

    `Payload: '{"week": 2, "name": "sample-lesson", "number": 9, "content": "sample content", "meta_data": "http://sample.image.com"}'`

    `{"week": 2, "name": "sample-lesson", "is_active": true, "number": 9, "content": "sample content", "meta_data": "http://sample.image.com", "id": "9bd44d01"}`

4. PUT

    `METHOD: PUT`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/lesson/<lesson_id>`

    `Example: http://localhost:8812/user/9bd44d01`

    `Payload: '{"name": "new-sample-lesson", "number": 9, "content": "new sample content", "meta_data": "http://new-sample.image.com"}'`

    `{"week": 2, "name": "new-sample-lesson", "is_active": true, "number": 9, "content": "new sample content", "meta_data": "http://new-sample.image.com", "id": "9bd44d01"}`

5. DELETE

    `METHOD: DELETE`

    `Headers: "Content-Type: application/json", "Accept-Type: application/json"`

    `URL: http://localhost:8812/lesson/<lesson_id>`

    `Example: http://localhost:8812/lesson/9bd44d01`

    `Lesson (9bd44d01: new-sample-lesson) deleted successfully`
