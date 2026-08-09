# Changelog

## 0.2.0 — 2026-08-09

### local-model-workflow
- Reset/substituição do tracker concluído ao iniciar uma nova solicitação ou fase de correção.
- Nova fase após conclusão cria um novo plano curto.
- Evidência manual, screenshot ou log do usuário prevalece sobre PASS anterior.
- Bugs manuais que escaparam da suíte devem virar testes de regressão exatos.
- Reforço de anti-loop, continuação automática e compactação preventiva.

### python-testing
- Cobertura avaliada por comportamento específico, não por contagem total.
- Relatórios finais mostram entradas e saídas críticas reais.
- Falhas manuais viram regressões permanentes.

### pyside6-testing
- Testes explícitos para INITIAL/EDITING/RESULT/ERROR.
- Verificação de lifecycle para evitar START/CLOSE duplicados.
- Interação real de GUI deve reproduzir o fluxo encontrado pelo usuário.

### Qwen profile
- Regra contra generalização indevida de resultados de testes.
- Tracker concluído é substituído em novo pedido.
- Evidência real substitui confiança em relatório anterior.
