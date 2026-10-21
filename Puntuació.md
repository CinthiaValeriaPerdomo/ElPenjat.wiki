La puntuació es calcula a la pàgina de joc (play.php), amb JavaScript, quan acaba la partida. Té en compte els tres factors de l'enunciat: la frase a endevinar, el nombre d'errors i el temps emprat.

## Algorisme

- **Si el jugador perd:** puntuació = 0.
- **Si el jugador guanya:**

  puntuació = (lletres de la frase × 10) − (errors × 15) − (segons)

  Si el resultat és negatiu, la puntuació és 0.

| Factor | Efecte |
|---|---|
| Lletres de la frase (només A-Z, sense espais ni signes) | +10 punts per lletra. Una frase més llarga dona més punts |
| Errors | −15 punts per error (màxim 6) |
| Temps | −1 punt per segon, des que es carrega la pàgina fins al final |

## Exemple

Frase amb 20 lletres, 2 errors i 40 segons:

(20 × 10) − (2 × 15) − 40 = 200 − 30 − 40 = **130 punts**

## Què es guarda

En acabar la partida, la puntuació s'envia a PHP, que la guarda a la sessió juntament amb la data. Si el jugador accepta registrar el rècord, es guarda al fitxer `records.txt` amb el nom, la puntuació i la data.