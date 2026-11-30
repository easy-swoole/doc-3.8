# 嵌套与多级验证

HTTP-Annotation **4.2.5** 使用 `ObjectParam` 描述对象，`ListParam` 描述列表。DTO 的公开非静态属性使用 `#[Param]`、`#[ObjectParam]` 或 `#[ListParam]` 定义规则。组件先完成字段转换和验证，再把结果注入 Action。

| 请求结构 | 定义方式 | Action 接收到的值 |
| --- | --- | --- |
| 单个对象 | `ObjectParam(class: AddressDto::class)` | `AddressDto` |
| 对象列表 | `ListParam(itemClass: BoxDto::class)` | `list<BoxDto>` |
| 整数等标量列表 | `ListParam(itemType: ParamType::INT, itemValidate: [...])` | 转换后的标量数组 |
| 多维列表 | `ListParam(itemList: new ListParam(...))` | 嵌套数组 |

## 定义 DTO

新建 `App/Dto/DangerousDetailDto.php`：

```php
<?php

namespace App\Dto;

use EasySwoole\HttpAnnotation\Attributes\Param;
use EasySwoole\HttpAnnotation\Bean\AbstractDto;
use EasySwoole\HttpAnnotation\Validator\NotEmpty;

class DangerousDetailDto extends AbstractDto
{
    #[Param(description: '危险品标识', validate: [new NotEmpty()])]
    public string $id;
}
```

新建 `App/Dto/BoxDto.php`：

```php
<?php

namespace App\Dto;

use EasySwoole\HttpAnnotation\Attributes\ObjectParam;
use EasySwoole\HttpAnnotation\Attributes\Param;
use EasySwoole\HttpAnnotation\Bean\AbstractDto;
use EasySwoole\HttpAnnotation\Validator\IsFloat;
use EasySwoole\HttpAnnotation\Validator\Min;
use EasySwoole\HttpAnnotation\Validator\MultipleOf;
use EasySwoole\HttpAnnotation\Validator\Optional;

class BoxDto extends AbstractDto
{
    #[Param(description: '包裹长度，最多三位小数', validate: [
        new IsFloat(),
        new Min(0.001),
        new MultipleOf(0.001),
    ])]
    public float $box_length;

    #[ObjectParam(description: '危险品详情', validate: [new Optional()])]
    public ?DangerousDetailDto $dangerous_detail = null;
}
```

字段名和类型从 PHP 属性推断，内部 `ObjectParam` 的 DTO 类可以从属性类型推断。显式配置优先于推断值。继承 `AbstractDto` 后可以用 `toArray()` 递归序列化，也可以直接将 DTO 交给 JSON 编码。普通 PHP 类同样可作 DTO。

## 创建接口

新建 `App/HttpController/ShippingValidation.php`：

```php
<?php

namespace App\HttpController;

use App\Dto\BoxDto;
use EasySwoole\HttpAnnotation\AnnotationController;
use EasySwoole\HttpAnnotation\Attributes\Api;
use EasySwoole\HttpAnnotation\Attributes\ListParam;
use EasySwoole\HttpAnnotation\Enum\HttpMethod;
use EasySwoole\HttpAnnotation\Enum\ParamFrom;
use EasySwoole\HttpAnnotation\Exception\ParamValidateFail;
use EasySwoole\HttpAnnotation\Validator\NotEmpty;

class ShippingValidation extends AnnotationController
{
    #[Api(
        allowMethod: HttpMethod::POST,
        requestParam: [
            new ListParam(
                name: 'box_list',
                from: ParamFrom::JSON,
                itemClass: BoxDto::class,
                validate: [new NotEmpty()],
                description: '包裹列表',
            ),
        ],
    )]
    public function create(array $data): void
    {
        // 命名参数数组里的 box_list 为 list<BoxDto>。
        $this->writeJson(200, [
            'firstLength' => $data['box_list'][0]->box_length,
            'boxes' => $data['box_list'],
        ]);
    }

    protected function onException(\Throwable $error): void
    {
        if ($error instanceof ParamValidateFail) {
            $this->writeJson(422, ['field' => $error->getParamName()], $error->getMessage());
            return;
        }
        parent::onException($error);
    }
}
```

