# Документація External Data API

* Версія API: v2.1.1
* Дата оновлення: 03-09-2025
* Короткий опис: External Data API надає можливість авторизованим користувачам отримувати дані пристроїв (лічильників).

---

### Ключові деталі протоколу:

  - Тип API: RESTful
  - Протокол зв'язку: HTTPS
  - Формат даних: JSON  
  - Кодування: UTF-8

## Умови доступу та авторизація
Доступ до API надається лише авторизованим користувачам.

Процес отримання доступу:
  1. Необхідно зареєструватися в системі як "Працівник організації".
  2. Звернутися до "Супер адміністратора" вашої організації для отримання постійного API-ключа.
  3. Отриманий ключ необхідно додавати до кожного запиту в заголовок: ``X-Api-Key: <API_KEY>``

## Методи API

### 1) Отримання даних пристрою

**URL:**
`GET /api/external/data/device`

**Заголовки:**
- `X-Api-Key: <API_KEY>` (обов’язковий)  

**Параметри запиту (Query String)**

| Параметр   | Тип           | Обов’язковий | Опис                                                                 |
|------------|---------------|--------------|----------------------------------------------------------------------|
| ManualID   | string        |      ✅      | Унікальний ідентифікатор пристрою (лічильника).                      |
| StartDate  | string (date) |      ✅      | Початкова дата періоду (формат: `YYYY-MM-DD`).                       |
| EndDate    | string (date) |      ✅      | Кінцева дата періоду (формат: `YYYY-MM-DD`).                         |

**Приклад запиту:**
```http
GET https://backend.energy-portal.com.ua/api/external/data/device?ManualID=00078754&StartDate=2025-02-11&EndDate=2025-02-13
X-Api-Key: 328BF438A89EEB2E35473C6C3C1FC7D059C9839D466B45F364FDB1FC14E32655
```

#### **Приклад відповіді (200 Created)**

```json
{
    "deviceLastData": {
        "manualId": "00078754",
        "deviceGroupName": "Тепло",
        "roomNumber": "281",
        "roomType": "Квартира",
        "buildingName": "ЖК \"Старокиївський\"",
        "fullAddress": "Київ, Кирило-Мефодіївська вулиця, 2",
        "measurements": [
            {
                "date": "2025-02-11T00:00:13",
                "originalValue": 30430000,
                "originalValueUnit": "kcal"
            },
            {
                "date": "2025-02-11T04:00:13",
                "originalValue": 30435000,
                "originalValueUnit": "kcal"
            },
            {
                "date": "2025-02-11T08:00:13",
                "originalValue": 30440000,
                "originalValueUnit": "kcal"
            },
            {
                "date": "2025-02-11T12:00:13",
                "originalValue": 30444000,
                "originalValueUnit": "kcal"
            },
            {
                "date": "2025-02-11T16:00:13",
                "originalValue": 30450000,
                "originalValueUnit": "kcal"
            },
            {
                "date": "2025-02-11T20:00:13",
                "originalValue": 30456000,
                "originalValueUnit": "kcal"
            },
            {
                "date": "2025-02-12T00:00:13",
                "originalValue": 30461000,
                "originalValueUnit": "kcal"
            },
            {
                "date": "2025-02-12T04:00:13",
                "originalValue": 30465000,
                "originalValueUnit": "kcal"
            },
            {
                "date": "2025-02-12T08:00:13",
                "originalValue": 30469000,
                "originalValueUnit": "kcal"
            },
            {
                "date": "2025-02-12T12:00:13",
                "originalValue": 30473000,
                "originalValueUnit": "kcal"
            },
            {
                "date": "2025-02-12T16:00:13",
                "originalValue": 30476000,
                "originalValueUnit": "kcal"
            },
            {
                "date": "2025-02-12T20:00:13",
                "originalValue": 30480000,
                "originalValueUnit": "kcal"
            }
        ]
    }
}
```

## 🎥 Відео приклади роботи з API

- [Отримання даних пристрою (GET-запит)](https://drive.google.com/file/d/1eD7JxZvyURDM33evPbzAX8ljklURZDsY/view?usp=sharing)
- [Генерація API-ключа (POST-запит)](https://drive.google.com/file/d/16xjhlhKQdyHo6sRlprOauNJ1FNaaGp6C/view?usp=sharing)
