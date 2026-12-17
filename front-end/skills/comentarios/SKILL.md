---
name: comentarios
description: Regra do projeto eTutor sobre comentários no código-fonte e documentação em docs/. Use SEMPRE antes de escrever, revisar ou decidir se um comentário vai no código — ao criar/editar arquivos em qualquer repositório do eTutor (etutor-web, etutor-lib, back-ends), ao portar lógica de outro back-end, ou ao explicar uma decisão não óbvia.
---

# Comentários no código e docs — regra do eTutor

Comentário **pode ficar no código** quando ajuda quem lê aquele trecho. Ao mesmo tempo, regra de
negócio, restrição técnica, bug conhecido de back-end, divergência de contrato e decisão não óbvia
**sempre** são registradas também em `docs/<módulo>.md` no repositório do front
(`front-end/etutor-web/docs/`), um arquivo por módulo, indexados em
`docs/README.md`. O docs é a fonte completa; o comentário é o lembrete no lugar certo.

## O que fazer

1. **Atualizar o docs é obrigatório.** Toda mudança que cria ou altera regra de negócio, contorna bug
   de back-end, diverge do contrato ou toma uma decisão não óbvia atualiza `docs/<módulo>.md` no mesmo
   commit/PR. Se o arquivo do módulo ainda não existe, crie e indexe em `docs/README.md`.
2. **Comentário no código é permitido quando faz sentido** — explica o *porquê* de um trecho que não
   fica claro pela leitura ou pelos nomes: uma regra aplicada ali, um contorno de bug, um detalhe de
   layout que parece estranho, um limite da lib. Escreva-o objetivo e perto da linha que explica.
   Quando a explicação for longa, resuma no código e aponte para o doc (`// Ver docs/<módulo>.md.`).
3. **Comentário e docs não podem se contradizer.** Mudou a regra → atualize os dois.
4. **CLAUDE.md** (de cada repositório) cobre estrutura e convenções mecânicas — pastas, como registrar
   rota, onde fica cada back-end. Regra de negócio vai no `docs/*.md`, com ponteiro no CLAUDE.md
   quando fizer sentido.

## O que não deixar no código

- **Comentário óbvio**, que só repete o que o código diz (`// incrementa o contador`).
- **Comentário tipo changelog** ("migrado de X", "antes isso vinha de Y", "adicionado em tal data") —
  histórico vai na mensagem de commit ou no `docs/*.md`.
- **Código comentado.** Bloco desativado "para usar depois" é apagado — o git guarda a versão
  anterior. (Ex. a não repetir: `escola/.../manter-estrutura-escola/composables/useEstrutura.ts`
  inteiro comentado.)
- **Comentário desatualizado** — ao mexer no trecho, revise o comentário junto.

## Onde documentar cada tipo de conteúdo

| Conteúdo | Onde |
|---|---|
| Estrutura de pastas, convenção de rotas, registro automático | `CLAUDE.md` do repositório |
| Regra de negócio, bug de back-end, divergência de contrato | `docs/<módulo>.md` (obrigatório) + comentário no trecho, se ajudar |
| Decisão de arquitetura ampla (login único, sem menu central) | `CLAUDE.md`, seção curta + ponteiro pro `docs/*.md` se houver detalhe |
| Porquê pontual de um trecho específico | Comentário no local; se for regra, também no `docs/<módulo>.md` |
| Histórico de mudança, data, "antes vs depois" | Mensagem de commit — nunca no código nem no CLAUDE.md |
