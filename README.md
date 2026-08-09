# pi-local-model-skills-by-yasu

Skills para o **Pi Agent** focadas em modelos locais, execução incremental, testes reais e controle preventivo de contexto.

## Instalação

```powershell
pi install git:github.com/yasumitsuru/pi-local-model-skills-by-yasu
```

## Skills

```text
/skill:local-model-workflow
/skill:python-testing
/skill:pyside6-testing
```

## v0.2.0

Atualizações baseadas em falhas reais observadas durante o projeto:

- novo pedido/correção substitui um `plan_tracker` antigo já concluído;
- nova fase de correção recebe um novo plano curto de 5–8 tarefas;
- evidência do usuário por teste manual, log ou screenshot prevalece sobre PASS anterior;
- bug manual que escapou dos testes deve virar regressão automatizada exata;
- cobertura é validada por comportamento, não pela quantidade total de testes;
- PySide6 testa estados da GUI e eventos de lifecycle explicitamente;
- o perfil Qwen trata generalização indevida de resultados de testes.

## Estrutura

```text
skills/
├── local-model-workflow/
│   ├── SKILL.md
│   └── profiles/
│       └── qwen.md
├── python-testing/
│   └── SKILL.md
└── pyside6-testing/
    └── SKILL.md
```

O diretório convencional `skills/` é usado para descoberta pelo Pi.

## Perfis

O workflow principal é genérico. Ajustes específicos ficam em arquivos auxiliares, começando por:

```text
skills/local-model-workflow/profiles/qwen.md
```

Outros perfis podem ser adicionados futuramente sem duplicar a skill principal.

## Licença

MIT
