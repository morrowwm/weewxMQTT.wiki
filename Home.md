Welcome to the weewxMQTT wiki! 

Below is sample weewx.conf Configuration. Just add the settings for the wxMesh driver.
----
    [wxMesh]
        driver = user.wxMesh
    
        # MQTT specifics
        host = 192.168.0.10    # MQTT broker hostname
        client = weewx         # MQTT broker client id
        username = imweewx     # MQTT broker user name. Assumption is your broker requires authentication
        password = mypasswd    
        topic = weather        # topic is all weather (indoor and outdoor, e.g.)
    
        poll_interval = 20 
    
        [[label_map]]
            TIME = dateTime    # compulsory. Current driver replaces the provided value with server time
            HUMT = outTemp
            RHUM = outHumidity
            INTE = inTemp
            INHU = inHumidity
            BARP = barometer
            PHOV = supplyVoltage
            BATV = consBatteryVoltage
            AMBT = extraTemp1
            SYST = extraTemp2
            WDIR = windDir
            WIND = windSpeed
----
