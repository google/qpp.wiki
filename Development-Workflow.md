0. Dedicate a directory to this setup (I use /work). All of the commands below are within that directory.
0. git clone git@github.com:google/devtoolsExtended.git
0. cd devtoolsExtended; git checkout atopwi; cd ..
1. git clone git@github.com:google/qpp.git
2. git clone https://code.google.com/r/johnjbarton-devtools-save/
2. Install [Chrome browser dev channel](http://www.chromium.org/getting-involved/dev-channel).
2. Open chrome://extensions, developer mode, load unpacked extn, navigate to devtoolsExtended/extension, install.
2. Repeat for qpp/ and johnjbarton-devtools-save/extension/
3. cd qpp/http; node DAVServer.js
3. open localhost:8686/test/qpd.html from this project in a web page 
4. right click on the test page, debug with Devtools Extended. 
The Querypoint panel should be available.

For JS development work, use the [Remote Debugging](https://github.com/google/qpp/wiki/Remote-Debugging-with-the-Querypoint-Prototype) setup. Then you can open normal Chrome Devtools on the 'client' (the browser running the querypoint debugger). JS debugging will not work properly if you open Chrome Devtools on qpp with a single browser (since qpp uses the devtools infrastructure underneath).

The code should follow the [http://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml Google JavaScript Style guide]. 

Testing:

Use the [Remote Debugging](https://github.com/google/qpp/wiki/Remote-Debugging-with-the-Querypoint-Prototype) setup and install [testRunner](https://github.com/google/testRunner) as an extension in the 'client' browser. Open the querypoint debugger and then open Chrome devtools on that window (control+shift+I). The Chrome Devtools will have a testRunner panel to drive the feature tests.

DocGen:

The screenshots are created with testRunner using the 'tests' in the DocGen directory. The setup is funky:
* open http://localhost:9696/atopwi/atopwi.html?ws=localhost:9222/devtools/page/4
* append  the correct page number read off the atopwi page,
* open devtools with testRunner on this web page and run the tests in DocGen/.
* output is written back to the localhost:9696 server in -walkthru.html pages.
* git clone git@github.com:google/qpp.git -b gh-pages qpp-gh-pages
* Copy qpp/test/* to qpp-gh-pages/test and push to publish. 


Commits:

* Only commit 'fixes' to `master`. That is, each commit should start with 'Fixes #<an issue number>' followed by information about the fix.
* Commits should have a test case.
* For Bug fixes, this 'only fixes' system is just natural.
* New features should start with by adding an issue and creating a development branch.
* To commit a new feature, update `master` and rebase the development branch to `master`, 
     `git rebase master`
find the common ancestor:
     `git merge-base <dev-branch> master`
then squash 
     `git rebase -i <common-ancestor>`
* Merge or cherry-pick the single dev-branch commit on to master, test, commit with a message starting with 'Fixes #<the feature issue number>'