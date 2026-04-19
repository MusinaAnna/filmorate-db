# Схема базы данных Filmorate

## ER-диаграмма
![ER-диаграмма](filmorate_er_diagram.png)

## Описание таблиц
- **mpa_rating** – справочник рейтингов MPA (G, PG, PG-13, R, NC-17).
- **genre** – справочник жанров фильмов.
- **film** – основная таблица фильмов.
- **film_genre** – связь фильмов с жанрами (многие ко многим).
- **users** – пользователи приложения.
- **friendship** – связь дружбы между пользователями (с атрибутом confirmed: false – неподтверждённая, true – подтверждённая).
- **film_like** – лайки фильмов от пользователей.

## Примеры запросов

```sql
-- Топ-10 популярных фильмов (по количеству лайков)
SELECT f.id, f.name, COUNT(fl.user_id) AS likes_count
FROM film f
LEFT JOIN film_like fl ON f.id = fl.film_id
GROUP BY f.id
ORDER BY likes_count DESC
LIMIT 10;

-- Список друзей пользователя (только подтверждённые) для user_id = 1
SELECT DISTINCT u.id, u.login, u.name
FROM (
    SELECT friend_id AS friend FROM friendship WHERE user_id = 1 AND confirmed = TRUE
    UNION
    SELECT user_id FROM friendship WHERE friend_id = 1 AND confirmed = TRUE
) AS friends
JOIN users u ON u.id = friends.friend;

-- Общие друзья двух пользователей (id = 1 и id = 2)
SELECT u.id, u.login, u.name
FROM (
    SELECT friend_id AS friend FROM friendship WHERE user_id = 1 AND confirmed = TRUE
    UNION
    SELECT user_id FROM friendship WHERE friend_id = 1 AND confirmed = TRUE
) f1
JOIN (
    SELECT friend_id AS friend FROM friendship WHERE user_id = 2 AND confirmed = TRUE
    UNION
    SELECT user_id FROM friendship WHERE friend_id = 2 AND confirmed = TRUE
) f2 ON f1.friend = f2.friend
JOIN users u ON u.id = f1.friend;

-- Неподтверждённые заявки в друзья (для пользователя c id = 1)
SELECT u.id, u.login, u.name
FROM friendship f
JOIN users u ON f.user_id = u.id
WHERE f.friend_id = 1 AND f.confirmed = FALSE;
