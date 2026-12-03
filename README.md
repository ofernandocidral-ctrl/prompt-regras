# Prompt Regras

Modelo do arquivo de regras de ouro, para registrar cada correção que você repete para a IA. Alvo: Claude Code.

> Rascunho, não testado em uso real. v1.0, 24.11.2026.

## Modelo do arquivo regras-de-ouro.md

```markdown
# Regras de ouro

Quando eu corrigir a mesma coisa duas vezes, ela entra aqui. Leia este arquivo antes de qualquer tarefa.

## Regra 01
- **Situação:** (em que tipo de tarefa isso acontece)
- **O que eu não quero:** (o que a IA fez e eu rejeitei)
- **O que eu quero no lugar:** (o resultado esperado)
- **Exemplo:** (um trecho bom, se tiver)
- **Registrada em:** (data)
```

## Prompt para ativar

```text
Crie o arquivo regras-de-ouro.md na raiz desta pasta usando o modelo que eu colei acima. Depois, acrescente no meu CLAUDE.md a instrução: "Antes de qualquer tarefa, leia regras-de-ouro.md e siga as regras". Combine comigo: sempre que eu disser "isso vira regra", você acrescenta uma nova regra ao arquivo, me perguntando só o que faltar para preencher os campos, e me mostra o resultado.
```
