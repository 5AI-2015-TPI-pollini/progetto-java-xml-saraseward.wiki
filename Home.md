## WeatherForecast
### lingua: italiano

WeatherForecast è un'applicazione Java che mostra le previsioni del tempo (solo quelle attuali) di un qualsiasi luogo. 
Essa sfrutta il servizio di Geocoding di Google. E' sufficiente che l'utente inserisca un indirizzo, e con la tecnologia XPath leggere gli attributi let/long (latitudine e longitudine) del file XML restituito dall'API Google. 

OpenWeather, un servizio meteo, fornisce un'API che ritorna un file XML con le informazioni del meteo corrente nella località scelta. Anche queste vengono lette utilizzando XPath, e viene poi generata una stringa contenente la descrizione delle previsioni del tempo. La lingua utilizzata è l'inglese. Il progetto può funzionare anche in presenza di un proxy. Sono inoltre necessari due file, uno per l'eventuale configurazione del proxy contenente indirizzo IP, porta, nome utente, password, ed uno contenente l'APIKEY collegata al mio account OpenWeather, che permette di utilizzarne le API. Il primo, seppur caricato su Github, contiene solo le istruzioni su come riempirlo. Non ho ritenuto fondamentale mantenere privata l'apikey.

## Classi
Il progetto è diviso in due package, il primo si occupa esclusivamente della parte logica ed è composto da cinque classi: Connection, GMapsReader, WeatherReader, PrintMeteo ed il main. 
Il secondo si occupa della parte grafica, realizzata con JavaFX, e contiene il main ed un file css. 

Il secondo package nominato è il più semplice, poiché è supportato dal primo:
* Il main legge il campo dove l'utente inserisce l'indirizzo, e memorizza questo in una variabile. Viene anche letto il campo che utilizziamo per chiedere all'utente di dirci se c'è bisogno di connettersi ad un proxy. Per questo internamente usiamo un flag, che se settato a true indica che il proxy è presente, se settato a false il contrario. Questo viene  utilizzato nel costruttore di GMaps Reader e Weather Reader
Per quanto riguarda il primo package:
* Connection viene utilizzata per creare una connessione, e per configurare il proxy se necessario. Legge le impostazioni dal file proxyconfig.
* GMapsReader, il cui costruttore riceve l'indirizzo scritto dall'utente e il flag precedentemente nominato, si connette al rispettivo link dell'API Google, e legge latitudine e longitudine del documento XML restituito. 
Per fare questo utilizza la tecnologia XPath, grazie alla quale, dato il percorso in cui vogliamo cercare di un file xml, restituisce il contenuto dei tag desiderati.
* WeatherReader, data una località con una particolare latitudine e longitudine, utilizza il servizio di OpenWeather per leggere temperatura (in Kelvin poiché è così fornita dal servizio), umidità, cielo (nuvoloso, chiaro, piovoso...). 
* PrintForecast riceve i dati precedentemente elencati e, dopo aver convertitore la temperatura in gradi Celsius, ritorna una stringa. Questa è la stringa "finale", quella che verrà mostrata all'utente, e contiene i dati delle previsioni del tempo comprensibilmente formattati.


## Interfaccia utente
L'interfaccia grafica è stata creata utilizzando JavaFX da codice.
E' presente un file css per la formattazione di caratteri, e per inserire uno sfondo nella finestra.
L'interfaccia vera e propria consiste in due TextField, una per l'indirizzo e una necessaria per il flag dedicato al proxy.