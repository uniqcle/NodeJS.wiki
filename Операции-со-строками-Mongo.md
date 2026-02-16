### 🔠 Операции преобразования для строк

* Операторы работают только со строками (string). Для чисел/дат — сначала преобразуйте через ```$toString```.  

* По умолчанию все операции чувствительны к регистру (```"А" ≠ "а"```). Для игнорирования регистра используйте ```$toLower/$toUpper``` перед сравнением.

* Если поле ```null``` или отсутствует — результат оператора будет ```null```. Используйте ```$ifNull``` для защиты.


1️⃣ Базовые манипуляции

Оператор | Описание | Синтаксис | Пример
-- | -- | -- | --
```$concat``` | Склеивание строк | ```{ $concat: [str1, str2, ...] }``` | ```{ fullName: { $concat: ["$firstName", " ", "$lastName"] } }```
```$substr``` / ```$substrBytes``` / ```$substrCP``` | Извлечение подстроки | ```{ $substr: [строка, старт, длина] }``` | ```{ initials: { $substr: ["$name", 0, 1] } } → "И"```
```$strLenBytes``` | Длина в байтах | ```{ $strLenBytes: "$field" }``` | Для "Привет" → 12 байт (UTF-8)
```$strLenCP``` | Длина в символах (code points) | ```{ $strLenCP: "$field" }``` | Для "Привет" → 6 символов
```$indexOfBytes``` / ```$indexOfCP``` | Позиция подстроки | ```{ $indexOfCP: ["$text", "искомое"] }``` | ```{ $indexOfCP: ["MongoDB", "DB"] } → 4```

 
```js
[
  {$match: {status: "active"} },
  {$project: {
    _id: 0,
    email: 1,
    // Извлечение логина до @
    username: {
      $substrCP: ["$email", 0, {$indexOfCP: ["$email", "@"]}]
    }, 
    // Домен после @
    domain: {
       $substrCP: [
          "$email",
          { $add: [{ $indexOfCP: ["$email", "@"] }, 1] },
          { $subtract: [{ $strLenCP: "$email" }, { $indexOfCP: ["$email", "@"] }] }
        ]
    }
  }   
  }]
```

2️⃣ Работа с регистром

 
Оператор | Описание | Пример
-- | -- | --
```$toLower``` | Приведение к нижнему регистру | ```{ $toLower: "$name" } → "иван"```
```$toUpper``` | Приведение к верхнему регистру | ```{ $toUpper: "$code" } → "ABC123"```

 
```js
// Поиск пользователей по имени без учёта регистра
db.users.aggregate([
  { $project: {
      _id: 0,
      name: 1,
      normalized: { $toLower: "$name" } // "Иван" → "иван"
  }},
  { $match: { normalized: "иван" } }
])
```


 

3️⃣ Поиск и замена

Оператор |  Описание | Пример
-- |  -- | --
```$replaceOne``` | Замена первого вхождения | ```{ $replaceOne: { input: "$text", find: "old", replacement: "new" } }```
```$replaceAll``` |  Замена всех вхождений | ```{ $replaceAll: { input: "$text", find: " ", replacement: "_" } }```
```$regexFind``` | Поиск по регулярному выражению | ```{ $regexFind: { input: "$email", regex: "@[a-z]+\\.com$" } }```
```$regexFindAll``` |  Все совпадения по регулярке | ```{ matches: { $regexFindAll: { input: "$text", regex: "\\d+" } } }```
```$regexMatch``` |  Проверка соответствия регулярке | ```{ isValidEmail: { $regexMatch: { input: "$email", regex: "^[^@]+@[^@]+\\.[^@]+$" } } }```

```js
// Замена первого вхождения
[
  {$match: {status: "active"} },
  {$project: {
    _id: 0, 
    lastName: 1, 
    email: "$email",
    modified: {
      $replaceOne: {
        input: "$email", // поле по которому ищется
        find: "@",       // что заменяем
        replacement: "[]"  // на что заменяем
      }
    }
  }} 
]
```

```
{
  "lastName": "Соколов",
  "email": "m.sokolov88@example.com",
  "modified": "m.sokolov88[]example.com"
}
```