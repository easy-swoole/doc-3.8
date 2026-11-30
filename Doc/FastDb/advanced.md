# 转换与关联

本章以 FastDb `3.1.4` 为准。先按[实体与字段映射](/FastDb/entity.md)创建 `users` 表、`App\Model\User`，并按[连接配置](/FastDb/connection.md)注册连接。下面的字段示例需要在原有 `User` 类中**替换或新增**对应属性，不是创建多个同名实体类。代码块中的 `use` 导入语句应放在 PHP 文件的 `namespace` 后、类声明前；属性和方法放在类的大括号内。

## 转换在什么时候发生

`#[Property(convertObject: ...)]` 支持以下转换类型：

| 方式 | 实体属性 | 输入时 | `toArray()`、插入、更新时 |
| --- | --- | --- | --- |
| `ConvertBeanInterface` | 自定义值对象或转换器 | 调用 `toObject()` | 调用 `toValue()` |
| `SplBean` 子类 | JSON 对象 | 从数组或 JSON 构造 Bean | 调用 `__toString()` |
| 原生 BackedEnum | int/string 枚举 | 按 backing value 映射 | 输出枚举的 `value` |

数据库查询结果、构造函数中的数据和 `setData()` 都会经过输入转换。实体的 `toArray()` 使用**输出转换值**，不等于转换对象自己的 `toArray()`。`update()` 比较转换后的数据库值，因此对象内部修改也能被识别，成功保存后不会反复更新未变化字段。

## JSON 数组：ConvertList

示例表已有 `tags JSON DEFAULT NULL`。在 `App/Model/User.php` 中，把原来的 `public ?string $tags;` **替换**成：

```php
use EasySwoole\FastDb\Convert\ConvertList;
use EasySwoole\FastDb\Attributes\Property;

// 放在 User 类内，不能与原来的 string $tags 并存。
#[Property(convertObject: ConvertList::class)]
public ?ConvertList $tags;
```

读取、修改和保存：

```php
use App\Model\User;

$user = User::findRecord(1);
if ($user === null) {
    throw new \RuntimeException('User not found');
}

// 数据库 tags = '["php"]' 时，实体里是 ConvertList 对象。
$user->tags ??= new ConvertList([]); // 数据库为 NULL 时，先创建空列表。
$user->tags->append('swoole');
var_dump($user->tags->has('php', true)); // true
var_dump($user->tags->length());          // 2
var_dump($user->tags->first());           // 'php'
var_dump($user->tags->toArray());         // ['php', 'swoole']
var_dump($user->tags->toValue());         // '["php","swoole"]'

if (!$user->update()) {
    throw new \RuntimeException('Save tags failed');
}
var_dump($user->toArray()['tags']);       // '["php","swoole"]'，不是 PHP 数组。
```

`ConvertList::toObject()` 接受 JSON 字符串或 PHP 数组；`append(null)` 不追加。从连续列表删除元素后会重新编号，JSON 保持数组形式。原数据使用字符串键或稀疏整数键时，普通列表保留剩余键，JSON 可能呈现对象形式。类型化列表的 `toValue()` 始终整理为 JSON 数组。

```php
$user->tags->remove('php', true);
$user->update(); // 原来的连续列表无需手动重新编号。
```

SQL `NULL` 和 JSON 空数组是两种值：

```php
$user->setData(['tags' => null]);
$user->update(); // SQL NULL。

$user->tags = new ConvertList([]);
$user->update(); // JSON []。
```

可空属性收到 `null` 会保持 `null`；非可空 `ConvertList` 属性收到 `null` 时，转换器会生成空列表。

## JSON 对象：SplBean

如果 JSON 列保存一个结构化对象，可以继承 `SplBean`。先给示例表增加字段：

```sql
ALTER TABLE users ADD COLUMN profile JSON DEFAULT NULL;
```

新建 `App/Model/Profile.php`：

```php
<?php

namespace App\Model;

use EasySwoole\Spl\SplBean;

class Profile extends SplBean
{
    public string $nickname = '';
    public ?string $city = null;
}
```

在 `User` 类中增加：

```php
#[Property(convertObject: Profile::class)]
public ?Profile $profile;
```

