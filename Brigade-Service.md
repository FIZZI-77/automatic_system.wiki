# Сервис бригад (Brigade Service)

## Ответственность

Бригады, участники, skills, schedules, service zones и operational readiness.

## Ключевое поведение

- При добавлении участника запрашивает Profile, получает canonical user/profile IDs и snapshot действующих skills.
- Один user/profile не должен одновременно состоять в нескольких активных membership records.
- Архивная бригада не изменяет composition, skills, schedule и zones.
- Хранит историю ключевых изменений и использует outbox.

## Зависимости

| Категория | Текущая реализация |
|---|---|
| Хранилища / внешние системы | PostgreSQL. |
| Синхронные взаимодействия | Profile и Department. |
| Kafka | Publisher: `brigades.events.v1`; consumers: `profiles.events.v1`, `routing.events.v1`, `tickets.events.v1`. |

## Эксплуатационная интерпретация

Страница описывает реализованные границы сервиса в текущей ветке `test`. Конфигурационная переменная или подписка потребителя сама по себе не доказывает работоспособность полного сквозного сценария.

## Функции

Полные сигнатуры и структуры параметров приведены в [справочнике функций Brigade Service](https://automaticsystem.youtrack.cloud/articles/ACS-A-39/Kod-i-funkcii-Brigade-Service).

### `NewService`

```go
func NewService(repo *repository.Repo, departmentClient departmentv1.DepartmentServiceClient, logger *zap.Logger) *Service
```

Вызывает `NewServiceWithProfile` без клиента профилей.

### `NewServiceWithProfile`

```go
func NewServiceWithProfile(repo *repository.Repo, departmentClient departmentv1.DepartmentServiceClient, profileClient profilev1.ProfileServiceClient, logger *zap.Logger) *Service
```

Подставляет журнал без вывода при `nil` и собирает единый `Service` из служб бригад, участников, навыков, расписания и зон. При наличии клиента профилей участники создаются через строгую проверку профиля.

### `NewBrigadeService`, `NewMemberServiceStruct`, `NewMemberServiceStructWithProfile`

Создают службы и сохраняют зависимости. Вариант `WithProfile` устанавливает `requireProfile=true`, поэтому отсутствие клиента считается недоступностью зависимости.

### `NewSkillServiceStruct`, `NewScheduleServiceStruct`, `NewZoneServiceStruct`

Создают специализированные службы поверх общего хранилища и журнала.

### `BrigadeServiceStruct.CreateBrigade`

Проверяет вход, права и подразделение. До записи трижды обращается к `Department Service` с тайм-аутом две секунды, растущей задержкой и случайной добавкой; продолжает только для активного подразделения. Затем создает бригаду, историю и событие через хранилище.

### `BrigadeServiceStruct.getDepartmentByIDWithRetry`

Повторяет только ошибки `Unavailable`, `DeadlineExceeded`, `ResourceExhausted`; учитывает отмену контекста. После последней попытки преобразует ошибку через `mapDepartmentServiceError`.

### `mapDepartmentServiceError`

Преобразует отсутствие подразделения в `ErrNotFound`, временную недоступность и нехватку ресурсов — в `ErrDependencyUnavailable`, остальные ошибки оставляет без изменения.

### `isRetryableDepartmentError`

Возвращает `true` только для трех временных кодов gRPC, перечисленных выше.

### `BrigadeServiceStruct.GetBrigadeByID`

Проверяет UUID, загружает бригаду и применяет правило администратора/диспетчера. Если оно не выполнено, разрешает чтение работнику, который активно состоит именно в этой бригаде.

### `BrigadeServiceStruct.ListBrigades`

Разрешает запрос только `admin` или `dispatcher`. Для диспетчера принудительно заменяет фильтр подразделения на его `ActorDepartmentID`, затем передает нормализованные фильтры хранилищу.

### `BrigadeServiceStruct.UpdateBrigade`

Проверяет запрос, загружает текущую бригаду для определения подразделения, проверяет права и выполняет частичное обновление. Конфликт активного названия возвращается как `ErrAlreadyExists`.

### `BrigadeServiceStruct.DeactivateBrigade`

Проверяет бригаду и права, подставляет `ActorUserID` в `ChangedByUserID`, если автор не указан, и переводит бригаду в неактивное состояние с причиной.

### `BrigadeServiceStruct.ArchiveBrigade`

Работает аналогично деактивации, но переводит запись в `ARCHIVED` и фиксирует время архивирования.

### `BrigadeServiceStruct.SetBrigadeStatus`

Проверяет вход, загружает бригаду, проверяет права и готовность через `checkStatusReadiness`, подставляет автора и передает переход хранилищу. В журнал пишутся длительности этапов.

### `BrigadeServiceStruct.GetBrigadeStatusHistory`

Проверяет страницу и доступ к подразделению, затем возвращает историю переходов бригады.

### `BrigadeServiceStruct.GetAvailableBrigades`

Проверяет подразделение, парность координат, требуемые навыки и роли, страницу, затем выбирает готовые бригады с учетом указанных условий.

### `BrigadeServiceStruct.CheckBrigadeCanHandleTicket`

Передает проверенный идентификатор бригады, подразделение, точку и требования хранилищу. Возвращает `CanHandle` и конкретные причины отказа.

### `checkPermissionAndDepartmentForAdminAndDispatcher`

Администратору разрешает действие сразу. Диспетчеру требует непустой `ActorDepartmentID`, совпадающий с подразделением объекта. Остальным возвращает `ErrPermissionDenied`.

### `BrigadeServiceStruct.checkStatusReadiness`

Для `ACTIVE` требует готовность состава. Для `AVAILABLE` дополнительно запрещает исходные `INACTIVE` и `ARCHIVED` и требует полную готовность. Наличие причин превращает результат в `ErrBrigadeUnavailable`.

### `MemberServiceStruct.AddBrigadeMember`

Проверяет вход, бригаду и права. При включенной связи с профилями проверяет разрешение на вступление, заменяет идентификаторы каноническими и загружает действующие навыки. Затем запрещает второе активное членство пользователя, подставляет автора и сохраняет участника, историю, навыки и событие.

### `MemberServiceStruct.RemoveBrigadeMember`

Проверяет права и через `checkCanRemoveMember` не дает удалить последнего активного участника рабочей бригады. Затем деактивирует участника, фиксирует выход, историю и событие.

### `MemberServiceStruct.ChangeBrigadeMemberRole`

Проверяет бригаду, права и новую роль, подставляет автора и сохраняет изменение вместе с прежней и новой ролью в истории.

### `MemberServiceStruct.SetBrigadeMemberAvailability`

Проверяет состояние `AVAILABLE`/`UNAVAILABLE`, бригаду и права, подставляет автора, изменяет личную доступность и записывает отдельную историю с причиной.

### `MemberServiceStruct.ListBrigadeMembers`

Администратор и диспетчер читают состав по общему правилу. Работник также может читать состав собственной активной бригады. Поддерживаются фильтры активности, роли и доступности.

### `MemberServiceStruct.GetBrigadeMemberHistory`

После проверки бригады и прав возвращает историю вступления, выхода и смены роли, при необходимости только для одного участника.

### `MemberServiceStruct.GetBrigadeMemberStatusHistory`

Возвращает историю личной доступности участника с теми же правилами доступа и постраничным выводом.

### `MemberServiceStruct.GetBrigadeByUserID`

Проверяет `UserID` и возвращает бригаду вместе с записью участника; `OnlyActive` ограничивает поиск действующим членством.

### `MemberServiceStruct.getBrigadeForMemberOperation`

Загружает бригаду, оборачивает ошибку и запрещает любые операции над архивной бригадой.

### `MemberServiceStruct.checkCanRemoveMember`

Для рабочего состояния загружает до двух активных участников. Если удаляемая запись — единственный активный участник, возвращает `ErrBrigadeUnavailable`.

### `brigadeStatusRequiresActiveMember`

Требует активного участника для `ACTIVE`, `AVAILABLE`, `BUSY`, `ON_ROUTE`, `ON_SITE`, `OFFLINE`; для `INACTIVE` и `ARCHIVED` не требует.

### `SkillServiceStruct.CreateSkill`

Требует роль `admin`, проверяет код, название и описание, затем создает навык.

### `SkillServiceStruct.UpdateSkill`

Требует `admin`, хотя бы одно изменяемое поле и корректные значения; затем обновляет навык.

### `SkillServiceStruct.DeactivateSkill`

Требует `admin` и переводит навык в неактивное состояние без физического удаления.

### `SkillServiceStruct.ListSkills`

Разрешен `admin` и `dispatcher`; применяет фильтр активности, текстовый поиск и страницу.

### `SkillServiceStruct.AddBrigadeSkill`

Проверяет неархивную бригаду и доступ к ее подразделению, затем добавляет или восстанавливает связь навыка.

### `SkillServiceStruct.RemoveBrigadeSkill`

Проверяет те же условия и деактивирует связь навыка с бригадой.

### `SkillServiceStruct.ListBrigadeSkills`

Проверяет бригаду и права, затем возвращает ее навыки с необязательным фильтром активности.

### `SkillServiceStruct.getBrigadeForSkillOperation`

Загружает бригаду и запрещает работу с навыками архивной бригады.

### `checkAdminRole`, `checkAdminOrDispatcherRole`

Первая функция разрешает только `admin`; вторая — `admin` или `dispatcher`. При отказе пишут предупреждение и возвращают `ErrPermissionDenied`.

### `ScheduleServiceStruct.SetBrigadeSchedule`

Проверяет каждый день, время, часовой пояс и период действия, затем проверяет неархивную бригаду и права. Хранилище заменяет расписание набором переданных строк.

### `ScheduleServiceStruct.ListBrigadeSchedule`

Администратор и диспетчер читают расписание по общему правилу; участник может прочитать расписание своей активной бригады. Поддерживается фильтр активности.

### `ScheduleServiceStruct.getBrigadeForScheduleOperation`

Загружает бригаду и запрещает расписание архивной бригады.

### `ZoneServiceStruct.CreateBrigadeZone`

Проверяет UUID, название, GeoJSON, координатную структуру и приоритет. Требует совпадения подразделения зоны и бригады, затем проверяет права и сохраняет географию.

### `ZoneServiceStruct.UpdateBrigadeZone`

Загружает зону, по ней определяет бригаду и подразделение, проверяет права и частично обновляет поля.

### `ZoneServiceStruct.DeleteBrigadeZone`

Загружает зону и бригаду, проверяет доступ и удаляет зону через хранилище.

### `ZoneServiceStruct.ListBrigadeZones`

Проверяет неархивную бригаду и доступ, затем возвращает ее зоны с фильтром активности.

### `ZoneServiceStruct.CheckBrigadeCoversPoint`

Проверяет координаты и возвращает признак попадания точки хотя бы в одну действующую зону и список совпавших зон.

### `ZoneServiceStruct.FindBrigadesByPoint`

Проверяет точку, подразделение, роли, навыки и страницу. Хранилище ищет бригады по пространственному пересечению и может оставить только доступные.

### `ZoneServiceStruct.getBrigadeForZoneOperation`

Загружает бригаду для операции с зоной и запрещает архивную запись.

## Источники

- [README сервиса](https://github.com/FIZZI-77/automatic_system/blob/test/Brigade_Service/README.md)
- [Точка запуска и реализации](https://github.com/FIZZI-77/automatic_system/blob/test/Brigade_Service/src/cmd/server/main.go)
- [Проверенная карта взаимодействий](https://github.com/FIZZI-77/automatic_system/blob/test/docs/architecture/code-interactions.md)
