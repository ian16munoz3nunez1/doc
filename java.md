# Crear un jar ejecutable

```
javac -d . main.java
MANIFEST.MF --> Main-Class: main
jar -cvmf MANIFEST.MF main.jar main.class
java -jar main.jar
```

Para revisar el contenido del archivo _**.jar**_

```
jar -tvf main.jar
```

# Usar librerias de un archivo jar

```
java -cp <filename>.jar <filename>.java
```

# Crear un modulo con `jmod`

1. Crear una estructura como la siguiente

***Caso 1***

```
.
└── src
    ├── my
    │   └── example
    │       └── MyModule.java
    └── module-info.java
```

***Caso 2***

```
.
└── src
    └── my.example
        ├── my
        │   └── example
        │       └── MyModule.java
        └── module-info.java
```

2. En el archivo `module-info.java` agregar una estructura como la siguiente

```
module my.example {
    requires java.desktop;
    exports my.example;
}
```

3. En el archivo `MyModule.java` agregar al encabezado

```
package my.example;
```

y crear el código

4. Para compilar se ejecuta desde la raíz del directorio

_**Caso 1**_

```
javac -d build/my.example src/module-info.java src/my/example/MyModule.java
```

_**Caso 2**_

```
javac -d build --module-source-path src --module my.example
```

5. Ahora se tiene un árbol como el siguiente

_**Caso 1**_

```
.
├── build
│   └── my.example
│       ├── my
│       │   └── example
│       │       └── MyModule.class
│       └── module-info.class
└── src
    ├── my
    │   └── example
    │       └── MyModule.java
    └── module-info.java
```

_**Caso 2**_

```
.
├── build
│   └── my.example
│       ├── my
│       │   └── example
│       │       └── MyModule.class
│       └── module-info.class
└── src
    └── my.example
        ├── my
        │   └── example
        │       └── MyModule.java
        └── module-info.java
```

se puede ver que en ambos casos, la estructura del directorio build es igual

6. Para crear el _**JMOD**_ se ejecuta

```
jmod create --class-path build/my.example my.example.jmod
```

De forma alternativa, se puede crear primero un archivo _**.jar**_ con

```
jar -cvf MyModule.jar -C build/my.example .
```

y luego crear el _**JMOD**_ con

```
jmod create --class-path MyModule.jar my.example.jmod
```

7. Para revisar el contenido del _**JMOD**_ se puede usar

```
jmod list my.example.jmod
```

## Extra

Para utilizar el nuevo modulo creado, agregar los archivos _**.jar**_ y _**.jmod**_ a una carpeta, igual o diferente y hacer lo siguiente

1. Para los archivos _**.jar**_, agregar la ubicación del archivo a _**CLASSPATH**_ en el archivo `~/.bashrc` o `~/.zshrc` de la siguiente manera

```
export CLASSPATH=.:$HOME/.jdk/MyModule.jar
```

2. Para los archivos _**.jmod**_ ir a la configuracion de [[Kate#LSP for Java|LSP for Java]]


# maven

1. Crear un árbol de trabajo de la siguiente forma

```
.
├── pom.xml
└── src
    └── main
        └── java
            └── Main.java
```

O crear el proyecto con

```
mvn archetype:generate -DgroupId=<class_name> -DartifactId=<folder_name> -DarchetypeVersion=1.4 -DinteractiveMode=false
// ejemplo: mvn archetype:generate -DgroupId=com.ian.playwright -DartifactId=playwright -DarchetypeVersion=1.4 -DinteractiveMode=false
```

2. Agregar al archivo `pom.xml`

```
<?xml version="1.0" encoding="UTF-8"?>
<project>
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>test-project</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <name>test-project</name>
    <description>A simple Maven project</description>

    <properties>
        <maven.compiler.source>11</maven.compiler.source>
        <maven.compiler.target>11</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.11.0</version>
                <configuration>
                    <source>11</source>
                    <target>11</target>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-jar-plugin</artifactId>
                <version>3.3.0</version>
                <configuration>
                    <archive>
                        <manifest>
                            <addClasspath>true</addClasspath>
                            <mainClass>Main</mainClass>
                            <addDefaultImplementationEntries>true</addDefaultImplementationEntries>
                            <addDefaultSpecificationEntries>true</addDefaultSpecificationEntries>
                        </manifest>
                        <manifestEntries>
                            <Built-By>${user.name}</Built-By>
                            <Build-Jdk>${java.version}</Build-Jdk>
                            <Implementation-Title>${project.name}</Implementation-Title>
                            <Implementation-Version>${project.version}</Implementation-Version>
                            <Implementation-Vendor-Id>${project.groupId}</Implementation-Vendor-Id>
                        </manifestEntries>
                    </archive>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

O se puede solo agregar al archivo `pom.xml` generado con el comando anterior de `maven` lo siguiente

```
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-jar-plugin</artifactId>
  <configuration>
    <archive>
      <manifest>
        <addClasspath>true</addClasspath>
        <mainClass><class_name/ejemplo:com.ian.playwright.App></mainClass>
      </manifest>
    </archive>
  </configuration>
</plugin>
```

3. Para compilar el proyecto

```
mvn compile
```

4. Para empaquetar el proyecto

```
mvn package
```

5. Para limpiar el proyecto

```
mvn clean
```


# ant

1. Crear un arbol de trabajo de la siguiente manera (con el archivo Loop como el principal):

```
.
├── build.xml
└── src
    ├── loop
    │   └── Loop.java
    └── math
        └── Operations.java
```

2. Agregar al archivo `build.xml`

```
<project name="Main" default="compile">
    <property name="src.dir" value="src"/>
    <property name="build.dir" value="build"/>
    <property name="dist.dir" value="dist"/>

    <target name="clean">
        <delete dir="${build.dir}"/>
        <delete dir="${dist.dir}"/>
    </target>

    <target name="init" depends="clean">
        <mkdir dir="${build.dir}"/>
        <mkdir dir="${dist.dir}"/>
    </target>

    <target name="compile" depends="init">
        <javac srcdir="${src.dir}" destdir="${build.dir}" includeantruntime="false"/>
    </target>

    <target name="jar" depends="compile">
        <jar destfile="${dist.dir}/loop.jar" basedir="${build.dir}">
            <manifest>
                <attribute name="Main-Class" value="loop.Loop"/>
                <!-- <attribute name="Class-Path" value="path/to/other/classes"/> -->
            </manifest>
        </jar>
    </target>
</project>
```

3. Para compilar se usa `ant compile`
4. Para generar un archivo jar se usa `ant jar`