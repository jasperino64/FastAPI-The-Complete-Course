```bash
uvicorn books:app --reload
or
uv run fastapi dev
```

```bash
uv init
uv add fastapi uvicorn pydantic sqlalchemy
```

```bash
cd TodoApp
uv run uvicorn main:app --reload
```
```sql
INSERT INTO todos (title, description, priority, completed)
VALUES ('Todo 1', 'Description 1', 1, False),
       ('Todo 2', 'Description 2', 2, False),
       ('Todo 3', 'Description 3', 3, False);
```

```bash
# for SECRET
openssl rand -hex 32
```