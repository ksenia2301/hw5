# Отчет по ДЗ 5

Лахнова Ксения, 1 курс

Я нарешала на 6.

## 4. Готовый инструмент на localhost

Запустила сервер из папки `starter`:

```bash
.venv/Scripts/python.exe server.py --host 127.0.0.1 --port 8000
```

Сервер запустился: `Uvicorn running on http://127.0.0.1:8000`.

### initialize: команда и ответ

```bash
curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"my-client","version":"1.0"}}}'
```

HTTP/1.1 200 OK  
content-type: application/json  
content-length: 275

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "capabilities": {
      "prompts": {"listChanged": false},
      "resources": {"listChanged": false, "subscribe": false},
      "tools": {"listChanged": false}
    },
    "protocolVersion": "2025-11-25",
    "serverInfo": {"name": "Клубное расписание", "version": "0.1.0"}
  }
}
```

Сервер вернул версию 2025-11-25.

### notifications/initialized: команда и HTTP-статус

```bash
curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-H "MCP-Protocol-Version: 2025-11-25" \
-d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

HTTP/1.1 202 Accepted  
content-type: application/json  
content-length: 0

Получила 202, ответ пустой.

### tools/list: команда и ответ

```bash
curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-H "MCP-Protocol-Version: 2025-11-25" \
-d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

HTTP/1.1 200 OK  
content-type: application/json  
content-length: 767

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {"title": "Result", "type": "string"}
          },
          "required": ["result"],
          "type": "object",
          "title": "pingOutput"
        }
      },
      {
        "description": "Найти аудиторию клуба по точному идентификатору",
        "inputSchema": {
          "properties": {
            "club_id": {"title": "Club Id", "type": "string"}
          },
          "required": ["club_id"],
          "type": "object",
          "title": "lookup_club_roomArguments"
        },
        "name": "lookup_club_room",
        "outputSchema": {
          "properties": {
            "result": {"title": "Result", "type": "string"}
          },
          "required": ["result"],
          "type": "object",
          "title": "lookup_club_roomOutput"
        }
      }
    ]
  }
}
```

### tools/call: команда и ответ

```bash
curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-H "MCP-Protocol-Version: 2025-11-25" \
-d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
```

HTTP/1.1 200 OK  
content-type: application/json  
content-length: 131

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [{"text": "pong", "type": "text"}],
    "isError": false,
    "structuredContent": {"result": "pong"}
  }
}
```

### На что я посмотрела в inputSchema, чтобы выбрать аргументы

У `ping` в `inputSchema` нет аргументов, поэтому передала пустой объект. У `lookup_club_room` указан обязательный аргумент `club_id` типа `string`, поэтому передала идентификатор клуба строкой.

## 6. Поиск аудитории на localhost

### Вывод тестов

```bash
.venv/Scripts/python.exe -m unittest discover -s tests -v
```

test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok  
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok  
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok  
test_ping (test_ping.PingTests.test_ping) ... ok  

\----------------------------------------------------------------------  
Ran 4 tests in 0.002s  

OK

### Список инструментов после регистрации поиска

В разделе 4 видно, что в списке есть `ping` и `lookup_club_room`.

### Вызов для orbit

```bash
curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-H "MCP-Protocol-Version: 2025-11-25" \
-d '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": [{"text": "Б-204", "type": "text"}],
    "isError": false,
    "structuredContent": {"result": "Б-204"}
  }
}
```

### Вызов для ORBIT

```bash
curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-H "MCP-Protocol-Version: 2025-11-25" \
-d '{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

HTTP/1.1 200 OK  
content-type: application/json  
content-length: 175

```json
{
  "jsonrpc": "2.0",
  "id": 5,
  "result": {
    "content": [{"text": "Клуб не найден", "type": "text"}],
    "isError": false,
    "structuredContent": {"result": "Клуб не найден"}
  }
}
```

Для `orbit` получила Б-204, для `ORBIT` — «Клуб не найден». В обоих ответах `isError: false`. Все 4 теста прошли.

JSON записала в более читаемом виде. Из заголовков оставила статус, тип и длину ответа.
