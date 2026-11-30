# Звіт з лабораторної роботи №5

## Загальна інформація

- **ПІБ студента:** Мазурок Денис
- **Група:** ІПЗ-31
- **Варіант (предметна область):** Система управління спортивним клубом (Sport Club)
- **Рівень виконання:** Другий рівень

## Тема
Оптимізація запитів, представлення, тригери, правила та резервне копіювання бази даних PostgreSQL.

## Мета роботи
Навчитися оптимізувати запити до бази даних за допомогою індексів, створювати представлення (VIEW), розробляти тригери для автоматизації та перевірки даних, реалізовувати журнал аудиту, обмежувати права користувачів, а також виконувати резервне копіювання та відновлення бази даних.

## 1. Опис предметної області

У лабораторній роботі використовується база даних `sport_club`, призначена для автоматизації роботи спортивного клубу.

База даних містить такі основні таблиці:

- `members` — інформація про клієнтів клубу;
- `trainers` — інформація про тренерів;
- `membership_plans` — тарифні плани абонементів;
- `memberships` — абонементи клієнтів;
- `training_sessions` — тренування;
- `bookings` — записи клієнтів на тренування;
- `audit_log` — журнал змін у базі даних.

## 2. Аналіз продуктивності SQL-запитів

Для аналізу продуктивності використовувався оператор `EXPLAIN ANALYZE`.

### Запит 1. Отримання записів на тренування

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT
    m.first_name,
    m.last_name,
    ts.session_name,
    b.booking_date,
    b.status
FROM bookings b
JOIN members m ON b.member_id = m.member_id
JOIN training_sessions ts ON b.session_id = ts.session_id
ORDER BY b.booking_date DESC;
```

Початковий час виконання: **0,307 мс**.

### Запит 2. Отримання активних абонементів

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT
    m.first_name,
    m.last_name,
    mp.plan_name,
    ms.start_date,
    ms.end_date
FROM memberships ms
JOIN members m ON ms.member_id = m.member_id
JOIN membership_plans mp ON ms.plan_id = mp.plan_id
WHERE ms.status = 'active'
ORDER BY ms.end_date;
```

Початковий час виконання: **0,139 мс**.

### Запит 3. Статистика тренерів

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT
    t.first_name,
    t.last_name,
    COUNT(ts.session_id) AS total_sessions
FROM trainers t
LEFT JOIN training_sessions ts
    ON t.trainer_id = ts.trainer_id
GROUP BY t.trainer_id, t.first_name, t.last_name
ORDER BY total_sessions DESC;
```

Початковий час виконання: **0,480 мс**.

За результатами аналізу PostgreSQL використовував послідовне сканування таблиць (`Seq Scan`), з'єднання таблиць (`Hash Join`) та сортування (`Sort`). Для невеликих таблиць послідовне сканування може бути ефективнішим за використання індексів.

## 3. Створення індексів

Для оптимізації поширених запитів створено три індекси:

```sql
CREATE INDEX idx_bookings_booking_date
ON bookings(booking_date DESC);

CREATE INDEX idx_memberships_status_end_date
ON memberships(status, end_date);

CREATE INDEX idx_training_sessions_trainer_id
ON training_sessions(trainer_id);

ANALYZE;
```

Команда `ANALYZE` оновлює статистику таблиць, яку PostgreSQL використовує для вибору плану виконання запитів.

## 4. Створення представлень VIEW

Було створено два представлення для спрощення доступу до часто використовуваних даних.

### 4.1. Представлення активних абонементів

```sql
CREATE OR REPLACE VIEW active_memberships AS
SELECT
    m.member_id,
    m.first_name,
    m.last_name,
    mp.plan_name,
    mp.price,
    ms.start_date,
    ms.end_date,
    ms.status
FROM memberships ms
JOIN members m ON ms.member_id = m.member_id
JOIN membership_plans mp ON ms.plan_id = mp.plan_id
WHERE ms.status = 'active';
```

Перевірка:

```sql
SELECT * FROM active_memberships;
```

Представлення відображає інформацію про клієнтів, їхні активні абонементи та відповідні тарифні плани.

### 4.2. Представлення статистики тренерів

```sql
CREATE OR REPLACE VIEW trainer_statistics AS
SELECT
    t.trainer_id,
    t.first_name,
    t.last_name,
    t.specialization,
    COUNT(ts.session_id) AS total_sessions,
    AVG(ts.duration_minutes) AS avg_duration,
    SUM(ts.capacity) AS total_capacity
