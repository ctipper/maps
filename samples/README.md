# Gluon Maps Mobile Sample

This sample demonstrates how to use Gluon Maps inside a JavaFX application.

## Instructions

To run the application, simply execute the following command from the `samples` directory:

    ../mvnw javafx:run

## Native Image

[GluonFX plugin](https://docs.gluonhq.com/) is used to build a native image for platforms including desktop, android, iOS and embedded.
Please follow the GluonFX prerequisites as stated [here](https://docs.gluonhq.com/#_requirements).

### Desktop

Build a native image using:

    ../mvnw gluonfx:build

Run the native image app:

    ../mvnw gluonfx:nativerun

### Android

Build a native image for Android using:

    ../mvnw gluonfx:build -Pandroid

Package the native image as an 'apk' file:

    ../mvnw gluonfx:package -Pandroid

Install it on a connected android device:

    ../mvnw gluonfx:install -Pandroid

Run the installed app on a connected android device:

    ../mvnw gluonfx:nativerun -Pandroid

### iOS

Build a native image for iOS using:

    ../mvnw gluonfx:build -Pios

Install and run the native image on a connected iOS device:

    ../mvnw gluonfx:nativeRun -Pios

Create an IPA file (for submission to TestFlight or App Store):

    ../mvnw gluonfx:package -Pios


