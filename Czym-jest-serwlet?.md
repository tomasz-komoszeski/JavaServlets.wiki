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


Serwlety Java to technologia implementacyjna wchodząca w skład obszernej dystrybucji Java Platform,
Enterprise Edition (Java EE, dawniej J2EE). Serwlet Java jest programem Java umiejscowionym po stronie
serwera HTTP, służącym do automatycznego generowania dokumentów (np. HTML) stanowiących
odpowiedzi na żądania HTTP. Serwlety Java wymagają dedykowanego środowiska uruchomieniowego
nazywanego serwerem aplikacji Java EE, który odpowiada m.in. za zarządzanie pamięcią operacyjną,
kontrolę dostępu, komunikację z bazami danych, itp. Przykładami serwerów Java EE są: 
- BEA Weblogic (www.beasys.com), 
- Borland Visibroker (www.borland.com), 
- Caucho Resin (www.caucho.com), 
- JBOSS (www.jboss.org), 
- IBM WebSphere (www.ibm.com), 
- Tomcat (www.tomcat.apache.org), 
- Oracle Application Server (www.oracle.com), 
- Orion (www.orionserver.com), 
- Sun Java Web Server (www.sun.com), 
- W3 Jigsaw (www.w3.org) 