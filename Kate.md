# LSP

## LSP for C

Instalar el servidor de lenguaje con

```
sudo apt install clangd
```

y agregar la entrada

```
	"c": {
        "command": ["clangd", "-log=error", "--background-index", "--limit-results=500", "--completion-style=bundled"],
        "commandDebug": ["clangd", "-log=verbose", "--background-index"],
        "url": "https://clangd.llvm.org",
        "highlightingModeRegex": "^(C|ANSI C89|Objective-C)$"
    }
```

al archivo `/home/${USER}/.config/kate/lspclient/settings.json`


## LSP for C++

Agregar la entrada

```
    "cpp": {
        "use": "c",
        "highlightingModeRegex": "^(C\\+\\+|ISO C\\+\\+|Objective-C\\+\\+)$"
    }
```


## LSP for Golang

Instalar el servidor de lenguaje con

```
sudo apt install gopls
```

Y agregar la entrada

```
    "go": {
        "command": ["gopls"],
        "commandDebug": ["gopls", "serve", "-rpc.trace"],
        "path": ["%{ENV:GOPATH}/bin","%{ENV:HOME}/go/bin", "%{ENV:USERPROFILE}/go/bin"],
        "rootIndicationFileNames": ["go.mod"],
        "url": "golang.org/x/tools/gopls",
        "highlightingModeRegex": "^Go$"
    }
```

al archivo `/home/${USER}/.config/kate/lspclient/settings.json`

## LSP for HTML

1. Instalar _**vscode-html-languageserver**_ con `snap install vscode-html-languageserver`
2. Agregar la siguiente entrada al archivo `/home/${USER}/.config/kate/lspclient/settings.json`

```
    "html": {
        "command": ["vscode-html-languageserver", "--stdio"],
        "url": "https://github.com/Microsoft/vscode/tree/main/extensions/html-language-features/server",
        "highlightingModeRegex": "^HTML$"
    }
```


## LSP for Java

1. Instalar maven con `sudo apt install maven`
2. Clonar el repositorio [JLS](https://github.com/georgewfraser/java-language-server) en `/home/${USER}/.config`
3. Ir al directorio del repo y editar el archivo `./scripts/linx_linux.sh` y agregar `JAVA_HOME=</path/to/java/>` y los siguiente modulos

```
java.base,java.compiler,java.desktop,java.instrument,java.logging,java.sql,java.xml,jdk.compiler,jdk.jdi,jdk.unsupported,jdk.zipfs
```

Si se tienen más módulos propios para agregar al servidor, se tendría una configuración como la siguiente

```
jlink \
  --module-path $JAVA_HOME/jmods:$HOME/.jmods \
  --add-modules java.base,java.compiler,java.desktop,java.instrument,java.logging,java.sql,java.xml,jdk.compiler,jdk.jdi,jdk.unsupported,jdk.zipfs,my.example \
  --output dist/linux \
  --no-header-files \
```

en los valores para `--module-path` se agregan diferentes paths separados por `:`, y en los valores de `--add-modules` se agregan los modulos que se encuentran en los paths anteriores

4. Ir al directorio del repo y ejecutar `./scripts/link_linux.sh`
5. Ejecutar `mvn package -DskipTests`
6. Agregar la entrada

```
    "java": {
        "command": ["bash","/home/${USER}/.config/java-language-server/dist/lang_server_linux.sh"],
        "url": "https://github.com/georgewfraser/java-language-server",
        "highlightingModeRegex": "^Java$"
    }
```


## LSP for LaTex

1. Descargar servidor con `wget 'https://github.com/latex-lsp/texlab/releases/download/v5.21.0/texlab-x86_64-linux.tar.gz'`
2. Mover el archivo dentro del tar a `/usr/bin`
3. Agregar la siguiente entrada al archivo `/home/${USER}/.config/kate/lspclient/settings.json`

```
    "latex": {
        "command": ["texlab"],
        "url": "https://texlab.netlify.com/",
        "highlightingModeRegex": "^LaTeX$"
    }
```


## LSP for MarkDown

1. Descargar servidor con `wget https://github.com/artempyanykh/marksman/releases/download/2024-12-18/marksman-linux-x64`
2. Mover `marksman-linux-x64` a `/usr/bin`
3. Agregar la siguiente entrada al archivo `/home/${USER}/.config/kate/lspclient/settings.json`

```
    "markdown": {
        "command": ["marksman","server"],
        "rootIndicatorFileNames": [".git",".marksman.toml"],
        "url": "https://github.com/artempyanykh/marksman",
        "highlightingModeRegex": "^Markdown$"
    }
```


## LSP for Python

Instalar el servidor de lenguaje con

```
sudo apt install python3-pylsp
```

Y agregar la entrada

```
    "python": {
        "command": ["pylsp", "--check-parent-process"],
        "url": "https://github.com/python-lsp/python-lsp-server",
        "highlightingModeRegex": "^Python$"
    }
```

al archivo `/home/${USER}/.config/kate/lspclient/settings.json`


## LSP for Ruby

Instalar el servidor de lenguaje con

```
sudo gem install solargraph
```

Y agregar la entrada

```
    "ruby": {
        "command": ["solargraph", "stdio"],
        "rootIndicationFileNames": ["Gemfile", "Gemfile.lock", "gems.rb", "gems.lock", "Rakefile"],
        "url": "https://solargraph.org",
        "highlightingModeRegex": "^Ruby$"
    }
```

al archivo `/home/${USER}/.config/kate/lspclient/settings.json`
