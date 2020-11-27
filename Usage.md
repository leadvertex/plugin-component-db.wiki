## С чего начать?

### Модель

Модель - это класс, который наследуется от класса [`\Leadvertex\Plugin\Components\Db\Model`](#Model) и позволяет сохранять поля класса в базу.
Существует три возможных сценария использования:
- для любого класса(ниже пример [`User`](#user))
- для классов плагина(ниже пример [`Post`](#post))
- для классов плагина, которые имеют один экземпляр(ниже пример [`Settings`](#settings))

Давайте напишем модели для каждого из сценариев.

### Реализация модели `User`<a name="user"></a>

В качестве примера, напишем класс `User`, у которой, есть два поля: `$name` и `$age`:
```
class User extends Model
{
    public string $name;
    public int $age;

    public function setId($uuid) {
        $this->id = $uuid;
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
Как вы могли заметить, мы написали метод `public static function schema(): array.
Данный метод, возвращает схему, по которой будет создана таблица в базе.
В ней должны содержаться все поля класса, которые необходимо записывать в базу. Подробнее о схеме в соответствующем разделе.
Так же, мы инициализируем поле `$id`, которое объявлено в классе [`Model`](#Model).
Обратите внимание, что поле `id` не было добавлено в схему. Сделано это намерено, так как оно добавится автоматически.
Рекомендуется, в `$id` передавать с генерированный `uuid`, например, при помощи `Ramsey\Uuid\`

Пример записи модели `User` в базу и чтения из нее:

```
Connector::config(new Medoo([
    'database_type' => 'sqlite',
    'database_file' => __DIR__ . '/newDB.db'
]));

$command = new CreateTablesCommand();
$tester = new CommandTester($command);
$tester->execute([]);

$model = new User();
$model->name = 'Sasha';
$model->age = 25;
$id = $model->getId();
$model->save();

$findModel = User::findById($id);
echo $findModel->name; // возвращает 'Sasha'
echo $findModel->age; // возвращает '25'
```
В примере, мы сначала инициализируем базу, при помощи класса `Connector`. Для этого, используем статичный метод `config`, в который передаем объект класса `Medoo`. [Документация Medoo](https://medoo.in/api/new).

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


Для того, что-бы найти модель, можно воспользоваться одним из методов `find`, объявленных в классе `Model`. Подробнее об этих методах и их особенностях в соответствующем разделе.

### Реализация модели `Post`<a name="post"></a>

Класс `Model` сам использует [`ModelInterface`](#ModelInterface) и практически полностью реализует его.

Поэтому, в примере выше, реализуя класс `User`, использующий [`ModelInterface`](#ModelInterface), мы не указывали явно, что используем его.

Для остальных интерфейсов, необходимо явно указывать какой конкретно интерфейс ваш класс реализует, например: `class Post extends Model implements PluginModelInterface`.

В качестве примера, напишем класс `Post`, у которой, есть два поля: `$address` и `$postcode`:
```
class Post extends Model implements PluginModelInterface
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

    /**
     * @inheritDoc
     */
    public static function schema(): array
    {
        return [
            'address' => ['VARCHAR(255)'],
            'postcode' => ['VARCHAR(255)'],
        ];
    }
    
    public function getAddress(): string
    {
        return $this->address;
    }

    public function getPostcode(): string
    {
        return $this->postcode;
    }
}
```

Класс реализующий интерфейс [`PluginModelInterface`](#PluginModelInterface), не сильно отличается от реализации [`ModelInterface`](#ModelInterface).
Так происходит, из-за того, что [`PluginModelInterface`](#PluginModelInterface) наследуется от [`ModelInterface`](#ModelInterface) и не объявляет своих методов.
Единственное отличие, только в названии. Однако, именно из-за этого, данный интерфейс удобно использовать для плагинов.
Класс `Model`, отличает [`PluginModelInterface`](#PluginModelInterface) и для него создает дополнительные поля, а именно:
- `companyId`
- `pluginAlias`
- `pluginId`

Пример записи модели `Post` в базу и чтения из нее:
```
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

$postModel = new Post('City', '123456');
$postModel->setId(1);
$postModel->save();

$findModel = SimplePost::findById(1);
echo $findModel->getAddress(); // возвращает 'City'
echo $findModel->getPostcode(); // возвращает '123456'
```

Аналогично примеру с `User`, инициализируем бд и создаем таблицу в ней, для нашей модели. Но теперь еще и устанавливаем ссылку на плагин.
Делаем это при помощи статичного метода `setReference` в классе `Connector`. Передаем в него объект `PluginReference`, который в себе содержит три поля:
- `companyId` - Идентификатор компании, которая использует плагин.
- `pluginAlias` - Псевдоним плагина(от чьего имени исполняется)
- `pluginId` - Идентификатор плагина

Сохранение и поиск, выполняются аналогично.
Однако разница есть, а именно в содержимом базы:

|companyId|pluginAlias|pluginId|id |address|postcode|
|---------|-----------|--------|---|-------|--------|
|1|user|1|1|City|123456|

В таблице видно, что в базе модель, помимо, добавленных нами `address` и `postcode`, содержит дополнительные столбцы. Они добавляются автоматически. 

Давайте, еще раз, сохраним `$postModel` в базу, предварительно изменим ссылку на плагин:
```
Connector::setReference(new PluginReference(2, $pluginAlias, $pluginId));
$postModel->save();
```

После этого в базе появится запись, которая отличается только `companyId`, который мы изменили в `setReference`:

|companyId|pluginAlias|pluginId|id |address|postcode|
|---------|-----------|--------|---|-------|--------|
|1|user|1|1|City|123456|
|2|user|1|1|City|123456|

Модель сохранялась одна и та же, однако, в базе, `companyId` у них разные.
И если, попробовать найти модель, то найдена будет та, для которой ссылка на плагин соответствует установленной в `Connector::setReference()`.
То есть, в нашем случае, ту, у которой в базе `$companyId = 2`.
Происходит так из-за того, что для [`PluginModelInterface`](#PluginModelInterface), в качестве уникального идентификатора служат поля
`companyId + pluginAlias + pluginId + id` и при выполнении записи или чтения модели, данные поля подставляются автоматически. Необходимо это для, того, что бы отличать схожие данные, для разных компаний и пользователей плагина, а так же для того, что бы автоматически предотвращать случайный доступ к чужим данным(другой компании или пользователя).


### Реализация модели `Settings`<a name="settings"></a>


