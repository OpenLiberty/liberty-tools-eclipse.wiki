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
-consoleLog
-vmargs
-Dosgi.debug=C:/wdt2/debug.opts
```

# Attaching Debugger to Maven while running from Liberty Tools Eclipse

1. Create a file in the project app root named `.mvn/jvm.config` with contents:
`-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=y,address=8000`
(or use **suspend=n** if that's more convenient)

(not sure what version of Maven adds this support...just look in the 'mvn' script to see if this is read)
