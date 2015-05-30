####Inledning   
I dagsläget kan följande data hämtas: 
* Väderparametrar (temperatur, vindhastighet etc.)   
* Väderstationer   
* Vindhastighet (m/s) senaste timmen (medelvind)    
* Vindhastighet (m/s) senaste dygnet (medelvind)    
* Vindhastighet senaste (m/s) månaderna (medelvind)    
* Vindriktning (grader) senaste timmen   
* Vindriktning (grader) senaste dygnet   
* Vindriktning (grader) senaste månaderna    
* Momentantemperatur(grader Celsius) senaste timmen   
* Momentantemperatur(grader Celsius) senaste dygnet   
* Momentantemperatur(grader Celsius) senaste månaderna   
* Maxtemperatur (grader Celsius) senaste dygnet   
* Maxtemperatur (grader Celsius) senaste månaderna   
* Mintemperatur (grader Celsius) senaste dygnet   
* Mintemperatur (grader Celsius senaste månaderna    
* Medeltemperatur (grader Celsius) senaste dygnet   
* Medeltemperatur (grader Celsius) senaste månaderna   

Ett typiskt scenario för att hämta data är att först välja parameter, därefter station och sist vilken period datan ska avse. 

Data sparas i cacheminnet under en tidsperiod som bestämt av http-protokollets 'max-age'. Om max-age är null (ex. GetStations(), GetPArameters()) så cachas datan i 60 minuter. 
    
