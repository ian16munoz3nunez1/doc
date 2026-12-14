# Development

Se construye la siguiente estructura de directorios

```
.
├── app
│   ├── build.gradle
│   └── src
│       └── main
│           ├── AndroidManifest.xml
│           ├── java
│           │   └── com
│           │       └── test
│           │           └── holamundo
│           │               └── MainActivity.java
│           └── res
│               ├── layout
│               │   └── activity_main.xml
│               └── values
│                   ├── strings.xml
│                   └── themes.xml
└── settings.gradle
```

Con el siguiente contenido en los archivos:

## `settings.gradle`

```groovy
pluginManagement {
   repositories {
       google()
       mavenCentral()
       gradlePluginPortal()
   }

   plugins {
       id 'com.android.application' version '8.5.0'
   }
}

dependencyResolutionManagement {
   repositories {
       google()
       mavenCentral()
   }
}

rootProject.name = 'HolaMundo'
include ':app'
```

## `app/build.gradle`

```groovy
plugins {
   id 'com.android.application'
}

android {
   namespace 'com.test.holamundo'
   compileSdk 33

   defaultConfig {
       applicationId 'com.test.holamundo'
       minSdk 29
       targetSdk 33
       versionCode 1
       versionName '1.0.0'
   }

   buildTypes {
       release {
           minifyEnabled false
       }
   }

   compileOptions {
       sourceCompatibility JavaVersion.VERSION_17
       targetCompatibility JavaVersion.VERSION_17
   }
}
```

## `app/src/main/AndroidManifest.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>  
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
   <application android:allowBackup="true" android:label="Test" android:supportsRtl="true">
       <activity android:name=".MainActivity" android:exported="true">
           <intent-filter>
               <action android:name="android.intent.action.MAIN"/>
               <category android:name="android.intent.category.LAUNCHER"/>
           </intent-filter>
       </activity>
   </application>
</manifest>
```

## `app/src/main/res/layout/activity_main.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>  
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
   android:orientation="vertical"
   android:gravity="center"
   android:layout_width="match_parent"
   android:layout_height="match_parent">
   <TextView android:text="@string/text"
       android:textSize="24sp"
       android:layout_width="wrap_content"
       android:layout_height="wrap_content"/>
</LinearLayout>
```

## `app/src/main/res/values/strings.xml`

```xml
<resources>
   <string name="app_name">Test</string>
   <string name="text">Hello, friend...</string>
</resources>
```

## `app/src/main/res/values/themes.xml`

```xml
<resources xmlns:tools="http://schemas.android.com/tools">
   <style name="Theme.HolaMundo" parent="android:Theme.Material.Light.DarkActionBar"/>
</resources>
```

## `app/src/main/java/com/test/holamundo/MainActivity.java`

```java
package com.test.holamundo;

import android.app.Activity;
import android.os.Bundle;

public class MainActivity extends Activity {
   @Override
   protected void onCreate(Bundle savedInstanceState) {
       super.onCreate(savedInstanceState);
       setContentView(R.layout.activity_main);
   }
}
```


## Descargar `java`

Descargar la versión de java que se necesita para la aplicación con alguno de estos comandos

`java8`
```bash
sudo apt-get install openjdk-8-jdk
```

`java17`
```bash
sudo apt-get install openjdk-17-jdk
```

`java21`
```bash
sudo apt-get install openjdk-21-jdk
```

`java25`
```bash
sudo apt-get install openjdk-25-jdk
```

Para cambiar la versión de `java` se puede configurar la variable `$JAVA_HOME` o usando el comando `update-java-alternatives`


## Descarga de `gradle`

Se puede descargar `gradle` desde https://services.gradle.org/distributions/ 
Descargar el `.zip` con `bin` en el nombre y descomprimir. Después generar un `wrapper` en el directorio raíz de la aplicación con

```bash
/path/to/gradle/bin/gradle wrapper --gradle-version x.x
```

Este comando genera un archivo `gradlew` que se usará una vez esté todo configurado


## Descarga de `cmdline-tools`

Para descargar el paquete se puede buscar con

```
apt search cmdline-tools
```

```bash
sudo apt-get install google-android-cmdline-tools-19.0-installer
```

Este paquete contiene `sdkmanager` con el que se descarga el nivel de API que se necesita para la aplicación de ***Android***

Para instalar paquetes con `sdkmanager` se usa el siguiente comando para activar licencias

```bash
sdkmanager --license
```

Para instalar el nivel de API 33 se ejecuta

```bash
sdkmanager "platforms;android-33"
```


## Compilando la aplicación

Para generar el archivo `.apk` se ejecuta en la raíz del directorio de la aplicación el siguiente comando:

```bash
./gradlew assembleDebug
```

Esto genera el archivo `.apk` en `app/build/outputs/apk/debug/`


## Uso de `adb`

Para compartir el archivo `.apk` con `adb` de una forma más simple se puede usar `adb` con el comando

```bash
adb push app-debug.apk /storage/emulated/0/Download/
```

E instalar el `.apk` desde esta ruta en el celular