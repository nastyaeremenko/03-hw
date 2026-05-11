# Домашнее задание к занятию "`SQL. Часть 2`" - `Еременко Анастасия`


---

### Задание 1

```sql
SELECT
    s.first_name,
    s.last_name,
    c.city,
    COUNT(cu.customer_id) AS customer_count
FROM store st
    JOIN staff s ON s.store_id = st.store_id
    JOIN address a ON a.address_id = st.address_id
    JOIN city c ON c.city_id = a.city_id
    JOIN customer cu ON cu.store_id = st.store_id
GROUP BY st.store_id, s.first_name, s.last_name, c.city
HAVING COUNT(cu.customer_id) > 300;
```
|first_name|last_name|city|customer_count|
|----------|---------|----|--------------|
|Mike|Hillyer|Lethbridge|326|


---

### Задание 2

```sql
SELECT COUNT(*) AS films_longer_than_avg
FROM film
WHERE length > (SELECT AVG(length) FROM film);
```
|films_longer_than_avg|
|---------------------|
|489|


---

### Задание 3

```sql
SELECT 
    EXTRACT(YEAR FROM payment_date) AS year,
    EXTRACT(MONTH FROM payment_date) AS month,
    SUM(amount) AS total_amount,
    COUNT(*) AS total_rentals
FROM payment
GROUP BY EXTRACT(YEAR FROM payment_date), EXTRACT(MONTH FROM payment_date)
ORDER BY total_amount DESC
LIMIT 1;
```
|year|month|total_amount|total_rentals|
|----|-----|------------|-------------|
|2005|7|28368.91|6709|


### Задание 4

```sql
SELECT 
    s.staff_id,
    s.first_name,
    s.last_name,
    COUNT(p.payment_id) AS sales_count,
    CASE 
        WHEN COUNT(p.payment_id) > 8000 THEN 'Да'
        ELSE 'Нет'
    END AS Премия
FROM staff s
LEFT JOIN payment p ON p.staff_id = s.staff_id
GROUP BY s.staff_id, s.first_name, s.last_name
ORDER BY sales_count DESC;
```
|staff_id|first_name|last_name|sales_count|Премия|
|--------|----------|---------|-----------|------|
|1|Mike|Hillyer|8054|Да|
|2|Jon|Stephens|7990|Нет|


### Задание 5

```sql
SELECT f.film_id, f.title
FROM film f
	LEFT JOIN inventory i ON i.film_id = f.film_id
	LEFT JOIN rental r ON r.inventory_id = i.inventory_id
GROUP BY f.film_id, f.title
HAVING COUNT(r.rental_id) = 0;
```
|film_id|title|
|-------|-----|
|14|ALICE FANTASIA|
|33|APOLLO TEEN|
|36|ARGONAUTS TOWN|
|38|ARK RIDGEMONT|
|41|ARSENIC INDEPENDENCE|
|87|BOONDOCK BALLROOM|
|108|BUTCH PANTHER|
|128|CATCH AMISTAD|
|144|CHINATOWN GLADIATOR|
|148|CHOCOLATE DUCK|
|171|COMMANDMENTS EXPRESS|
|192|CROSSING DIVORCE|
|195|CROWDS TELEMARK|
|198|CRYSTAL BREAKING|
|217|DAZED PUNK|
|221|DELIVERANCE MULHOLLAND|
|318|FIREHOUSE VIETNAM|
|325|FLOATS GARDEN|
|332|FRANKENSTEIN STRANGER|
|359|GLADIATOR WESTWARD|
|386|GUMP DATE|
|404|HATE HANDICAP|
|419|HOCUS FRIDA|
|495|KENTUCKIAN GIANT|
|497|KILL BROTHERHOOD|
|607|MUPPET MILE|
|642|ORDER BETRAYED|
|669|PEARL DESTINY|
|671|PERDITION FARGO|
|701|PSYCHO SHRUNK|
|712|RAIDERS ANTITRUST|
|713|RAINBOW SHOCK|
|742|ROOF CHAMPION|
|801|SISTER FREDDY|
|802|SKY MIRACLE|
|860|SUICIDES SILENCE|
|874|TADPOLE PARK|
|909|TREASURE COMMAND|
|943|VILLAIN DESPERATE|
|950|VOLUME HOUSE|
|954|WAKE JAWS|
|955|WALLS ARTIST|

