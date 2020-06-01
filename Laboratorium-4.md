# Laboratorium 4
## Pliki źródłowe

###  Folder "convert"
* _dh.json_ - plik do którego wprowadzamy tabelę notacji Denavita-Hartenberga.
* _convert.py_ - plik wykonalny konwertujący wartości z tabeli DH na reprezentację potrzebną do URDF.
* _urdf.yaml_ - plik zawierający przekonwertowane wartości parametrów z tabeli DH.

### Folder "launch"
* -rviz.launch - uruchamia węzeł joint_state_publisher oraz robot_state_publisher, program rviz, oraz wyświetla utworzonego na wcześniejszych zajęciach robota. 

### Folder "models"
* _move.urdf_ - zawiera reprezentację robota o ruchomych połączeniach, utworzoną na podstawie zadanych parametrów.
* _limits.json_ - w pliku zapisane są w postaci liczbowej, ograniczenia ruchu połączeń.

### Folder "rviz" - pliki konfiguracyjne rviza.

### Folder "scripts"
* _jint.py_ - program realizujący węzeł jint, który interpoluje zadaną trajektorię funkcją liniową lub kwadratową w zależności od wyboru. Sprawdza czy wpisywane parametry przemieszczenia są zgodne z ograniczeniami, a następnie realizuje interpolację i rysuje otrzymaną trajektorię. Publikuje wiadomości na tematach 'interpolation' oraz 'jint_path'.            
* _oint.py_ - program realizujący węzeł oint. Węzeł umożliwia interpolację zmiany położenia i orientacji funkcją liniową raz kwadratową. Sprawdza także, czy wprowadzone dane są poprawne (np. czy czas jest dodatni). Publikuje wiadomości na tematach `/oint_pose`(aktualny stan układu) oraz `/oint_path`(położenie układu wykorzystywane do rysowania trajektorii ruchu.  

### Folder "srv"
* _JintServiceStruct.srv_ - definiuje strukturę usługi wykorzystywanej do komunikacji z węzłem jint.
* _OintServiceStruct.srv_ - definiuje strukturę usługi wykorzystywanej do komunikacji z węzłem oint.

## Uruchamianie pakietu
1. Otwieramy 3 terminale.
2. W każdym przechodzimy do catkin_ws i wykonujemy polecenie `source ./devel/setup.bash`.
3. W pierwszym terminalu wykonujemy polecenie `roslaunch lab4 rviz.launch`.
4. W drugim terminalu wykonujemy po kolei polecenia: `catkin_make install` , `rosrun lab4 jint.py` lub `rosrun lab4 oint.py` 
5. W trzecim terminalu wywołujemy procedury poleceniami:
* _dla węzła jint:_ `rosservice call /jint_control_srv -- <joint1> <joint2> <joint3> <czas> <funkcja>` , gdzie w  miejscu funkcji wpisujemy linear lub quadratic;
* _dla węzła oint:_ `rosservice call /oint_control_srv -- <x> <y> <z> <qx> <qy> <qz> <qw> <czas> <funkcja>` , gdzie w  miejscu funkcji wpisujemy linear lub quadratic; 

## Struktura
![](https://github.com/pw-eiti-anro-20l/salej_piatek/blob/master/lab_4/pictures/6.png)
![](https://github.com/pw-eiti-anro-20l/salej_piatek/blob/master/lab_4/pictures/7.png)


## Testy - węzeł oint
1. Przykładowa zmiana położenia prezentowana w programie rviz:
![](https://github.com/pw-eiti-anro-20l/salej_piatek/blob/master/lab_4/pictures/2.png)

2. Zmiana położenia z [0 0 0] na [1 3 2] z użyciem interpolacji funkcją liniową:
![](https://github.com/pw-eiti-anro-20l/salej_piatek/blob/master/lab_4/pictures/4.png)

3. Zmiana orientacji z [0 0 0 0] na [1 2 3 1.5] z użyciem interpolacji funkcją liniową:
![](https://github.com/pw-eiti-anro-20l/salej_piatek/blob/master/lab_4/pictures/5.png)

4. Zmiana położenia z [0 0 0] na [1 3 2] z użyciem interpolacji funkcją kwadratową:
![](https://github.com/pw-eiti-anro-20l/salej_piatek/blob/master/lab_4/pictures/1.png)

5. Zmiana orientacji z [0 0 0 0] na [1 2 3 1.5] z użyciem interpolacji funkcją kwadratową:
![](https://github.com/pw-eiti-anro-20l/salej_piatek/blob/master/lab_4/pictures/3.png)

Wszystkie powyższe testy dały oczekiwany rezultat.

## Testy - węzeł jint
1. Przykładowa zmiana położenia prezentowana w programie rviz:
![](https://github.com/pw-eiti-anro-20l/salej_piatek/blob/master/lab_4/pictures/8.png)

2. Zmiana położenia stawów z [0 0 0] na [0.1 -0.2 -0.15] z użyciem interpolacji funkcją liniową:
![](https://github.com/pw-eiti-anro-20l/salej_piatek/blob/master/lab_4/pictures/10.png)

3. Zmiana położenia stawów z [0 0 0] na [0.1 -0.2 -0.15] z użyciem interpolacji funkcją kwadratową:
![](https://github.com/pw-eiti-anro-20l/salej_piatek/blob/master/lab_4/pictures/9.png)

Wszystkie powyższe testy dały oczekiwany rezultat.

## Testy - węzeł jint
* przy użyciu interpolacji funkcją liniową elemety robota natychmiast ruszają z maksymalną prędkością. Tak duże chwilowe przyśpieszenie może być niemożliwe do wykonania lub szkodliwe dla niektórych urządzeń.
* przy interpolacji funkcją kwadratową elementy robota ruszają i zwalniają z mniejszym przyśpieszeniem, jednak ich maksymalna prędkość jest wyższa. 
