# pi-local-model-skills-by-yasu

Skills para o **Pi Agent** focadas em modelos locais, execução incremental, testes reais, desktop runtime e controle preventivo de contexto.

## Instalação

```powershell
pi install git:github.com/yasumitsuru/pi-local-model-skills-by-yasu
```

## Skills

```text
/skill:local-model-workflow
/skill:python-testing
/skill:pyside6-testing
/skill:desktop-app-testing
```

## v0.4.0

A versão 0.4.0 adiciona regras para projetos desktop e sessões longas:

- **Environment Gate**: ambiente requerido vs. ambiente real;
- WSL/Linux não valida automaticamente runtime Windows;
- separação entre falha do ambiente e bug da aplicação;
- classificação de evidência por camada:
  `SOURCE`, `UNIT`, `API`, `FRONTEND`, `INTEGRATION`,
  `DESKTOP_RUNTIME`, `PACKAGED_RUNTIME`, `TARGET_OS`;
- **batch complete != global objective complete**;
- nova skill `desktop-app-testing`;
- erro visual conta como `FAIL`;
- janelas e processos de teste devem ser limpos entre tentativas;
- cleanup deve preferir PID/process tree pertencente à execução atual;
- checkpoint persistente `PROJECT_STATE.md` para recuperação de sessão;
- Qwen: `recognized-cause loop` e `environment workaround drift`.

## Estrutura

```text
skills/
├── local-model-workflow/
│   ├── SKILL.md
│   └── profiles/
│       └── qwen.md
├── python-testing/
│   └── SKILL.md
├── pyside6-testing/
│   └── SKILL.md
└── desktop-app-testing/
    └── SKILL.md
```

## Licença

MIT
