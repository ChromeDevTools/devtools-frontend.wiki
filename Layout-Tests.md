## Overview

DevTools relies on a suite of integration tests called "layout tests". While they were originally intended for the Blink (formerly WebKit) rendering engine to catch visual regressions, they have been re-purposed to test DevTools functionality. They rely on golden files which means that test results are compared to a baseline (e.g. {`$TEST_NAME}-expected.txt`).

### Folders for Layout Tests
Within [`blink/web_tests/`](https://cs.chromium.org/chromium/src/third_party/blink/web_tests/)

https://cs.chromium.org/chromium/src/third_party/blink/web_tests/inspector-protocol/
```./inspector-protocol ./http/tests/inspector-protocol ./http/tests/devtools```

## Debugging Tests

### Debugging Standard Layout Tests

1. Modify the test code as follows:

**BEFORE:**
```
      function test() {
          /* TEST CODE */
      }
```
    
**AFTER:**
```
      window.debugTest = true;
      function test() {
          /* TEST CODE */
      }
```

2a. Run from the chromium/src folder: 
```npm run debug-test -- inspector/test-name.html```

**OR**

2b. If you need to debug an `http/tests/inspector` test, start `third_party/WebKit/Tools/Scripts/run-blink-httpd` now.

3b. Run content_shell: ```out/Release/content_shell --remote-debugging-port=9222 --debug-devtools --run-layout-test path/to/test.html```

4\. Open [`http://localhost:9222`](http://localhost:9222) in a stable/beta/canary Chrome, click the single link to open the devtools with the test loaded. You will need to replace `devtools.html` with `inspector.html` in your URL (or you can use local chrome inspection of content_shell from `chrome://inspect` instead)

5\. In the loaded devtools, set required breakpoints and execute `test()` in the console to actually start the test.

### Debugging Unit Tests
1. Run a DevTools unit test in debug mode:
```sh
dtrun test -d http/tests/devtools/unit/tabbed-pane.js
```
2. Navigate to:
[http://localhost:8080/inspector-sources/debug/integration_test_runner.html?experiments=true&test=http://localhost:8080/devtools/unit/tabbed-pane.js](http://localhost:8080/inspector-sources/debug/integration_test_runner.html?experiments=true&test=http://localhost:8080/devtools/unit/tabbed-pane.js)
3. You need a remote debugging connection so go to localhost:9222, click on "inspected-page.html", and copy the ws query parameter (e.g. ws=localhost:9222/devtools/page/25e98ef3-23d8-4a70-9892-48e779ecefd4) and append it to the integration_test_runner.html tab as "&ws=${YOUR_WEBSOCKET_CONNECTION_HASH}"
4. Open DevTools (so DevTools on DevTools) and then run `test()` in Console.

Tip: remove `/debug/` from the URL path to debug the release mode version (useful when a test only fails in release mode)

## Other Tips

### Bookmark to copy command to rerun failed layout tests:
Create bookmark with [the script in this gist](https://gist.github.com/wwwillchen/b8792d485fde465430aab1288db1e7e0). On click by this bookmark on the page with layout test results, it will copy command to rerun failed tests like `blink/tools/run_layout_tests.py {test names}`. Paste this command in chromium/src directory and hit enter.