FROM trainers t
LEFT JOIN training_sessions ts
    ON t.trainer_id = ts.trainer_id
GROUP BY
    t.trainer_id,
    t.first_name,
    t.last_name,
    t.specialization;
```

Перевірка:

```sql
SELECT *
FROM trainer_statistics
ORDER BY total_sessions DESC;
```

Представлення дозволяє отримувати статистику проведених тренувань для кожного тренера.

## 5. Створення системи аудиту

Для збереження інформації про зміни в базі даних створено таблицю `audit_log`.

```sql
CREATE TABLE IF NOT EXISTS audit_log (
    log_id SERIAL PRIMARY KEY,
    table_name VARCHAR(100),
    operation VARCHAR(10),
    record_id INTEGER,
    old_values JSONB,
    new_values JSONB,
    changed_by VARCHAR(100),
    changed_at TIMESTAMP DEFAULT NOW()
);
```

Створено функцію для автоматичного запису змін:

```sql
CREATE OR REPLACE FUNCTION audit_members_changes()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        INSERT INTO audit_log
            (table_name, operation, record_id, new_values, changed_by)
        VALUES
            (TG_TABLE_NAME, TG_OP, NEW.member_id,
             to_jsonb(NEW), current_user);
        RETURN NEW;

    ELSIF TG_OP = 'UPDATE' THEN
        INSERT INTO audit_log
            (table_name, operation, record_id,
             old_values, new_values, changed_by)
        VALUES
            (TG_TABLE_NAME, TG_OP, NEW.member_id,
             to_jsonb(OLD), to_jsonb(NEW), current_user);
        RETURN NEW;

    ELSIF TG_OP = 'DELETE' THEN
        INSERT INTO audit_log
            (table_name, operation, record_id, old_values, changed_by)
        VALUES
            (TG_TABLE_NAME, TG_OP, OLD.member_id,
             to_jsonb(OLD), current_user);
        RETURN OLD;
    END IF;

    RETURN NULL;
END;
$$;
```

Створення тригера:

```sql
DROP TRIGGER IF EXISTS trg_audit_members ON members;

CREATE TRIGGER trg_audit_members
AFTER INSERT OR UPDATE OR DELETE
ON members
FOR EACH ROW
EXECUTE FUNCTION audit_members_changes();
```

Для перевірки виконано оновлення запису:

```sql
UPDATE members
SET last_name = last_name
WHERE member_id = 1;
```

Перевірка журналу:

```sql
SELECT *
FROM audit_log
ORDER BY changed_at DESC;
```

У результаті тригер автоматично записав операцію оновлення до журналу аудиту.

## 6. Створення тригера перевірки даних

Для перевірки коректності електронної пошти клієнтів створено функцію:

```sql
CREATE OR REPLACE FUNCTION validate_member_email()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    IF NEW.email IS NULL
       OR NEW.email !~ '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$'
    THEN
        RAISE EXCEPTION 'Некоректний формат email: %', NEW.email;
    END IF;

    RETURN NEW;
END;
$$;
```

Створення тригера:

```sql
DROP TRIGGER IF EXISTS trg_validate_member_email ON members;

CREATE TRIGGER trg_validate_member_email
BEFORE INSERT OR UPDATE OF email
ON members
FOR EACH ROW
EXECUTE FUNCTION validate_member_email();
```

Перевірка роботи тригера:

```sql
UPDATE members
SET email = 'wrong-email'
WHERE member_id = 1;
```

Під час виконання запиту PostgreSQL повернув помилку:

`ERROR: Некоректний формат email: wrong-email`

Отже, тригер успішно відхиляє некоректні значення та запобігає їх збереженню в таблиці.

## 7. Створення представлення з можливістю оновлення через RULE

Створено представлення контактної інформації клієнтів:

```sql
CREATE OR REPLACE VIEW member_contacts AS
SELECT
    member_id,
    first_name,
    last_name,
    email
FROM members;
```

Створено правило для передавання операцій оновлення до основної таблиці:

```sql
DROP RULE IF EXISTS member_contacts_update
ON member_contacts;

CREATE RULE member_contacts_update AS
ON UPDATE TO member_contacts
DO INSTEAD
    UPDATE members
    SET
        first_name = NEW.first_name,
        last_name = NEW.last_name,
        email = NEW.email
    WHERE member_id = OLD.member_id;
```

Перевірка:

```sql
UPDATE member_contacts
SET last_name = last_name
WHERE member_id = 1;

