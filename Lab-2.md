**_LABORATORIUM 2_**

Struktura pakietu:
1. launch
pliki static.launch oraz moving.launch - wyświetlają model robota w środowisku RVIZ
2. scripts
dhconverter.py - plik wykonalny konwertujący wartości z tabeli DH na reprezentację potrzebną do URDF.
3. urdf
static.urdf i moving.urdf - zawierają reprezentacje robotów utworzone na podstawie zadanych parametrów
4. yaml
dh.json - plik do którego wprowadzamy tabelę DH.
urdf.yaml - plik zawierający przekonwertowane wartości parametrów z tabeli DH.
