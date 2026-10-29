# 🏥 База данных страховой медицинской организации (СМК)

Учебный проект по проектированию и программированию базы данных на **Microsoft SQL Server (T-SQL)**: схема данных, представления, функции, хранимые процедуры и тестовые данные для предметной области обязательного медицинского страхования (ОМС).

**Стек:** T-SQL · Microsoft SQL Server 2019 (compatibility level 150) · SQL Server Management Studio

---

## 📌 О проекте

База данных `smk_db` моделирует движение денег и документов в системе ОМС:

1. **Компании-страхователи** платят взносы в **территориальный фонд ОМС (ФОМС)**.
2. **ФОМС** переводит средства **страховым медицинским компаниям (СМК)**.
3. **Медицинские организации** оказывают услуги застрахованным людям и выставляют **счета** на оплату.
4. Счёт проходит через статусы (например, «Создан» → «Одобрен» → «Оплачен»), по каждому счёту хранится детализация услуг: врач, дата, длительность процедуры.

Проект показывает, как перенести такой бизнес-процесс в реляционную модель с контролем целостности данных и типовой бизнес-логикой на стороне СУБД.

## 📂 Содержимое репозитория

| Файл | Описание |
|------|----------|
| [`script.sql`](script.sql) | Полный скрипт: создание БД, таблиц, ограничений, представлений, функций, процедур и наполнение тестовыми данными |
| [`КДЗ_Порфирьев_Глеб_БИВТ-24-7.docx`](КДЗ_Порфирьев_Глеб_БИВТ-24-7.docx) | Отчёт по контрольному домашнему заданию |

## 🧰 Какие навыки SQL демонстрирует проект

| Навык | Где посмотреть в `script.sql` |
|-------|-------------------------------|
| **Проектирование схемы** — 10 связанных таблиц, первичные и внешние ключи | `CREATE TABLE`, блок `ALTER TABLE ... ADD FOREIGN KEY` |
| **Составные ключи** — `Services (MedId, NameServices)`, `InvoicesDetail` из трёх полей, составной внешний ключ на `Services` | таблицы `Services`, `InvoicesDetail` |
| **Ограничения целостности** — `NOT NULL`, `UNIQUE` (номер полиса, номер счёта, лицензии, телефоны, расчётные счета), `DEFAULT (getdate())` | блок `ADD UNIQUE`, `ADD DEFAULT` |
| **Выбор типов данных** — `DECIMAL(15,2)` для денег, `DATE`/`DATETIME2` для дат, `CHAR(1)` для пола | описания таблиц |
| **Представления (VIEW)** — многотабличные `JOIN`, агрегаты `COUNT / SUM / AVG`, `GROUP BY`, `UNION ALL` | `PopularServices`, `FinancialFlow`, `PendingInvoices`, `vw_MedicalInstitutions_CRUD` |
| **Пользовательские функции** — скалярные и табличная (inline TVF) | `GetCompanyPaymentsTotal`, `GetPatientAge`, `GetInvoicesByStatus` |
| **Хранимые процедуры** — параметры (в т.ч. со значением по умолчанию), валидация входных данных, `TRY...CATCH`, `THROW` с собственными кодами ошибок, `SCOPE_IDENTITY()` | `sp_AddNewPatient`, `sp_AddNewService`, `sp_CreateInvoice` |
| **Транзакции** — `BEGIN TRANSACTION` / `COMMIT` / `ROLLBACK` | `sp_CreateInvoice` |
| **Курсоры** — `DECLARE CURSOR`, `FETCH NEXT`, `@@FETCH_STATUS` | `sp_ShowPatientsPerCompany` |
| **Работа с датами и NULL** — `DATEDIFF`, `GETDATE`, `ISNULL` | `PendingInvoices`, `GetPatientAge`, `GetCompanyPaymentsTotal` |
| **Тестовые данные** — согласованный набор записей по всем таблицам, включая граничные случаи (`NULL` в телефоне, неоплаченные платежи, счёт без одобренной суммы) | блок `INSERT` |

## 🗺️ Схема данных

```mermaid
erDiagram
    Companies ||--o{ People : "работают в"
    Companies ||--o{ CompanyPay : "вносят платежи"
    FOMS ||--o{ CompanyPay : "получает"
    FOMS ||--o{ FOMSPay : "переводит"
    InsuranceCompanies ||--o{ FOMSPay : "получает"
    MedicalInstitushions ||--o{ Services : "оказывает"
    MedicalInstitushions ||--o{ Invoices : "выставляет"
    People ||--o{ Invoices : "лечатся по"
    Invoices ||--o{ InvoicesDetail : "содержит"
    Services ||--o{ InvoicesDetail : "входит в"

    Companies {
        int Id PK
        varchar Name
        varchar Address
        date RegistrationDate
        varchar PhoneNumber UK
    }
    People {
        int id PK
        varchar PoliceNumber UK
        varchar FirstName
        varchar LastName
        date DateOfBirth
        char Sex
        int CompanyId FK
    }
    FOMS {
        int Id PK
        varchar BankAccount UK
        varchar Mail UK
        varchar PhoneNumber UK
    }
    InsuranceCompanies {
        int Id PK
        varchar Name
        varchar LicenseNum UK
        varchar BankAccount UK
    }
    MedicalInstitushions {
        int id PK
        varchar LicenseNum UK
        varchar Name
        varchar BankAccount UK
    }
    Services {
        int MedId PK
        varchar NameServices PK
        decimal Tariff
    }
    Invoices {
        int id PK
        varchar InvoiceNumber UK
        date Date
        int MedId FK
        int PeopleId FK
        decimal Amount_Declared
        decimal Amount_Aproved
        varchar Status
    }
    InvoicesDetail {
        int InvoiceId PK
        int ServiceMedId PK
        varchar ServiceName PK
        date DateOfService
        varchar DoctorName
        int ProcedureDuration
    }
    CompanyPay {
        int id PK
        int CompanyId FK
        int FOMSId FK
        decimal Amount
        varchar Status
    }
    FOMSPay {
        int id PK
        int FomsId FK
        int SmkId FK
        decimal Amount
        date TransferDate
        date RecieveDate
    }
```

