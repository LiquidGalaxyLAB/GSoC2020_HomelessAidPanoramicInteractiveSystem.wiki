A point of interest, or POI, is a specific point location that someone may find useful or interesting. 

To create a POI we use the next method:


`    private POI createPOI(String latitude, String longitude, String altitude, String poiName){`

        POI poi = new POI()
                 .setName(poiName)
                .setLongitude(Double.parseDouble(longitude))
                .setLatitude(Double.parseDouble(latitude))
                .setAltitude(Double.parseDouble(altitude))
                .setHeading(0.0d)
                .setTilt(40.0d)
                .setRange(800.0d)
                .setAltitudeMode("relativeToSeaFloor");

        return poi;
    }


To create a POI, we use the next parameters:

* Longitude (East or West)—Angular distance in degrees relative to Prime Meridian. Values west of Meridian range from –180 to 0 degrees. Values east of Meridian range from 0 to 180 degrees. Default is 0.Coordinates in degrees, minutes, seconds, direction:–Degrees (–180 to 180)–Minutes (0 to 59)–Seconds (00.00 to 59.99)–Direction—East or West (E, W)Decimal format (converted from degrees, minutes, and seconds):–Longitude can range from –179.59.59.99 W to 179.59.59.99 E

* Latitude (North or South)—Angular distance in degrees relative to the Equator. Values south of the Equator range from –90 to 0 degrees. Values north of the Equator range from 0 to 90 degrees. Default is 0.Coordinates in degrees, minutes, seconds, direction:–Degrees (–90 to 90)–Minutes (0 to 59)–Seconds (00.00 to 59.99)–Direction—North or South (N, S)Decimal format (converted from degrees, minutes, and seconds):–Latitude can range from –89.59.59.99 S to 89.59.59.99 N

* Altitude—Height or distance of the access point from the earth’s surface in meters. If not provided, value defaults to 0. Values range from 0 to 99999.

* Tilt—Values range from 0 to 90 degrees (cannot be negative). A tilt value of 0 degrees indicates viewing from directly above the access point. A tilt value of 90 degrees indicates viewing along the horizon. Values range from 0 to 90. The default azimuth angle is 0.

* Range—Distance in meters from the point specified by longitude and latitude to the point where the access point is being viewed (the Look At position)(camera range above sea level). Values range from 0 to 999999.

* Heading—Compass direction in degrees. Default is 0 (North). Values range from 0 to ±180 degrees.

* Altitude Mode—Indicates how the specified for the Look At point is interpreted.–Clamped to ground—Ignores the specification and places the Look At position on the ground. This is the default.–Relative to ground—Interprets the as a value in meters above the ground.–Absolute—Interprets the as a value in meters above sea level.

* Extend to ground—Indicates whether or not the access point is attached to a mast.


