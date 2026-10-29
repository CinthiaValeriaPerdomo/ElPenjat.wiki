                                                              Frases i dificultat 

Objectiu
Classificar les frases d’un únic arxiu de text en tres nivells de dificultat, segons les lletres de l’abecedari que hi apareixen i la seva longitud.


Funció
Retorna una llista de 3 elements. Cada element és una llista de frases:

INDEX                      NIVELL                      CONTINGUT
0                          Fàcil                       Frases Fácils
1                          Normal                      Frases Normals
2                          Difícil                     Frases Difícils


Com funciona
· Es recorre cada frase de l’arxiu.
· Es neteja la frase: se’n treuen els espais i els accents, i s’eliminen les lletres repetides. Només queda el conjunt de lletres diferents.
· Es comparen amb una llista de l’abecedari per saber quines lletres hi són i quines no.
· Es compten les lletres que falten (lletres de l’abecedari que no apareixen).
· Es calcula la longitud de la frase.
· Es classifica la frase amb aquestes regles:


NIVELL                     LLETRAS QUE FALTEN                       LONGITUD
Difícil                    13 o més                                 Menor que 28
Fàcil                      9 o menys                                30 o més
Normal                     Tot el que no compleix l’anterior

Criteri escollit
La dificultat es basa en els dos factors combinats. Una frase curta que fa servir poques lletres diferents dona poques pistes, així que és difícil. Una frase llarga que fa servir moltes lletres diferents dona moltes pistes, així que és fàcil. Tot el que queda pel mig es considera normal.
