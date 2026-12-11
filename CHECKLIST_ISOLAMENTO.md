# Checklist de isolamento — PréMold (Passo 1)

## Verificação automatizada (emulador local, 2026-12-11)

**40 testes automatizados, 40 passaram, 0 falharam** — `~/workspace/premold/tests/run-tests.mjs`,
rodados com `./run-tests.sh` (emulador local, projeto `premold-test`, sem
tocar produção). Nenhuma alteração em `firestore.rules` foi necessária: as
regras como escritas já isolam os tenants.

> Atenção: estes testes validam as **regras**. A publicação no Firebase de
> produção e o teste com o app real (login, código + nome + senha) ainda
> precisam ser feitos — ver "Rodar depois de publicar" abaixo.

## Rodar depois de publicar `firestore.rules` no Firebase Console
(Firestore Database > Regras > publicar) ou via `firebase deploy --only firestore:rules`.

Ambiente de teste: criar 2 empresas de teste (A e B), 1 funcionário ativo
na empresa A e 1 funcionário inativo na empresa A.

## Testes que precisam PASSAR (acesso permitido)

- [ ] Gerente A abre o sistema e vê só os dados da empresa A.
- [ ] Gerente B abre o sistema e vê só os dados da empresa B.
- [ ] Funcionário ativo da empresa A entra com código + nome + senha e vê os dados da empresa A.
- [ ] Master (rcskull@outlook.com) lista todos os clientes no painel Master.
- [ ] Master cria uma conta (plano + expiração) e a empresa consegue entrar.
- [ ] Gerente A cria um funcionário novo e ele consegue entrar.

## Testes que precisam FALHAR (acesso negado)

- [ ] Gerente A tenta ler `empresas/B/dados/principal` (via console do navegador ou regra direta) e recebe `permission-denied`.
- [ ] Funcionário da empresa A tenta ler `empresas/B/dados/principal` e recebe `permission-denied`.
- [ ] Funcionário INATIVO da empresa A tenta entrar e não acessa os dados.
- [ ] Visitante sem login não lê nenhum documento de `empresas/`, `clientes/` ou `funcionarios/`.
- [ ] Gerente A tenta listar a coleção `clientes/` e recebe `permission-denied`.
- [ ] Gerente A tenta escrever em `empresas/A/meta/conta` (mudar o próprio plano) e recebe `permission-denied`.
- [ ] Conta com `meta/conta.bloqueada == true` não consegue ler nem escrever os dados do tenant, mesmo com login válido.

## Como testar sem mexer no app

No console do navegador, logado como gerente A:

```js
// Deve funcionar (próprios dados)
await getDoc(doc(db, 'empresas', '<UID_A>', 'dados', 'principal'));
// Deve dar permission-denied (dados de outra empresa)
await getDoc(doc(db, 'empresas', '<UID_B>', 'dados', 'principal'));
// Deve dar permission-denied (listar clientes)
await getDocs(collection(db, 'clientes'));
```

## Pendências conhecidas (Passo 1b)

- Expiração (`expiraEm` como string) ainda só vale na tela de login.
  Até migrar para Timestamp, o fluxo de cobrança deve marcar
  `bloqueada = true` junto com o vencimento.
- Master identificado por e-mail fixo nas regras; migrar para custom claim.
- Senha de funcionário ainda é SHA-256 sem sal (deriva a senha do Firebase
  Auth). Migração com dupla derivação + remarcação de versão — não trocar
  a derivação sem migrar as contas existentes, senão os funcionários
  atuais perdem o acesso.
