# Changelog

## 0.4.0 — 2026-08-10

### local-model-workflow
- Adicionado Environment Gate.
- Evidência classificada por camada de execução.
- Falha de ambiente separada de bug da aplicação.
- Reforço: batch concluído não significa objetivo global concluído.
- Test environment hygiene para janelas, dialogs e processos.
- `PROJECT_STATE.md` para recuperação de sessões longas.

### desktop-app-testing
- Nova skill genérica para Electron, PySide6, Flet, Tkinter e outros apps desktop.
- Diferencia DESKTOP_RUNTIME, PACKAGED_RUNTIME e TARGET_OS.
- Caixa visual de erro conta como FAIL.
- Cleanup seguro por PID/process tree.
- Artefato final deve ser testado após o último rebuild.

### python-testing
- Resultado de teste registra ambiente de execução.
- WSL/Linux não valida automaticamente runtime Windows específico.

### Qwen profile
- Novo padrão: recognized-cause loop.
- Novo padrão: environment workaround drift.
- WSL execution não pode ser promovido para Windows runtime PASS.

## 0.3.0 — 2026-08-09

- Evidence boundaries.
- Final-artifact rule.
- Evidence inflation no perfil Qwen.
- Logs podem servir como evidência end-to-end quando registram o evento real.

## 0.2.0 — 2026-08-09

- Reset do tracker em nova solicitação.
- Evidência do usuário prevalece sobre PASS anterior.
- Bugs manuais viram regressões exatas.
