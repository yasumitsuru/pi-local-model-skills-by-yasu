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

## v0.3.0

Esta versão reforça a disciplina de evidência aprendida durante testes e releases reais:

- `build exit 0` não prova que o artefato executa;
- arquivo existente não prova runtime funcional;
- código inalterado não pode virar automaticamente `PASS`;
- um novo rebuild invalida evidência de runtime do binário anterior;
- o artefato final empacotado deve receber smoke test próprio;
- itens não executados permanecem `UNVERIFIED`;
- logs e reproduções reais podem comprovar fluxos end-to-end;
- o perfil Qwen trata explicitamente **evidence inflation**.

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

O workflow principal é genérico. Ajustes específicos ficam em:

```text
skills/local-model-workflow/profiles/qwen.md
```

## Licença

MIT
