--DESCRIZIONE TEMPORANEA--
WeatherForecast è un'applicazione Java che mostra le previsioni del tempo (solo quelle attuali) di un qualsiasi luogo. Dal momento che sfrutta il servizio di Geocoding di Google, è sufficiente inserire l'indirizzo del luogo, e con la tecnologia XPath leggere gli attributi let/long (latitudine e longitudine) dell'indirizzo letto in input.
OpenWeather, un servizio meteo, fornisce un'API che ritorna un file XML con le informazioni del meteo corrente nella località scelta. Anche queste vengono lette utilizzando XPath, e viene poi generata una stringa contenente la descrizione delle previsioni del tempo.
Il progetto può funzionare anche in presenza di un proxy.
Sono inoltre necessari due file, uno per l'eventuale configurazione del proxy contenente indirizzo IP, porta, nome utente, password, ed uno contenente l'APIKEY collegata al mio account OpenWeather, che permette di utilizzarne le API. Questi non sono stati caricati su GitHub per ovvie motivazioni.

Il progetto è diviso in cinque classi: Connection, GMapsReader, WeatherReader, MeteoBello ed il main.
Connection viene utilizzata per creare una connessione.
GMapsReader, al cui costruttore viene passato l'indirizzo scritto dall'utente, si connette al rispettivo link dell'API Google, e legge latitudine e longitudine del documento XML restituito.
WeatherReader, data una località con una particolare latitudine e longitudine, utilizza il servizio di OpenWeather per leggere temperatura,

L'interfaccia grafica è in corso di sviluppo, ed è stata creata utilizzando JavaFX da codice.


WeatherForecast is a Java application to see the weather forecast in a particular place.