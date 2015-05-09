## Bakgrund/Syfte
En wrapper (ibland kallad library-wrapper, wrapper-library eller bibliotek) används för att möjliggöra programmering mellan inkompatibla gränssnitt/dataformat, eller förenkla programmering genom att 'wrappern' utför flera subrutiner vid ett proceduranrop.
Syftet med detta projekt är att skapa en REST API Wrapper för .NET (skrivet i C#) av SMHI's väderdata. SMHI levererar väderdata genom teknologin REST. För att underlätta utveckling av väderapplikationer, ska wrappern tillgodose att metoder och procedurer som returnerar användbar data. Det innebär att programmeraren inte behöver skriva all kod som krävs för att ta emot data via REST, utan istället kan det räcka med att ett objekt skapas och därefter anropa en metod.


## Användargrupper
Målgruppen för produkten är programmerare som vill använda SMHI's öppna väderdata. Den kommer att kunna möjliggöra att programmerare med mindre erfarenhet kan hämta väderdata, utan att de behöver förstå tekniken bakom. Erfarna programmerare kan använda produkten för att effektivisera sitt arbete. 


## Marknad
Produkten kommer att släppas som Open Source på Github. 


## Beskriv konkurrerande och liknande system. 
Så vitt jag vet, finns det ingen wrapper till .NET. Jag har letat på google, GitHub och Bitbucket. Det finns en blogg där en programmerare påstår sig ha skrivit ett bibliotek, men det finns ingen länk till själva bibliotet, och han själv skriver att dokumentation saknas. På Github och Bitbucket finns det några enstaka program som använder SMHI's API tillsammans med C#, och som samtidigt är sökbara på "SMHI". De använder APIet i klasser som tillhör projektet, och är inte utformade som ett bibliotek. SMHI's själva säger att de inte känner till något parsers (tolkare) (inte riktigt samma sak) för deras API.   


## Baskrav/Egenskaper/Features/Unique Selling Points 
Ett urval av prognoser, samt observationer från SMHI's öppna data ska ska kunna tillhandahållas genom metodanrop. Genom abstraktion döljs subrutiner som är nödvändiga och användaren kommer inte att behöva ha kunskap om den bakomliggande tekniken som används för leverans av datan. Fördelarna är att användaren behöver producera mindre mängd kod, samt att det kommer att vara mindre komplext att få väderdata.
Wrappern kommer att demonstreras med en enklare webbplats.   



## Teknik 
Programmeringsspråket som kommer att användas är C#. Eftersom jag inte kommer att programmera mot ett specifikt gränssnitt tror jag att TDD (Test Driven Development) kan vara en bra arbetsmetod. Jag kommer i så stor utsträckning som möjligt följa Microsofts konventioner för utveckling av klassbibliotek ([Design Guidelines for Developing Class Libraries] (https://msdn.microsoft.com/en-us/library/vstudio/ms229042(v=vs.100).aspx)) SMHI's API bygger på tekniken REST, med formaten xml, Atom, json och csv. Jag kommer att använda formatet json. 
Demonstrationssidan kommer att programmeras i Asp.net webforms. 



Andreas Bom, ab22cw
WP-14
