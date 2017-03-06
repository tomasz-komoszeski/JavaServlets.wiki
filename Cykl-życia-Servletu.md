Cykl życia serwletów jest związany z trzema metodami. Są to: 
- init() - metoda, w której serwlet jest inicjializowany i tworzona jest instancja obiektu klasy HttpServlet lub innej implementującej interfejs Servlet 
- service() - metoda, w której obsługiwane są żądania serwletu. 
- destroy() -  metoda, w której serwlet staje się niedostępny dla kilenta Http oraz klasa serwletu jest przekazywana do garbage collectora

Metody te są zaimplementowane niemal we wszystkich serwletach i wywoływane przez serwer w określonych sytuacjach. Każdy serwlet musi implementować interfejs o nazwie **Servlet**, którego zadaniem jest zarządzanie cyklem życia serwletu.

Klasa serwletu jest ładowana do pamięci tylko raz, przy starcie kontenera webowego lub przy pierwszym wczytaniu strony. Tworzona jest instancja klasy - wywoływana jest metoda init() inicjalizująca obiekt. Inicjalizacja obiektu dokonywana jest tylko raz - przed obsłużeniem pierwszego żądania. Po zainicjalizowaniu, instancja klasy serwletu rezyduje w pamięci, oczekując na przydział żądań. W chwili gdy serwer otrzymuje żądanie od klienta, tworzy obiekty (instancje klas Javy) reprezentujące żądanie klienta i odpowiedź serwera, następnie uruchamia nowy wątek, który wywołuje metodę service() przekazującą obiekty żądania i odpowiedzi do odpowiedniej metody zaimplementowanej przez programistę.
Po zakończeniu pracy serwletu wywoływana jest metoda destroy() zwalniająca zasoby alokowane przez uruchomiony serwlet.

W skrócie:

1. Klient HTTP przekazuje żądanie HTTP do serwera HTTP. Żądanie jest kierowane do serwera aplikacji
Java EE.

2. Serwer aplikacji analizuje adres URL żądania HTTP, pobiera z dysku klasę wskazanego serwletu i
tworzy jej obiekt (tzw. obiekt serwletu).

3. Serwer aplikacji wywołuje metodę init() obiektu serwletu.

4. Serwer aplikacji wywołuje metodę doGet() obiektu serwletu. Dokument będący wynikiem działania
metody doGet() jest przekazywany klientowi HTTP. Obsługa żądania została zakończona.

Po zakończeniu obsługi żądania HTTP obiekt serwletu pozostaje w pamięci operacyjnej. W związku z tym,
podczas obsługi kolejnych żądań nie jest konieczne pobieranie klasy serwletu z dysku ani tworzenie jej
nowego obiektu. Kolejne żądania nie powodują też wykonania metody init(), a jedynie doGet().
Obiekt serwletu zwykle pozostaje w pamięci operacyjnej aż do zatrzymania serwera aplikacji. W chwili
usuwania obiektu serwletu z pamięci operacyjnej wykonywana jest jego metoda destroy().
Metody init() i destroy() służą zwykle do realizacji zadań inicjacyjnych i końcowych, np.
nawiązanie/rozłączenie połączenia z bazą danych, odczyt plików konfiguracyjnych, otwarcie/zamknięcie
pliku dziennika.