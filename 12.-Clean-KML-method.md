In order to clean the Kmls from Liquid Galaxy, we send the next comman from Android Application:


`   public static void cleanKm(){`

     String sentence = "chmod 777 /var/www/html/kmls.txt; echo '' > /var/www/html/kmls.txt";
     LGConnectionManager.getInstance().addCommandToLG(new LGCommand(sentence, LGCommand.CRITICAL_MESSAGE, null));
   `}`


Into the first line we send the command, and the sencod line is an external method that we use to send commands to Liquid Galaxy. [Here](https://github.com/LiquidGalaxyLAB/GSoC2020_HomelessAidPanoramicInteractiveSystem/blob/master/app/src/main/java/mihaela/claudia/diosan/gsoc2020_homelessaidpanoramicinteractivesystem/liquidGalaxy/lg_connection/LGConnectionManager.java) you can find the complete LGConnectionManager class.


