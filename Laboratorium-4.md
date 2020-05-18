# Laboratorium 4
## Pliki źródłowe

###  Folder "convert"
* _dh.json_ - plik do którego wprowadzamy tabelę notacji Denavita-Hartenberga
* _convert.py_ - plik wykonalny konwertujący wartości z tabeli DH na reprezentację potrzebną do URDF
* _urdf.yaml_ - plik zawierający przekonwertowane wartości parametrów z tabeli DH

### Folder "launch"
* -rviz.launch - uruchamia węzeł joint_state_publisher oraz robot_state_publisher, program rviz, oraz wyświetla utworzonego na wcześniejszych zajęciach robota. 

### Folder "models"
* _move.urdf_ - zawiera reprezentację robota o ruchomych połączeniach, utworząną na podstawie zadanych parametrów
* _limits.json_ - w pliku zapisane są w postaci liczbowej, ograniczenia ruchu połączeń

### Folder "rviz" - pliki konfiguracyjne rviza.

### Folder "scripts"
* _jint.py_ - [todo]
* _oint.py_ - [todo]

### Folder "srv"
* _JintServiceStruct.srv_ - [todo]
* _OintServiceStruct.srv_ - [todo]

## Uruchamianie pakietu