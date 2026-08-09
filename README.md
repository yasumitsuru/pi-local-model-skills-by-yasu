# pi-local-model-skills-by-yasu

Skills para o **Pi Agent** focadas em modelos locais, com execução incremental, verificação real e controle preventivo de contexto.

## Instalação

```powershell
pi install git:github.com/yasumitsuru/pi-local-model-skills-by-yasu
```

Depois reinicie o Pi se as skills não aparecerem imediatamente.

## Skills

### `/skill:local-model-workflow`

Workflow genérico para modelos locais em tarefas de programação:

- microtarefas em lotes de 5–8;
- continuação automática entre lotes;
- atualização real do `plan_tracker`;
- prevenção de loops e overthinking;
- criação de um novo plano para fases de correção;
- uso preventivo de `context_info` e `compact_context` quando disponíveis;
- conclusão somente após evidência real.

Inclui um perfil opcional para a família **Qwen** em:

```text
skills/local-model-workflow/profiles/qwen.md
```

A arquitetura permite adicionar perfis de outros modelos futuramente sem duplicar a skill principal.

### `/skill:python-testing`

Verificação de projetos Python:

- pytest incremental;
- testes de regressão;
- `py_compile` / `compileall`;
- checagem de imports;
- exit codes reais;
- proibição de mascarar falhas alterando testes sem justificativa.

### `/skill:pyside6-testing`

Validação específica de aplicações PySide6:

- estrutura da janela e layouts;
- widgets realmente visíveis;
- sinais e slots;
- armadilha `clicked(bool)` em lambdas;
- cliques reais nos controles;
- entrada de teclado;
- testes automatizados de interação;
- smoke test funcional, não apenas “a janela abriu”.

## Uso combinado

Exemplo para um projeto PySide6 com modelo local:

```text
/skill:local-model-workflow
/skill:python-testing
/skill:pyside6-testing

Crie uma calculadora desktop em Python + PySide6.
```

As skills têm responsabilidades separadas para manter o contexto enxuto.

O pacote usa o diretório convencional `skills/`, que o Pi pode descobrir automaticamente; por isso a versão 0.1.1 não precisa declarar `pi.skills` no `package.json`.

## Gerenciamento de contexto

`local-model-workflow` aproveita as tools da extensão `pi-context-tools` quando elas estiverem disponíveis:

- `context_info`
- `compact_context`

A recomendação padrão é verificar o contexto por checkpoint e compactar preventivamente a partir de aproximadamente 70% de uso, preservando estado, decisões, arquivos e resultados de testes.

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

## Licença

MIT
