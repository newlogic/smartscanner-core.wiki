## Dependencies

Be sure to have the following build tools installed before proceeding:

- [Gradle](https://gradle.org/install/)

## Clone the repository

```bash
git clone https://github.com/idpass/smartscanner-core.git
```

## Build the project

```bash
./gradlew build
```

This generates `.aar` files which can be found in the `core-lib/build/outputs/aar` directory.


### Notes
- When using the library and an error occurred like [class not found](https://stackoverflow.com/questions/37392296/class-not-found-in-aar), make sure to import the require dependencies needed in your app build.gradle
