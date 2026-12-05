# Hands-on: оркестрация обработки заказа в AWS Step Functions

## Цель

Собрать в AWS Step Functions рабочий процесс (state machine), который проверяет заказ, отправляет крупные заказы менеджеру на согласование по почте через Amazon SNS, ждёт и подтверждает их, а некорректные заказы отклоняет. Вы увидите, как сервис сам выбирает ветку, ждёт без сервера и показывает путь выполнения на схеме, а затем проверите, что происходит при неверных входных данных и при нехватке прав.

Время: около 40 минут. Стоимость: $0 (практика укладывается в бесплатные 4 000 переходов состояний в месяц).

## Что нужно перед началом

- Аккаунт AWS и вход в консоль под IAM-пользователем с правами администратора (не под root).
- Регион **Europe (Frankfurt) eu-central-1**: выберите его в правом верхнем углу консоли.
- Адрес электронной почты, на который придёт письмо менеджеру.
- Ключи доступа не нужны: Step Functions обращается к SNS от имени IAM-роли.
- Все ресурсы называем с префиксом `ind-` и добавляем тег `Lab` со значением `individual`.

## Шаг 1. Тема SNS и подписка

1. Откройте **SNS → Topics → Create topic**. Тип **Standard**, имя `ind-orders`, тег `Lab = individual`. Нажмите **Create topic**.
<img width="1646" height="744" alt="image" src="https://github.com/user-attachments/assets/fd7bc886-f366-47e0-afc8-e567284c6748" />

2. На странице темы скопируйте **ARN**, он выглядит так: `arn:aws:sns:eu-central-1:<ACCOUNT_ID>:ind-orders`. Он понадобится в шагах 2 и 3.

<img width="1631" height="735" alt="image" src="https://github.com/user-attachments/assets/f0dc094d-2dfe-4852-9aa0-7580dd88baff" />

3. Нажмите **Create subscription**: Protocol **Email**, Endpoint ваша почта. Откройте письмо от AWS (проверьте папку «Спам») и перейдите по ссылке **Confirm subscription**.
<img width="1636" height="741" alt="image" src="https://github.com/user-attachments/assets/e74bd417-21fa-45db-ad57-68b93c1ab9d9" />

4. Обновите страницу подписки, статус должен стать **Confirmed**.
<img width="1756" height="715" alt="image" src="https://github.com/user-attachments/assets/7ae006dd-7bee-4682-a2c0-3ea11bbf5add" />

## Шаг 2. IAM-роль для Step Functions

Step Functions будет вызывать SNS не от вашего имени, а от имени роли.

1. Откройте **IAM → Roles → Create role**. Trusted entity type: **AWS service**. В списке **Use case** (раздел «Use cases for other AWS services») выберите **Step Functions** и нажмите **Next**.
 <img width="1767" height="706" alt="image" src="https://github.com/user-attachments/assets/39df1232-2d10-4968-b550-5c7173d9658e" />

2. Политики не прикрепляйте: нажмите **Next**. Имя роли `ind-order-flow-role`, тег `Lab = individual`. Нажмите **Create role**.
<img width="1653" height="736" alt="image" src="https://github.com/user-attachments/assets/a20f038f-e101-44e4-98a0-659c0a4e3246" />

