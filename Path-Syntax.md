# Path Syntax

JsonConfig uses a dot-notation syntax to traverse the JSON hierarchy. This allows you to read and modify deeply nested values without retrieving intermediate objects.

## Dot Notation

The dot `.` separates keys in a JSON object.

**JSON:**
```json
{
  "server": {
    "database": {
      "host": "localhost"
    }
  }
}
```

**Access:**
```java
String host = config.getString("server.database.host");
```

## Array Access

You can access array elements using brackets `[index]`.

**JSON:**
```json
{
  "users": [
    { "name": "Alice", "id": 1 },
    { "name": "Bob", "id": 2 }
  ]
}
```

**Access:**
```java
// Get the name of the first user
String firstUser = config.getString("users[0].name"); // "Alice"

// Helper method to get the ID of the second user
int secondId = config.getInt("users[1].id"); // 2
```

## Relative Paths

When working with a [JsonSection](https://github.com/frosxt/JsonConfig/blob/master/jsonconfig-core/src/main/java/com/github/frosxt/jsonconfig/api/JsonSection.java) (a subsection of the config), paths are relative to that section.

```java
JsonSection dbSection = config.getConfigurationSection("server.database");

// access 'host' relative to 'server.database'
String host = dbSection.getString("host"); 
```
