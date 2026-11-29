# telemetry-gitops-infra

Манифесты canary-развёртывания сервиса телеметрии «СмартДом» (вариант 06, slug `230237-v06`).
За каталогом `canary/` следит приложение Argo CD `telemetry-canary` (namespace `gitops06-canary`).

Новый тег образа поступает через Pull Request от конвейера репозитория
[telemetry-gitops](https://github.com/Alekasndr1/telemetry-gitops). Конвейер этого репозитория проверяет
манифесты правилами conftest. Выпуск начинается только после слияния Pull Request.
Шаги Argo Rollouts: 10 % трафика, пауза 4 мин, 100 %. Откат выполняется командой `git revert`.
