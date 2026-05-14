# **Лабораторная работа №2. Введение в AWS. Вычислительные сервисы**

# **1. Описание лабораторной работы**

В рамках данной лабораторной работы я изучил основные вычислительные сервисы AWS и научился практическим навыкам работы с инфраструктурой: настройкой IAM, созданием бюджета, запуском EC2-инстансов, подключением по SSH и развёртыванием статических и PHP-веб-приложений на веб-сервере Nginx.

---

# **2. Постановка задачи**

Необходимо:

1. Создать и настроить AWS-аккаунт.
2. Настроить права доступа (IAM).
3. Настроить бюджет расходов.
4. Запустить EC2-инстанс и установить на него Nginx через User Data.
5. Проверить мониторинг и логи.
6. Подключиться по SSH.
7. Развернуть веб-сайт (HTML или PHP).
8. Остановить ресурсы и объяснить разницу между Stop и Terminate.

Все действия выполнялись в регионе **eu-central-1 (Frankfurt)**.

---

# **3. Цель и основные этапы работы**

### **Цель**

Получить практический опыт работы с облачными вычислительными сервисами AWS, в частности EC2, IAM и Billing, а также научиться разворачивать веб-приложения.

### **Основные этапы**

1. Регистрация AWS Free Tier.
2. Настройка IAM: группа, пользователь, политика.
3. Создание Zero-Spend бюджета.
4. Запуск EC2-инстанса с User Data.
5. Мониторинг статуса и логирование.
6. SSH-подключение.
7. Развёртывание веб-сайта (HTML/PHP).
8. Остановка инстанса.

---

# **4. Практическая часть**


# **4.1. Задание 0 — Подготовка среды**

