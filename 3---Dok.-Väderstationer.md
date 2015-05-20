######Hämta Stationer
Skapa ett observationsobjekt och anropa metoden GetWeatherStations(int parameterKey);   
`var obsObj = new WeatherObservation();`    
`var stations = obsObj.GetWeatherStations(4)`   

I exemplet ovan har parameterKey angetts till 4, vilket innebär att stationer som registrerar _vindhastighet_ kommer att returneras.   
   
   
Metoden GetWeatherStations() returnerar `IEnumerable<WeatherStationModel>`, där WeatherStationModel innefattas av egenskaperna:   
* (int) ParameterKey   
* (DateTime?) DataUpdated   
* (string) DataSummary   
* (string) Name   
* (int) Id    
* (float) Height   
* (double) Latitude   
* (double) Longitude   
* (DateTime?) Updated   
* (string) Title   
* (string) Summary   
   
   

   

######Exempel där GetParameters() och GetWeartherStations() används tillsammans   

Skapa ett observationsobjekt och anropa GetParameters()   
`var obsObj = new WeatherObservation();`   
`var stations = obsObj.GetWeatherStations(4)`     

Skriv ut resultatet på skärmen och låt användaren välja en parameter      
`foreach (var parameter in parameters)`   
`{`   
`Console.WriteLine(para.Key + ": " + para.Title"`   
`}`   
   
`Console.WriteLine("Välj en parameter (Skriv in siffra)");`    
`int selectedParameter = Convert.ToInt32(Console.ReadLine());`   
    
`var stations = obsObj.GetWeatherStations(selectedParameter);`   
      
 
Vi kan kontrollera att GetWeatherStations() har använt korrekt parameterKey:   
`Console.WriteLine((from station in stations select station.ParameterKey).FirstOrDefault());`     
   
      