```php
$user = User::findRecord(1);
if ($user === null) {
    throw new \RuntimeException('User not found');
}

$user->setData(['profile' => ['nickname' => '小明', 'city' => '杭州']]);
$user->update();
$user->profile->city = '上海';
$user->update(); // Bean 内部变化也会写入。

var_dump($user->profile->toArray()); // ['nickname' => '小明', 'city' => '上海']
var_dump($user->toArray()['profile']); // JSON 字符串。
```

FastDb 从 JSON 字符串或数组恢复 `SplBean`，写入数据库和比较变化时通过 `__toString()` 输出 JSON 字符串。

## JSON 对象数组：类型化 ConvertList

FastDb `3.1.4` 的 `ConvertList` 可以通过 `itemClass()` 指定列表元素的 Bean 类型。先增加列：

```sql
ALTER TABLE users ADD COLUMN contacts JSON DEFAULT NULL;
```

新建 `App/Model/Contact.php`：

```php
<?php

namespace App\Model;

use EasySwoole\Spl\SplBean;

class Contact extends SplBean
{
    public string $name = '';
    public string $phone = '';
}
```

新建 `App/Model/ContactList.php`：

```php
<?php

namespace App\Model;

use EasySwoole\FastDb\Convert\ConvertList;

class ContactList extends ConvertList
{
    protected static function itemClass(): ?string
    {
        return Contact::class;
    }
}
```

在 `User` 类中增加：

```php
#[Property(convertObject: ContactList::class)]
public ?ContactList $contacts;
```

```php
$user = User::findRecord(1);
if ($user === null) {
    throw new \RuntimeException('User not found');
}

// setData() 接受数组或 JSON 字符串，元素自动转为 Contact。
$user->setData(['contacts' => [['name' => '张三', 'phone' => '13800000000']]]);
$user->contacts->first()->phone = '13900000000';
$user->contacts->append(['name' => '李四', 'phone' => '13700000000']);
$user->contacts->append(new Contact(['name' => '王五', 'phone' => '13600000000']));
$user->update();

var_dump($user->contacts->first() instanceof Contact); // true
var_dump($user->contacts->length());                   // 3
var_dump($user->contacts->toArray()[0]->phone);       // '13900000000'
```

数据库中的内容类似：

```json
[{"name":"张三","phone":"13900000000"},{"name":"李四","phone":"13700000000"},{"name":"王五","phone":"13600000000"}]
```

`$user->contacts->toArray()` 返回 `Contact` 对象数组，而 `toValue()` 和 `$user->toArray()['contacts']` 返回 JSON 字符串。类型化列表删除元素后会重新排列键，仍输出 JSON 数组；`append()` 只接受元素数组或 `Contact` 对象，其他类型抛出 `InvalidArgumentException`。`itemClass()` 也可指定 `SplBean` 子类。

## 列表内嵌套 Bean

联系人内部还可有结构化地址，仍使用 `contacts` JSON 列，不需要单独的 `address` 数据库列。新建 `App/Model/ContactAddress.php`：

```php
<?php

namespace App\Model;

use EasySwoole\Spl\SplBean;

class ContactAddress extends SplBean
{
    public string $city = '';
}
```

在 `Contact` 类中保留 `name`、`phone`，增加：

```php
use EasySwoole\Spl\Attribute\ConvertBean as NestedBean;

#[NestedBean(ContactAddress::class)]
public ?ContactAddress $address;
```

这里的 `#[NestedBean]` 来自 `easyswoole/spl`，用于 Bean 的内部属性；实体的数据库字段仍使用 FastDb `#[Property]`。

```php
$user->setData(['contacts' => [
    ['name' => '张三', 'phone' => '13800000000', 'address' => ['city' => '杭州']],
]]);
$user->contacts->first()->address->city = '上海';
$user->update();

var_dump($user->contacts->first()->address instanceof ContactAddress); // true
```

数据库中保存的 JSON 形如 `[{"name":"张三","phone":"13800000000","address":{"city":"上海"}}]`。嵌套 Bean 的修改同样参与变更比较。

## 日期时间：ConvertDateTime

示例表已有 `created_at DATETIME NOT NULL`。在 `User` 类中，把原来的 `public string $created_at;` **替换**为：

```php
use EasySwoole\FastDb\Convert\ConvertDateTime;

#[Property(convertObject: ConvertDateTime::class)]
public ConvertDateTime $created_at;
```

