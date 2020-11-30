## С чего начать?

### Модель

Модель - это класс, который наследуется от [`\Leadvertex\Plugin\Components\Db\Model`](#Model) и позволяет сохранять объект в базу.
Существует три возможных сценария использования:
- для любого класса(ниже пример [`User`](#user))
- для классов плагина(ниже пример [`Shipment`](#Shipment))
- для классов плагина, которые имеют один экземпляр(ниже пример [`Settings`](#settings))

Давайте напишем модели для каждого из сценариев.

### Реализация модели `User`<a name="user"></a>

В качестве примера, напишем класс `User`, у которой, есть два поля: `$name` и `$age`:
```php
class User extends \Leadvertex\Plugin\Components\Db\Model
{
    public string $name;
    public int $age;

    public function setId($uuid) {
        $this->id = $uuid;
    }

    public function getId() {
        return $this->id;
    }

    public static function schema(): array
    {
        return [
            'name' => ['VARCHAR(255)'],
            'age' => ['INT'],
        ];
    }
}
```
Класс должен наследоваться от `Model`.
Как вы могли заметить, мы написали метод `public static function schema(): array`.
Данный метод, возвращает схему, по которой будет создана таблица в базе.
В ней должны содержаться все поля класса, которые необходимо записывать в базу. Подробнее о схеме в соответствующем [разделе документации](#schema).
Так же, мы инициализируем поле `$id`, которое объявлено в классе [`Model`](#Model).
Обратите внимание, что поле `id` не было добавлено в схему. Сделано это намерено, так как оно добавится автоматически.
Рекомендуется, в `$id` передавать с генерированный `uuid`, например, при помощи `Ramsey\Uuid\`, как в следующем примере.

Пример записи модели `User` в базу и чтения из нее:

```php
\Leadvertex\Plugin\Components\Db\Components\Connector::config(new Medoo([
    'database_type' => 'sqlite',
    'database_file' => __DIR__ . '/newDB.db'
]));

$command = new CreateTablesCommand();
$tester = new CommandTester($command);
$tester->execute([]);

$model = new User();
$model->setId(Uuid::uuid4())
$model->name = 'Sasha';
$model->age = 25;
$model->save();

$id = $model->getId();
$findModel = User::findById($id);
echo $findModel->name; // возвращает 'Sasha'
echo $findModel->age; // возвращает '25'
```
В примере, мы сначала инициализируем базу, при помощи класса `\Leadvertex\Plugin\Components\Db\Components\Connector`. Для этого, используем статичный метод `config`, в который передаем объект класса `Medoo`. [Документация Medoo](https://medoo.in/api/new).

Для того, что-бы модель сохранялась в базу, необходимо создать таблицу в базе, предварительно, инициализировав бд. Сделать это можно, используя консольную команду:
`php console.php db:create-tables` или как в примере
```
$command = new CreateTablesCommand();
$tester = new CommandTester($command);
$tester->execute([]);
```

После чего, можно создать объект класса `User`,`$model = new User()`, и установив в поля, необходимые значения `$model->name = 'Sasha'` и `$model->age = 25`, сохранить, используя `$model->save()`.
В базе появится запись:

|id |name|age|
|---|----|---|
|0f8169f8-ffb6-4801-8791-8008476acbeb|Sasha|25|


Для того, что-бы найти модель, можно воспользоваться методами для поиска, объявленными в классе `Model`. Давайте попробуем найти сохраненную модель:

```php
$findModelById = User::findById(1);
echo $findModelById->name; // возвращает 'Sasha'
echo $findModelById->age; // возвращает '25'
echo $findModelById->getId(); // возвращает '1'

$findModelByIds = User::findByIds([1, 2, 3, 4]);
echo var_dump($findModelByIds); // возвращает array(1) { [1]=> object(Leadvertex\Plugin\Components\User) }
echo $findModelById[1]->name; // возвращает 'Sasha'
echo $findModelById[1]->age; // возвращает '25'
echo $findModelById[1]->getId(); // возвращает '1'

$findModelByCondition = User::findByCondition(['name' => 'Sasha']);
echo var_dump($findModelByCondition); // возвращает array(1) { [1]=> object(Leadvertex\Plugin\Components\User) }
echo $findModelByCondition[1]->name; // возвращает 'Sasha'
echo $findModelByCondition[1]->age; // возвращает '25'
echo $findModelByCondition[1]->getId(); // возвращает '1'
```

Подробнее об этих методах и их особенностях в соответствующем [разделе документации](#findMethod).

### Реализация модели `Shipment`<a name="Shipment"></a>

В качестве примера, напишем класс `Shipment`, у которой, есть два поля: `$address` и `$postcode`:
```php
class Shipment extends Model implements \Leadvertex\Plugin\Components\Db\PluginModelInterface
{

    public string $address;
    public string $postcode;

    public function __construct(string $address, string $postcode)
    {
        $this->postcode = $postcode;
        $this->address = $address;
    }

    public function setId($uuid) {
        $this->id = $uuid;
    }
    
    public function getAddress(): string
    {
        return $this->address;
    }

    public function getPostcode(): string
    {
        return $this->postcode;
    }

    public static function schema(): array
    {
        return [
            'address' => ['VARCHAR(255)'],
            'postcode' => ['VARCHAR(255)'],
        ];
    }
}
```
Класс должен наследоваться от `Model` и реализовывать интерфейс [`\Leadvertex\Plugin\Components\Db\PluginModelInterface`](#PluginModelInterface).
В `Model`, для [`PluginModelInterface`](#PluginModelInterface) создает дополнительные поля, а именно:
- `companyId`
- `pluginAlias`
- `pluginId`

Обратите внимание, что в `schema()`, мы снова не объявляем `id`, так же как и `companyId`, `pluginAlias` с `pluginId`. Они будут добавлены автоматически.
Пример записи модели `Shipment` в базу и чтения из нее:
```php
Connector::config(new Medoo([
    'database_type' => 'sqlite',
    'database_file' => __DIR__ . '/newDB.db'
]));
$companyId = 1;
$pluginAlias = 'user';
$pluginId = 1;
$reference = new \Leadvertex\Plugin\Components\Db\Components\PluginReference($companyId, $pluginAlias, $pluginId);
Connector::setReference($reference);

$command = new CreateTablesCommand();
$tester = new CommandTester($command);
$tester->execute([]);

$shipmentModel = new Shipment('City', '123456');
$shipmentModel->setId(1);
$shipmentModel->save();

$findModel = Shipment::findById(1);
echo $findModel->getAddress(); // возвращает 'City'
echo $findModel->getPostcode(); // возвращает '123456'
```

Аналогично примеру с `User`, инициализируем бд и создаем таблицу в ней, для нашей модели. Но теперь еще и устанавливаем ссылку на плагин.
Делаем это при помощи статичного метода `setReference` в классе `Connector`. Передаем в него объект `\Leadvertex\Plugin\Components\Db\Components\PluginReference`, который в себе содержит три поля:
- `companyId` - Идентификатор компании, которая использует плагин.
- `pluginAlias` - Псевдоним плагина(от чьего имени исполняется)
- `pluginId` - Идентификатор плагина

Сохранение и поиск, выполняются аналогично.
Однако разница есть, а именно в содержимом базы:

|companyId|pluginAlias|pluginId|id |address|postcode|
|---------|-----------|--------|---|-------|--------|
|1|user|1|1|City|123456|

В таблице видно, что в базе модель, помимо, добавленных нами `address` и `postcode`, содержит дополнительные столбцы, как уже упоминалось, они добавляются автоматически. 

Давайте, еще раз, сохраним `$postModel` в базу, предварительно изменим ссылку на плагин:
```php
Connector::setReference(new PluginReference(2, $pluginAlias, $pluginId));
$postModel->save();
```

После этого в базе появится запись, в которой отличается только `companyId`, который мы изменили в `setReference`:

|companyId|pluginAlias|pluginId|id |address|postcode|
|---------|-----------|--------|---|-------|--------|
|1|user|1|1|City|123456|
|2|user|1|1|City|123456|

Модель сохранялась одна и та же, однако, в базе, `companyId` у них разные.

Давайте попробуем найти сохраненную модель:

```php
$findModelById = Shipment::findById(1);
echo $findModelById->address; // возвращает 'City'
echo $findModelById->postcode; // возвращает '123456'
echo $findModelById->getId(); // возвращает '1'

$findModelByIds = Shipment::findByIds([1, 2, 3, 4]);
echo var_dump($findModelByIds); // возвращает array(1) { [1]=> object(Leadvertex\Plugin\Components\User) }
echo $findModelById[1]->address; // возвращает 'City'
echo $findModelById[1]->postcode; // возвращает '123456'
echo $findModelById[1]->getId(); // возвращает '1'

$findModelByCondition = Post::findByCondition(['name' => 'Sasha']);
echo var_dump($findModelByCondition); // возвращает array(1) { [1]=> object(Leadvertex\Plugin\Components\User) }
echo $findModelByCondition[1]->name; // возвращает 'City'
echo $findModelByCondition[1]->age; // возвращает '123456'
echo $findModelByCondition[1]->getId(); // возвращает '1'
```
На первый взгляд, поиск осуществляется аналогично прошлому примеру с классом `User`, однако разница есть, так как находится именно та модель, для которой ссылка на плагин соответствует установленной в `Connector::setReference()`.
То есть, в нашем случае, та, у которой в базе `$companyId = 2`.
Происходит так из-за того, что для [`PluginModelInterface`](#PluginModelInterface), в качестве уникального идентификатора служат поля
`companyId + pluginAlias + pluginId + id` и при выполнении записи или чтения модели, данные поля подставляются автоматически. Необходимо это для, того, что бы автоматически предотвращать случайный доступ к чужим данным(другой компании или пользователя).

Что произойдет, если попробовать удалить найденную модель? 
```php
$findModelById = Shipment::findById(1);
$findModelById->delete();
```
В базе:

|companyId|pluginAlias|pluginId|id |address|postcode|
|---------|-----------|--------|---|-------|--------|
|1|user|1|1|City|123456|

То есть удалилась модель с `id = 1`, но только для компании с `companyId = 2`. Данный другой компании не изменились.

### Реализация модели `Settings`<a name="settings"></a>

В качестве примера, напишем класс `Settings`, у которой, есть два поля: `$deliveryType` и `$packType`:
```php
class Settings extends Model implements \Leadvertex\Plugin\Components\Db\SinglePluginModelInterface
{

    public string $deliveryType;

    public string $packType;

    /**
     * @inheritDoc
     */
    public static function schema(): array
    {
        return [
            'deliveryType' => ['VARCHAR(255)'],
            'packType' => ['VARCHAR(255)'],
        ];
    }
}
```
Класс должен наследоваться от `Model` и реализовывать интерфейс [`\Leadvertex\Plugin\Components\Db\SinglePluginModelInterface`](#SinglePluginModelInterface).
Аналогично прошлым примерам, пишем метод `schema()`. Вы могли заметить, что в данном примере не инициализируется поле `id`, происходит так специально, так как объект данного класса может быть только один в базе.

Давайте попробуем записать модель `Post` в базу, после чего, найдем ее и изменим:

```php
Connector::config(new Medoo([
    'database_type' => 'sqlite',
    'database_file' => __DIR__ . '/newDB.db'
]));
$companyId = 1;
$pluginAlias = 'user';
$pluginId = 1;
Connector::setReference(new PluginReference($companyId, $pluginAlias, $pluginId));

$command = new CreateTablesCommand();
$tester = new CommandTester($command);
$tester->execute([]);

$settingModel = new Setting();
$settingModel->deliveryType = 'Посылка до 10 кг';
$settingModel->packType = 'Коробка "S"';
$settingModel->save();

$findModel = Setting::find();
echo $findModel->deliveryType; // возвращает 'Посылка до 10 кг'
echo $findModel->packType; // возвращает 'Коробка "S"'

$findModel = Settings::find();
$findModel->deliveryType = 'Посылка до 5 кг';
$findModel->save();

echo Settings::find()->deliveryType; // возвращает 'Посылка до 5 кг'
```

Как видно в примере, поиск модели осуществляется с помощью метода `find()`, он не принимает ни каких параметров, так как в базе может существовать только один объект данного класса, для каждого набора `companyId + pluginAlias + pluginId + id`. То есть, если в `Connector::setReference`, передать `PluginReference`, с другим набором `companyId`, `pluginAlias`, `pluginId`, после чего, сохранить модель, то в базе, будет создана еще одна запись, соответствующая текущим `companyId + pluginAlias + pluginId + id`.

## Схема <a name="schema"></a>

Схема - это массив, содержащий в себе название поля(индекс) и его тип(значение).
Пример схемы:
```php
[
    'name' => ['VARCHAR(255)'],
    'age' => ['INT'],
    'weight' => ['FLOAT']
];
```
Тип поля может быть любой, поддерживаемый ваше базой данных.

## Методы для поиска моделей <a name="findMethod"></a>

Есть 4 метода для поиска:

- `public static function findById(string $id): ?self` метод принимает `$id`, и возвращает найденную модель.
- `public static function findByIds(array $ids): array` метод принимает на вход массив `$ids` и возвращает массив найденных моделей.
- `public static function findByCondition(array $where): array` метод принимает массив `$where` и возвращает массив найденных моделей.
- `public static function find(): ?Model` - ничего не принимает и возвращает одну модель, может использоваться только для модели, которые имеют один экземпляр и реализующей [`SinglePluginModelInterface`](#SinglePluginModelInterface).

### Массив `$where`

Это массив условий для поиска. Подробнее о синтаксисе `where` в [документации `Medoo`](https://medoo.in/api/where).

Приведем несколько примеров использования:

Пусть в таблице есть несколько моделей `User`
|id |name|age|
|---|----|---|
|0f8169f8-ffb6-4801-8791-8008476acbeb|Sasha|25|
|750cb54c-c35e-4e11-a9cd-37559cce7a0c|Marina|25|
|7748576c-8d8f-4d70-8fa8-bc1a4cb78f9f|Viktoria|18|
|f81c1ccb-72c4-4e97-91e4-8418320a43eb|Daria|38|
|31fa349b-31f2-4947-80ea-c80a201118ec|Dima|40|
 
```php
$model = User::findByCondition(['name' => 'Marina'])
foreach $models as $model {
   echo $model->name; // возвращает 'Marina'
   echo $model->age; // возвращает '25'
   echo $model->getId(); // возвращает '750cb54c-c35e-4e11-a9cd-37559cce7a0c'
}

$models = User::findByCondition(['age' => '25'])
foreach $models as $model {
   echo $model->name; // возвращает 'Marina' / 'Sasha'
   echo $model->age; // возвращает '25' / '25`
   echo $model->getId(); // возвращает '750cb54c-c35e-4e11-a9cd-37559cce7a0c' / `0f8169f8-ffb6-4801-8791-8008476acbeb`
}

$models = User::findByCondition(['age[>]' => '30'])
foreach $models as $model {
   echo $model->name; // возвращает 'Daria' / 'Dima'
   echo $model->age; // возвращает '38' / '40`
   echo $model->getId(); // возвращает 'f81c1ccb-72c4-4e97-91e4-8418320a43eb' / `31fa349b-31f2-4947-80ea-c80a201118ec`
}
```

### Особенности поиска классов плагина

У классов плагина, которые реализуют [`PluginModelInterface`](#PluginModelInterface) или [`SinglePluginModelInterface`](#SinglePluginModelInterface), как уже говорилось, автоматически добавляются поля `companyId`, `pluginAlias` и `pluginId`.
При выполнении поиска, даные поля подставляются в каждый запрос, за счет этого, осуществляется безопасное взаимодействие с данными и исключается возможность получить доступ к чужим данным.

### Особенности применения метода `find()`

Метод `find()` позволяет найти модель класса, объект которого может существовать в единичном экземпляре(в прим. `Settings`). Потому, что объект может быть только один, не требуется передавать `$id` или другую информацию о нем, так как поиск осуществляется по полям `companyId`, `pluginAlias` и `pluginId`. 
По этой причине, для подобных классов, стоит использовать только метод `find()`, как наиболее удобный. 
Учитывая, что остальные классы, которые могут иметь множество экземпляром(в прим. `User` и `Post`), не могут быть найдены только по полям `companyId`, `pluginAlias` и `pluginId`, использования метода `find()` с такими моделями невозможно.

## Реализация сложных классов

Не редка ситуация, когда тип одного из полей вашего класса является сложным. Например `json` или объект другого класса. Для записи и чтения такого поля, необходимо выполнить определенные преобразования в тип, поддерживаемый бд. Приведем примеры реализации подобных классов.

Допустим, у нас есть класс `PostOffice`:
```php
class PostOffice
{

    private string $address;
    private string $postcode;

    public function __construct(string $address, string $postcode)
    {
        $this->postcode = $postcode;
        $this->address = $address;
    }
    
    public function getPostcode(): string
    {
        return $this->postcode;
    }

    public function getAddress(): string
    {
        return $this->address;
    }
}
```
Мы хотим сохранять его:
```php
class Shipment extends Model implements PluginModelInterface
{

    public PostOffice $postOffice;

    public function setId($id)
    {
        $this->id = $id;
    }

    protected static function beforeWrite(array $data): array
    {
        $data['postOffice'] = serialize($data['postOffice']);
        return $data;
    }

    protected static function afterRead(array $data): array
    {
        $data['postOffice'] = unserialize($data['postOffice']);
        return $data;
    }

    public static function schema(): array
    {
        return [
            'postOffice' => ['VARCHAR(255)'],
        ];
    }
}
```

Как видно в примере, мы переопределили два метода `beforeWrite` и `afterRead`.
Метод `beforeWrite` выполняется перед записью, а метод `afterRead` сразу после чтения.
Оба метода принимают на вход массив $data, в котором содержатся все поля класса и возвращают его же.

Давайте попробуем записать модель в базу:

```php
Connector::config(new Medoo([
    'database_type' => 'sqlite',
    'database_file' => __DIR__ . '/newDB.db'
]));
$companyId = 1;
$pluginAlias = 'user';
$pluginId = 1;
Connector::setReference(new PluginReference($companyId, $pluginAlias, $pluginId));

$command = new CreateTablesCommand();
$tester = new CommandTester($command);
$tester->execute([]);

$postModel= new Post();
$postModel->postOffice = new PostOffice('City', '123456');
$id = Uuid::uuid4();
$postModel->setId($id);
$postModel->save();
```

В базе:

|companyId|pluginAlias|pluginId|id |postOffice|
|---------|-----------|--------|---|-------|
|1|user|1|df835626-b130-4f59-9363-71caef0ec2ad|O:39:"Leadvertex\Plugin\Components\PostOffice":2:{s:48:" Leadvertex\Plugin\Components\PostOffice address";s:4:"City";s:49:" Leadvertex\Plugin\Components\PostOffice postcode";s:6:"123456";}|

А теперь найдем ее:
```php
$findModel = Shipment::findById($id);
$postOffice = $findModel->postOffice;
echo $postOffice->getAddress(); // возвращает 'City'
echo $postOffice->getPostcode(); // возвращает '123456'
```

Попробуем еще раз сохранить класс `PostOffice`, но теперь в формате json:

```php
class Shipment extends Model implements PluginModelInterface
{

    public PostOffice $postOffice;

    /**
     * @param PostOffice $postOffice
     */

    public function setPostOffice(PostOffice $postOffice): void
    {
        $this->postOffice = $postOffice;
    }

    public function setId($id)
    {
        $this->id = $id;
    }


    public function getPostcode(): string
    {
        return $this->postOffice->getPostcode();
    }

    public function getAddress(): string
    {
        return $this->postOffice->getAddress();
    }

    public static function schema(): array
    {
        return [
            'postOffice' => ['VARCHAR(255)'],
        ];
    }

    protected static function beforeWrite(array $data): array
    {
        $postOffice = $data['postOffice'];
        $data['postOffice'] = json_encode(self::postOfficeToArray($postOffice));
        return $data;
    }

    protected static function afterRead(array $data): array
    {
        $postArray = json_decode($data['postOffice'], true);
        $data['postOffice'] = new PostOffice($postArray['address'], $postArray['postcode']);
        return $data;
    }

    private static function postOfficeToArray(PostOffice $postOffice): array
    {
        return ['address' => $postOffice->getAddress(), 'postcode' => $postOffice->getPostcode()];
    }
}
```
Запишем модель в базу:

```php
Connector::config(new Medoo([
    'database_type' => 'sqlite',
    'database_file' => __DIR__ . '/newDB.db'
]));
$companyId = 1;
$pluginAlias = 'user';
$pluginId = 1;
Connector::setReference(new PluginReference($companyId, $pluginAlias, $pluginId));

$command = new CreateTablesCommand();
$tester = new CommandTester($command);
$tester->execute([]);

$postOffice = new PostOffice('City', '123456');
$shipmentModel = new Shipment();
$id = Uuid::uuid4();
$shipmentModel->setId($id);
$shipmentModel->setPostOffice($postOffice);
$shipmentModel->save();
```

В базе:

|companyId|pluginAlias|pluginId|id |postOffice|
|---------|-----------|--------|---|-------|
|1|user|1|1df95f06-c881-43fa-8cf6-6cd1c9e01f70|{"address":"City","postcode":"123456"}|

И найдем ее:
```php
$findModel = Post::findById($id);
echo $findModel->getAddress(); // возвращает 'City'
echo $findModel->getPostcode(); // возвращает '123456'
```

## Класс Model<a name="Model"></a>

Это класс, который позволяет сохранять объекты дочерних классов в базу данных.
Для этого в нем реализованы методы:
- `public function getId(): string`
- `public function save(): void`
- `public function delete(): void`
- `public function isNewModel(): bool`
- `protected function beforeSave(bool $isNew): void`
- `protected function afterFind(): void`
- `public static function findById(string $id): ?self`
- `public static function findByIds(array $ids): array`
- `public static function findByCondition(array $where): array`
- `public static function find(): ?Model`
- `public static function tableName(): string`
- `abstract public static function schema(): array;`
- `public static function freeUpMemory(): void`
- `protected static function afterRead(array $data): array`
- `protected static function beforeWrite(array $data): array`
- `protected static function db(): Medoo`

### Отличие методов `beforeWrite`, `beforeSave` и `afterRead`, `afterFind`

Методы `beforeSave` и `afterFind` ничего не возвращают, в отличие от рассмотренных выше `beforeWrite` и `afterRead`. Данные методы можно переопределить для выполнения любого, необходимого кода.
При выполнении метода `save` или одного из `find`, сначала вызывается `beforeWrite` или `afterRead`, после чего `beforeSave` или `afterFind`, соответственно.

### Метод tableName
Данный метод является статическим и возвращает имя таблицы, в которой хранятся объекты класса.

### Метод freeUpMemory

//todo

## Класс Connector<a name="Connector"></a>

Это класс, который позволяет установить соединение с базой данных.
Для этого в нем реализованы методы:
- `public static function config(Medoo $medoo): void`
- `public static function db(): Medoo`
- `public static function hasReference(): bool`
- `public static function getReference(): PluginReference`
- `public static function setReference(PluginReference $reference)`

### Метод config
Данный метод принимает объект класса `Medoo` [Документация Medoo](https://medoo.in/api/new) и используется для инициализации базы, как в примерах выше.

### Метод setReference
Данный метод принимает объект класса [`PluginReference`](#PluginReference) и используется для создания ссылки на плагин, как в примерах выше.

## Класс PluginReference<a name="PluginReference"></a>

Это класс, который позволяет установить ссылку на плагин.
Метод принимает три поля в конструктор:
- `companyId` - Идентификатор компании, которая использует плагин.
- `pluginAlias` - Псевдоним плагина(от чьего имени исполняется)
- `pluginId` - Идентификатор плагина
Данный класс используется в [`Connector`](#Connector).