A balloon is just a placemark with a description.The data shown in the balloon is an HTML code where we can add the description we need.In this case I created a placemark with a description, using the kml element _[CDATA[_ to write the html code.Next, is the code used to create the balloon:

`private static String buildDescriptionBallon(POI poi, String description, String image, String route ){`

       return  "echo '<?xml version=\"1.0\" encoding=\"UTF-8\"?>\n" +
               "<kml xmlns=\"http://www.opengis.net/kml/2.2\"\n" +
               "  xmlns:gx=\"http://www.google.com/kml/ext/2.2\">\n" +
               "  \n" +
               "    <Placemark>\n" +
               "      <name>" + poi.getName() + "</name>\n" +
               "<img src=" + image + " " +  "width = \"400px\" class=\"center\" > \n"+
               "      <description>\n" +
               "        <![CDATA[\n" +
               "<body style=\"width:500px; height:550px\"> " + description +
               "</body>" +
               "        ]]> \n" +
               "      </description>\n" +
               " <gx:displayMode>panel</gx:displayMode>" +
               "      <gx:balloonVisibility>1</gx:balloonVisibility>\n" +
               "      <Point>\n" +
               "        <coordinates>" + poi.getLongitude() + "," + poi.getLatitude( + "," + poi.getAltitude() + "</coordinates>\n" +
               "      </Point>\n" +
               "    </Placemark>\n" +
               "    \n" +
               "</kml>' > /var/www/html/hapis/" + route + "/" + poi.getName() + ".kml";
    }

In this case, so we can see the balloon only into the master, we use _localhost_, not the ip of the master:

` private static String setBalloonRoute(POI poi,String route){`

        return "echo 'http://localhost:81/hapis/" + route + "/" + poi.getName() + ".kml' >> /var/www/html/kmls.txt";
 `  }`