| Роль | Права роли | Группы пользователей |
|---|---|---|
| **security-engineer** | Полные права на кластер | Специалист по ИБ |
| **devops-engineer** | Управление приложениями и инфраструктурой | DevOps-инженеры, Инженеры по эксплуатации |
| **developer** | Разработка в назначенных namespace | Разработчики |
| **cluster-viewer** | Доступ только на чтение | Владельцы продукта, Менеджеры и т.д. |

## Настройка RBAC
```
kubectl apply -f roles.yaml
kubectl apply -f users.yaml
kubectl apply -f bindings.yaml
```