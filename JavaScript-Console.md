# JavaScript Console

Glyff implements a javascript runtime environment (JSRE) that can be used in either interactive (console) or non-interactive (script) mode.

Glyff's Javascript console exposes the full web3 JavaScript Dapp API and the admin API.

## Interactive use: the JSRE REPL Console
The CLI executable glyff has a JavaScript console (a Read, Evaluate & Print Loop = REPL exposing the JSRE), which can be started with the console or attach subcommand. The console subcommands starts the glyff node and then opens the console. The attach subcommand will not start the glyff node but instead tries to open the console on a running glyff instance.

```
$ glyff console
$ glyff attach
```

The attach node accepts an endpoint in case the glyff node is running with a non default ipc endpoint or you would like to connect over the rpc interface.

```
$ glyff attach ipc:/some/custom/path
$ glyff attach http://191.168.1.1:8545
$ glyff attach ws://191.168.1.1:8546
```

Note that by default the glyff node doesn't start the http and websocket service and not all functionality is provided over these interfaces due to security reasons. These defaults can be overridden when the --rpcapi and --wsapi arguments when the glyff node is started, or with admin.startRPC and admin.startWS.

If you need log information, start with:

`$ glyff --verbosity 5 console 2>> /tmp/eth.log`

Otherwise mute your logs, so that it does not pollute your console:

`$ glyff console 2>> /dev/null`

or

`$ glyff --verbosity 0 console`

Glyff has support to load custom JavaScript files into the console through the --preload argument. This can be used to load often used functions, setup web3 contract objects, or ...

`glyff --preload "/my/scripts/folder/utils.js,/my/scripts/folder/contracts.js" console`

## Non-interactive use: JSRE script mode
It's also possible to execute files to the JavaScript interpreter. The console and attach subcommand accept the --exec argument which is a javascript statement.

`$ glyff --exec "eth.blockNumber" attach`
This prints the current block number of a running glyff instance.

Or execute a local script with more complex statements on a remote node over http:
```
$ glyff --exec 'loadScript("/tmp/checkbalances.js")' attach http://123.123.123.123:8545
$ glyff --jspath "/tmp" --exec 'loadScript("checkbalances.js")' attach http://123.123.123.123:8545
```
Use the --jspath <path/to/my/js/root> to set a libdir for your js scripts. Parameters to loadScript() with no absolute path will be understood relative to this directory.

You can exit the console cleanly by typing exit or simply with CTRL-C.

Caveat
The glyff JSRE uses the Otto JS VM which has some limitations:

"use strict" will parse, but does nothing.
The regular expression engine (re2/regexp) is not fully compatible with the ECMA5 specification.
Note that the other known limitation of Otto (namely the lack of timers) is taken care of. Ethereum JSRE implements both setTimeout and setInterval. In addition to this, the console provides admin.sleep(seconds) as well as a "blocktime sleep" method admin.sleepBlocks(number).

Since web3.js uses the bignumber.js library (MIT Expat Licence), it is also autoloaded.

Timers
In addition to the full functionality of JS (as per ECMA5), the glyff JSRE is augmented with various timers. It implements setInterval, clearInterval, setTimeout, clearTimeout you may be used to using in browser windows. It also provides implementation for admin.sleep(seconds) and a block based timer, admin.sleepBlocks(n) which sleeps till the number of new blocks added is equal to or greater than n, think "wait for n confirmations".

Management APIs
Beside the official DApp API interface the glyff node has support for additional management API's. These API's are offered using JSON-RPC and follow the same conventions as used in the DApp API. The glyff package comes with a console client which has support for all additional API's.

The management API has its own wiki page.

