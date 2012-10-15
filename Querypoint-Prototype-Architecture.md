This Querypoint prototype aims to provide a full functional Querypoint debugger for the Chrome browser. The issues we can explore include
* What is an effective user interface for query specification and result display?
* What new features in the WebInspector backend are needed for effective Querypoint debugging?
* What kinds of queries are most useful, how can developers discover and use them?

## Component Architecture

This prototype consists of a modified Chrome devtools front-end (devtoolsExtended) and a Chrome devtools extension (qpp). 

devtoolsExtended:
 * A Chrome extension,
 * includes a full copy of Chrome devtools front-end,
 * a wrapper to connect front-end to back-end over Web sockets or chrome.debugger,
 * an extension hook similar to chrome.devtools,
 * patches to extend devtools,

qpp:
 * a Chrome extension and a devtoolsExtended extension,
 * uses chrome.devtools to extensively hack both the page runtime and the page's JavaScript,
 * a devtools extension panel showing console logging, JavaScript source, and Querypoint results,
 * a stored history to support debugging over time.

The long-range goal is to migrate the patches in devtoolsExtended down to devtools or up to qpp, so that qpp can be a (normal) devtools extension implementing Querypoint debugging.

### devtoolsExtended internal components

### qpp internal components

## Runtime Architecture
### devtoolsExtended runtime architecture
### qpp runtime architecture