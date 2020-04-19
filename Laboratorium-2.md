# **_LABORATORIUM 2_**

## Struktura pakietu:
* launch -
zawiera pliki static.launch oraz move.launch - wyświetlają model robota w środowisku RVIZ.
* models -
static.urdf i move.urdf - zawierają reprezentacje robotów utworzone na podstawie zadanych parametrów.
* convert - 
dh.json - plik do którego wprowadzamy tabelę DH.
urdf.yaml - plik zawierający przekonwertowane wartości parametrów z tabeli DH.
convert.py - plik wykonalny konwertujący wartości z tabeli DH na reprezentację potrzebną do URDF.

## Sposób uruchomienia:
* Konwerter tabeli DH
1. wpisujemy dane do pliku dh.json,
2. przechodzimy do folderu convert,
3. używamy komendy 'rosrun lab2 convert.py'
* Wyświetlenie modelu robota
1. używamy jednej z komend:
'roslaunch lab2 static.launch' (dla robota statycznego) / 'roslaunch lab2 move.launch' (dla robota mobilnego)