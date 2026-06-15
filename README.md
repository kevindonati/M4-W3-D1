ES 1
SELECT \* FROM clienti WHERE nome = 'Mario'

ES2
SELECT nome, cognome FROM clienti WHERE EXTRACT(YEAR FROM anno_di_nascita) = 1982

ES3
SELECT COUNT(\*) FROM fatture WHERE iva = 20

ES4
SELECT \* FROM prodotti WHERE (in_produzione = true OR in_commercio = true) AND EXTRACT(YEAR FROM data_attivazione) = 2017

ES5
SELECT \* FROM fatture JOIN clienti ON fatture.id_cliente = clienti.numero_cliente WHERE importo < 1000

ES6
SELECT \* FROM fatture JOIN fornitori ON fatture.numero_fornitore = fornitori.numero_fornitore

ES7
SELECT
EXTRACT(YEAR FROM data_fattura) AS anno,
COUNT(\*) AS num_fatture
FROM fatture
WHERE iva = 20
GROUP BY EXTRACT(YEAR FROM data_fattura)

ES8
SELECT
EXTRACT(YEAR FROM data_fattura) AS anno,
COUNT(\*) AS num_fatture,
SUM(importo) AS totale
FROM fatture
GROUP BY EXTRACT(YEAR FROM data_fattura)

ES9
SELECT
EXTRACT(YEAR FROM data_fattura) AS anno
FROM fatture
WHERE tipologia = 'Vendita'
GROUP BY EXTRACT(YEAR FROM data_fattura)
HAVING COUNT(\*) >= 2

ES10
SELECT
SUM(importo) AS totale_importi,
regione_residenza
FROM fatture
JOIN clienti ON fatture.id_cliente = clienti.numero_cliente
GROUP BY regione_residenza

ES11
SELECT
COUNT(\*) AS numero_clienti
FROM fatture
JOIN clienti ON fatture.id_cliente = clienti.numero_cliente
WHERE importo > 50 AND EXTRACT(YEAR FROM anno_di_nascita) = 1980
