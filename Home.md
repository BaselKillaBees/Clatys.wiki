**How to make an automatic water pump with an onion Arduino ? **


**Step 1** : Download Arduino IDE in http://www.arduino.cc/en/Main/Donate

**Step 2** : update the file _boards.txt_ in your Arduino IDE installation. Add the following link into the boards.txt file with any text editor : 
uno.upload.via_ssh=true

To help you, you can check information in https://wiki.onion.io/Tutorials/Arduino-Dock/Initial-Setup

**Step 3** : Clone git repository to use the library you need : https://github.com/OnionIoT/Onion-Arduino-Library
Then to install the library open the Arduino IDE and open the Sketch Menu and then Include Library -> Add .zip Library.
Thus you can include the Library by opening the Sketch menu -> Include Library -> Onion.

**Step 4** : Setting up using GUI
First, connect to the Omega's Access Point. Then you have to browse to http://omega-ABCD.local where ABCD are the same characters from the network name above. (Alternatively, you can browse to http://192.168.3.1).
Then follow the instruction in https://wiki.onion.io/get-started.

**Step 5** : flash the Arduino using the Omega + Mini Dock as a Programmer's step : https://wiki.onion.io/Tutorials/Arduino-Dock/Initial-Setup

**Step 6** : To use the device, go to http://omega-ABCD.local/ (where ABCD are the sae characters from the network name above) to access at the menu. You also can use the onion terminal now. 

![](https://lh3.googleusercontent.com/FomQfVpqAs15b9ha1mlfm0GHgy6f7d9A09qnWcWpzhEsgc7NzwGaRuAz9wVJIYPRivVNw5bD_AO8ETCN6Pnb6bKK-qaix9l2JsA-JhZGtlCVRjzgu5HunDiO-wdtFw_Uce9bkHI8sUoodq-gVikq3kxQUSNJ3VjbBGxMp1uKCjTBBEKCnj2R_vo65OYMdW3V-rQuuPyXaprhA7QM81h0jd4vGGUEj1rYfjr4YUwW0jsa1wirG7YNnGVdcg5U4ii-P75DWlhwM1Zxch3NCgqsrpcqgntiy6mb9No6Sjpxq-bnjrbFeWLXfr1zngOhjjcnqWbLvykcg93C0eclPAUMuTLaLPE3jGBpbK4mwUCAlS1k5TkdWpvZw3vqD4NzEwLMGM2ptNqkrjNOT8qQNF_zapajWOs9ZqQIjoS-8Qx47gbz2H59pry3vkSkIc9dqWMLJSYjDkyDJa2WmT7aKqtBTqbTurXZJnpCL_YwZ1fJNz1pJncE2RKU9jtlb1K31528MdalTqBwwNIRT3JpX6KwmZ3HsmpakrEOW367hkPnolnq=w1093-h615-no)

Next we've tried to plug the pump to the device and to make it work like explain with this scheme : 


![](https://lh3.googleusercontent.com/1_3gosgvRcyhfnsRPjbLoiYk-kiHKZ0YHPFt0urA695AKbxRE7jQL6ifKDTbOypBF2V3ae043YQsRY3Lf5MwEMfSGisEau-m04FrTx1_Gi0JnDPsQz4Kcjsemo659YVXKnOJYUlUA-4M-Ltvi-pz6aVc9G226AjsAng1Ft-h48ONov0KnsnSW04M7fDDq7U1OGMTW2QaL191CHim6pH-ue1zNuigzEqhCXACfvxiw32ALCPsQlUAU1FrPAddqSw_wCrN41W3MmZGaVwvwbkz5JJqjStmCJstTf3VOu9CUBT9Mc1dWsdIMCXiJJ2-73vHsMlkS3p__OnPprJz2v12BMqc9dlmufPrOZfdNlFaJdlc_3yIhw2pbRytvYivgemlgbOOJ-a3yRW2fV87E_xj40PkdvK6-hW7yH61Z1gYj48KSSk5CdkjxrgomkUd-LqHLzU0EhpZopz_5NNDR_ghbySI_y5qxvnsUhtipINu2mzGQB8woGcYMVv12PddJZ4fWx_8HmMpRBDMOZPibM-r93IS2XFEktW06hd4mE_Hg2C8=w501-h889-no)
