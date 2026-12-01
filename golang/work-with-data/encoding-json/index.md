---
metaTitle: Обработка JSON в Golang
metaDescription: "encoding/json в Go: json.Marshal, json.Unmarshal, теги omitempty, ошибка неверного JSON и json.NewDecoder. Примеры проверены на Go 1.27."
author: Александр Гольцман
title: Обработка JSON в Go
preview: "Разбираем стандартный пакет encoding/json в Go: сериализация и десериализация, теги, обработка ошибок и работа с потоком. Примеры на Go 1.27."
---

JSON (JavaScript Object Notation) — основной формат для обмена данными в веб-сервисах. В Go для этого есть стандартный пакет `encoding/json`: он кодирует структуры в JSON и разбирает JSON обратно. Примеры в статье проверены на **Go 1.27**. Разбираем стабильный `encoding/json`; пакет `encoding/json/v2` здесь не рассматриваем.

Короткий рабочий пример `json.Marshal` и `json.Unmarshal`:

```go
package main

import (
    "encoding/json"
    "fmt"
)

type User struct {
    Name string `json:"name"`
    Age  int    `json:"age"`
}

func main() {
    data, err := json.Marshal(User{Name: "Анна", Age: 22})
    if err != nil {
        panic(err)
    }
    fmt.Println(string(data)) // {"name":"Анна","age":22}

    var u User
    if err := json.Unmarshal(data, &u); err != nil {
        panic(err)
    }
    fmt.Printf("%+v\n", u) // {Name:Анна Age:22}
}
```

