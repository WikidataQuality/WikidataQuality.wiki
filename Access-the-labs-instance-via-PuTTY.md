_Make sure, you've uploaded your SSH key to Wikitech > Preferences > OpenStack > Add public SSH key._

###Configure PuTTY:  

In "Session" enter Host Name `bastion.wmflabs.org`

![](https://github.com/WikidataQuality/WikidataQuality/blob/master/media/images/putty_1.png)  

In "Connection > SSH > Auth" check "Allow agent forwarding" and choose your private key location

![](https://github.com/WikidataQuality/WikidataQuality/blob/master/media/images/putty_2.png)  

In "Connection > Data" you can enter your shell-name

![](https://github.com/WikidataQuality/WikidataQuality/blob/master/media/images/putty_3.png)  

In "Session" you can save the configuration

![](https://github.com/WikidataQuality/WikidataQuality/blob/master/media/images/putty_4.png)

###Connect to the instance
Open the connection with PuTTY (via the "Open"-Button).  
PuTTY should open a terminal and connect to the bastion server. To connect to our instance, type  

`ssh wikidata-quality-playground`