重载 Worker 后运行：

```bash
curl -i -X POST http://127.0.0.1:9501/shippingValidation/create \
  -H 'Content-Type: application/json' \
  -d '{"box_list":[{"box_length":1.234,"dangerous_detail":{"id":"UN3481"}}]}'
```

请求成功返回 HTTP 200，`firstLength` 为浮点数，`boxes` 递归编码为 JSON 数组。把 `id` 改成空字符串后返回 HTTP 422，`result.field` 为 `box_list[0].dangerous_detail.id`，`msg` 包含对应规则的提示。

## 整份请求映射为 DTO

`Api::requestParam` 可以直接接收单个 `ObjectParam` 或 `ListParam`，从整份请求体构造根对象或列表。以下片段放入控制器，先导入 `App\Dto\BoxDto` 和 `EasySwoole\HttpAnnotation\Attributes\ObjectParam`，其余导入沿用上例。

```php
#[Api(
    allowMethod: HttpMethod::POST,
    requestParam: new ObjectParam(from: ParamFrom::JSON, class: BoxDto::class),
)]
public function single(BoxDto $box): void
{
    $this->writeJson(200, $box->toArray());
}
```

此接口接收 `{"box_length":1.234}`，Action 的参数就是已验证的 DTO。将根定义换成 `new ListParam(from: ParamFrom::JSON, itemClass: BoxDto::class)` 时，可接收顶层 JSON 数组并用一个 `array` 形参获取列表。

## 标量列表与数组模式

以下定义可放入 `Api::requestParam` 的数组，先导入 `ListParam`、`ParamFrom`、`ParamType`、`Integer`、`Min`：

```php
new ListParam(
    name: 'ids',
    from: ParamFrom::JSON,
    itemType: ParamType::INT,
    itemValidate: [new Integer(), new Min(1)],
)
```

`itemClass`、`itemType/itemValidate` 和 `itemList` 三种元素定义互斥。需要保留对象的关联数组形式时，为 `ObjectParam` 或对象列表的 `ListParam` 设置 `asArray: true`。数组模式保留未知字段，DTO 模式按声明属性构造。

## 默认值、比较与错误路径

- DTO 属性的 `name`、`type`、`value` 可由属性名、PHP 类型和默认值推断。`ignoreAction` 只用于公共参数，DTO 属性禁止设置。
- 可空对象搭配 `Optional`，缺省时保持 `null`。未声明可选或必填规则的非可空对象缺省时，会以空对象进入子字段校验，再为当前请求创建独立 DTO。
- 默认值优先使用标量、`null` 或数组。直接提供已经创建的可变对象作为默认值可能在请求间复用对象状态。
- 兄弟字段先全部解析，再逐个校验。跨字段规则只能引用当前对象内的兄弟字段。
- `ListParam` 接受连续列表。XML 来源会将 SimpleXML 退化的单元素归一化为列表。空结构需要拒绝时增加 `NotEmpty`。
- 最多嵌套 32 层。字段错误抛出 `ParamValidateFail`，错误名保留完整路径；配置错误和超限抛出 `Annotation`。
- `IsObject` 和 `IsList` 适合仅检查结构的普通参数。需要逐字段或逐元素验证时，使用本页的结构化参数定义。

## 接口文档展示

生成文档时会自动展开 DTO 属性，例如 `box_list[]`、`box_list[].box_length`，并处理自引用 DTO。JSON「立即尝试」仍填写完整请求体，参见[生成接口文档](/Http/AnnotationController/document.md)。

## 版本与 GitHub

- [HTTP-Annotation 4.2.5](https://github.com/easy-swoole/http-annotation/tree/4.2.5)
- [ObjectParam（4.2.5）](https://github.com/easy-swoole/http-annotation/blob/4.2.5/src/Attributes/ObjectParam.php)
- [ListParam（4.2.5）](https://github.com/easy-swoole/http-annotation/blob/4.2.5/src/Attributes/ListParam.php)
- [AbstractDto（4.2.5）](https://github.com/easy-swoole/http-annotation/blob/4.2.5/src/Bean/AbstractDto.php)
