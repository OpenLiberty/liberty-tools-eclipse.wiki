# Trace 

Make a 'debug.opts' file like below and run with:

`PATH="$PATH:C:\mvn\bin:C:\gradle7\gradle-7.4.2-bin\gradle-7.4.2\bin" mvn clean install -Dosgi.debug="C:/wdt2/debug.opts" -Dtycho.showEclipseLog`

### debug.opts
```
io.openliberty.tools.eclipse/trace/utils=true
io.openliberty.tools.eclipse/debug=true
io.openliberty.tools.eclipse/trace/tools=true
io.openliberty.tools.eclipse/trace/handlers=true
io.openliberty.tools.eclipse/trace/ui=true
```

## For Lemminx (XML Language Server ) 

Run with env var LEMMINX_DEBUG:  
> `LEMMINX_DEBUG=true eclipse.exe ...`

## For an end-user install

The **eclipse.ini** could look like:
```
-debug 
C:/wdt2/debug.opts
```

# Attaching Debugger to Maven while running from Liberty Tools Eclipse (since the user can't run 'mvnDebug')

1. Create a file in the project app root named `.mvn/jvm.config` with contents:
`-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=y,address=8000`
(or use **suspend=n** if that's more convenient)

(not sure what version of Maven adds this support...just look in the 'mvn' script to see if this is read)


# Language Server Debug

## Liberty LS

To debug lemminx, start the hosting Eclipse with JVM sysprop like:  `-Dorg.eclipse.wildwebdeveloper.xml.internal.XMLLanguageServer.debugPort=8000`  (from [https://github.com/eclipse/wildwebdeveloper/blob/master/org.eclipse.wildwebdevelop[…]rg/eclipse/wildwebdeveloper/xml/internal/XMLLanguageServer.java](https://github.com/eclipse/wildwebdeveloper/blob/master/org.eclipse.wildwebdeveloper.xml/src/org/eclipse/wildwebdeveloper/xml/internal/XMLLanguageServer.java#L77))

## Debugger

To debug all the language servers, start the hosting Eclipse with JVM sysprop like this (set in **Arguments** tab under **VM Arguments**): 
 
> -Dio.openliberty.tools.eclipse.mpls.LibertyMPLSConnection.debugPort=8000

> -Dorg.eclipse.wildwebdeveloper.xml.internal.XMLLanguageServer.debugPort=8001

> -Dio.openliberty.tools.eclipse.liberty.languageserver.LibertyLSConnection.debugPort=8002

> -Dio.openliberty.tools.eclipse.jakarta.languageserver.JakartaLSConnection.debugPort=8003

You can narrow this down to a subset if you'd like it to be less disruptive.

## Debugging end-user install

Like any Java process, you can include this at some point after the -vmargs:
```text
-vmargs
-Xrunjdwp:transport=dt_socket,server=y,suspend=y,address=8000
```