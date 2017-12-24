## Hot keys e comandi principali utilizzati.

* **T**: vista top
* **F**: vista front
* **W**: move
* **R**: scale
* _swift loop_ a cui ho assegnato la mia hot key **Shift+S**
* _turbosmooth_ modifier

## 1. Preparazione dell'area di lavoro.

Inseriamo le 2 immagini di riferimento all'interno dello spazio di lavoro.

Assicuriamoci di averle disposte in modo da poter avere il solido centrato all'origine.

L'oggetto che realizzeremo è il lavabo LUV di DURAVIT.

![](https://github.com/federicapiazzi/labmod17_ex3/blob/master/img/tutorial/Lavabo%20finito%20topologia.PNG?raw=true)

## 2. Cilindro di partenza.

Iniziamo creando un cilindro di 16 lati che andremo a posizionare al centro della scena (0;0;0) e di cui elimineremo tutte le facce eccetto quella interiore (non dimentichiamo di girare la normale con _flip normals_).

![](https://github.com/federicapiazzi/labmod17_ex3/blob/master/img/tutorial/1%20cilindro%2016%20centro.PNG?raw=true)

Ruotiamo il cilindro di 11,25 gradi con l'*angle snap*.

![](https://github.com/federicapiazzi/labmod17_ex3/blob/master/img/tutorial/2%20angle%20snap%2011,5.PNG?raw=true)

## 3. Inizio modellazione.

Scaliamo il cilindro in modo che sia della dimensione del buco al centro del lavabo, e lo posizioniamo al livello giusto con la visualizzazione frontale *F*.

![](https://github.com/federicapiazzi/labmod17_ex3/blob/master/img/tutorial/3%20posiziono%20livello%20tappo%20F.PNG?raw=true)

Iniziamo la modellazione della forma del lavabo selezionando tutti i lati del cilindro e usando il comando _uniform scale_ (*R*) mentre teniamo premuto *shift*.

Scaliamo dunque i lati esterni della figura con _scale_ e _move_, avendo cura di selezionare i vertici sempre simmetricamente.

![](https://github.com/federicapiazzi/labmod17_ex3/blob/master/img/tutorial/4%20scalo%20cilindro%20fuori.PNG?raw=true)
![](https://github.com/federicapiazzi/labmod17_ex3/blob/master/img/tutorial/5%20risultato%20scalo%20vertici.PNG?raw=true)

## 4. Modellazione parte interna.

Selezioniamo i lati esterni e con _move_ li portiamo a livello del bordo superiore (visualizazione *F*).

![](https://github.com/federicapiazzi/labmod17_ex3/blob/master/img/tutorial/6%20porto%20su.PNG?raw=true)

Modelliamo la parte interna aggiungendo _swift loops_ e usando i comandi _move_ e _scale_ usando come riferimento l'immagine (visualizzazione *F*), fino ad ottenere un risultato simile all'immagine sottostante.

Si consiglia di rendere il modello trasparente con *Alt* + *X*.

![](https://github.com/federicapiazzi/labmod17_ex3/blob/master/img/tutorial/7%20modello%20interno.PNG?raw=true)

## 5. Modellazione parte esterna.

Selezionando i lati esterni, usiamo il comando _move_ tenendo premuto *shift* per creare il bordo del lavabo.
Sempre con *shift* e _move_ portiamo giù i lati creando la parte esterna.

![](https://github.com/federicapiazzi/labmod17_ex3/blob/master/img/tutorial/8%20bordino%20e%20porto%20gi%C3%B9.PNG?raw=true)

Creiamo la base scalando la parte inferiore dell'esterno e poi estrudendola con _move_ + *shift*

![](https://github.com/federicapiazzi/labmod17_ex3/blob/master/img/tutorial/9%20scalo%20base.PNG?raw=true)
![](https://github.com/federicapiazzi/labmod17_ex3/blob/master/img/tutorial/10%20estrudo%20base.PNG?raw=true)

Per finire, modelliamo l'esterno con lo stesso metodo usato prima per l'interno.

![](https://github.com/federicapiazzi/labmod17_ex3/blob/master/img/tutorial/11%20seguo%20curva%20fuori.PNG?raw=true)

Chiudiamo la base con *cap* e poi con *cut* uniamo i vertici in questo modo, per ottenere una topologia corretta.

![](https://github.com/federicapiazzi/labmod17_ex3/blob/master/img/tutorial/Bottom.PNG?raw=true)

## 6. Tappo.

Per realizzare il tappo del lavabo, cancelliamo il cilindro di partenza, selezioniamo i 16 lati, usiamo _scale_ + *shift* e _move_ + *shift* per ottenere un risultato come quello mostrato nelle foto:

![](https://github.com/federicapiazzi/labmod17_ex3/blob/master/img/tutorial/14%20scale%20extrude%20scale%20ecc.PNG?raw=true)
![](https://github.com/federicapiazzi/labmod17_ex3/blob/master/img/tutorial/15%20extrude%20scale%20cap.PNG?raw=true)

Finiamo con _scale_ + *shift* creando una bombatura, visto che il tappo non è piatto, e per migliorare la topologia al centro ed ottenere dei _quads_, usiamo _cut_ per unire i vertici come mostrato qui sotto:

![](https://github.com/federicapiazzi/labmod17_ex3/blob/master/img/tutorial/19%20tappo.PNG?raw=true)

## 7. Tocchi finali.

Inseriamo dei support loops come mostrato nelle figure.

![](https://github.com/federicapiazzi/labmod17_ex3/blob/master/img/tutorial/16%20support%20loops.PNG?raw=true)
![](https://github.com/federicapiazzi/labmod17_ex3/blob/master/img/tutorial/17%20support%20loops.PNG?raw=true)

Per finire applichiamo il modificatore *turbosmooth* con 2 iterazioni e _isoline display_.

![](https://github.com/federicapiazzi/labmod17_ex3/blob/master/img/tutorial/20%20fine%20topologia%20giusta.PNG?raw=true)

