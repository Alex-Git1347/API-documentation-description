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
GET https://backend.energy-portal.com.ua/api/external/data/device?ManualID=00079564&StartDate=2025-02-11&EndDate=2025-06-06
X-Api-Key: 4153F74F9AB028CF7D55031F6877CC18373A7E7B48F209366A4733FD5F092987
```

#### **Приклад відповіді (200 Created)**

```json
{
    "deviceLastData": {
        "manualId": "00079564",
        "deviceGroupName": "Тепло",
        "roomNumber": "82",
        "roomType": "Квартира",
        "buildingName": "ЖК \"Олександрія\"",
        "fullAddress": "Київ, вул. Патріарха Скрипника, 48-А",
        "measurements": [
            {
                "originalValue": 30970000,
                "originalValueUnit": "kcal",
                "date": "2025-02-11T00:08:57"
            },
            {
                "originalValue": 31015000,
                "originalValueUnit": "kcal",
                "date": "2025-02-12T00:08:58"
            },
            {
                "originalValue": 31055000,
                "originalValueUnit": "kcal",
                "date": "2025-02-13T00:09:00"
            },
            {
                "originalValue": 31087000,
                "originalValueUnit": "kcal",
                "date": "2025-02-14T00:09:10"
            },
            {
                "originalValue": 31114000,
                "originalValueUnit": "kcal",
                "date": "2025-02-15T00:08:12"
            },
            {
                "originalValue": 31145000,
                "originalValueUnit": "kcal",
                "date": "2025-02-16T00:09:13"
            },
            {
                "originalValue": 31176000,
                "originalValueUnit": "kcal",
                "date": "2025-02-17T00:09:15"
            },
            {
                "originalValue": 31215000,
                "originalValueUnit": "kcal",
                "date": "2025-02-18T00:09:13"
            },
            {
                "originalValue": 31243000,
                "originalValueUnit": "kcal",
                "date": "2025-02-19T00:09:11"
            },
            {
                "originalValue": 31273000,
                "originalValueUnit": "kcal",
                "date": "2025-02-20T00:09:11"
            },
            {
                "originalValue": 31308000,
                "originalValueUnit": "kcal",
                "date": "2025-02-21T00:09:13"
            },
            {
                "originalValue": 31339000,
                "originalValueUnit": "kcal",
                "date": "2025-02-22T00:07:11"
            }
        ]
    }
}

```

## 🎥 Відео приклади роботи з API

- [Отримання даних пристрою (GET-запит)](https://drive.google.com/file/d/1wdk_pY7THeZSO_87pCHV-D7leYTzaAnh/view?usp=sharing)
- [Генерація API-ключа (POST-запит)](https://drive.google.com/file/d/16xjhlhKQdyHo6sRlprOauNJ1FNaaGp6C/view?usp=sharing)
