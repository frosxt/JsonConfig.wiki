# Integrations

JsonConfig is designed to be standalone, but many projects already use Gson or Jackson. We provide adapter modules to convert strictly typed `JsonNode` objects to/from Gson `JsonElement` or Jackson `JsonNode`.

## Gson Adapter

**Module:** `jsonconfig-gson`

### Usage

```java
import com.github.frosxt.jsonconfig.gson.GsonAdapter;
import com.google.gson.JsonElement;
import com.github.frosxt.jsonconfig.tree.JsonNode;

// Convert from JsonConfig -> Gson
JsonNode configNode = config.getNode("some.val");
JsonElement gsonElement = GsonAdapter.toGson(configNode);

// Convert from Gson -> JsonConfig
JsonElement customGsonObj = ...;
JsonNode jConfigNode = GsonAdapter.toJConfig(customGsonObj);
```

## Jackson Adapter

**Module:** `jsonconfig-jackson`

### Usage

```java
import com.github.frosxt.jsonconfig.jackson.JacksonAdapter;
import com.fasterxml.jackson.databind.JsonNode;

// Convert from JsonConfig -> Jackson
com.github.frosxt.jsonconfig.tree.JsonNode myNode = config.getNode("data");
JsonNode jacksonNode = JacksonAdapter.toJackson(myNode);

// Convert from Jackson -> JsonConfig
JsonNode jacksonInput = ...;
com.github.frosxt.jsonconfig.tree.JsonNode result = JacksonAdapter.toJConfig(jacksonInput);
```

### Why use adapters?

These are useful if you want to use JsonConfig's **Path API** or **Merge Logic** to manage a file, but then pass the resulting object tree to Gson/Jackson for advanced POJO mapping or serialization.
