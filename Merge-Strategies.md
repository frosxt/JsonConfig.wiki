# Merge Strategies

When loading configurations, you often need to merge a user's configuration file with a default configuration bundled in your JAR. JsonConfig provides several strategies for this.

## Usage

Use the [addDefault(path, value)](github.com/frosxt/JsonConfig/blob/master/jsonconfig-core/src/main/java/com/github/frosxt/jsonconfig/api/concurrent/ConcurrentJsonConfiguration.java) method to set default values, and then [copyDefaults()](https://github.com/frosxt/JsonConfig/blob/master/jsonconfig-core/src/main/java/com/github/frosxt/jsonconfig/api/JsonOptions.java) to apply them.

However, strict merging is often handled via `JsonConfiguration.loadConfiguration(file, defaults, strategy)`.

## Available Strategies

The `MergeStrategy` enum defines how conflicts are resolved when a key exists in both the target config and the source (default) config.

### 1. OVERWRITE
Replaces the value in the target with the value from the source.
*   **Behavior:** If [key](https://github.com/frosxt/JsonConfig/blob/master/jsonconfig-core/src/main/java/com/github/frosxt/jsonconfig/tree/container/JsonObject.java) exists in both, the source wins.
*   **Use Case:** Resetting a config to strict defaults.

### 2. DEEP_MERGE_OBJECTS
This is the **recommended** strategy for most configuration files.
*   **Behavior:**
    *   If both values are **Objects**, it recurses into them. New keys from the default are added to the user config. Existing keys in the user config are preserved.
    *   If values are primitives (string, int) or arrays, the user's value is **preserved** (defaults are only applied if the key is missing).
*   **Use Case:** Adding new configuration options to an updated application without deleting the user's existing settings.

### 3. CONCAT_ARRAYS
Similar to `DEEP_MERGE_OBJECTS`, but behaves differently for Arrays.
*   **Behavior:** If both values are **Arrays**, the default array elements are **appended** to the user's array.
*   **Use Case:** Cumulative lists (e.g., adding default permissions to a user's permission list).

## Example: Updating a Config

```java
File file = new File("config.json");
JsonConfiguration userConfig = JsonConfiguration.loadConfiguration(file);

// Load defaults from resources
InputStream defStream = getClass().getResourceAsStream("/default_config.json");
JsonConfiguration defaultConfig = JsonConfiguration.loadConfiguration(new InputStreamReader(defStream));

// Merge: Add new keys from default to user config, keeping user values
userConfig.merge(defaultConfig, MergeStrategy.DEEP_MERGE_OBJECTS);

userConfig.save(file);
```
