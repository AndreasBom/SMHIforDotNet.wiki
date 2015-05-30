######Hämta prognos   
Prognoser för utvalt område hämtas timme för timme de två första dygnen, och därefter sex gånger per dygn i totalt tio dygn. Metoden tar två parametrar, latitud och longitud, och de kan antingen vara av typen double eller string. 

Instansiera ett WeatherForcast-objekt och anropa metoden GetForcast.   
`var forcastObject = new WeatherForcast();`   
`var forcast = forcastObject.GetForcast(56.663, 16.357);`   
   
Alternativt anropa den överlagrade metoden som har parametrar av typen string.   
`var forcastObject = new WeatherForcast();`   
`var forcast = forcastObject.GetForcast("56,663", "16,357");`   
   
 Resultatet som returneras är IEnumerable av typen ForcastModel.    
    
Exempel på hur tidpunkt och temperatur kan skrivas ut i ett console-program:    
`foreach (var item in forcast)`   
`{`   
`    Console.WriteLine(item.ValidTime + item.T);`    
`}`   
 
   
######ForcastModels egenskaper:   
(double) Longitude   
(double) Latitude   
(DateTime) ApprovedTime   
(DateTime) ReferenceTime   
   
//Time for forcast     
(DateTime) ValidTime    
   
//Pressure reduced to MSL, in unit hPh      
(float) MSL   
   
//Temperature, in degree Celsius     
(float) T   
   
//Visibility, in kilometers    
(float) VIS   
   
//Wind direction, in degrees    
(float) WD   
   
//Wind velocity, in meter per seconds   
(float) WS    
   
//Relative humidity, in procent    
(int) R   
    
//Probability thunderstorm, in procent    
(int) TSTM       
   
//Total cloud cover, in scale 0-8   
(int) TCC_MEAN   
   
//Low cloud cover, in scale 0-8    
(int) LCC_MEAN   
   
//Medium cloud cover, in scale 0-8   
(int) MCC_MEAN    
   
//High cloud cover, in scale 0-8   
(float) HCC_MEAN   
   
//Wind gust, in meter per second   
(float) GUST   
   
Min precipitation, in millimeter per hour   
(float) PMIN    
    
//Max precipitation, in millimeter per hour   
(float) PMAX    
   
//Frozen part of total precipitation, in procent   
(int) SPP   
   
// Category of precipitation,   
// 0 no,   
// 1 snow,    
// 2 snow and rain,      
// 3 rain,     
// 4 drizzle,    
// 5, freezing rain,     
// 6 freezing drizzle    
(int) PCAT    
    
/Mean precipitation, in millimeter per hour   
(float) PMEAN   
   
//Mean precipitation, in millimeter per hour    
(float) PMEDIAN   
   