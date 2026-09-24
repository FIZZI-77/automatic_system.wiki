# Сервис профилей (Profile Service)

## Ответственность

Личный профиль и отдельный рабочий профиль: подразделение, должность, статус, certificates и professional skills.

## Ключевое поведение

- Проверяет account через Auth и активность department через Department.
- Verified certificate создаёт skill grants; revoke/expiry отзывает связанные grants.
- Write operations используют idempotency с документированным сроком 24 часа.
- Authorization разделяет self-service, admin, dispatcher, HR/qualification-verifier и internal reads.

## Зависимости

| Категория | Текущая реализация |
|---|---|
| Хранилища / внешние системы | PostgreSQL. |
| Синхронные взаимодействия | Auth и Department. |
| Kafka | Publisher: `profiles.events.v1`. |

## Эксплуатационная интерпретация

Страница описывает реализованные границы сервиса в текущей ветке `test`. Конфигурационная переменная или подписка потребителя сама по себе не доказывает работоспособность полного сквозного сценария.

## Функции

Полные сигнатуры и структуры параметров приведены в [справочнике функций Profile Service](https://automaticsystem.youtrack.cloud/articles/ACS-A-40/Kod-i-funkcii-Profile-Service).

### `NewService`

```go
func NewService(repo *repository.Repository, deps Dependencies, logger *zap.Logger) *Service
```

Подставляет безопасный журнал при `nil` и собирает службы личных, рабочих, внутренних профилей и квалификаций с зависимостями `UserAccountChecker` и `DepartmentChecker`.

### `NewUserProfileServiceStruct`, `NewWorkProfileServiceStruct`, `NewProfileInternalServiceStruct`, `NewCertificationServiceStruct`

```go
func NewUserProfileServiceStruct(repo *repository.Repository, userChecker UserAccountChecker, logger *zap.Logger) *UserProfileServiceStruct
```

Создают специализированные службы и сохраняют необходимые зависимости; каждый конструктор защищает методы от отсутствующего журнала.

### `UserProfileServiceStruct.CreateUserProfile`

Проверяет UUID, имя, телефон и способ связи. Создавать профиль может сам пользователь или `admin`; при создании администратором дополнительно проверяется существование учетной записи. Команда идемпотентно создает профиль и событие.

### `UserProfileServiceStruct.GetUserProfileByID`

Загружает профиль по UUID и после получения владельца разрешает чтение только ему или администратору.

### `UserProfileServiceStruct.GetUserProfileByUserID`

До обращения к хранилищу требует совпадения исполнителя с `UserID` либо роль `admin`.

### `UserProfileServiceStruct.GetMyUserProfile`

Требует ненулевой `ActorUserID`, ищет профиль по нему и преобразует результат в `GetMyUserProfileResult`.

### `UserProfileServiceStruct.ListUserProfiles`

Разрешен только администратору. Нормализует сортировку и страницу, применяет текстовый поиск и возвращает список с общим количеством.

### `UserProfileServiceStruct.UpdateUserProfile`

Проверяет изменяемые поля, загружает текущий профиль и разрешает изменение владельцу или администратору. Идемпотентная команда обновляет данные; отдельные флаги явно очищают телефон и изображение.

### `WorkProfileServiceStruct.CreateWorkProfile`

Требует `admin`, существующий личный профиль и активное подразделение. После проверок идемпотентно создает рабочий профиль и его начальную историю.

### `WorkProfileServiceStruct.GetWorkProfileByID`, `WorkProfileServiceStruct.GetWorkProfileByUserID`

Загружают объединенные данные и вызывают `ensureCanReadWorkProfile`: владелец, `admin`, кадровая роль и диспетчер того же подразделения имеют доступ.

### `WorkProfileServiceStruct.ListWorkProfiles`

Администратор сохраняет переданный фильтр. Диспетчер обязан иметь рабочий профиль; его подразделение вычисляется и принудительно подставляется в запрос. Остальным доступ запрещен.

### `WorkProfileServiceStruct.UpdateWorkProfile`

Требует `admin`, проверяет табельный номер и должность и идемпотентно выполняет частичное обновление.

### `WorkProfileServiceStruct.DeactivateWorkProfile`

Требует `admin` и причину, переводит профиль в `INACTIVE`, устанавливает время деактивации, историю и событие.

### `WorkProfileServiceStruct.ChangeWorkProfileDepartment`

Требует `admin`, проверяет активность нового подразделения и идемпотентно переносит профиль с фиксацией причины.

### `WorkProfileServiceStruct.SetWorkProfileStatus`

Администратор может устанавливать поддерживаемое состояние. Сам работник ограничен переходами, которые разрешает `isWorkerStatusTransitionAllowed`; команда фиксирует историю и событие.

### `WorkProfileServiceStruct.GetWorkProfileStatusHistory`

Загружает профиль для проверки прав и возвращает страницу истории его состояний.

### `WorkProfileServiceStruct.ensureCanReadWorkProfile`

Разрешает владельца, администратора и кадровую роль. Для диспетчера вычисляет его подразделение и сравнивает с подразделением читаемого профиля.

### `WorkProfileServiceStruct.actorDepartmentID`

Требует `ActorUserID`, вызывает `ResolveWorkingDepartment` и возвращает `DepartmentID`.

### `WorkProfileServiceStruct.ensureDepartmentActive`

Если проверяющий подразделения задан, вызывает его; ошибку оборачивает именем операции.

### `isWorkerStatusTransitionAllowed`

Ограничивает самостоятельные переходы работника теми парами состояний, которые явно перечислены в коде; остальные переходы доступны только администратору.

### `ProfileInternalServiceStruct.ResolveWorkingDepartment`

По `UserID` возвращает личный и рабочий профиль, подразделение, состояние и рассчитанный `CanOperate`.

### `ProfileInternalServiceStruct.CheckProfileCanJoinBrigade`

Ищет профиль по пользователю или рабочему профилю и возвращает не ошибку доступа, а `Allowed` с точной причиной: отсутствие/состояние профиля либо несовпадение подразделения.

### `CertificationServiceStruct.CreateCertificationType`

Требует `admin`, проверяет код, название и положительный срок и идемпотентно создает вид сертификата.

### `CertificationServiceStruct.UpdateCertificationType`

Требует `admin`, хотя бы одно изменение и корректные значения. Флаги очистки позволяют отличить очистку от отсутствия поля.

### `CertificationServiceStruct.ListCertificationTypes`

Разрешает администратору, кадровой роли, диспетчеру и внутреннему вызову читать справочник с фильтрами и страницей.

### `CertificationServiceStruct.AddCertificationTypeSkill`

Требует `admin`, проверяет идентификаторы и уровень, затем связывает вид сертификата с выдаваемым навыком.

### `CertificationServiceStruct.RemoveCertificationTypeSkill`

Требует `admin` и деактивирует связь вида сертификата с навыком.

### `CertificationServiceStruct.ListCertificationTypeSkills`

Проверяет право чтения справочника и возвращает навыки вида, при необходимости только активные.

### `CertificationServiceStruct.UploadWorkProfileCertification`

Проверяет реквизиты и даты, затем `ensureCertificationCanBeUploaded`: вид должен быть активным, обязательный файл присутствовать, срок быть будущим, рабочий профиль — не `INACTIVE`/`SUSPENDED`, а исполнитель — владельцем, администратором или кадровой ролью. Сертификат создается как `PENDING`.

### `CertificationServiceStruct.VerifyWorkProfileCertification`

Требует кадровую роль или администратора. Идемпотентно переводит сертификат в `VERIFIED`, фиксирует проверяющего и создает активные выдачи всех навыков действующих связей вида сертификата.

### `CertificationServiceStruct.RejectWorkProfileCertification`

Требует кадровую роль или администратора и непустую причину; переводит ожидающий сертификат в `REJECTED`.

### `CertificationServiceStruct.RevokeWorkProfileCertification`

Требует кадровую роль или администратора и причину; переводит сертификат в `REVOKED` и отзывает активные выдачи, созданные этим сертификатом.

### `CertificationServiceStruct.ExpireWorkProfileCertifications`

Системная пакетная операция выбирает до заданного предела проверенные сертификаты с прошедшим сроком, переводит их в `EXPIRED` и отзывает связанные навыки.

### `CertificationServiceStruct.ListWorkProfileCertifications`

Проверяет право чтения рабочего профиля, применяет фильтры вида и состояния и возвращает страницу сертификатов.

### `CertificationServiceStruct.GrantManualWorkProfileSkill`

Требует администратора или кадровую роль, проверяет навык, срок и причину и создает ручную выдачу `MANUAL`.

### `CertificationServiceStruct.RevokeWorkProfileSkillGrant`

Требует администратора или кадровую роль и причину; деактивирует выдачу и устанавливает `RevokedAt`.

### `CertificationServiceStruct.ListEffectiveWorkProfileSkills`

После проверки чтения возвращает только активные и неистекшие выдачи рабочего профиля.

### `CertificationServiceStruct.BatchListEffectiveWorkProfileSkills`

Принимает ограниченный уникальный список профилей. Разрешен администратору и внутреннему вызову; возвращает карту навыков по идентификаторам профилей.

### `CertificationServiceStruct.CheckWorkProfileHasSkills`

Проверяет право чтения и сравнивает действующие выдачи с `RequiredSkillIDs`; возвращает разрешение и отсутствующие навыки.

### `ensureCertificationCanBeUploaded`, `ensureCertificationTypeAcceptsUpload`, `ensureCanUploadCertification`, `ensureWorkProfileAcceptsCertification`

Последовательно загружают вид и профиль, проверяют активность вида, обязательность файла, будущий срок, права владельца/администратора/кадровой роли и допустимое состояние рабочего профиля.

### `CertificationServiceStruct.ensureCanReadWorkProfile`, `CertificationServiceStruct.actorDepartmentID`

Реализуют те же правила чтения: внутренний вызов, владелец, администратор, кадровая роль или диспетчер совпадающего подразделения.

### `requireCatalogReader`, `requireAdmin`, `requireAdminOrHR`, `isInternalCall`

Проверяют роли для чтения справочника, административных действий и квалификаций. Внутренним считается вызов без пользователя и ролей.

### `withIdempotency`, `hashRequest`, `runCommand`, `runLoggedCommand`

`hashRequest` вычисляет SHA-256 JSON-запроса. `withIdempotency` выполняет новую команду в транзакции либо возвращает сохраненный ответ/конфликт/состояние обработки. `runCommand` добавляет имя операции и исполнителя, а `runLoggedCommand` также пишет начало, успех или ошибку.

### `validationError`, `hasRole`, `isAdmin`, `isDispatcher`, `isHR`, `actorKey`, `isSelf`, `permissionDenied`, `wrapServiceError`

Формируют единообразные ошибки и реализуют нечувствительную к регистру проверку ролей. Системный исполнитель получает ключ `system`.

### `startOperation`, `logValidationFailed`, `logPermissionDenied`, `logOperationFailed`, `logOperationSuccess`, `runLoggedQuery`

Добавляют `request_id`, время выполнения и поля операции в структурированный журнал. `runLoggedQuery` объединяет выполнение читающего запроса, оборачивание ошибки и запись результата.

## Источники

- [README сервиса](https://github.com/FIZZI-77/automatic_system/blob/test/Profile_Service/README.md)
- [Точка запуска и реализации](https://github.com/FIZZI-77/automatic_system/blob/test/Profile_Service/src/cmd/server/main.go)
- [Проверенная карта взаимодействий](https://github.com/FIZZI-77/automatic_system/blob/test/docs/architecture/code-interactions.md)