```php
$user = User::findRecord(1);
if ($user === null) {
    throw new \RuntimeException('User not found');
}

echo $user->created_at->format('Y-m-d');
$user->created_at->modify('+1 day');
$user->update();
```

`toObject()` 接受日期字符串、`DateTimeInterface`、整数 Unix 时间戳或 `null`；已有日期对象会复制，避免共享可变实例。非可空属性初始化时以 `null` 调用转换器，会得到当前时间。`toValue()` 通常输出 `Y-m-d H:i:s`，有微秒时输出 `Y-m-d H:i:s.u`；如需保留微秒，数据库列应使用 `DATETIME(6)`。MySQL `DATETIME` 不存时区，请统一 PHP 与数据库时区；空字符串和非法 MySQL 日期（包括零日期）会抛异常。

3.1.4 对标准 MySQL 日期字符串校验后直接保留解析实例，保持默认时区和微秒精度。例如：

```php
$date = ConvertDateTime::toObject('2026-11-20 12:34:56.123456');
echo $date->toValue(); // 2026-11-20 12:34:56.123456
```

如果数据库列允许 `NULL`，属性可声明为 `?ConvertDateTime`；此时 `setData(['created_at' => null])` 会写入 SQL `NULL`，不会转换成当前时间。

## 日期与时间戳

MySQL `DATE` 列可用 `ConvertDate`，解析后时分秒归零，输出 `Y-m-d`。保存 Unix 秒级整数的列可用 `ConvertTimestamp`，输出整数时间戳。以下声明用于实体属性，数据库需先有对应列。

```php
use EasySwoole\FastDb\Convert\ConvertDate;
use EasySwoole\FastDb\Convert\ConvertTimestamp;

#[Property(convertObject: ConvertDate::class)]
public ?ConvertDate $birthday;

#[Property(convertObject: ConvertTimestamp::class)]
public ?ConvertTimestamp $login_at;
```

`ConvertTimestamp::toObject()` 接受整数、纯整数字符串、日期字符串或 `DateTimeInterface`。日期字符串没有时区时使用 PHP 默认时区，输出通过 `toValue()` 读取。

## 原生枚举

PHP 原生的 int/string BackedEnum 可以直接用于 `convertObject`。例如将下面的枚举保存在 `App/Model/UserStatus.php`，并在数据库中增加对应的 `status` 整数列或使用现有列：

```php
<?php

namespace App\Model;

enum UserStatus: int
{
    case Disabled = 0;
    case Enabled = 1;
}
```

在实体中声明：

```php
#[Property(convertObject: UserStatus::class)]
public UserStatus $status = UserStatus::Enabled;
```

数据库值按枚举映射，输出和写入使用枚举的 backing value。非可空枚举没有默认值时保持未初始化，须由构造数据或 `setData()` 赋值。需要处理未知值或使用自定义映射时，实现下面的 `ConvertBeanInterface`。

## 自定义转换：枚举

数据库保存数字、业务代码使用枚举时，可以实现 `ConvertBeanInterface`。先增加示例列：

```sql
ALTER TABLE users
    ADD COLUMN sex TINYINT UNSIGNED NOT NULL DEFAULT 0 COMMENT '0未知 1男性 2女性';
```

新建 `App/Model/SexEnum.php`：

```php
<?php

namespace App\Model;

use EasySwoole\Spl\AbstractInterface\ConvertBeanInterface;

enum SexEnum: int implements ConvertBeanInterface
{
    case UNKNOWN = 0;
    case MALE = 1;
    case FEMALE = 2;

    public static function toObject(mixed $data): object
    {
        return self::tryFrom((int) $data) ?? self::UNKNOWN;
    }

    public function toValue(): int
    {
        return $this->value;
    }
}
```

在 `User` 类中增加：

```php
#[Property(convertObject: SexEnum::class)]
public SexEnum $sex = SexEnum::UNKNOWN;
```

```php
$user = User::findRecord(1);
if ($user === null) {
    throw new \RuntimeException('User not found');
}

// 数据库 sex=1，驱动也可能返回字符串 '1'。
var_dump($user->sex === SexEnum::MALE); // true
$user->sex = SexEnum::FEMALE;
$user->update();                       // 数据库写入 2。
var_dump($user->toArray()['sex']);     // 2

$user->setData(['sex' => 1]);
var_dump($user->sex === SexEnum::MALE); // true
```

