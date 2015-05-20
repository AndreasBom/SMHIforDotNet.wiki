######Temperatur
Temperaturdata är indelat i fyra kategorier,     
* Momentantemperatur (1 mätvärde/tim)   
* Medeltemperatur (1 värde/dygn)   
* Maxtemperatur (1 värde/dygn)   
* Mintemperatur (1 värde/dygn)   

Data för momentantemperatur finns i tre perioder, temperatur den senaste timmen, temperatur det senaste dygnet samt temperatur de senaste månaderna. De övriga har data för perioderna senaste dygnet samt senaste månaderna. In-parametern som metoderna kräver är id-numret på väderstationen.   
   
Exemplen använder id-numret för Nidingen (71190).   
    
**Temperatur (momentan) senaste timmen**   
Skapa ett observationsobjekt och anropa metoden GetTempLatestHour(int Id):   
`var obsObj = new WeatherObservation();`   
`var tempLatestHour = obsObj.GetTempLatestHour(71190)`   
   
**Temperatur (momentan) senaste dygnet**   
Skapa ett observationsobjekt och anropa metoden GetTempLatestDay(int Id):   
`var obsObj = new WeatherObservation();`   
`var tempLatestDay = obsObj.GetTempLatestDay(71190)`    
    
**Temperatur (momentan) senaste månaderna**   
Skapa ett observationsobjekt och anropa metoden GetTempLatestMonths(int Id):   
`var obsObj = new WeatherObservation();`   
`var tempLatestMonths = obsObj.GetTempLatestMonths(71190)`    
   
   
**Temperatur (max) senaste dygnet**   
Skapa ett observationsobjekt och anropa metoden GetMaxTempLatestDay(int Id):   
`var obsObj = new WeatherObservation();`   
`var maxLatestDay = obsObj.GetMaxTempLatestDay(71190)`   
   
**Temperatur (max) senaste månaderna**   
Skapa ett observationsobjekt och anropa metoden GetMaxTempLatestMonths(int Id):   
`var obsObj = new WeatherObservation();`   
`var maxLatestMonths = obsObj.GetMaxTempLatestMonths(71190)`     
   
**Temperatur (min) senaste dygnet**   
Skapa ett observationsobjekt och anropa metoden GetMinTempLatestDay(int Id):   
`var obsObj = new WeatherObservation();`   
`var minLatestDay = obsObj.GetMinTempLatestDay(71190)`     
    
**Temperatur (min) senaste månaderna**   
Skapa ett observationsobjekt och anropa metoden GetMinTempLatestMonths(int Id):   
`var obsObj = new WeatherObservation();`   
`var minLatestMonths = obsObj.GetMinTempLatestMonths(71190)`       
   
**Temperatur (medel) senaste dygnet**   
Skapa ett observationsobjekt och anropa metoden GetMeanTempLatestDay(int Id):   
`var obsObj = new WeatherObservation();`   
`var meanLatestDay = obsObj.GetMeanTempLatestDay(71190)`    
   
**Temperatur (medel) senaste månaderna**   
Skapa ett observationsobjekt och anropa metoden GetMeanTempLatestMonths(int Id):   
`var obsObj = new WeatherObservation();`   
`var meanLatestMonths = obsObj.GetMeanTempLatestMonths(71190)`    
   
   
Metoderna returnerar `IEnumerable<ObservationModel>` där ObservationModel har egenskaperna:   
(DateTime?) To   
(DateTime?) From   
(string) Ref   
(DateTime?) Date    
(float) Value   
(string) Quality   
(DateTime?) Updated   
(int) ParameterKey   
(string) ParameterName   
(string) ParameterSummary   
(string) ParameterUnit    
