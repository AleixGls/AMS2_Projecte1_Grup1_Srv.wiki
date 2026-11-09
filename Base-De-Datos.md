# Base de dades

El servidor guarda totes les dades en una base de dades **SQLite**, al fitxer `src/main/resources/cataleg.db`.

Substitueix l'antic `ESDEVENIMENTS.XML` (catàleg) i els fitxers `<id_esdeveniment>.json` (compres).

SQLite només té tres tipus de dades: `TEXT`, `INTEGER` i `REAL`. No té longituds màximes com `VARCHAR(n)`: les longituds i els valors permesos es controlen amb restriccions `CHECK`. Per exemple, tots els identificadors han de tenir **exactament 6 caràcters**.

## Diagrama

![Diagrama de la base de dades](https://raw.githubusercontent.com/AleixGls/AMS2_Projecte1_Grup1_Srv/main/docs/bbdd.png)

## Taules

### RECINTE

Els teatres o espais on es fan els esdeveniments.

| Camp | Tipus | Restriccions | Descripció |
|---|---|---|---|
| ID_Recinte | TEXT | Clau primària, 6 caràcters | Identificador del recinte (ex: `R00001`) |
| Nom | TEXT | Obligatori | Nom del recinte |

### ZONA

Les parts d'un recinte (platea, amfiteatre, pista...).

| Camp | Tipus | Restriccions | Descripció |
|---|---|---|---|
| ID_Zona | TEXT | Clau primària, 6 caràcters | Identificador de la zona |
| Nom | TEXT | Obligatori | Nom de la zona |
| Tipus | TEXT | `numerada` o `general` | Si té seients assignats o no |
| Aforament | INTEGER | Major que 0 | Capacitat màxima de la zona |
| ID_Recinte | TEXT | Clau forana → RECINTE | Recinte al qual pertany |

### SEIENT

Els seients de les zones numerades.

| Camp | Tipus | Restriccions | Descripció |
|---|---|---|---|
| ID_Seient | TEXT | Clau primària, 6 caràcters | Identificador del seient |
| Fila | INTEGER | Major que 0 | Fila |
| Columna | INTEGER | Major que 0 | Columna |
| ID_Zona | TEXT | Clau forana → ZONA | Zona on és el seient |
| Estat | TEXT | `disponible` o `bloquejat` (per defecte `disponible`) | Si es pot vendre |

No hi pot haver dos seients amb la mateixa fila i columna dins d'una zona.

### ESDEVENIMENT

Els espectacles que es poden comprar.

| Camp | Tipus | Restriccions | Descripció |
|---|---|---|---|
| ID_Esdeveniment | TEXT | Clau primària, 6 caràcters | Identificador de l'esdeveniment |
| Nom | TEXT | Obligatori | Nom de l'espectacle |
| Data_Hora | TEXT | Obligatori, format `AAAA-MM-DDTHH:MM` | Data i hora |
| Categoria | TEXT | Obligatori | Ex: Teatre, Concert |
| Descripcio | TEXT | Opcional | Descripció de l'espectacle |
| Imatge | TEXT | Opcional | Nom del fitxer de la imatge |
| ID_Recinte | TEXT | Clau forana → RECINTE | Recinte on es fa |

### TIPUS_ENTRADA

Els tipus d'entrada de cada esdeveniment, amb el seu preu i quota.

| Camp | Tipus | Restriccions | Descripció |
|---|---|---|---|
| ID_Tipus_Entrada | TEXT | Clau primària, 6 caràcters | Identificador del tipus |
| Nom | TEXT | Obligatori | Ex: Premium, Economica |
| Preu | REAL | Major o igual que 0 | Preu de l'entrada |
| Quota | INTEGER | Major o igual que 0 | Màxim d'entrades que es poden vendre |
| ID_Zona | TEXT | Clau forana → ZONA | Zona de l'entrada |
| ID_Esdeveniment | TEXT | Clau forana → ESDEVENIMENT | Esdeveniment al qual pertany |

### VENDA

Cada compra que fa un usuari.

| Camp | Tipus | Restriccions | Descripció |
|---|---|---|---|
| ID_Venda | TEXT | Clau primària, 6 caràcters | Identificador de la compra |
| Nom_Comprador | TEXT | Obligatori | Nom del comprador |
| Email_Comprador | TEXT | Obligatori | Correu del comprador |
| Data_Reserva | TEXT | Obligatori | Data de la compra |
| Estat | TEXT | `pendent`, `confirmada` o `cancelada` (per defecte `pendent`) | Estat de la venda |

### ENTRADA

Cada entrada venuda dins d'una compra.

| Camp | Tipus | Restriccions | Descripció |
|---|---|---|---|
| ID_Entrada | TEXT | Clau primària, 6 caràcters | **Localitzador** de l'entrada (ex: `ABC123`) |
| ID_Venda | TEXT | Clau forana → VENDA, obligatori | Compra a la qual pertany |
| ID_Seient | TEXT | Clau forana → SEIENT, opcional | Seient (buit si és una entrada general) |
| ID_Tipus_Entrada | TEXT | Clau forana → TIPUS_ENTRADA, obligatori | Tipus d'entrada |
| Preu_Pagament | REAL | Major o igual que 0 | Preu pagat en el moment de la compra |
| Estat | TEXT | `venuda`, `validada` o `reemborsada` (per defecte `venuda`) | Estat de l'entrada |

## Relacions

| Relació | Tipus |
|---|---|
| Recinte → Zona | 1:N |
| Recinte → Esdeveniment | 1:N |
| Zona → Seient | 1:N |
| Zona → Tipus_Entrada | 1:N |
| Esdeveniment → Tipus_Entrada | 1:N |
| Venda → Entrada | 1:N |
| Tipus_Entrada → Entrada | 1:N |
| Seient → Entrada | 1:N |

## Regles

Aquestes regles es controlen dins de la base de dades amb restriccions `CHECK` i **triggers**, que s'executen automàticament abans d'inserir o modificar dades i cancel·len l'operació si no es compleixen.

### Regles generals

- L'aforament d'una zona ha de ser major que 0.
- El preu d'un tipus d'entrada i la seva quota no poden ser negatius.
- La fila i la columna d'un seient han de ser majors que 0.
- No hi pot haver dos seients a la mateixa fila i columna d'una zona.
- Una zona només pot ser `numerada` o `general`.
- Un seient només pot estar `disponible` o `bloquejat`.

### Regles de vendes i entrades

- Una venda pot contenir una o diverses entrades.
- Una entrada ha de pertànyer a una venda i ha de tenir un tipus d'entrada.
- Una entrada pot tenir un seient o cap (entrada general).
- El preu de l'entrada es guarda tal com era en el moment de la compra.
- Una venda ha de tenir un comprador i un correu electrònic.
- Només es poden afegir entrades a una venda `pendent`.
- Una venda cancel·lada no es pot modificar, i una venda confirmada no pot tornar a `pendent`.
- Una entrada reemborsada no pot canviar d'estat, i una validada no pot tornar a `venuda`.

### Regles de disponibilitat i seients

- No es poden vendre més entrades d'un tipus que la seva quota.
- La suma de les quotes dels tipus d'entrada d'una zona no pot superar el seu aforament.
- La zona i l'esdeveniment d'un tipus d'entrada han de ser del mateix recinte.
- Una zona general no pot tenir seients assignats a les seves entrades.
- Una zona numerada ha de tenir un seient assignat a cada entrada confirmada.
- Un seient no es pot vendre dues vegades per al mateix esdeveniment, però sí per a esdeveniments diferents.
- Una entrada d'una venda cancel·lada no compta com a venuda.
- Un seient bloquejat no es pot vendre.