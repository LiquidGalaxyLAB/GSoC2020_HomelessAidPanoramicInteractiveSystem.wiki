The flyTo is a command used to move from a location to other in Google Earth. To use it, first we send the command to the Liquid Galaxy using the next code:

`   private static String buildCommand(POI poi) {`
      
        return "echo 'flytoview=<gx:duration>3</gx:duration><gx:flyToMode>smooth</gx:flyToMode><LookAt>" +
                "<longitude>" + poi.getLongitude() + "</longitude>" +
                "<latitude>" + poi.getLatitude() + "</latitude>" +
                "<altitude>" + poi.getAltitude() + "</altitude>" +
                "<range>" + poi.getRange() + "</range>" +
                "<gx:altitudeMode>" + poi.getAltitudeMode() + "</gx:altitudeMode>" +
                "</LookAt>' > /tmp/query.txt";
    }

We build the command, passing as parameter a POI. 
Than, we send the command to the Liquid Galaxy:

` private LGCommand sendPoiToLG(LGCommand.Listener listener) {`

        LGCommand lgCommand = new LGCommand(buildCommand(currentPOI), LGCommand.CRITICAL_MESSAGE, (String result) -> {
         
        if(listener != null)
          listener.onResponse(result);
        });
        LGConnectionManager.getInstance().addCommandToLG(lgCommand);
        return lgCommand;
    }