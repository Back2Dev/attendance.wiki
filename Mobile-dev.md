# Deploying to mobile

## iOS 

Tested working on Cordova 6.2.0, Xcode 12.4, Meteor 2.3.5 and iphone 8 simulator

1. in the project dir run `meteor add-platform ios`

2. in terminal run: 

* `sudo gem install cocoapods` (As of Cordova iOS 4.3.0 you may also need to sudo gem install cocoapods to resolve a dependency with PhoneGap Push Plugin.)

* `meteor add cordova:cordova-plugin-inappbrowser@5.0.0` Meteor installs 3.2.0 by default which is incompatible. See https://github.com/apache/cordova-plugin-inappbrowser/issues/709#issuecomment-636724016 and https://guide.meteor.com/cordova.html#what-environment This command will add a file `.meteor/cordova-plugins`

3. Add a new file `project root/mobile-config.js`:

```
App.configurePlugin('cordova-plugin-googleplus', {
  REVERSED_CLIENT_ID: 'REVERSED_CLIENT_ID_FOR_cordova-plugin-googleplus',
})
```

4. In `package.json` add a new script: `"debug-ios": "meteor run ios-device --mobile-server 192.168.1.4:3000 --settings dev.settings.json --exclude-archs web.browser,web.browser.legacy"`. Ensure the IP matches the local server.

5. Run it with `meteor npm run debug-ios` which will start building the project in `.meteor/local/cordova-build`. Once the local server is spun up, xcode will launch. 

6. In Xcode, do the following https://guide.meteor.com/cordova.html#running-on-ios

7. Enable debugging the client app using safari devtools https://guide.meteor.com/cordova.html#remote-debugging-ios 

After signing into the b2b-app, tapping the burger menu will not show admin menu. To get around it, open up safari on the server and in the menubar `develop > simulator > localhost (under b2b-app)` will bring up the devtools. Go to `storage` tab, `local storage` in the  left sidebar and update the `viewas` key with a value `ADM`. Click the reload button (3rd button in devtools)

### Troubleshooting

* If you get xcode build error `'Cordova/CDVUserAgentUtil.h' file not found`, make sure inappbrowser plugin is using v5.0.0. You can check which version is being used by going to `.meteor/local/cordova-build/plugins/cordova-plugin-inappbrowser/package.json`. You should be able to delete `.meteor/local/cordova-build` and re-run `meteor run ios` to get it to update. Otherwise try `meteor reset` which will remove the entire build.