## Buddy System
The buddy system is a setting that the user can take advantage of to manually add users to an "impersonated user" list.<br>
Enabling this setting will allow the extension to use the buddies list when scanning for potential impersonators.<br>
Disabling this setting will prevent adding buddies and will not use the buddies list in scanning for impersonators.

## Reputation Checker
The reputation checker (either under Steam Profiles or Steam Trades) is used to request reputation information about a Steam user. The reputation checker under Steam Profiles uses [SteamRep](http://steamrep.com/), while the Steam Trades reputation uses [Rep.TF](Rep.TF).<br>
Once a good response is received by the service used, it will be temporarily saved to prevent unnecessary requests, and for a faster response the next time you visit the page or user.<br>
The reputation checker for Steam Trades will display an overlay if the user is banned in any community. The overlay will also display which community the user is banned in. If the Trade Toolbar setting is enabled along with the Steam Trades reputation scanner, the results (banned or otherwise) will be displayed under the tab "Reputation".

The Steam Profile reputation scanner exclusively uses [SteamRep](http://steamrep.com/) to check a user's reputation. Along with displaying the results, the reputation checker panel will also provide direct links to allow the extension user to quickly search other communities for where their profile may appear. 

## Impersonator Checker
The Impersonator checker uses the [Backpack.tf](http://backpack.tf/) impersonated list to find potential impostors. Steam Account Protection will also use lists provided by other trading communities to check for users impersonating their trading bots. If a user is detected as a potential impostor, the extension user will be alerted via an in-page popup.

## API Warning
The API warning will display an API warning where applicable. Typically on a trade offer.
Stolen (or hijacked) API keys can result in a serious hole in your account's security.
This isn't typically something you'd want to be enabled if you actively have an API key on your account and you have under wraps.

## Trade Toolbar
The Trade Toolbar setting will enable or disable the injection of a toolbar used to consolidate information about the trade and the trade partner.
This setting works in conjunction with the Impersonator Checker, and Reputation Checker.
The toolbar will also clearly display warnings about the user in its own "Warnings" tab.