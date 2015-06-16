# Projekt: aplikacja do wizualizacji danych otrzymywanych od urządzeń

Nasz projekt dotyczył utworzenia aplikacji, która obsługuje dane otrzymywane od urządzeń komunikujących się z serwerem aplikacji i przedstawianiu ich w postaci wykresów, diagramów lub innych komponentów graficznych.

## Składowe aplikacji
* klient w Javie i w C++, który łączy się z serwerem aplikacji i może wysyłać do niego dane potrzebne do wizualizacji. Komunikacja klient - serwer odbywa się z wykorzytaniem Json-ów, których format znajduje się na tej stronie: 
https://github.com/matips/toik-java-monitoring-library
* serwer aplikacji, który służy do komunikacji z urządzeniami wysyłającymi dane. Urządzenie łączy się z serwerem, wskazując na gotowość do wysyłania danych. Typy tych danych przesyła do serwera.
* interfejsu użytkownika - dzięki niemu użytkownik dostaje informację o podłączonych do serwera urządzeniach oraz sensorach, jakie odbierają dane u tych urządzeń i jakie dane mogą zostać nam udostępnione. Użytkownik może wybrać komponenty, jakie mają zostać wyświetlone, a następnie spośród podłączonych urządzeń wybrać taki sensor, który dostarczy nam danych o typie zgodnym z wybranym komponentem. Gdy urządzenie otrzyma informację o wyborze użytkownika, zaczyna emitować dane prosto do serwera, a te są prezentowane w komponentach
* graficzne komponenty - wyświetlane w głównym oknie interfejsu użytkownika, stanowią graficzną reprezentację otrzymanych od urządzeń danych

## Języki programowania i technologie
Serwer, interfejs użytkownika aplikacji serwerowej i komponenty graficzne - język C#
Aplikacje klienta łączące się z serwerem: języki Java i C++

Interfejs użytkownika oraz komponeny graficzne zostały wykonany w WPF (Windows Presentation Foundation).
Komunikacja klient - serwer z wykorzystaniem protokołu TCP


**IGuiComponent **- interfejs komponentu. 
* Pola:
    * String ComponentDisplayName - nazwa komponentu
    * bool State - czy komponent jest używany
* Metody:
    * void AddValue(DataValue dataValue) - dodawanie danych z sensorów do komponentu
    * IGuiComponent getNewInstance() - zwraca instancję komponentu


**ClientConnection **- klasa obsługująca odbiór żadania połączenia od klienta, zarządzaniem nim, odbiera i wysyła informacje do klienta.
* Pola:
   * TcpClient - klienta, który łączy się z serwerem poprzez TCP
   * ClientObject - obiekt klienta z danymi, jakie o sobie przesyła (nazwa, sensory
   * ClientDataReceivedDelegate onDataReceived - delegat umożliwiający podpięcie metody do uzyskiwania danych z sensorów klienta
   * ClientDisconnectedDelegate onDisconnect - rozłączanie się z klientem
   * byte[] receivedDataLeftovers - Data, which were loaded with previous read, but belonging to currently parsed packet.

* Metody:
   * public ClientObject retreiveClientObject() - uzyskiwanie danych klienta
   * public void HandleClientComm() - zarządzanie połączeniem
   * public string readMessage() - parsowanie wiadomości klienta
   * public void WriteMessage(String message) - odpowiedź do klienta
