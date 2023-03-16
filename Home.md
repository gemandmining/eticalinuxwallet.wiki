Welcome to the eticalinuxwallet wiki!

Linux wallet installation and testing (cloning repo and install npm):

`$ git clone https://github.com/etica/etica-gui.git`

`$ cd etica-gui/`

`$ sudo apt-get install npm`

`~/etica-gui$ sudo npm install`

**If get this error:**

_> electron@23.1.3 postinstall /home/remote/etica-gui/node_modules/electron_
_> node install.js_

_Error: EACCES: permission denied, stat '/root/.cache/electron/8efe19808a31d3777d825b7b8cf0e9a8458f00a36d80c25a3c1bee33051554f5/electron-v23.1.3-linux-x64.zip'_
_npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@~2.3.2 (node_modules/chokidar/node_modules/fsevents):_
_npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@2.3.2: wanted {"os":"darwin","arch":"any"} (current: {"os":"linux","arch":"x64"})_
_npm WARN notsup Unsupported engine for electron@23.1.3: wanted: {"node":">= 12.20.55"} (current: {"node":"10.19.0","npm":"6.14.4"})_
_npm WARN notsup Not compatible with your version of node/npm: electron@23.1.3_
_npm WARN notsup Unsupported engine for @electron/get@2.0.2: wanted: {"node":">=12"} (current: {"node":"10.19.0","npm":"6.14.4"})_
_npm WARN notsup Not compatible with your version of node/npm: @electron/get@2.0.2_

_npm ERR! code ELIFECYCLE_
_npm ERR! errno 1_
_npm ERR! electron@23.1.3 postinstall: `node install.js`_
_npm ERR! Exit status 1_
_npm ERR! _
_npm ERR! Failed at the electron@23.1.3 postinstall script._
_npm ERR! This is probably not a problem with npm. There is likely additional logging output above._

_npm ERR! A complete log of this run can be found in:_
_npm ERR!     /root/.npm/_logs/2023-03-14T20_48_09_059Z-debug.log_

**Run this to fix:**

`$ sudo su`

`# npm config set user 0`

`# npm config set unsafe-perm true`

`# exit`

`$ npm install `

`oot@vmi1023398:/home/remote/etica-gui# npm install`

`> electron@23.1.3 postinstall /home/remote/etica-gui/node_modules/electron`
`> node install.js`

`npm notice created a lockfile as package-lock.json. You should commit this file.`
`npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@~2.3.2 (node_modules/chokidar/node_modules/fsevents):`
`npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@2.3.2: wanted {"os":"darwin","arch":"any"} (current: {"os":"linux","arch":"x64"})`
`npm WARN notsup Unsupported engine for electron@23.1.3: wanted: {"node":">= 12.20.55"} (current: {"node":"10.19.0","npm":"6.14.4"})`
`npm WARN notsup Not compatible with your version of node/npm: electron@23.1.3`
`npm WARN notsup Unsupported engine for @electron/get@2.0.2: wanted: {"node":">=12"} (current: {"node":"10.19.0","npm":"6.14.4"})`
`npm WARN notsup Not compatible with your version of node/npm: @electron/get@2.0.2`

`added 54 packages from 83 contributors and audited 558 packages in 13.172s`

`36 packages are looking for funding`
  `run `npm fund` for details`

`found 6 vulnerabilities (1 moderate, 1 high, 4 critical)`
  `run `npm audit fix` to fix them, or `npm audit` for details`
`root@vmi1023398:/home/remote/etica-gui# npm audit fix`
`npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@2.3.2 (node_modules/fsevents):`
`npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@2.3.2: wanted {"os":"darwin","arch":"any"} (current: {"os":"linux","arch":"x64"})`

`up to date in 2.378s`

`36 packages are looking for funding`
  `run `npm fund` for details`

`fixed 0 of 6 vulnerabilities in 558 scanned packages`
  `3 vulnerabilities required manual review and could not be updated`
  `1 package update for 3 vulnerabilities involved breaking changes`
  `(use `npm audit fix --force` to install breaking changes; or refer to `npm audit``

`$ npm audit fix`

`$ npm start`

_> eticawallet@1.2.0 start /home/remote/etica-gui_
_> electron ._

![ETICA wallet running](https://media.discordapp.net/attachments/1023717802374332527/1085304785579823295/image.png?width=1110&height=676)

Select "New wallet" option if you want create it and put name, password, and paths where you want to save data and wallet, e.g:

_ETILINUXTEST_
_/home/eticadata_
_/home/wallet_

![NEW WALLET](https://media.discordapp.net/attachments/1023717802374332527/1085321239544987888/image.png)

After that maybe you get error:

_Error iniciating geth: _

**How to fix:**

`$chmod +x /home/def/etica-gui/bin/linux/geth` `(replacing /home/def/etica-gui by your path to etica-gethInitProcess exited with code 0)`

`LOGS`
`gethInitProcess closed with code 0`
`startGeth called!`
`stopGeth called`

After that you can send, receive, stake, watch tx, all is working fine at least with Ubuntu 20.04 we tested.

![WALLET WORKING](https://media.discordapp.net/attachments/1023717802374332527/1085343497323810927/image.png?width=984&height=676)

![WALLET SENDING](https://media.discordapp.net/attachments/1023717802374332527/1085358807246446623/image.png?width=1042&height=676)