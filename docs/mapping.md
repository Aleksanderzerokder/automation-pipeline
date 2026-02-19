# Маппинг полей (пример)

Вход → нормализованные поля:
- name: webform.name / telegram.name
- phone: webform.phone / telegram.contact.phone
- email: webform.email / (если нет) "unknown"
- request: webform.message / telegram.message
- source: webform.source / telegram.source
