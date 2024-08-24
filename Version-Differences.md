This is the differences between different versions of Eleven, but not the Change Log (see the [releases](https://www.github.com/Vincent392/Eleven/releases))

**Web Version**
* Written in JavaScript, so types do not exist
* GUI is via HTML
* imports are via ```import {} from "./eleven.js"```

**JVM Version**
* GUI via JavaSwing
* imports are via ```import```
* not importing ```com.eleven``` breaks the entire language

**Low-Level Version**
* GUI not included (you van always do SDL2 or GTK+ though)
* Fastest Version
* imports are via ```#include```
* not importing ```eleven.h``` breaks the language