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