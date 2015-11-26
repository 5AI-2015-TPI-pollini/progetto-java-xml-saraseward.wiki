# WeatherForecast

## -DESCRIZIONE TEMPORANEA-- 
### lingua: italiano

WeatherForecast è un'applicazione Java che mostra le previsioni del tempo (solo quelle attuali) di un qualsiasi luogo. 
Essa sfrutta il servizio di Geocoding di Google. E' sufficiente che l'utente inserisca un indirizzo, e con la tecnologia XPath leggere gli attributi let/long (latitudine e longitudine) del file XML restituito dall'API Google. 

OpenWeather, un servizio meteo, fornisce un'API che ritorna un file XML con le informazioni del meteo corrente nella località scelta. Anche queste vengono lette utilizzando XPath, e viene poi generata una stringa contenente la descrizione delle previsioni del tempo. La lingua utilizzata è l'inglese. Il progetto può funzionare anche in presenza di un proxy. Sono inoltre necessari due file, uno per l'eventuale configurazione del proxy contenente indirizzo IP, porta, nome utente, password, ed uno contenente l'APIKEY collegata al mio account OpenWeather, che permette di utilizzarne le API. Questi non sono stati caricati su GitHub per ovvie motivazioni.

## Classi
Il progetto è diviso in cinque classi: Connection, GMapsReader, WeatherReader, PrintMeteo ed il main. 
* Connection viene utilizzata per creare una connessione, e per configurare il proxy se necessario. 
* GMapsReader, il cui costruttore riceve l'indirizzo scritto dall'utente, si connette al rispettivo link dell'API Google, e legge latitudine e longitudine del documento XML restituito. 
* WeatherReader, data una località con una particolare latitudine e longitudine, utilizza il servizio di OpenWeather per leggere temperatura (in Kelvin poiché è così fornita dal servizio), umidità, vento (calmo, ..), cielo (nuvoloso, chiaro, piovoso...). 
* PrintMeteo riceve i dati precedentemente elencati e, dopo aver convertitore la temperatura in gradi Celsius, ritorna una stringa. Questa è la stringa "finale", quella che verrà mostrata all'utente, e contiene i dati delle previsioni del tempo comprensibilmente formattati.

## Interfaccia utente
L'interfaccia grafica è in corso di sviluppo. Quella attuale è stata creata utilizzando JavaFX da codice.