Дальше — теги полей, разбор JSON с неизвестной структурой, обработка ошибок и чтение из потока. Чтобы применить это в проекте, можно пройти курс [Основы Golang](https://purpleschool.ru/course/go-basics?utm_source=knowledgebase&utm_medium=text&utm_campaign=obrabotka-json-v-go).

## Основы работы с JSON в Go

JSON в Go обычно превращают в структуру (`struct`) или в карту (`map`). Базовые операции:

- кодирование (сериализация) структур в JSON — `json.Marshal`;
- декодирование JSON в структуры — `json.Unmarshal`;
- разбор JSON, структура которого заранее неизвестна — `map[string]any`.

Для уверенной работы нужны структуры, теги полей и проверка ошибок: и `Marshal`, и `Unmarshal` возвращают `error`. Если хотите систематически закрыть синтаксис Go, структуры и работу с данными — курс [Основы Golang](https://purpleschool.ru/course/go-basics?utm_source=knowledgebase&utm_medium=text&utm_campaign=obrabotka-json-v-go): 193 урока и 16 упражнений, AI-тренажеры, ревью наставника и еженедельные встречи с менторами.

## Сериализация структуры в JSON

`json.Marshal` преобразует значение в байтовый срез (`[]byte`).

```go
package main

import (
    "encoding/json"
    "fmt"
)

type User struct {
    Name  string `json:"name"`
    Age   int    `json:"age"`
    Email string `json:"email"`
}

func main() {
    user := User{Name: "Иван", Age: 30, Email: "ivan@example.com"}

    jsonData, err := json.Marshal(user)
    if err != nil {
        fmt.Println("Ошибка при сериализации:", err)
        return
    }

    fmt.Println("JSON:", string(jsonData))
}
```

- Тег `json:"name"` задаёт имя поля в JSON, если оно должно отличаться от имени в Go.
- `json.Marshal` возвращает `[]byte`, поэтому для вывода его приводят к строке: `string(jsonData)`.

## Десериализация JSON в структуру

Обратная операция — `json.Unmarshal`.

```go
package main

import (
    "encoding/json"
    "fmt"
)

type User struct {
    Name  string `json:"name"`
    Age   int    `json:"age"`
    Email string `json:"email"`
}

func main() {
    jsonString := `{"name": "Мария", "age": 25, "email": "maria@example.com"}`

    var user User
    err := json.Unmarshal([]byte(jsonString), &user)
    if err != nil {
        fmt.Println("Ошибка при разборе JSON:", err)
        return
    }

    fmt.Println("Имя:", user.Name)
    fmt.Println("Возраст:", user.Age)
    fmt.Println("Email:", user.Email)
}
```

`json.Unmarshal` принимает JSON в виде `[]byte` и **указатель** на значение, куда записать результат. После успешного вызова поля структуры заполнены.

## Теги json, omitempty и пропуск поля

Кроме имени поля в теге часто нужны два модификатора:

- `omitempty` — не включать поле в JSON, если у него нулевое значение (`""`, `0`, `false`, `nil`);
- `-` — полностью исключить поле из кодирования и декодирования.

```go
type User struct {
    Name  string `json:"name"`
    Email string `json:"email,omitempty"`
    Token string `json:"-"`
}

func main() {
    data, _ := json.Marshal(User{Name: "Олег", Token: "secret"})
    fmt.Println(string(data)) // {"name":"Олег"} — email пустой, Token не попал в JSON
}
```

## Работа с JSON, структура которого неизвестна заранее

Если схема JSON заранее неизвестна или меняется, удобно разобрать его в `map[string]any` (эквивалент старшего `map[string]interface{}`).

```go
package main

import (
    "encoding/json"
    "fmt"
)

func main() {
    jsonString := `{"name": "Анна", "age": 22, "skills": ["Go", "Python", "JavaScript"]}`

    var data map[string]any
    err := json.Unmarshal([]byte(jsonString), &data)
    if err != nil {
        fmt.Println("Ошибка при разборе JSON:", err)
        return
    }

    fmt.Println("Имя:", data["name"])
    fmt.Println("Возраст:", data["age"])
    fmt.Println("Навыки:", data["skills"])
}
```

Значения в карте имеют тип `any`, поэтому для арифметики или обхода вложенных массивов их нужно приводить к конкретному типу.

## Обработка вложенных структур

Вложенные объекты JSON описывают вложенными структурами.

```go
package main

import (
    "encoding/json"
    "fmt"
)

type Address struct {
    City  string `json:"city"`
    State string `json:"state"`
}

type Person struct {
    Name    string  `json:"name"`
    Age     int     `json:"age"`
    Address Address `json:"address"`
}

func main() {
    jsonString := `{"name": "Дмитрий", "age": 35, "address": {"city": "Москва", "state": "Россия"}}`

    var person Person
    err := json.Unmarshal([]byte(jsonString), &person)
    if err != nil {
        fmt.Println("Ошибка при разборе JSON:", err)
        return
    }

    fmt.Println("Имя:", person.Name)
    fmt.Println("Город:", person.Address.City)
    fmt.Println("Страна:", person.Address.State)
}
```

## Ошибка неверного JSON

И `Marshal`, и `Unmarshal` нужно проверять на ошибку. Типичный случай — обрезанный или синтаксически неверный JSON: `Unmarshal` вернёт ошибку, структуру лучше не использовать.

```go
package main

import (
    "encoding/json"
    "fmt"
)

type User struct {
    Name string `json:"name"`
}

func main() {
    var user User
    err := json.Unmarshal([]byte(`{"name":`), &user)
    if err != nil {
        fmt.Println("Неверный JSON:", err)
        return
    }
    fmt.Println(user.Name)
}
```

Пустая строка, обрывок объекта или неверный тип поля (например, строка вместо числа в `age`) тоже дают `error`. Не игнорируйте его через `_`.

## Потоки: json.NewDecoder и json.NewEncoder

Для тела HTTP-запроса, файла или другого `io.Reader` удобнее `json.NewDecoder`: он читает JSON напрямую из потока, без обязательной промежуточной строки на весь документ. Для записи в `io.Writer` — `json.NewEncoder`.

```go
package main

import (
    "encoding/json"
    "fmt"
    "strings"
)

type User struct {
    Name string `json:"name"`
    Age  int    `json:"age"`
}

func main() {
    r := strings.NewReader(`{"name": "Мария", "age": 25}`)
    var user User
    if err := json.NewDecoder(r).Decode(&user); err != nil {
        fmt.Println("Ошибка при разборе JSON:", err)
        return
    }
    fmt.Println(user.Name, user.Age)
}
```

В обработчике HTTP это обычно выглядит как `json.NewDecoder(r.Body).Decode(&user)`.

## Настройка кодирования JSON

По умолчанию `json.Marshal` пишет JSON в одну строку. Для читаемого вывода используйте `json.MarshalIndent`.

```go
package main

import (
    "encoding/json"
    "fmt"
)

type User struct {
    Name  string `json:"name"`
    Age   int    `json:"age"`
    Email string `json:"email"`
}

func main() {
    user := User{Name: "Екатерина", Age: 28, Email: "katya@example.com"}

    jsonData, err := json.MarshalIndent(user, "", "  ")
    if err != nil {
        fmt.Println("Ошибка при сериализации:", err)
        return
    }

    fmt.Println(string(jsonData))
}
```

`json.MarshalIndent(user, "", "  ")` добавляет переносы строк и отступы в два пробела.

## Заключение

- Для сериализации используйте `json.Marshal`, для читаемого вида — `json.MarshalIndent`.
- Для десериализации — `json.Unmarshal` или `json.NewDecoder`, если данные приходят потоком.
- Теги `json:"name"`, `omitempty` и `-` управляют именами и составом полей.
- Если схема неизвестна заранее, подойдёт `map[string]any`.
- Ошибку `Marshal` / `Unmarshal` / `Decode` всегда проверяйте: неверный JSON не должен тихо превращаться в пустую структуру.

Чтобы систематизировать синтаксис Go и работу с данными, обратите внимание на курс [Основы Golang](https://purpleschool.ru/course/go-basics?utm_source=knowledgebase&utm_medium=text&utm_campaign=obrabotka-json-v-go). В первых трёх модулях уже есть бесплатное содержание.
