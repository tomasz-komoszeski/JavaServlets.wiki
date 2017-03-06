Cykl życia serwletów jest związany z trzema metodami. Są to: 
- init() - metoda, w której serwlet jest inicjializowany i tworzona jest instancja obiektu klasy HttpServlet lub innej implementującej interfejs Servlet 
- service() - metoda, w której obsługiwane są żądania serwletu. 
- destroy() -  metoda, w której serwlet staje się niedostępny dla kilenta Http oraz klasa serwletu jest przekazywana do garbage collectora

Metody te są zaimplementowane niemal we wszystkich serwletach i wywoływane przez serwer w określonych sytuacjach. Każdy serwlet musi implementować interfejs o nazwie **Servlet**, którego zadaniem jest zarządzanie cyklem życia serwletu.

Klasa serwletu jest ładowana do pamięci tylko raz, przy starcie kontenera webowego lub przy pierwszym wczytaniu strony. Tworzona jest instancja klasy - wywoływana jest metoda init() inicjalizująca obiekt. Inicjalizacja obiektu dokonywana jest tylko raz - przed obsłużeniem pierwszego żądania. Po zainicjalizowaniu, instancja klasy serwletu rezyduje w pamięci, oczekując na przydział żądań. W chwili gdy serwer otrzymuje żądanie od klienta, tworzy obiekty (instancje klas Javy) reprezentujące żądanie klienta i odpowiedź serwera, następnie uruchamia nowy wątek, który wywołuje metodę service() przekazującą obiekty żądania i odpowiedzi do odpowiedniej metody zaimplementowanej przez programistę.
    Po zakończeniu pracy serwletu wywoływana jest metoda destroy() zwalniająca zasoby alokowane przez uruchomiony serwlet.


