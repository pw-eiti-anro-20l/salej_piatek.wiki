# Laboratorium 3
## Pliki źródłowe

###  Folder "convert"
* _dh.json_ - plik do którego wprowadzamy tabelę notacji Denavita-Hartenberga
* _convert.py_ - plik wykonalny konwertujący wartości z tabeli DH na reprezentację potrzebną do URDF
* _urdf.yaml_ - plik zawierający przekonwertowane wartości parametrów z tabeli DH

### Folder "launch"
* _nonkdl.launch_ -  uruchamia robotic_state_publisher,joint_state_publisher oraz węzeł NONKDL, który oblicza kinematykę bez wykorzystania biblioteki KDL
* _kdl.launch_ - uruchamia robotic_state_publisher,joint_state_publisher oraz węzeł KDL, który oblicza kinematykę, wykorzystując bibliotekę KDL
* _comparison.launch_ -  uruchamia robotic_state_publisher,joint_state_publisher, węzeł NONKDL oraz węzeł KDL 

### Folder "models"
* _move.urdf_ - zawiera reprezentację robota o ruchomych połączeniach, utworząną na podstawie zadanych parametrów
* _limits.json_ - w pliku zapisane są w postaci liczbowej, ograniczenia ruchu połączeń

### Folder "scripts"
* _NONKDL_DKIN.py_ - program wczytuje pliki json, a następnie oblicza kinematykę prostą jeżeli wartości zadane mieszczą się w ograniczeniach; przeprowadza obliczenia, bez użycia biblioteki KDL, w sposób powolny, wymnażając macierze; publikuje wynik w postaci obiektu PoseStamped w temacie nkdl_pose oraz w postaci Marker w temacie nkdl_visual
* _KDL_DKIN.py_ - program wczytuje pliki json, a następnie oblicza kinematykę prostą jeżeli wartości zadane mieszczą się w ograniczeniach; przeprowadza obliczenia z wykorzystaniem biblioteki KDL; publikuje wynik w postaci obiektu PoseStamped w temacie nkdl_pose oraz w postaci Marker w temacie nkdl_visual

## Uruchamianie pakietu
1. source /opt/ros/melodic/setup.bash 
2. source devel/setup.bash
3. cd src/salej_piatek/lab_3/launch
4. roslaunch nonkdl.launch **lub** roslaunch kdl.launch **lub** roslaunch comparison.launch

## Uzyskane efekty
### Po uruchomieniu _comparison.launch_ otrzymaliśmy model zgodny z zadanymi parametrami
![](https://github.com/pw-eiti-anro-20l/salej_piatek/blob/master/lab_3/pictures/compare.png)

### Model poprawnie stosuje się również do ustawionych limitów ruchu połączeń
#### Wizualizacja ograniczenia dla _joint_1_
![](https://github.com/pw-eiti-anro-20l/salej_piatek/blob/master/lab_3/pictures/j1.png)

#### Wizualizacja ograniczenia dla _joint_2_
![](https://github.com/pw-eiti-anro-20l/salej_piatek/blob/master/lab_3/pictures/j2.png)

#### Wizualizacja ograniczenia dla _joint_3_
![](https://github.com/pw-eiti-anro-20l/salej_piatek/blob/master/lab_3/pictures/j3.png)

### Komunikacja w manipulatorze z wykorzystaniem węzłów **NONKDL**, * KDL oraz **robot_state_publisher**
#### Węzły oraz tematy:
![](https://github.com/pw-eiti-anro-20l/salej_piatek/blob/master/lab_3/pictures/rqtgraph.png)
#### Pełny graf:
![](https://github.com/pw-eiti-anro-20l/salej_piatek/blob/master/lab_3/pictures/rosgraph2.png)

### Wykres porównujący położenie końcówki robota w zależności od użytego programu
![](https://github.com/pw-eiti-anro-20l/salej_piatek/blob/master/lab_3/pictures/plot1.png)
Jak łatwo zauważyć, niezależnie od użytego programu, wyniki pokrywają się.