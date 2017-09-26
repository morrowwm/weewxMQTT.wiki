The driver expects to get an MQTT message of the following format:

> TIME:0,AMBT: 7.23,BARP:1001.97,RHUM:70.92,HUMT: 4.44,IRRA:12,BATV:974,PHOV:673,SYST:33.20,WIND:  0.0,WDIR:  0.0

that is, repeated "keyword:value," sections. The keyword and value should be separated by a colon, the pairs by a comma.

Each keyword:value pair is translated into the weewx internal names for observed data, using mapping configuration in the weewx.conf file.

Here is an example wxMesh section from weewx.conf
> ##############################################################################
> [wxMesh]
>     driver = user.wxMesh
>     
>     # MQTT specifics
>     host = localhost           # MQTT broker hostname
>     client = clientname <-- change to suit your setup
>     username = username <-- change to suit your setup
>     password = password <-- change to suit your setup
>     topic = weather          # topic is all weather (indoor and outdoor, e.g.)

>     poll_interval = 1
>     
>     [[label_map]]
>     TIME = dateTime
>     HUMT = outTemp
>     RHUM = outHumidity
>     INTE = inTemp
>     INHU = inHumidity
>     BARP = barometer
>     IRRA = radiation
>     PHOV = supplyVoltage
>     BATV = consBatteryVoltage
>     AMBT = extraTemp1
>     SYST = extraTemp2
>     WDIR = windDir
>     WIND = windSpeed

> ##############################################################################

Not every publication has to have every possible key. I have an outdoor station which provides some data, and a separate indoor one which provides indoor temperature and humidity. The wxMesh driver subscription brings both in, pushes them in to baseline weewx, which magically combines them into loop packets.