`toObject()` 必须返回对象，通常与属性声明类型一致；`toValue()` 返回可写入数据库的值。非可空转换属性初始化时可能把默认值或 `null` 传给转换器，应明确处理。上例把未知值转成 `UNKNOWN`；若需严格拒绝非法数据库值，可抛异常。`setData()` 收到已是目标类型的对象时不重复转换。

## JSON 转换失败

`SplBean` 字段和 `ConvertList` 的 JSON 解析使用 `JSON_THROW_ON_ERROR`。空字符串、损坏文本、非法 UTF-8 和超出解析深度的 JSON 都会抛出 `JsonException`。合法 JSON 的 `null`、布尔值、数字或字符串不符合这两个转换器的数据结构要求，会抛出 `InvalidArgumentException`；JSON 对象和数组仍解码为 PHP 数组。PHP `null` 与 JSON 文本 `'null'` 分别按上述默认值和结构规则处理。

实体构造、`setData()` 和查询结果转换会向调用方传播这些异常。实体可空属性接收 PHP `null` 时仍保留 null，不调用转换器；非空属性使用转换器定义的默认对象或空列表约定。

需要“解析失败时返回空列表”等降级行为时，由业务继承转换器并在属性上显式选择：

```php
use EasySwoole\FastDb\Convert\ConvertList;
use EasySwoole\FastDb\Attributes\Property;

class TolerantTags extends ConvertList
{
    public static function toObject(mixed $data): static
    {
        try {
            return parent::toObject($data);
        } catch (\JsonException $exception) {
            // 业务可在这里记录原始数据和异常，再选择返回空列表。
            return new static([]);
        }
    }
}

// 放在实体类中，以该业务转换器替代内置 ConvertList。
#[Property(convertObject: TolerantTags::class)]
public TolerantTags $tags;
```

业务 `SplBean` 若要自定义容错，可同时实现 `EasySwoole\Spl\AbstractInterface\ConvertBeanInterface`，在 `toObject()` 中处理异常。默认对象仍需满足业务字段约束。

示例仅降级 JSON 解析错误；结构错误、类型化列表元素校验和 Bean 初始化异常继续抛出。若业务也要处理结构错误，可在子类中明确增加对应的处理规则。FastDb 不统一吞掉转换异常，也不提供全局自动降级策略。

## 关联查询

FastDb 默认按需加载关联，列表查询可以显式声明 `withRelations()` 批量预加载。假设 `orders.userId` 指向用户：

```php
use EasySwoole\FastDb\Attributes\Relate;

class User extends AbstractEntity
{
    #[Relate(
        targetEntity: Order::class,
        targetProperty: 'userId',
        selfProperty: 'id'
    )]
    public function orders()
    {
        return $this->relateMany();
    }
}
```

```php
$user = User::findRecord(1);
$orders = $user?->orders();
```

遍历大量用户后逐个调用 `orders()` 会产生 N+1 查询。列表接口可通过下一节的 `withRelations()` 批量加载。

## 批量预加载关联

使用 `queryLimit()->withRelations(['profile', 'orders'])` 为当前列表批量加载关联。实体模式通过关联方法读取预加载结果，数组模式会把结果放进同名键。父查询需要选出关联使用的键。

## 源码依据

- [`easyswoole/fast-db` 3.1.4 · GitHub](https://github.com/easy-swoole/fast-db/tree/3.1.4)

- [FastDb 3.1.4 README：属性转换](https://github.com/easy-swoole/fast-db/blob/3.1.4/README.md#属性转换)
- [ConvertList（3.1.4）](https://github.com/easy-swoole/fast-db/blob/3.1.4/src/Convert/ConvertList.php)
- [ConvertDateTime（3.1.4）](https://github.com/easy-swoole/fast-db/blob/3.1.4/src/Convert/ConvertDateTime.php)
- [SPL Bean 源码](https://github.com/easy-swoole/spl/tree/2.2.2)
- [FieldCodec（3.1.4）](https://github.com/easy-swoole/fast-db/blob/3.1.4/src/Internal/FieldCodec.php)
- [Property（3.1.4）](https://github.com/easy-swoole/fast-db/blob/3.1.4/src/Attributes/Property.php)
