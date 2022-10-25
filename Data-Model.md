# Описание назначений коллекций, типов данных и сущностей
## Графическое представление
![image](https://user-images.githubusercontent.com/54909102/197797522-5af6d353-1c70-4560-b358-b99b178a014d.png)
## Подробное описание
БД содержит 3 коллекции:
1. Autopark
* _id - уникальный идентификатор автомобиля
* number - гос. номер автомобиля  
* brand - название марки авто
* model - название модели авто
* vin - VIN номер автомобиля

2. Users
* _id - уникальный идентификатор пользователя
* first_name - Имя 
* second_name - Фамилия
* fathers-name - Отчество
* login - логин, для входа  
* password - пароль для входа
* timetable - Рассписание работы (если пользователь -- работник)
* type - Тип пользователя

3. Orders
* _id - уникальный идетификатор пользователя
* sender_info - информация о отправителе
  * first_name - Имя 
  * second_name - Фамилия
  * fathers-name - Отчество
* recipient_info - информация о получателе
  * first_name - Имя 
  * second_name - Фамилия
  * fathers-name - Отчество
* size - размеры посылки
  * height - высота посылки
  * width - ширина посылки
  * length - длина посылки
  * weight - вес посылки
* expected_date - ожидаемая дата доставки
* real_date - реальная дата доставки
* courier_info - информация о курьере
  * first_name - Имя 
  * second_name - Фамилия
  * fathers-name - Отчество
  * car_info - информация об автомобиле, если доставка большого груза
    * number - гос. номер автомобиля  
    * brand - название марки авто
    * model - название модели авто
* complete - выполнен ли заказ

## Оценка удельного объема информации, хранимой в моделе
1. Autopark
* _id - int64 - 8b
* number - str (9 символов) - 9b 
* brand - str - max 15b
* model - str - max 15b
* vin - str (17 символов) - 17b 
Один элемент занимает 64b


2. Users
* _id - уникальный идентификатор пользователя
* first_name - str - max 35b 
* second_name - str - max 35b
* fathers-name - str - max 35b
* login - str - max 35b  
* password - str - max 35b
* timetable - list(list(str, str)) - max 100b
* type - char - 1b
Один элемент занимает 276b

3. Orders
* _id - int64 - 8b
* sender_info - list[str, str, str] -  105b
* recipient_info - list[str, str, str] -  105b
* size - list[int64, int64, int64, int64] - 32b
* expected_date - date - 4b
* real_date - date - 4b
* courier_info - list[str, str, str, list[str, str, str]] - 144b
* complete - bool - 1b
Один элемент занимает 403b

Моделирование компании с 30 автомобилями, 50 сотрудниками, 1000 пользователей и 50000 заказов - 20391720b ~ 20,4Mb

## Запросы
* Поиск пользователя при авторизации
```
db.users.findOne({login:login, password: password})
```
* Создание заказа
```
db.order.insertOne({sender_info: sender, recipient_info: recipient, 
                    size: size, expected_date: expected_date, 
                    real_date: real_date, courier_info: None })
```

* Добавление курьера в заказ
```
courier = db.users.findOne({_id: courier_id})
db.order.updateOne({_id: order_id}, {$set: {courier_info: [courier...]}})
```
Если используется машина
``` 
car = db.autopark.findOne({_id: car_id})
courier = db.users.findOne({_id: courier_id})
db.order.updateOne({_id: order_id}, {$set: {courier_info: [courier... [car...]]}})
```
* Поиск заказов с опозданием
```
db.order.find({$where: function(){
   return obj.expected_date !== obj.real_date}})
```

# Аналогичная реляционная модель
## Графическое представление
![image](https://user-images.githubusercontent.com/54909102/197804087-ab51553c-6735-4537-ad40-c127f0e1d775.png)
## Подробное описание

1. Autopark
* _id - уникальный идентификатор автомобиля - int64 - 8b
* number - гос. номер автомобиля - varchar (9 символов) - 9b 
* brand - название марки авто - varchar (15 символов) - 15b 
* model - название модели авто - varchar (15 символов) - 15b
* vin - VIN номер автомобиля - varchar (17 символов) - 17b

2. Users
* _id - уникальный идентификатор пользователя  - int64 - 8b
* first_name - Имя - varchar (35 символов) - 35b 
* second_name - Фамилия - varchar (35 символов) - 35b 
* fathers-name - Отчество - varchar (35 символов) - 35b
* login - логин, для входа - varchar (35 символов) - 35b  
* password - пароль для входа - varchar (35 символов) - 35b
* type - Тип пользователя - char - 1b 

3. Timetable
* _id - уникальный идентификатор расписания - int64 - 8b
* day - день недели - varchar (2 символов) - 2b 
* time - время работы - varchar (11 символов) - 11b 
* user - идентификатор пользователя, кому принадлежит расписание - int64, 8b

4. Order
* _id - уникальный идентификатор заказа - int64 - 8b
* sender_info - уникальный идентификатор отправителя - int64 - 8b
* recipient_info - уникальный идентификатор получателя - int64 - 8b
* height - высота посылки - int64 - 8b
* width - ширина посылки - int64 - 8b
* length - длина посылки - int64 - 8b
* weight - вес посылки - int64 - 8b
* expected_date - ожидаемая дата доставки - date - 4b
* real_date - реальная дата доставки - date - 4b
* courier_info - информация о курьере - int64 - 8b
* complete - выполнен ли заказ - bool - 1b