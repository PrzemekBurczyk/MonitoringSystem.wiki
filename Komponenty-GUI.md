# Obecne komponenty

Do tej pory zaimplementowane zostały następujące komponenty graficzne:
* RichConsole - obsługuje typy danych:
    ```
    DataType.TEXT,
    DataType.INTEGER
    ```
Służy do wyświetlenia logu tekstowego, który może mieć kilka źródeł. Każde źródło jest wtedy oznaczone innym kolorem tekstu w konsoli. Nowy wpis w logu jest oznaczony również punktem w czasie, z momentu gdy został pozyskany.

* Gauge - obsługuje typy danych:
    ```
    DataType.INTEGER
    ```
Służy do wyświetlenia wartości numerycznych za pomocą wskaźnika (podobnego do prędkościomierza).

* TimeChart - obsługuje typy danych:
    ```
    DataType.INTEGER
    ```
Wyświetla kilka serii danych przedstawionych jako punkty w czasie. Widok wykresu wyświetla 60 jednostek czasu jednocześnie. Zakres osi Y dostosowuje się do wartości minimalnej i maksymalnej obecnej w wyświetlanych danych.
![Time Chart](https://raw.githubusercontent.com/PrzemekBurczyk/MonitoringSystem/master/Resources/TimeChart.PNG)

# Grid widoków

Aplikacja pozwala na rozmieszczenie komponentów graficznych w zdefiniowanym w aplikacji gridzie. Poszczególne komórki pustego grid'a zawierają checkbox'y, które możemy zaznaczyć komponując przestrzeń na element graficzny. 
![Empty Grid](https://raw.githubusercontent.com/PrzemekBurczyk/MonitoringSystem/master/Resources/Grid.png)

Jeżeli wybrana przestrzeń jest prostokątem, możliwe będzie dodanie do niej komponentu graficznego.
![Filled Grid](https://raw.githubusercontent.com/PrzemekBurczyk/MonitoringSystem/master/Resources/Grid_filled.PNG)

Każda komórka Grid'a jest ograniczona elementami typu Splitter. Splitter ten może być wykorzystany do dynamicznej zmiany rozmiarów komórek gridu. Należy jednak zwrócić uwagę, że zmieniamy rozmiar całego wiersza/kolumny, a nie tylko pojedynczej kolumny.