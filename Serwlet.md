# Serwlet
Jest to program napisany w języku Java należący do pakietu javax. Jego zadaniem jest przyjmowanie żądań od klientów (takich jak przeglądarki internetowe lub urządzenia mobilne) i odsyłanie im odpowiedzi. Bazuje on na protokole komunikacyjnym HTTP.  Serwlety pozwalają na zbudowanie aplikacji webowych, opartych na komponentach. 

Cechy serwletów:
- Dynamicznie rozszerzają funkcje serwera WWW.
- Służą do tworzenia dynamicznie generowanej treści.
- Mają dostęp do całego API Javy w tym JDBC
- Pośredniczą pomiędzy aplikacjami np. klientem HTTP i serwerem.

![Miejsce Serwletu w aplikacji webowej](https://www.tutorialspoint.com/servlets/images/servlet-arch.jpg)


Funkcje serwletów
- zaczytuje jawne dane przesyłane przez klienta , dotyczy to danych przesyłanych za pomocą formularzy HTML , apletów lub przez inny program klienta HTTP
- czyta niejawne dane HTTP przesyłane przez klienta (przeglądarki internetowe ) np. ciasteczka, systemy kompresji, które są znane przeglądarkom itp.
- przetwarza dane i generuje wyniki
- wysyła jawne dane np. pliki binarne, arkusze kalkulacyjne itp.
- wysyła dane niejawne, potrafi wysłać ciasteczko z ustawioną wartością, oraz zwrócić informacje jaki typ odpowiedzi jest wysyłany do klienta

# Fazy życia serwletu i Interfejs Servlet
Cykl życia serwletów jest związany z trzema metodami. Są to: init(), service() i destroy(). Metody
te są zaimplementowane niemal we wszystkich serwletach i wywoływane przez serwer w określonych sytuacjach. Każdy serwlet musi implementować interfejs o nazwie **Servlet**, którego zadaniem jest zarządzanie cyklem życia serwletu.


