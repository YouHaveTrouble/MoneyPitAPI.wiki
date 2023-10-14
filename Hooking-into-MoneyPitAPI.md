# Import MoneyPitAPI using your dependency manager

You should replace `API-VERSION` with latest version of the api available.

## Maven

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
<dependencies>
    <dependency>
        <groupId>com.github.YouHaveTrouble</groupId>
        <artifactId>MoneyPitAPI</artifactId>
        <version>API-VERSION</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

## Gradle
```gradle
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        mavenCentral()
        maven { url 'https://jitpack.io' }
    }
}
dependencies {
    implementation 'com.github.YouHaveTrouble:MoneyPitAPI:API-VERSION'
}
```

# Add MoneyPit to your plugin depends

## Bukkit plugin


```yaml
softdepend:
  - MoneyPit
```

## Paper plugin
```yaml
dependencies:
  MoneyPit:
    load: AFTER
    required: false
```

## Getting registered economy provider

```java
@Override
public void onEnable() {
    RegisteredServiceProvider<Economy> provider = getServer().getServicesManager().getRegistration(Economy.class);

    if (provider == null) {
        // No plugins are registered as economy providers
        this.getServer().getPluginManager().disablePlugin(this);
        return; 
    }

    Economy economy = provider.getProvider(); // provided Economy class you can use
}
```