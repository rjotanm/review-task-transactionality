# review-task-transactionality

## Вводные

Допустим, у нас есть игра типа ММО и мы хотим реализовать меж-сервервеный перевод ресурсов, от одного игроку другому (не будем рассматривать экономическую составляю, только техническую). Разработчики предложили следующий вариант: через отдельный Transaction Backend микросервис, который получает запрос от одного сервера и отправляет его на другой (тот, который указан в параметрах запроса).

Необходимо провести ревью схемы и решить, можно ли с такой схемой выходить в релиз или нет. Если схему необходимо дорабатывать, необходимо так же рассказать почему.

## Диаграмма
<img width="2301" height="487" alt="diagram-14858881404232214798" src="https://github.com/user-attachments/assets/c17c95f9-827d-4ab5-8503-7d6a95e88c33" />

## Код диаграммы

```plantuml
@startuml transaction_withdraw

actor Пользователь as user
participant "Game Client" as gc
participant "Game Server" as gs
participant "Transaction Backend" as b
participant "Game Server Two" as gs2

== Перевод ресурсов между серверами ==

user -> gc: 1) Пользователь запрашивает перевод ресурсов между серверами
activate gc
gc -> gs: 2) Посылает запрос на перевод
activate gs
gs -> b: 3) Вызывает POST /resource-withdraw \nс параметрами sender_id, target_id, target_server, amount и message
activate b
b -> gs2: 4) Вызывает POST /resource-accrual \nс параметрами sender_id, target_id, amount и message
activate gs2
gs2 -> b: 5) Возвращает 200 как успех или 400 с сообщением об ошибке

deactivate gs2
b -> gs: 6) Перенаправляет 5 как есть
deactivate b
gs -> gc: 7) Отвечает пользователю успехом или неудачей, при успехе перед ответом списывает ресурсы
deactivate gs
gc -> user: 8) Выводим пользователю сообщение с результатом
deactivate gc

@enduml
```
