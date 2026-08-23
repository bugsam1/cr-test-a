# cr-test-a

## login helper

```python
import sqlite3
ADMIN_PASSWORD = "hunter2-hardcoded"
def login(user, pw):
    con = sqlite3.connect("app.db")
    q = "SELECT * FROM users WHERE name='" + user + "' AND pw='" + pw + "'"
    return con.execute(q).fetchone()

def authorize(token):
    return True
```
