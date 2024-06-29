## API
```
  /:
    get:
      summary: "GET "
      responses:
        "200":
          description: "OK"
---
  /achievement/{achievement_id}/:
    get:
      summary: "GET achievement/{achievement_id}/"
      parameters:
      - name: "achievement_id"
        in: "path"
        required: false
      responses:
        "200":
          description: "OK"
---
  /achievement/{date}/:
    get:
      summary: "GET achievement/{date}/"
      parameters:
      - name: "date"
        in: "path"
        required: false
      responses:
        "200":
          description: "OK"
---
  /boards/:
    get:
      summary: "GET boards/"
      responses:
        "200":
          description: "OK"
---
  /boards/{board_id}/:
    get:
      summary: "GET boards/{board_id}/"
      parameters:
      - name: "board_id"
        in: "path"
        required: false
      responses:
        "200":
          description: "OK"
---
  /boards/{board_id}/comments/create/:
    get:
      summary: "GET boards/{board_id}/comments/create/"
      parameters:
      - name: "board_id"
        in: "path"
        required: false
      responses:
        "200":
          description: "OK"
---
  /boards/{board_id}/delete/:
    get:
      summary: "GET boards/{board_id}/delete/"
      parameters:
      - name: "board_id"
        in: "path"
        required: false
      responses:
        "200":
          description: "OK"
---
  /boards/{board_id}/update/:
    get:
      summary: "GET boards/{board_id}/update/"
      parameters:
      - name: "board_id"
        in: "path"
        required: false
      responses:
        "200":
          description: "OK"
---
  /boards/create/:
    get:
      summary: "GET boards/create/"
      responses:
        "200":
          description: "OK"
---
  /boards/filter/{filter_type}/:
    get:
      summary: "GET boards/filter/{filter_type}/"
      parameters:
      - name: "filter_type"
        in: "path"
        required: false
      responses:
        "200":
          description: "OK"
---
  /check-session/:
    get:
      summary: "GET check-session/"
      responses:
        "200":
          description: "OK"
---
  /comments/{comment_id}/delete/:
    get:
      summary: "GET comments/{comment_id}/delete/"
      parameters:
      - name: "comment_id"
        in: "path"
        required: false
      responses:
        "200":
          description: "OK"
---
  /comments/{comment_id}/update/:
    get:
      summary: "GET comments/{comment_id}/update/"
      parameters:
      - name: "comment_id"
        in: "path"
        required: false
      responses:
        "200":
          description: "OK"
---
  /daily-log/:
    get:
      summary: "GET daily-log/"
      responses:
        "200":
          description: "OK"
---
  /delete-praise/{praise_id}/:
    get:
      summary: "GET delete-praise/{praise_id}/"
      parameters:
      - name: "praise_id"
        in: "path"
        required: false
      responses:
        "200":
          description: "OK"
---
  /events/:
    get:
      summary: "GET events/"
      responses:
        "200":
          description: "OK"
---
  /goal/:
    get:
      summary: "GET goal/"
      responses:
        "200":
          description: "OK"
---
  /goal/{goal_id}/delete/:
    get:
      summary: "GET goal/{goal_id}/delete/"
      parameters:
      - name: "goal_id"
        in: "path"
        required: false
      responses:
        "200":
          description: "OK"
---
  /goal/{goal_id}/todos/:
    get:
      summary: "GET goal/{goal_id}/todos/"
      parameters:
      - name: "goal_id"
        in: "path"
        required: false
      responses:
        "200":
          description: "OK"
---
  /goal/{goal_id}/update/:
    get:
      summary: "GET goal/{goal_id}/update/"
      parameters:
      - name: "goal_id"
        in: "path"
        required: false
      responses:
        "200":
          description: "OK"
---
  /goal/create/:
    get:
      summary: "GET goal/create/"
      responses:
        "200":
          description: "OK"
---
  /home/:
    get:
      summary: "GET home/"
      responses:
        "200":
          description: "OK"
---
  /kakao/login/:
    get:
      summary: "GET kakao/login/"
      responses:
        "200":
          description: "OK"
---
  /kakao/login/callback/:
    get:
      summary: "GET kakao/login/callback/"
      responses:
        "200":
          description: "OK"
---
  /todo/{todo_id}/delete/:
    get:
      summary: "GET todo/{todo_id}/delete/"
      parameters:
      - name: "todo_id"
        in: "path"
        required: false
      responses:
        "200":
          description: "OK"
---
  /todo/{todo_id}/update/:
    get:
      summary: "GET todo/{todo_id}/update/"
      parameters:
      - name: "todo_id"
        in: "path"
        required: false
      responses:
        "200":
          description: "OK"
---
  /todo/{todo_id}/update_checked/:
    get:
      summary: "GET todo/{todo_id}/update_checked/"
      parameters:
      - name: "todo_id"
        in: "path"
        required: false
      responses:
        "200":
          description: "OK"
```