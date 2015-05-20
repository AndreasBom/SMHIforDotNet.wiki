######Hämta vindriktning   
Data för vindhastighet finns i tre olika perioder, vindhastighet den senaste timmen, vindhastighet det senaste dygnet samt vindhastighet senaste månaderna. In-parametern som metoden kräver är id-numret på väderstationen;
   

**Vindriktning senaste timmen**   
Skapa ett observationsobjekt och anropa metoden GetWindDirLatestHour(int Id):   
`var obsObj = new WeatherObservation();`   
`var windLatestHour = obsObj.GetWindLatestHour(71190)`   
   
**Vindriktning senaste dygnet**   
Skapa ett observationsobjekt och anropa metoden GetWindDirLatestDay(int Id):    
`var obsObj = new WeatherObervation();`   
`var windLatestDay = obsObj.GetWindLatestDay(71190);`   
   
**Vindriktning senaste månaderna**   
Skapa ett observationsobjekt och anropa metoden GetWindDirLatestMonths(int Id):    
`var obsObj = new WeatherObervation();`     
`var windLatestDay = obsObj.GetWindLatestMonths(71190);`   
   
   
I exemplen ovan hämtas data från Nidingen, som har id 71190.   
   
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