SELECT *
FROM member_contacts
WHERE member_id = 1;
```

Правило дозволяє виконувати оновлення через представлення `member_contacts`, передаючи зміни до таблиці `members`.

## 8. Створення часткових індексів

Для оптимізації запитів із конкретними умовами `WHERE` створено часткові індекси.

```sql
CREATE INDEX idx_memberships_active
ON memberships(end_date)
WHERE status = 'active';

CREATE INDEX idx_bookings_confirmed
ON bookings(booking_date)
WHERE status = 'confirmed';

ANALYZE memberships;
ANALYZE bookings;
```

Перевірка створених індексів:

```sql
SELECT
    indexname,
    indexdef
FROM pg_indexes
WHERE tablename IN ('memberships', 'bookings')
ORDER BY tablename, indexname;
```

Часткові індекси містять лише записи, які відповідають зазначеним умовам. Це дозволяє зменшити розмір індексу та оптимізувати відповідні запити.

## 9. Створення користувача з обмеженими правами

Створено нового користувача `sportclub_reader`:

```sql
CREATE USER sportclub_reader
WITH PASSWORD 'SportClub_Reader_2026!';

GRANT CONNECT ON DATABASE sport_club
TO sportclub_reader;

GRANT USAGE ON SCHEMA public
TO sportclub_reader;

GRANT SELECT ON TABLE members
TO sportclub_reader;
```

Перевірка прав доступу:

```sql
SELECT
    has_table_privilege(
        'sportclub_reader', 'members', 'SELECT'
    ) AS can_read_members,

    has_table_privilege(
        'sportclub_reader', 'members', 'INSERT'
    ) AS can_insert_members,

    has_table_privilege(
        'sportclub_reader', 'members', 'UPDATE'
    ) AS can_update_members,

    has_table_privilege(
        'sportclub_reader', 'bookings', 'SELECT'
    ) AS can_read_bookings;
```

Результат перевірки:

- Читання таблиці `members` — дозволено.
- Додавання записів до `members` — заборонено.
- Оновлення записів `members` — заборонено.
- Читання таблиці `bookings` — заборонено.

Таким чином, користувач має лише необхідні права доступу.

## 10. Резервне копіювання бази даних

Для резервного копіювання використано PostgreSQL 16 у Docker.

Назва контейнера: `sport-club-db`.

Виконано команду створення резервної копії:

```powershell
docker exec -t sport-club-db pg_dump -U postgres -d sport_club -F c -f /tmp/sport_club_backup.dump
```

Копіювання резервної копії на робочий стіл:

```powershell
docker cp sport-club-db:/tmp/sport_club_backup.dump "$env:USERPROFILE\Desktop\sport_club_backup.dump"
```

У результаті створено файл `sport_club_backup.dump`, який містить резервну копію бази даних.

## 11. Відновлення бази даних

Для перевірки резервної копії створено окрему базу даних:

```powershell
docker exec -it sport-club-db createdb -U postgres sport_club_restore
```

Копіювання файлу резервної копії до контейнера:

```powershell
docker cp "$env:USERPROFILE\Desktop\sport_club_backup.dump" sport-club-db:/tmp/sport_club_backup.dump
```

Відновлення бази даних:

```powershell
docker exec -it sport-club-db pg_restore -U postgres -d sport_club_restore /tmp/sport_club_backup.dump
```

Перевірка відновленої бази:

```powershell
docker exec -it sport-club-db psql -U postgres -d sport_club_restore -c "\dt"
```

У результаті успішно відновлено базу `sport_club_restore`. Під час перевірки виявлено сім таблиць:

1. `audit_log`
2. `bookings`
3. `members`
4. `membership_plans`
5. `memberships`
6. `trainers`
7. `training_sessions`

Отже, резервне копіювання та відновлення бази даних виконано успішно.

## 12. Висновок

Під час виконання лабораторної роботи було досліджено продуктивність SQL-запитів за допомогою `EXPLAIN ANALYZE`, створено звичайні та часткові індекси для оптимізації роботи бази даних.

Було розроблено два представлення для спрощення отримання інформації про активні абонементи та статистику тренерів. Створено тригери для автоматичного журналювання змін і перевірки коректності електронної пошти клієнтів.

Також реалізовано оновлення даних через представлення за допомогою правил `RULE`, створено користувача з обмеженими правами доступу та виконано резервне копіювання і відновлення бази даних за допомогою `pg_dump` і `pg_restore`.

У результаті роботи закріплено практичні навички адміністрування, оптимізації та забезпечення цілісності даних у PostgreSQL.