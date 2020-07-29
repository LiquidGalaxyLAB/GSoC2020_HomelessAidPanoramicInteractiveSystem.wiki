To send a placemark, I created a command to send the .kml file to the Liquid Galaxy:

`private static String buildPlacemark(POI poi, String placemarkIcon, String route){`

       return "echo '<?xml version=\"1.0\" encoding=\"UTF-8\"?>\n" +
               "<kml xmlns=\"http://www.opengis.net/kml/2.2\"> " +`
               "<Placemark>\n" +
               "  <Style id=\"homelessIcon\">\n" +
               "      <IconStyle>\n" +
               "        <Icon>\n" +`
               "          <href>" + placemarkIcon + "</href>\n" +
               "        </Icon>\n" +
               "      </IconStyle>\n" +
               "    </Style>\n" +
               "  <styleUrl>#homelessIcon</styleUrl>\n" +
               " <Point>\n" +
               " <coordinates>" + poi.getLongitude() + "," + poi.getLatitude() + "," + poi.getAltitude() + "</coordinates>\n" +
               " </Point>\n" +
               " </Placemark> </kml>' > /var/www/html/hapis/" + route + "/" + poi.getName() + ".kml";
    }


Then, we send another command that writes into the file /var/www/html/kmls.txt the route of the placemark .kml file.This way we can see it on the Liquid Galaxy:


` private static String setPlacemarkRoute(POI poi, String hostIp, String route){`

        return "echo 'http://" + hostIp + ":81/hapis/" + route + "/" + poi.getName() + ".kml' >> /var/www/html/kmls.txt";
    }

