# Forks-e-Pull-Requests-no-GitHub
Um projeto educacional para aprender a colaborar em projetos Open Source através de Forks, Clones, Branches e Pull Requests.
# Guia Prático: Forks e Pull Requests no GitHub

Um projeto educacional para aprender a colaborar em projetos Open Source através de Forks, Clones, Branches e Pull Requests.

## 📋 Índice

1. [O que é Fork?](#o-que-é-fork)
2. [O que é Pull Request?](#o-que-é-pull-request)
3. [Passo a Passo Completo](#passo-a-passo-completo)
4. [Exemplo Prático](#exemplo-prático)
5. [Boas Práticas](#boas-práticas)

## O que é Fork?

Um fork é uma cópia completa de um repositório para sua conta pessoal no GitHub. Permite que você trabalhe independentemente sem afetar o projeto original.

**Quando usar:** Quando você quer contribuir em um projeto que não tem acesso direto.

## O que é Pull Request?

Um Pull Request (PR) é uma solicitação para mesclar suas alterações no repositório original. É o mecanismo principal de colaboração em projetos Open Source.

**Quando usar:** Depois de fazer alterações em seu fork e quer que sejam incluídas no projeto original.

## Passo a Passo Completo

### 1️⃣ Fazer Fork do Repositório

**No GitHub (online):**
- Acesse o repositório original
- Clique no botão **Fork** no canto superior direito
- Selecione sua conta pessoal
- Aguarde a cópia ser criada

Agora você tem uma cópia do repositório em sua conta!

### 2️⃣ Clonar o Repositório Localmente

**No seu computador:**

```bash
git clone https://github.com/SEU_USUARIO/nome-do-repositorio.git
cd nome-do-repositorio
```

Substitua `SEU_USUARIO` pelo seu nome de usuário do GitHub.

### 3️⃣ Adicionar Remote Upstream

Para manter sincronizado com o repositório original:

```bash
git remote add upstream https://github.com/USUARIO_ORIGINAL/nome-do-repositorio.git
git remote -v
```

Agora você tem dois remotes:
- **origin**: seu fork (você tem permissão de escrita)
- **upstream**: repositório original (apenas leitura)

### 4️⃣ Criar uma Branch para sua Contribuição

Sempre crie uma branch nova para cada contribuição:

```bash
git checkout -b feature/sua-contribuicao
```

**Convenção de nomes:**
- `feature/nova-funcionalidade`
- `fix/corrigir-bug`
- `docs/melhorar-documentacao`
- `refactor/melhorar-codigo`

### 5️⃣ Fazer Alterações e Commits

Edite os arquivos necessários:

```bash
git add .
git commit -m "Descrição clara da mudança"
```

**Bom commit:**
