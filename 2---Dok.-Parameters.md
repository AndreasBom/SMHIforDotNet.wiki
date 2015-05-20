######Hämta parametrar
Skapa ett observationsobjekt och anropa metoden GetParameters():   
`var obsObj = new WeatherObservation;`      
`var parameters = obsObj.GetParameters();`   

Metoden GetParameters() returnerarar `IEnumerable<ParameterModel>`, där ParameterModel innehåller:
* (double) MinLatitude   
* (double) MinLongitude   
* (double) MaxLatitude   
* (double) MaxLongitude  
* (int) Key   
* (DateTime?) Updated   
* (string) Title    
* (string) Summary   

