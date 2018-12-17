# Config
Config API was refactored and there are a lot of changes. The main differences:
1. Method `Config.value()` is gone, please use `Config.asString()` instead (returns `ConfigValue` that has all the methods of `Optional<String>`, and it also has a method `ConfigValue.asOptional()` if actual `Optional` instance is required)
2. 