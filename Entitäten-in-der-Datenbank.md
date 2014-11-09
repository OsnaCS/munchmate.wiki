# Entitäten in der Datenbank
Im Folgenden sind alle Entitäten aus der Datenbank aufgelistet. Das dient zur Orientierung, was die Datentypen in den Apps angeht.


### 'canteen'
* `id` -> 32 Bit int; Unique-Key
* `city_id` -> 32 Bit int; Foreign-Key für city.id
* `name` -> string; z.B. "Mensa Westerberg"
* `location` -> point (double, double); (latitude, longitude) in Grad; z.B. (52.284364,8.022781)

### 'city'
* `id` -> 32 bit int; Unique-Key
* `name` -> string, z.B. "Osnabrück"

### 'device'
* `id` -> INT (11) PRIMARY AUTO_INCREMENT
* `device_id` -> BINARY(64) UNIQUE
* `os` -> ENUM('ANDROID', 'iOS')
* `active` -> BOOLEAN
* `created_at` -> DATETIME
* `updated_at` -> TIMESTAMP INDEX