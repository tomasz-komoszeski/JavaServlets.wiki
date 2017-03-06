W wyniku ewolucji technologii WWW wyodrębnione zostały dwa zasadnicze podejścia do konstrukcji
modułów logiki prezentacji:
1. Technologie serwletów - logika prezentacji ma postać aplikacji wykonywalnej, która odpowiada za
wygenerowanie kompletnego dokumentu dla użytkownika końcowego. Tego typu aplikacje są zwykle
nazywane serwletami (servlets), a najważniejszymi technologiami ich implementacji są: CGI i serwlety
Java.
2. Technologie szablonów - logika prezentacji ma postać szablonu dokumentu, w który wplecione są
fragmenty kodu wykonywalnego. Obsługa żądania użytkownika końcowego polega na wykonaniu
fragmentów kodu, a następnie osadzeniu ich wyników w szablonie. Najważniejszymi technologiami
implementacji szablonów są: JavaServer Pages, PHP, ASP.NET.

Serwlet - Jest to program napisany w języku Java należący do pakietu javax. Jego zadaniem jest przyjmowanie żądań od klientów (takich jak przeglądarki internetowe lub urządzenia mobilne) i odsyłanie im odpowiedzi. Bazuje on na protokole komunikacyjnym HTTP.  Serwlety pozwalają na zbudowanie aplikacji webowych, opartych na komponentach. 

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
- wysyła dane niejawne, potrafi wysłać ciasteczko z ustawioną wartością, 
