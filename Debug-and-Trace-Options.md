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

## For an end-user install

The **eclipse.ini** could look like:
```
-debug 
C:/wdt2/debug.opts
```

# Attaching Debugger to Maven while running from Liberty Tools Eclipse (since the user can't run 'mvnDebug')

1. Create a file in the project app root named `.mvn/jvm.config` with contents:
`-Xdebug -agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=8000`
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

### Suspend

By default the JVM will launch but not be suspended, when the debug port is set.

To start the JVM in a suspended state while the debugger is attached, use, e.g:

> -Dio.openliberty.tools.eclipse.mpls.LibertyMPLSConnection.debugSuspend=y

(use the corresponding property for each LS based on the classnames above) 

## Debugging end-user install

Like any Java process, you can include this at some point after the -vmargs:
```text
-vmargs
-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=7999
```


# LSP Debug

## LCLS bootstrap.properties, server.env

Just run with eclipse.ini (or from cmd line) with `-consoleLog` and the info-level logging will appear


## LCLS server.xml (XML, Lemminx, etc.)

1) Preferences -> Language Servers -> Logs 
   Select "LemMinX", Log to File (and console if desired)

2) Logging for LCLS extension

Add this into **eclipse.ini** 

   > -Dorg.eclipse.wildwebdeveloper.xml.internal.XMLLanguageServer.log.level=INFO
   
and it will log to: ${workspace}/.metadata/lemminx.log     

(not in a format we're especially used to in WAS/Liberty but there it is)

**WARNING:** - If I ran the XML LS in debug mode and failed to attach the debugger in time, it seemed it messed up logging for the lifetime of the JVM.

3) Run eclipse with `LEMMINX_DEBUG=true ... eclipse.exe ... 2>&1  | tee consoleLog.txt`
### Lemminx version discovery

Lemminx's XML server is started as a separate process, so it's not included as its own plugin.  This process is launched by the Wild Web Developer (WWD) XML plugin.

To understand the version of Lemminx:
 
1. Identify the version of WWD XML
2. Unzip the WWD XML plugin jar and look at the included lemminx pom.properties:

> cat ~\.p2\pool\plugins\org.eclipse.wildwebdeveloper.xml_1.0.2.202301201156.jar\language-servers\server\org.eclipse.lemminx-uber.jar\META-INF\maven\org.eclipse.lemminx\org.eclipse.lemminx\pom.properties

shows version "0.23.0"

## FURTHER INFO

For Xtrace and dumps, see approach outlined [here](https://github.com/OpenLiberty/liberty-tools-eclipse/issues/134#issuecomment-1331439865) comment 
			