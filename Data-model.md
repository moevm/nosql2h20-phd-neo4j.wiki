## Модель данных

------

#### Схема базы данных NoSql

![](https://github.com/moevm/nosql2h20-phd-neo4j/blob/Baherov_Daniil/data_model_images/data_model_nosql.jpg)

#### Список сущностей модели

User, Work

#### Описание назначений коллекций, типов данных и сущностей

Коллекции:

| Название | Описание                           |
| -------- | ---------------------------------- |
| User     | Содержит информацию о пользователе |
| Work     | Содержит информацию о работе       |

Описание User:

|     Название      | Тип данных |       Описание        |
| :---------------: | :--------: | :-------------------: |
|       name        |   String   |   Имя пользователя    |
|      surname      |   String   | Фамилия пользователя  |
|    patronymic     |   String   | Отчество пользователя |
|   group_number    |  Integer   |     Номер группы      |
| year_of_admission |  Integer   |    Год поступления    |
|       email       |   String   |   Электронная почта   |
|       login       |   String   |         Логин         |
|     password      |   String   |        Пароль         |

Описание Work:

|   Название   | Тип данных |                         Описание                         |
| :----------: | :--------: | :------------------------------------------------------: |
|   work_id    |  Integer   |              Идентификационный номер работы              |
| semester_num |  Integer   | Семестр, в течении которого была выполнена данная работа |
|     link     |   String   |                    Ссылка на документ                    |
|    index     |   String   |                    Показатель работы                     |

#### Удельный объем информации. Оценка удельного объема информации, хранимой в модели NoSql

| Тип данных |     Размер     |
| :--------: | :------------: |
|   String   | 2 байта/символ |
|  Integer   |    4 байта     |

Размер одной User: User_size = 2\*name_length + 2\*surname_length + 2\*patronymic_length + 4 + 4 + 2\*email_length + 2\*login_length + 2\*password_length = 8 + 2\*(name_length + surname_length + patronymic_length + email_length + login_length + password_length)

Размер одной Work: Work_size = 4 + 4 + 2\*link_length + 2\*index_length = 8 + 2\*(link_length + index_length)

Общий объем БД:

USERS_NUM \* User_size + WORKS_NUM \* Work_size

USERS_NUM - количество пользователей

WORKS_NUM - количество всех работ всех пользователей

#### Избыточность модели

Отсутствует избыточность данных. Это означает, что существующие данные в базе данных не могут быть образованы путем объединения или комбинирования прочих данных той же базы данных.

#### **Направление роста модели при увеличении количества объектов каждой сущности.**

При росте количества сущностей User сущности Work автоматически не добавляются. Увеличение количества сущностей Work не влияет на количество Users, добавление работы подразумевает лишь одного пользователя.

#### Схема базы данных Sql

![](https://github.com/moevm/nosql2h20-phd-neo4j/blob/Baherov_Daniil/data_model_images/data_model_sql.jpg)

#### Удельный объем информации. Оценка удельного объема информации, хранимой в модели Sql

Размер одной User: User_size = 2\*name_length + 2\*surname_length + 2\*patronymic_length + 4 + 4 + 2\*email_length + 2\*login_length + 2\*password_length = 8 + 2\*(name_length + surname_length + patronymic_length + email_length + login_length + password_length)

Размер одной Work: Work_size = 4 + 4 + 2\*link_length + 2\*index_length + 2\*user_login_length = 8 + 2\*(link_length + index_length + user_login_length)

Общий объем БД:

USERS_NUM \* User_size + WORKS_NUM \* Work_size

USERS_NUM - количество пользователей

WORKS_NUM - количество всех работ всех пользователей

#### Запросы к модели, с помощью которых реализуются сценарии использования

##### Поиск пользователя для NoSql:

MATCH (l:User) WHERE input_login = User.login

##### Поиск пользователя для SQL:

SELECT User FROM Users WHERE login LIKE input_login

------

##### Добавление нового пользователя для Neo4j:

CREATE (u:User {name: input_name, surname: input_surname, patronymic: input_patronymic, group_number: input_num, year_of_admission: input_date, email: input_email, login: input_login, password: input_password})

##### Добавление нового пользователя для SQL:

INSERT INTO Users
VALUES (input_name, input_surname, input_patronymic, input_num, input_date, input_email,  input_login, input_password);

------

##### Получение списка выполненных работ для Neo4j:

MATCH (user {login: current})-[:LINKED_TO]->(w)

RETURN w

##### Получение списка выполненных работ для SQL:

SELECT * FROM Works

------

##### Поиск работы для Neo4j:

MATCH (user {login: current})-[:LINKED_TO]->(w {work_id: id})

RETURN w.link

##### Поиск работы для SQL:

SELECT Work.link FROM Works WHERE Work.user_login LIKE current

------

##### Добавление новой работы для Neo4j:

CREATE (w:Work {work_id: id, semester_num: num, link: link, index: index})

MATCH (u: User {login: current})

MATCH (w:Work {work_id: id})

CREATE(u)-[:LINKED_TO]->(w)

##### Добавление новой работы для SQL:

INSERT INTO Works
VALUES (id, current, num, link, index);

##### Количество задействованных коллекций:

User, Work

#### Пример хранения данных в БД NoSql

![](https://github.com/moevm/nosql2h20-phd-neo4j/blob/Baherov_Daniil/data_model_images/graph_example.jpg)

![](https://github.com/moevm/nosql2h20-phd-neo4j/blob/Baherov_Daniil/data_model_images/storedata_example.jpg)

#### Сравнение SQL и NoSQL

SQL реализация данной БД занимает больше памяти, так как в сущности Work нужно дополнительно хранить поле user_login для связи с родительской сущностью User, в результате чего происходит дублирование информации.

#### Схема базы данных MongoDB

![](https://github.com/moevm/nosql2h20-phd-neo4j/blob/igor/data_model/data_model_mongo.png)

#### Удельный объем информации. Оценка удельного объема информации, хранимой в модели MongoDB

|    Тип данных    |     Размер      |
| :--------------: | :-------------: |
|     Integer      |     4 байта     |
|      String      | 4 байта/символ  |
|    Object_id     |     12 байт     |
| Array[Object_id] | 12 байт/элемент |

Размер Student: Student_size = 4 + 4\*name_length + 4\*surname_length + 4\*patronymic_length + 4 + 4 + 4\*email_length + 4\*login_length + 4\*password_length + 12\*array_length = 12 + 4\*(name_length + surname_length + patronymic_length + email_length + login_length + password_length + 3\*array_length)

Размер Works: Works_size = 4 + 4 + 4 + 4\*link_length + 4 = 16 + 4\*link_length

Общий объем БД:

Student_size\*N_S + Works_size\*N_W

N_S  - количество аспирантов

N_W - количество всех работ

Модель состоит из 2 коллекций:


	Graduate - хранит информацию о студенте
		* id - Int - уникальный идентификатор человека
		* name - String - имя
		* surname - String - фамилия
		* patronymic - String - отчество
		* group number - Int - номер группы
		* year of admission - Int - год поступленияя
		* email - String - email
		* login - String - логин, чтобы добавлять себе сделанные работы
		* password - String - пароль, чтобы добавлять себе сделанные работый)

		* works - Object - работы, если есть
			* p_id - Array[Object] - список работ

	Work - хранит информацию о работе
		* id - int - уникальный идентификатор работы
		* semester - Int - семестр, в котором она была выполнена
		* index - Int - номер работы в списке работ аспиранта
		* link - String - ссылка на google doc работы

		* student - Object - студент, сделавший её
			* f_id - Int - идентификатор студента

Примеры запросов:

Добавить студента
```python
db.person.insert_many([{
	'id' : id,
	'name' : "Igor",
    'surname' : "Filippov",
    'patronymic' : "Sergeevich",
    'group number' : 7382,
    'year of admission' : 2016,
    'email' : "filippovis.igor@yandex.ru",
    'login' : "RedHash",
    'password' : "123",
	'works' : works,
}])
```
Поиск пользователя по логину и паролю
```python
db.person.find({
    login : "input_login",
    password : "input_password"
})
```

Поиск работы
```python
db.work.find({
   student: "id",
   id: "work_id"
})
```