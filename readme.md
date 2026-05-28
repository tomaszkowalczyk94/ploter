links:
* https://www.repetier.com/
* https://github.com/marlinfirmware/marlin
* how to install and configure marlin: https://www.youtube.com/watch?v=38PkynA1uGI

## SCS8UU dimension
![alt text](image.png)

## connections


anet a8 board <--> real component

SY connector (stop Y axis) -> stop y axis button

Y motor  <-> right Y axis stepper 
E motor < -> left Y axis stepper 

## first test

move to middle:
> G0 X45 Y105

put your pen on the note
```gcode
G21 ; Ustawienie jednostek na milimetry
G90 ; Używanie absolutnych wspolrzednych maszyny (0-90 X, 0-150 Y)
G1 F1500 ; Ustawienie predkosci rysowania

; --- RYSOWANIE GWIAZDY ---
; Pióro jest juz w punkcie startowym (Górny wierzcholek: X45 Y105)
G1 X62.6 Y50.7 ; Przejazd do prawego-dolnego wierzcholka
G1 X16.5 Y84.3 ; Przejazd do lewego-gornego wierzcholka
G1 X73.5 Y84.3 ; Przejazd do prawego-gornego wierzcholka
G1 X27.4 Y50.7 ; Przejazd do lewego-dolnego wierzcholka
G1 X45.0 Y105.0 ; Powrot na sam szczyt (zamkniecie gwiazdy)

; --- RYSOWANIE OBWODKI (PIECIOKATA) ---
; Kontynuujemy bez odrywania piora!
G1 X73.5 Y84.3 ; Przejazd po krawedzi do prawego-gornego
G1 X62.6 Y50.7 ; Przejazd po krawedzi do prawego-dolnego
G1 X27.4 Y50.7 ; Przejazd po krawedzi do lewego-dolnego
G1 X16.5 Y84.3 ; Przejazd po krawedzi do lewego-gornego
G1 X45.0 Y105.0 ; Powrot na szczyt (zamkniecie figury)
; --- KONIEC ---

```