# **_LABORATORIUM 2_**

## Struktura pakietu:
* launch -
zawiera pliki static.launch oraz moving.launch - wyświetlają model robota w środowisku RVIZ.
* scripts - 
dhconverter.py - plik wykonalny konwertujący wartości z tabeli DH na reprezentację potrzebną do URDF.
* urdf -
static.urdf i moving.urdf - zawierają reprezentacje robotów utworzone na podstawie zadanych parametrów.
* yaml - 
dh.json - plik do którego wprowadzamy tabelę DH.
urdf.yaml - plik zawierający przekonwertowane wartości parametrów z tabeli DH.

## Sposób uruchomienia:
* Konwerter tabeli DH
1. wpisujemy dane do pliku dh.json,
2. przechodzimy do folderu yaml,
3. używamy komendy 'roslaunch lab2 dhconverter.py'
* Wyświetlenie modelu robota
1. używamy jednej z komend:
'roslaunch anro2 static.launch' (dla robota statycznego) / 'roslaunch anro2 moving.launch' (dla robota mobilnego)
