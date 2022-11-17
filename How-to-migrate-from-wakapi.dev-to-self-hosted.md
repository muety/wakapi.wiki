If you decide to top using the hosted Wakapi service at [wakapi.dev](https://wakapi.dev) and switch to a self-hosted instance instead, here is how to perform that migration. 

1. Set up your own Wakapi instance and create a user account, if not already done. Please follow [this guide](https://github.com/muety/wakapi#%EF%B8%8F-how-to-use). 
1. Get your API key from wakapi.dev <br>
  ![image](https://user-images.githubusercontent.com/8978843/202463241-d9271a5c-77a9-437a-9c47-d1c126f93b59.png)
1. On your own instance, go to _Settings_ -> _Integration_ <br>
  ![image](https://user-images.githubusercontent.com/8978843/202463669-b38f5571-f8e4-493d-86f1-1917ea07b32d.png)
1. Add `https://wakapi.dev/api/compat/wakatime/v1` as the server URL and paste your API key
1. Click _Connect_
1. Click _Import data_

The data import is in progress now. Depending on your amount of coding data stored on Wakapi, this might well take up to 30 minutes or so. You'll know the import is finished if you can see your _Today_ coding stats on the summary page.

**Don't forget** to click _Disconnect_ again in the settings after the import.

**Please note:** Only your actual coding data will be covered by the import. User settings, as well as aliases, language mappings, etc. won't be imported. You'll have to set them manually on your local instance. Shouldn't take long, though.

Have fun! :raised_hands:


