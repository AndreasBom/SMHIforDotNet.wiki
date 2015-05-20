######Temperatur
Temperaturdata är indelat i fyra kategorier, momentantemperatur (1 mätvärde/tim), medeltemperatur (1 värde/dygn), maxtemperatur (1 värde/dygn) och mintemperatur (1 värde/dygn)   

Data för momentantemperatur finns i tre perioder, temperatur den senaste timmen, temperatur det senaste dygnet samt temperatur de senaste månaderna. De övriga har data för perioderna senaste dygnet samt senaste månaderna. In-parametern som metoderna kräver är id-numret på väderstationen.   
   
    
**Temperatur (momentan) senaste timmen**   
Skapa ett observationsobjekt och anropa metoden GetWindTempLatestHour(int Id):   
`var obsObj = new WeatherObservation();`   
`var windLatestHour = obsObj.GetTempLatestHour(71190)`   