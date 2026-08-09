Integrating Sousei into your development workspace allows your mod to depend on Sousei's API classes or ship custom JSON biome/surface definitions

---

## Gradle Configuration

Add **JitPack** to your `repositories` block, then declare Sousei in your `dependencies` block inside `build.gradle`:

```gradle
repositories {
    mavenCentral()
    maven { url '[https://jitpack.io](https://jitpack.io)' }
}

dependencies {
    implementation 'com.github.AatreyuShau:Sousei:dc46ef4f94'
}
```