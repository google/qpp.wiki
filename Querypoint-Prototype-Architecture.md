This Querypoint prototype aims to provide a full functional Querypoint debugger for the Chrome browser. The issues we can explore include
* What is an effective user interface for query specification and result display?
* What new features in the WebInspector backend are needed for effective Querypoint debugging?
* What kinds of queries are most useful, how can developers discover and use them?

The architecture introduction below is a goal and an introduction for contributors. Not everything here is real yet, but its what we need to have a minimal qpp. 

## Component Architecture

This prototype consists of a modified Chrome devtools front-end (devtoolsExtended) and a Chrome devtools extension (qpp). 

[devtoolsExtended](https://github.com/johnjbarton/devtoolsExtended):
 * A Chrome extension,
 * includes a full copy of Chrome devtools front-end,
 * a wrapper to connect front-end to back-end over Web sockets or chrome.debugger,
 * an extension hook similar to chrome.devtools,
 * patches to extend devtools,

[qpp](https://github.com/google/qpp):
 * a Chrome extension and a devtoolsExtended extension,
 * uses chrome.devtools to extensively hack both the page runtime and the page's JavaScript,
 * a devtools extension panel showing console logging, JavaScript source, and Querypoint results,
 * a stored history to support debugging over time.

The long-range goal is to migrate the patches in devtoolsExtended down to devtools or up to qpp, so that qpp can be a (normal) devtools extension implementing Querypoint debugging.

### devtoolsExtended internal components
**options page**, where we input extensions like qpp

**background page**, 
* postMessage services including cross-origin XHR and chrome.debugger
* context menu handler, entries come from options page, launches extension popup  
* page-action on localhost:922* pages, launches extension popup

**extension popup**,
* atopwi.html launched by context menu or page-action 
* opens iframe with WebInspectorKit version of devtools front-end,
* monkey patches devtools according to URL parameter options, 
* loads extensions from options page into devtools front-end
* extensions use same API as devtools, need different included scripts.

**WebInspectorKit/**
* Copy of selected WebKit source directories and a few built files,
* directory tree matches WebKit tree,
* source patches add features not in stock WebKit, 

### qpp internal components
**devtoolsExtended extension (Querypoint/)**
* devtoolsExtended extension panel 
* chrome.devtools event listeners
* QPProject for web page
* traceur compiler with QPFunctionPreambleTransformer, LinearizeTransformer, QPIdentifierVisitor. 
* QPRuntime injected into web page 

**devtoolsExtended extension panel (Panel/)**
* iframe managed as devtools extension 
* Model-ViewModel-View
* Model: UI layout, settings, history, Querypoint history; JSON-able to chrome.storage 
* ViewModel: jQuery+knockout wiring Model to View, keymaster for keybindings
* View: iframe's HTML written from knockout templates.

**qpp UI**
* log scrubber, a horizontal scroll bar for the log view going down the page.
(Becoming a 'turn-scrubber' with log messages embedded as a side effect.) 
* log, expandable console output records with line links replaced by source lines (maybe reduced or removed)
* FileView = [ QuerypointViewModel | EditorViewModel ]
* EditorViewModel: CodeMirror editor included, see EditorByCodeMirror.js for API to editors.
* Status bar = { command input | counters: dirty, saved-but-not-reloaded, saved-but-hot-loaded}.


## Runtime Architecture
### devtoolsExtended runtime architecture
### qpp runtime architecture

**qpp startup**
* QuerypointDevtools.js runs when devtoolsExtended launches and runs extensions
* creates the panel instance (it won't run until the user selects it)
* adds chrome.devtools event listeners,
* creates the QPProject for the Web page, 
* reloads the page (for development)

**log (console) monitoring**
* As console messages arrive they are scanned for errors, warnings, turn-endings and page reloads. (todo)
* markers are placed on the log-scrubber for the scan results, (todo)
* messages are only rendered when the panel UI is selected. (todo)

**Acting on the page**
* qpp modifies the page by reloading it with a prefixed QPRuntime script and transcoding all JS in the page (QuerypointDevtools.js)
* the developer can then interact with the page, eg click a button
* The runtime and transcoding instructions create trace data stored in the page under window.__qp. (LinearizeTransformer)
* The minimum transcoding just adds function-redirection hooks for every function (QPFunctionPreambleTransformer)
* As the developer requests Querypoint operations, affected functions are transcoded with internal tracing (todo)
* Newly transcoded functions are 'hot-loaded' using devtools LiveEdit and linked using the function-redirection hooks. (todo)
* Again the developer can act on the page and new tracing data is stored.

**Querypoint Tracing data**
* Every way that JS can start a new event 'turn' is intercepted (QPRuntime),
* On every event we can record the first function call and increment the turn counter,
* When we enter every function we check for redirection (QPFunctionPreambleTransformer),
* In functions not redirected, we may be tracing,
* If we are tracing we create a new activation record upon entry (LinearizeTransformer),
* Every expression in the function adds a new array of values to a property of the activation record,
* The property name in the activation record encodes the expression's source code offset.
* (We'll need to work on loops, for now we'll only record the last value). (todo)
* The values stored are created by __qp.trace(), they must be JSONable objects. (todo)

**qpp panel refresh**
* log-scrubber updates with markers for errors etc. (todo)
* messages in the visible view port are rendered.  (todo)
* The selected editor buffer is shown and tracing data for its URL is requested from the page (QPOutput)
* The editor's viewport lines are used to select the tracing data viewport (todo)
* The tracing data is rendered for the editor viewport (todo)
* The tracing view is positioned to align with a highlighted line on the editor. (todo)

**editor interaction**
* open files with control+o
* open files with command line (todo)
* save files with control+s
* breakpoints (todo)
* integration with compiler for error messages, completion (todo)
* context menu for Querypoint operations (todo)
