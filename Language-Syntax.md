= Scripting Language =

The test engine processes test scripts which comprise lists of commands and tests using the following syntax:

== Control ==

; browser option
: Syntax: browser option "option string"
: Adds an option to the browser command line.

; browser start
: Syntax: browser start
: Start the browser using the options defined so far.

; browser size
: Syntax: browser size w,h
: Sizes the browser window to the specified width and height.

; browser pos
: Syntax: browser pos x,y
: Moves the browse window to the specified screen position.

; browser get
: Syntax: browser get "url"
: Navigate the browser window for the specified url.

; include
: Syntax: include "filename"
: Load and run the specified script

; alias
: Syntax: alias name { statements ... }
: Define an alias that can be called using its name

; debugger
: Syntax: debugger
: Used to aid debugging the test engine, allows setting of a breakpoint within a script

; sleep
: Syntax: sleep <seconds>
: Pause execution for the specified number of seconds

; wait
: Syntax: wait <seconds>
: Used to specify a timeout for following select statments, allowing the script to wait for elements to become available but respond to them as soon as they do (whereas sleep always waits for the specified duration)

; if
: Syntax: if test-statements then statements else statements endif
: If the test-statements yeild a positive result (only selectors can do this) the then part is processed otherwise the else part is processed.

; call
: Syntax: call <verb> <arg> ... end
: Call RegressionTest.test(verb, args) in the executing web page.

; alert
: Syntax: alert <verb>
: Allows the script to respond to browser alerts.  Only supported <verb> is accept which OKs the dialog.

== Selectors ==

; test-id, field, id
: Syntax: test-id "id-string"
: Locate an element with a test-id attribute matching id-string and make it the current context.

; select
: Syntax: select "css-selector"
: Locate an element using css-selector and make it the current context.

; xpath
: Syntax: xpath "xpath-expression"
: Locate an element using xpath-expression and make it the current context.

== Tests ==

; check
: Syntax: [not] check "string-value"
: Tests if the current elements's value or text node (depending on type of element) matches string-value, if not aborts the test.

; tag
: Syntax: tag "tag-name"
: Test if the current element's tag name matches tag-name, if not aborts the test.

; displayed
: Syntax: [not] displayed
: Tests if the current element is displayed, if not aborts the test.

; enabled
: Syntax: [not] enabled
: Tests if the current element is enabled, if not aborts the test.

; selected
: Syntax: [not] selected
: Tests if the current element is selected, if not aborts the test.

; at
: Syntax: at <x>,<y>
: Test if the location of the current context is at the specified position, if not aborts the test.

; size
: Syntax: size <x>,<y>
: Test if the location of the current context size matches the specified size, if not aborts the test.

== Info ==

; info
: Syntax: info
: Dumps the info for a the current context in a form suitable for inclusion in a test script.

; dump
: Syntax: dump
: Dumps the info for all elements with a test-id in a form suitable for inclusion in a test script.

== Input ==

; clear
: Syntax: clear
: clears the current context's input data.

; send
: Syntax: send "string"
: sends characters to current context.  Note that this does not replace the current contents, it adds to them.

; set
: Syntax: set "string"
: set the current context to the specified value.  The set command is equivalent to doing a clear send "string".

; click
: Syntax: click
: Clicks the current context.

; mouse
: Syntax: mouse { cmds ... }
: Starts a sequence of mouse movements in relation to the current context.

=== Mouse Commands ===

All mouse commands are relative to an element.  There are two elements that can be used, one is the current context (that selected with test-id or select etc) and there is the body element.  Mouse commands are a sequence of keywords or co-ordinates enclosed within { ... } braces of the mouse command arguments.

; origin
: Syntax: origin (or "0,0")
: Moves the mouse position to the top left corner of the current context.

; center
: Syntax: center (or centre)
: Moves the mouse position to the center of the current context.

; body
: Syntax: body
: Moves the mouse position to the top left of the body element.

; down
: Syntax: down
: Clicks and holds the left mouse button.

; up
: Syntax: up
: Releases the left mouse button.

; "x,y"
: Syntax: "-100,100"
: Moves the mouse position relatively by the specified x, y offsets.

==== Example ====

    mouse {
        "0,0"
        down "387,0" "0,205" "-387,0" "0,-205" up
        center "-25,-25"
        down "50,0" "0,50" "-50,0" "0,-50" up
        center "-50,-50"
        down "100,0" "0,100" "-100,0" "0,-100" up
        center "-75,-75"
        down "150,0" "0,150" "-150,0" "0,-150" up
        center "-100,-100"
        down "200,0" "0,200" "-200,0" "0,-200" up
    }
