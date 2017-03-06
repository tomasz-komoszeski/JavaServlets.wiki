# Fazy życia serwletu
Cykl życia serwletów jest związany z trzema metodami. Są to: 
- init() - metoda, w której serwlet jest inicjializowany i tworzona jest instancja obiektu klasy HttpServlet lub innej implementującej interfejs Servlet 
- service() - metoda, w której obsługiwane są żądania serwletu. 
- destroy() -  metoda, w której serwlet staje się niedostępny dla kilenta Http oraz klasa serwletu jest przekazywana do garbage collectora

Metody te są zaimplementowane niemal we wszystkich serwletach i wywoływane przez serwer w określonych sytuacjach. Każdy serwlet musi implementować interfejs o nazwie **Servlet**, którego zadaniem jest zarządzanie cyklem życia serwletu.


