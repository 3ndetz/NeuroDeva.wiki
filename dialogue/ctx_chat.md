# ctx_chat structure template

ctx_chat is a list with dicts, represents the messages or the events.

Sample:
```json
ctx_chat = [
    {"user":"Lexa542","msg":"Hello!"},
    {"event":"Lexa542","msg":"Hello!"}
]
```
env = minecraft
msg["date"] = eztime()
msg["processing_timestamp"] = time.time_ns()


# Minecraft message template

## format fields
"pre",
"rank",
"clan",
"team",
"server",
"serverMode",
"chat_type",
"precision",