3. Откройте созданную роль → **Add permissions → Create inline policy → JSON** и вставьте политику (замените ARN на ARN вашей темы из шага 1):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:eu-central-1:<ACCOUNT_ID>:ind-orders"
    }
  ]
}
```

4. Имя политики `ind-order-flow-sns`, нажмите **Create policy**.
<img width="1647" height="736" alt="image" src="https://github.com/user-attachments/assets/ec863099-ce4a-4a96-86a7-8535edea1427" />
<img width="1750" height="671" alt="image" src="https://github.com/user-attachments/assets/f823b962-7362-4927-b416-c16f29fccfff" />

5. Проверка: на вкладке **Trust relationships** роли должна быть строка с `states.amazonaws.com`.
<img width="1745" height="731" alt="image" src="https://github.com/user-attachments/assets/c39c67fd-ae34-4c4d-a582-e5ade2ecf9f3" />

## Шаг 3. Создание state machine

1. Откройте **Step Functions → State machines → Create state machine**. Выберите шаблон **Blank**.
<img width="1685" height="727" alt="image" src="https://github.com/user-attachments/assets/0ebcd757-512b-4485-8ea2-bbe1f2c07c76" />

2. Переключитесь в режим **Code** (справа вверху) и замените определение на следующее. В строке `TopicArn` подставьте ARN вашей темы:
<img width="1565" height="69" alt="image" src="https://github.com/user-attachments/assets/bd96048b-a56a-4155-9b20-9be803f9479d" />

```json
{
  "Comment": "Order approval flow",
  "StartAt": "CheckOrder",
  "States": {
    "CheckOrder": {
      "Type": "Choice",
      "Choices": [
        {
          "And": [
            { "Variable": "$.amount", "IsPresent": true },
            { "Variable": "$.amount", "IsNumeric": true },
            { "Variable": "$.amount", "NumericGreaterThanEquals": 1000 }
          ],
          "Next": "NotifyManager"
        },
        {
          "And": [
            { "Variable": "$.amount", "IsPresent": true },
            { "Variable": "$.amount", "IsNumeric": true },
            { "Variable": "$.amount", "NumericGreaterThan": 0 }
          ],
          "Next": "AutoApprove"
        }
      ],
      "Default": "RejectOrder"
    },
    "NotifyManager": {
      "Type": "Task",
      "Resource": "arn:aws:states:::sns:publish",
      "Parameters": {
        "TopicArn": "arn:aws:sns:eu-central-1:<ACCOUNT_ID>:ind-orders",
        "Subject": "Order needs approval",
        "Message.$": "States.Format('Order {} for {} needs manager review', $.id, $.amount)"
      },
      "ResultPath": null,
      "Next": "WaitForReview"
    },
    "WaitForReview": {
      "Type": "Wait",
      "Seconds": 10,
      "Next": "Approved"
    },
    "Approved": {
      "Type": "Succeed"
    },
    "AutoApprove": {
      "Type": "Succeed"
    },
    "RejectOrder": {
      "Type": "Fail",
      "Error": "InvalidOrder",
      "Cause": "amount is missing, not a number, or not positive"
    }
  }
}
```

3. Откройте вкладку **Config** (или нажмите **Next**, интерфейс может немного отличаться): имя `ind-order-flow`, тип **Standard**, права **Choose an existing role** → `ind-order-flow-role`, журналирование (Logging) **Off**, тег `Lab = individual`.
<img width="1433" height="65" alt="image" src="https://github.com/user-attachments/assets/d0eb09fa-cb3b-45f8-824e-6c1b0b5a75ef" />

4. Нажмите **Create**. На схеме (вкладка **Design** или **Graph**) должно быть состояние `CheckOrder`, из которого выходят три пути: `NotifyManager`, `AutoApprove` и `RejectOrder`.
<img width="1368" height="665" alt="image" src="https://github.com/user-attachments/assets/bcef8cb9-d885-4cb1-ab9a-9ae2e7f8ef86" />

## Шаг 4. Запуск процесса

Для каждого входного документа откройте state machine `ind-order-flow` → **Start execution**, вставьте JSON в поле **Input** и нажмите **Start execution**. Откроется страница выполнения со схемой.
<img width="1595" height="247" alt="image" src="https://github.com/user-attachments/assets/26b3442a-18dc-4dfa-b869-d9f4aa1e2db1" />
<img width="1762" height="687" alt="image" src="https://github.com/user-attachments/assets/09bc42d1-b575-4714-b9e5-fae5c22e4143" />
<img width="1763" height="479" alt="image" src="https://github.com/user-attachments/assets/54be573d-6079-430b-988b-8f56a65a4b1b" />

| № | Входные данные | Что проверяем |
|---|---|---|
| 1 | `{"id": "o-1", "amount": 250}` | Небольшой заказ подтверждается автоматически |
| 2 | `{"id": "o-2", "amount": 1500}` | Крупный заказ уходит менеджеру, процесс ждёт и завершается |

## Шаг 5. Проверка результата

| Запуск | Ожидаемый результат |
|---|---|
| `o-1` (250) | Статус **Succeeded**. На схеме подсвечен путь `CheckOrder` → `AutoApprove`. Письма нет |
| `o-2` (1500) | Около 10 секунд выполнение остаётся в состоянии `WaitForReview` (сервер при этом не работает, ждёт сам сервис), затем статус **Succeeded**. Путь: `CheckOrder` → `NotifyManager` → `WaitForReview` → `Approved`. На почту пришло письмо с темой `Order needs approval` и текстом `Order o-2 for 1500 needs manager review` |
<img width="902" height="712" alt="image" src="https://github.com/user-attachments/assets/291c973d-e5b1-40fd-9b93-04bd1e8f08d2" />
<img width="1530" height="220" alt="image" src="https://github.com/user-attachments/assets/ee62ec0b-fce0-41c8-b2d4-decc543cdcb7" />

Кроме того, на вкладке **Execution event history** видно каждое событие с временем, входом и выходом состояния. Скриншоты схем и письма пригодятся для отчёта.

<img width="1446" height="737" alt="image" src="https://github.com/user-attachments/assets/a47afc72-b883-4fc4-a61a-4a9fc381fa99" />

## Шаг 6. Проверка «что будет, если»

### 6.1. Неверные входные данные

Запустите три выполнения с неправильными данными:

| Входные данные | Чего не хватает |
|---|---|
| `{"id": "o-3"}` | Нет поля `amount` |
| `{"id": "o-4", "amount": "abc"}` | `amount` не число |
| `{"id": "o-5", "amount": -5}` | `amount` не положительное |

Ожидаемый результат для всех трёх: статус **Failed**, на схеме подсвечен путь `CheckOrder` → `RejectOrder`, ошибка `InvalidOrder` с пояснением из поля `Cause`. Письмо не приходит. Причина: ни одно условие в `CheckOrder` не выполнилось, и сработала ветка `Default`.

<img width="1650" height="634" alt="image" src="https://github.com/user-attachments/assets/74c79e0c-c85d-48aa-b616-55a69a41f9bf" />
<img width="1442" height="740" alt="image" src="https://github.com/user-attachments/assets/a55c5ded-10a6-4923-90b1-f518775a5bc4" />
<img width="1501" height="740" alt="image" src="https://github.com/user-attachments/assets/b17fbef5-68ba-4b34-8e60-769bc5b76c1d" />

### 6.2. Нехватка прав

1. Откройте **IAM → Roles → `ind-order-flow-role` → политика `ind-order-flow-sns` → Edit**. Замените `"Action": "sns:Publish"` на `"Action": "sns:GetTopicAttributes"` и сохраните (**Save changes**). Теперь у роли нет права публиковать сообщения.
<img width="1571" height="743" alt="image" src="https://github.com/user-attachments/assets/fa80c42e-470a-4691-994e-e96b4cbc8920" />

2. Подождите около 10 секунд изменения IAM применяются с небольшой задержкой.
3. Запустите выполнение крупного заказа: `{"id": "o-6", "amount": 2000}`.
<img width="1757" height="478" alt="image" src="https://github.com/user-attachments/assets/9b5850e1-6c5d-48ed-9d5b-860e565792d0" />

4. Ожидаемый результат: статус **Failed**, на схеме красным отмечено состояние `NotifyManager`, а на вкладке **Execution event history** в событии ошибки указана причина: роль не имеет права выполнить `sns:Publish` (имя ошибки вида `SNS.AuthorizationErrorException`, точный текст смотрите в вашем выполнении).
<img width="1472" height="735" alt="image" src="https://github.com/user-attachments/assets/5b8bb820-c03b-438e-a666-c9aa65e69996" />
5. Запустите небольшой заказ `{"id": "o-7", "amount": 100}`: он завершится успешно, потому что ветка `AutoApprove` не обращается к SNS и права на публикацию ей не нужны.
<img width="1764" height="526" alt="image" src="https://github.com/user-attachments/assets/18f2bfab-a039-4ab7-ae9f-809357865f6b" />
<img width="1429" height="742" alt="image" src="https://github.com/user-attachments/assets/3e12cc7f-fa45-4b9c-9ccc-18e8ce952de0" />

6. **Верните права:** снова откройте политику, замените действие на `sns:Publish` и сохраните. Повторите заказ `o-2` с суммой 1500 и убедитесь, что он снова проходит.

## Удаление ресурсов

1. **Step Functions → State machines**: выберите `ind-order-flow` → **Delete**. Подтвердите.
2. **SNS → Topics**: выберите `ind-orders` → **Delete** (подписка удалится вместе с темой).
3. **IAM → Roles**: выберите `ind-order-flow-role` → **Delete** (встроенная политика удалится вместе с ролью).
4. Проверка: **Resource Groups & Tag Editor → Tag Editor**, регион `eu-central-1`, тип ресурсов **All supported resource types**, тег `Lab = individual`: список должен быть пуст. Роль IAM в Tag Editor может не отображаться, поэтому убедитесь в её отсутствии на странице **IAM → Roles**.

## Если что-то не работает

| Симптом | Что проверить |
|---|---|
| Не получается создать state machine: ошибка в определении | В обоих местах подставлен настоящий ARN темы вместо `<ACCOUNT_ID>`, нет лишних запятых и кавычек в JSON |
| Роль не отображается в списке | У роли нет доверия к `states.amazonaws.com`: пересоздайте её с вариантом использования Step Functions |
| Крупный заказ завершается успешно, а письма нет | Подписка SNS в состоянии Pending confirmation, письмо попало в спам, либо ARN темы в определении не совпадает с вашей темой |
| Крупный заказ падает на `NotifyManager` ещё до проверки 6.2 | В политике роли указан не тот ARN темы или не то действие; исправьте на `sns:Publish` и свой ARN |
| После правки политики поведение не изменилось | Изменения IAM применяются с задержкой в несколько секунд, повторите запуск через полминуты |