1. Я зарегистрировал AWS-аккаунт по ссылке:
   [https://aws.amazon.com/](https://aws.amazon.com/)

   

3. Создал root-аккаунт, указал почту, телефон и данные банковской карты.

4. После входа в консоль в правом углу выбрал регион:
   **Europe (Frankfurt) — eu-central-1**.

---

# **4.2. Задание 1 — Создание IAM группы и пользователя**

### **Создание группы Admins**

1. Открыл сервис **IAM**.
2. Выбрал **User groups → Create group**.
3. Назвал группу — **Admins**.
   
4. Прикрепил политику **AdministratorAccess**.

**Ответ на вопрос: что делает данная политика?**
Политика *AdministratorAccess* предоставляет полный доступ ко всем сервисам AWS без ограничений. Пользователь может изменять, удалять и создавать любые ресурсы.

---

### **Создание IAM-пользователя**

1. Перешёл в **Users → Add user**.
2. Имя пользователя: **cloudstudent**.
3. Добавил в группу Admins.
4. Разрешил доступ в Web Console.


После выхода из root-аккаунта вошёл под IAM-пользователем.

---

# **4.3. Задание 2 — Настройка Zero-Spend Budget**

1. Открыл **Billing and Cost Management**.
2. Меню слева → **Budgets → Create budget**.
3. Выбрал шаблон **Zero spend budget**.
4. Заполнил поля:

   * Budget name: **ZeroSpend**
   * Email: *iaroslavrevazov@gmail.com*

ZeroSpend присылает уведомления, если траты превышают $0.00.

# **4.4. Задание 3 — Создание и запуск EC2-инстанса**

### **Параметры инстанса**

| Пункт          | Значение                             |
| -------------- | ------------------------------------ |
| Name           | webserver                            |
| AMI            | Amazon Linux 2023                    |
| Instance type  | t3.micro (Free Tier)                 |
| Key pair       | timofeibujor-keypair.pem             |
| Security Group | HTTP 80 (0.0.0.0/0), SSH 22 (мой IP) |

---

### **User Data скрипт**

```bash
#!/bin/bash
dnf -y update
dnf -y install htop
dnf -y install nginx
systemctl enable nginx
systemctl start nginx
```
<img width="1280" height="356" alt="instance" src="https://github.com/user-attachments/assets/e8399c7c-d52b-46d7-a8ca-618944be5c30" />


**Ответ: что такое User Data?**
User Data — это скрипт инициализации, который автоматически выполняется при первом запуске инстанса. Позволяет устанавливать программы и изменять конфигурацию без ручного логина.

**Ответ: для чего используется nginx?**
Nginx — это высокопроизводительный веб-сервер, который обслуживает HTTP-запросы и отдаёт веб-страницы.

---

После запуска инстанса убедился, что:

* Instance state: **Running**
* Status checks: **3/3 passed**

<img width="815" height="409" alt="Image" src="https://github.com/user-attachments/assets/a149304c-352b-4740-bd53-93b1d7dc629a" />

Открыл в браузере:

<img width="1280" height="264" alt="openVirtual" src="https://github.com/user-attachments/assets/d8266a1c-15be-4f64-afa2-61705770aa1f" />

# **4.5. Задание 4 — Логирование и мониторинг**

### **Status checks**

Обе проверки были **green**:

* System reachability
* Instance reachability

### **Monitoring (CloudWatch)**

Просмотрел метрики CPU, Network In/Out.

**Ответ: когда требуется detailed monitoring?**
В продакшене, при высоких нагрузках, когда важна частота обновления данных — раз в минуту.

<img width="1280" height="572" alt="metrics" src="https://github.com/user-attachments/assets/7307f1fe-8891-4bc6-82fd-07d407f287a3" />

---

### **System log**

Открыл:
**Actions → Monitor and troubleshoot → Get system log**

В логах увидел:

* запуск Amazon Linux,
* выполнение User Data,
* установку nginx.

<img width="1280" height="542" alt="Image" src="https://github.com/user-attachments/assets/ae018197-0936-4a1c-817f-ff018072883e" />
---

### **Instance Screenshot**

Проверил загрузочный экран ОС.
Инструмент полезен при ошибках загрузки или если SSH недоступен.

<img width="673" height="541" alt="instanceScreen" src="https://github.com/user-attachments/assets/14186178-4be1-4fe8-b8a6-184978015e4b" />

# **4.6. Задание 5 — Подключение по SSH**

### **SSH-подключение**

```powershell
 ssh -i "cloudstudent-new-key.pem" ec2-user@3.67.137.17
```


Успешно открылось приглашение:

```
[ec2-user@ip-172-31-44-213 ~]$
```

<img width="1016" height="306" alt="connected" src="https://github.com/user-attachments/assets/3fadef45-afee-46b8-a50e-72644e0f2ede" />


### **Проверка Nginx**

```
systemctl status nginx
```

<img width="1280" height="425" alt="systemstatus" src="https://github.com/user-attachments/assets/f2d986c6-5331-4803-98e2-f830dd217706" />


**Ответ: почему AWS запрещает вход по паролю?**

Потому что пароль легко подобрать brute-force атаками. SSH-ключи состоят из длинных криптографически стойких последовательностей, что делает взлом практически невозможным.

---

# **4.7. Задание 6a — Развёртывание статического сайта**

### **1. Создал три HTML-страницы**

(index.html, about.html, contact.html)

### **2. Скопировал файлы на сервер и переместил файлы в nginx**

<img width="1212" height="333" alt="copyFiles" src="https://github.com/user-attachments/assets/ebf270f4-f395-4afd-a423-48a792ba9fdd" />


### **3. Проверка**

```bash
ls -l /usr/share/nginx/html
```

Открыл сайт:

<img width="705" height="99" alt="openPage" src="https://github.com/user-attachments/assets/1a8a8bed-16b1-485f-96be-86c432fdb0d9" />

---


# **4.9. Задание 7 — Завершение работы**

Остановил инстанс:

<img width="949" height="445" alt="stopping" src="https://github.com/user-attachments/assets/a7443f20-e56a-48f8-b2fe-fe21b91269f8" />
<img width="1280" height="315" alt="verify" src="https://github.com/user-attachments/assets/8b551411-cf14-414e-9e21-a27fc8166f99" />



**Ответ: Stop vs Terminate**

| Действие      | Что происходит                                               |
| ------------- | ------------------------------------------------------------ |
| **Stop**      | Инстанс выключается, диск сохраняется, можно запустить снова |
| **Terminate** | Инстанс удаляется полностью, данные на диске теряются        |

---


# **5. Список использованных источников**

1. AWS Documentation
2. AWS EC2 User Guide
3. AWS IAM User Guide
4. Материалы курса 02_AWS_Introduction
5. Официальные ресурсы Nginx и PHP-FPM

---

# **6. Вывод**

В ходе лабораторной работы я научился:

* работать с IAM-пользователями и политиками,
* управлять затратами через Budgets,
* запускать и конфигурировать EC2-инстансы,
* выполнять подключение по SSH через ключи,
* использовать мониторинг и системные логи,
* разворачивать статические и PHP-сайты на Nginx,
* безопасно завершать работу инстансов.
