# Changelog

## 0.3.0 — 2026-08-09

### local-model-workflow
- Limites explícitos de evidência.
- Build, existência de arquivo e inspeção estática não provam runtime.
- Um rebuild final invalida smoke test de artefato anterior.
- `UNVERIFIED` permanece `UNVERIFIED` até existir evidência real.
- Relatórios distinguem fato observado de inferência.

### python-testing
- Cada resultado declara a camada realmente exercitada.
- Testes Python não validam automaticamente executáveis empacotados.
- Evidência de um artefato antigo não é reutilizada após rebuild.

### pyside6-testing
- Validação explícita de GUI empacotada/frozen.
- O binário final recebe smoke test após o último rebuild.
- Logs podem ser evidência complementar de fluxo end-to-end.
- Build `exit 0` e EXE existente não substituem abertura real da GUI.

### Qwen profile
- Novo padrão observado: evidence inflation.
- Inferências como “código não mudou” não podem ser promovidas para PASS de runtime.

## 0.2.0 — 2026-08-09

- Reset de tracker concluído em nova solicitação.
- Evidência do usuário prevalece sobre PASS anterior.
- Bugs manuais viram regressões exatas.
- Cobertura é avaliada por comportamento.
- Estados e lifecycle de GUI são testados explicitamente.
