# Configuring VSCCI
To configre vscci, run the client command ".vscci config". This opens the vscci configuration window

## Twitch
To connect to twitch, just click the "Login / Connect" button and a browser will open for you to allows vscci to connect to your twitch account. If you want events from this account to happen in vscci then this account must be the "streaming" account. 

## Streamlabs
To connect to streamlabs just paste the "Socket API" token into the "Streamlabs Key" text box and then press "Login / Connect". This will connect vscci to your streamslabs account and allow for all events that come from streamlabs. The "Socket API" token can be found on this [page](https://streamlabs.com/dashboard#/settings/api-settings). Once there just click on "API Settings" and you should see two fields
1. Your API Access Token
2. Your Socket API Token

To the right of "Your Socket API Token" there is a button "copy" just press that button and you will have the correct token to paste into the "Streamlabs key" text box.

## Whitelisting Players
By default, all players can do anything they want client side but can not do anything server side. To allow a player to perform any server side action, just add them to the white list located at {YourVintageStroyInstallDir}/VintageStoryData/ModConfig/vscci.json. The file will autogenerate on the first launch and will look like this
```
{
  "Whitelist": [
  ]
}
```
To White list a player just add them to this file like this
```
{
  "Whitelist": [
    "blakdragan7"
  ]
}
```
An example of adding multiple users would be this
```
{
  "Whitelist": [
    "blakdragan7",
    "SomeOtherUser123"
  ]
}
```
After that you must restart the server for the changes to be picked up.
 