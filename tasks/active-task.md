---
task:
  id: "task-template"
  goal: "Определить первую задачу нового проекта"
  expected_result: "Создан и согласован новый task-контракт для реальной задачи"
  in_scope:
    - "Создание первой рабочей задачи"
  out_of_scope:
    - "Любые изменения кода до утверждения новой задачи"
  files_or_areas:
    - "tasks/active-task.md"
    - "tasks/queue/QUEUE.md"
  risk_level: "LOW"
  risk_reason: "Файл хранит только шаблонные данные для старта"
  requires_owner_approval: false
  owner_approval_proof: ""
  rollback_plan: "Заменить файл на новый согласованный task-контракт"
  acceptance_criteria:
    - "Заполнен новый task-контракт для фактической задачи"
  verification_plan:
    - "python3 scripts/validate-task.py tasks/active-task.md"
---
