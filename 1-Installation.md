### Adding to your project
In order to use VerticalCardSwipe, you need to add Jitpack to your project root build.gradle.kts (or build.gradle):

```
// build.gradle.kts
allprojects {
    repositories {
        // ...
        maven { setUrl("https://jitpack.io") }
    }
    // ...
}
```

or

```
// build.gradle
allprojects {
    repositories {
        // ...
        maven { url "https://jitpack.io" }
    }
    // ...
}
```
and then, add the dependency to your module's build.gradle.kts (or build.gradle):

```
// build.gradle.kts
implementation("com.github.shynline:VerticalCardSwipe:0.1.0")
```
or
```
// build.gradle
implementation 'com.github.shynline:VerticalCardSwipe:0.1.0'
```