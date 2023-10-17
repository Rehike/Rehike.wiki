If you are having trouble with things loading on Rehike, like shown in the below screenshot, then it's a known issue that can be easily fixed.

Currently, uBlock Origin and the built-in Brave Browser adblocker are known to cause problems with important scripts loading on Rehike. They corrupt object definitions in the source code of the page which are required in order to bootstrap the frontend JS, so YouTube's JS crashes during initialisation, and the site is practically unusable.

There's nothing we can do about these issues other than recommending that you turn off your adblocker for YouTube. Rehike has had a built-in adblocker since day one, so using another adblocker along with it is not necessary. Without a third-party adblocker enabled, Rehike will work just fine.

![image](https://github.com/Rehike/Rehike/assets/28045018/d9264ac8-e588-4c55-bc95-7201a47cb740)