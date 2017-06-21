_Unless otherwise indicated, all commands executed from root of Ionic project._


`$ git clone https://github.com/votesmart/onpoint.git`

`$ cd onpoint/www/lib`

`$ rm -rf votesmartjs`

`$ git clone https://github.com/votesmart/votesmartjs.git`

`$ cd ../.. `

`$ git submodule init`

ignore warning about angular-soap

`$ git submodule update`

`$ cd onpoint/www/lib/votemsartjs`

`$ git checkout two`

`$ npm install `

`$ npm install -g ionic`

`$ npm install -g cordova `

`$ gulp`





**until this is added to master branch `package.json`, install [$cordovaLaunchNavigator](http://ngcordova.com/docs/plugins/launchNavigator/)**

`$ cordova plugin add uk.co.workingedge.phonegap.plugin.launchnavigator`

Git repo for this plugin: https://github.com/dpa99c/phonegap-launch-navigator







`$ ionic cordova add platform ios`

respond Y to everything

`$ ionic cordova platform add ios`

`$ ionic cordova platform add android`

`$ ionic cordova build ios`

`$ ionic cordova build android`



[See here for emulator configuration](https://github.com/mdublin/mdublin.github.io/wiki/ionic-emulators-config)


**For device ios build**

`$ cd platforms/ios`

`$ open -a Xcode onpoint.xcodeproj`

In General settings for onpoint project, you'll need to change both the bundle identifier and move up the deployment target to ios 10.3 as it currently defaults to ios 9. 

Make sure iPhone is connected then just run the build. 