## 🧱 Объекты базы данных

### Таблицы

| Таблица | Назначение |
|---------|-----------|
| `Companies` | Компании-страхователи (работодатели) |
| `People` | Застрахованные лица (пациенты): номер полиса, дата рождения, привязка к компании |
| `FOMS` | Территориальные фонды ОМС |
| `InsuranceCompanies` | Страховые медицинские компании |
| `MedicalInstitushions` | Медицинские организации |
| `Services` | Прейскурант: услуги и тарифы каждой медицинской организации |
| `Invoices` | Счета за оказанную медицинскую помощь: заявленная и одобренная суммы, статус |
| `InvoicesDetail` | Детализация счёта: услуга, врач, дата, длительность |
| `CompanyPay` | Платежи компаний в ФОМС |
| `FOMSPay` | Переводы из ФОМС в страховые компании |

### Представления

| Представление | Что возвращает |
|---------------|----------------|
| `PopularServices` | Рейтинг услуг: сколько раз оказана, суммарная выручка и средний тариф по каждой организации |
| `FinancialFlow` | Единый журнал денежных потоков «компания → ФОМС» и «ФОМС → СМК» (через `UNION ALL`) |
| `PendingInvoices` | Счета в статусе «Создан» и количество дней ожидания |
| `vw_MedicalInstitutions_CRUD` | Представление-обёртка над справочником медицинских организаций |

### Функции

| Функция | Тип | Назначение |
|---------|-----|-----------|
| `GetCompanyPaymentsTotal(@CompanyId, @StartDate, @EndDate)` | скалярная | Сумма оплаченных платежей компании за период |
| `GetPatientAge(@PatientId)` | скалярная | Возраст пациента |
| `GetInvoicesByStatus(@Status)` | табличная | Счета с заданным статусом вместе с именем пациента и названием организации |

### Хранимые процедуры

| Процедура | Что делает |
|-----------|-----------|
| `sp_AddNewPatient` | Добавляет пациента, проверяя существование компании и уникальность номера полиса |
| `sp_AddNewService` | Добавляет услугу в прейскурант, проверяя существование организации и дубликаты |
| `sp_CreateInvoice` | В транзакции создаёт счёт, проверяя пациента, организацию и уникальность номера; возвращает ID нового счёта |
| `sp_ShowPatientsPerCompany` | Курсором обходит компании и выводит число пациентов в каждой |

## 🚀 Быстрый старт

1. Откройте `script.sql` в SQL Server Management Studio (подключение к SQL Server 2019 или новее).
2. В начале скрипта в команде `CREATE DATABASE` указаны пути к файлам данных по умолчанию (`C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\DATA\`). Если у вас другая установка, измените пути или удалите секции `FILENAME`.
3. Выполните скрипт целиком — будут созданы база `smk_db`, все объекты и тестовые данные.

## 🔍 Примеры запросов

**Счета, ожидающие обработки, — самые «старые» первыми:**

```sql
USE smk_db;

SELECT InvoiceNumber, MedicalInstitution, Patient, Amount_Declared, DaysPending
FROM dbo.PendingInvoices
ORDER BY DaysPending DESC;
```

**Оплаченные счета через табличную функцию:**

```sql
SELECT InvoiceNumber, PatientName, MedicalInstitution, Amount_Declared, Amount_Aproved
FROM dbo.GetInvoicesByStatus(N'Оплачен');
```

**Сколько компания №1 перечислила в ФОМС за первый квартал 2024 года** (в тестовых данных результат — `505000.00`):

```sql
SELECT dbo.GetCompanyPaymentsTotal(1, '2024-01-01', '2024-03-31') AS TotalPaid;
```

**Самые доходные услуги:**

```sql
SELECT TOP 5 MedicalInstitution, NameServices, UsageCount, TotalRevenue
FROM dbo.PopularServices
ORDER BY TotalRevenue DESC;
```

**Движение денег между компаниями, ФОМС и страховыми:**

```sql
SELECT FlowType, Payer, Receiver, Amount, [Date]
FROM dbo.FinancialFlow
ORDER BY [Date];
```

**Создание счёта через процедуру (с транзакцией и проверками):**

```sql
DECLARE @NewId INT;
EXEC @NewId = dbo.sp_CreateInvoice
     @InvoiceNumber = 'INV-2026-001',
     @MedId         = 1,
     @PeopleId      = 1,
     @Amount        = 1500.00;
SELECT @NewId AS NewInvoiceId;
```

**Количество пациентов по компаниям:**

```sql
EXEC dbo.sp_ShowPatientsPerCompany;
```

## 🛣️ Возможные направления развития

- Индексы под частые запросы (`Invoices.Status`, `Invoices.Date`, внешние ключи).
- `CHECK`-ограничения на статусы счетов и пол.
- Триггеры для аудита изменений статусов счетов.
- Разграничение доступа через роли и представления.

## 👤 Автор

**Глеб Порфирьев**
Контакты: _[email / Telegram / LinkedIn]_
