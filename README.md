# ConnectPet

![ConnectPet — A rede social feita para pets](./imagens/connectpet-preview.jpg)

**A rede social feita para pets.** Crie o perfil do seu bichinho, compartilhe momentos, interaja com outros animais e faça parte de uma comunidade apaixonada por pets.

O ConnectPet é um projeto de front-end em HTML, CSS e JavaScript. A proposta é colocar o pet como protagonista: quem posta, comenta e faz amizades é o bichinho; o tutor ajuda a registrar a história.

- Repositório: [github.com/futura-programadora/connect-pet](https://github.com/futura-programadora/connect-pet)
- Versão atual: `1.0.0`
- Licença: [MIT](./LICENSE)

## Sobre o projeto

A landing page apresenta a rede com o slogan *Porque seu pet também merece compartilhar sua história*. Depois do login ou cadastro, o usuário entra na rede interna, com feed, perfil do pet, publicações, chat, favoritos, troféus e o Match Pet.

O fluxo principal hoje é:

1. Visitar a página inicial (`index.html`)
2. Conhecer os detalhes da rede
3. Fazer login ou cadastro
4. Navegar pela rede do pet, pelo ChatPet e pelo Match Pet

O login atual redireciona para a tela inicial da rede. Os dados de posts, perfis e conversas ainda são estáticos, pensados para receber integração com back-end.

## Funcionalidades

### Site institucional

- Página inicial com apresentação, diferenciais, galeria, depoimentos e carrossel
- Página de detalhes explicando como a rede funciona
- Login com usuário/e-mail e senha, além do botão *Continuar com Google*
- Cadastro inicial com usuário, e-mail, senha e aceite de termos
- Layout responsivo, com menu hambúrguer em telas menores

### Rede ConnectPet

- Feed com sugestões de perfis, pesquisa e filtros (recentes, última semana, mais vistos e amigos)
- Perfil do pet com idade, raça, sexo, amigos, personalidade, descrição e abas de posts, fotos, vídeos, sobre e amigos
- Visualização de perfil de outros pets
- Criação de publicação com texto, categoria, imagem, emojis e pré-visualização
- ChatPet com lista de conversas e tela de conversa
- Favoritos
- Troféus em três níveis (iniciais, pet social e elite pet)
- Configurações de atividade, privacidade, suporte, idioma, amigos próximos e bloqueados
- Navegação inferior no celular e menu no desktop
- Saída da conta com confirmação

### Match Pet

- Área para descobrir outros pets, curtir e comentar
- Lista de chats do Match Pet

## Tecnologias

- HTML5
- CSS3
- JavaScript
- [Remix Icon](https://remixicon.com/)
- Google Fonts (Fredoka, Work Sans, Space Mono e Suez One)
- [Axios](https://axios-http.com/) declarado em `package.json` para futuras chamadas de API

## Estrutura do projeto

```text
connect-pet/
├── index.html                      # Página inicial do site
├── imagens/                        # Logos, fotos e a prévia do projeto
├── icons/                          # Ícones da interface
├── scripts/
│   └── script.js                   # Menu hambúrguer do site
├── site/                           # Páginas institucionais
│   ├── detalhes.html
│   ├── login.html
│   ├── cadastro.html
│   ├── politica-de-privacidade.html
│   ├── termos-de-uso.html
│   └── estilos/
├── rede-connect-pet/               # Rede social do pet
│   ├── tela-inicial.html
│   ├── perfil.html
│   ├── conhecer-perfil.html
│   ├── criar-post.html
│   ├── visualizar-post.html
│   ├── chat-pet.html
│   ├── conversa.html
│   ├── criar-grupo-conversa.html
│   ├── favoritos.html
│   ├── trofeus.html
│   ├── configuracoes.html
│   ├── ajuda.html
│   ├── estilos-rede/
│   └── scripts-rede/
├── match-pet/                      # Match e chats entre pets
│   ├── match-inicio.html
│   ├── match-chat.html
│   ├── conversa.html
│   └── estilos-match/
├── api/
│   └── api.js                      # Espaço reservado para integração
├── paginas de erro/
│   └── desenvolvendo.html
├── package.json
└── LICENSE
```

## Como executar

O projeto é estático. Não é necessário build.

1. Clone o repositório:

```bash
git clone https://github.com/futura-programadora/connect-pet.git
cd connect-pet
```

2. Abra o arquivo `index.html` no navegador.

Se preferir um servidor local:

```bash
npx --yes serve .
```

Depois acesse o endereço indicado no terminal, em geral `http://localhost:3000`.

Para instalar a dependência declarada no projeto:

```bash
npm install
```

### Atalhos úteis

| Tela | Arquivo |
| --- | --- |
| Início | `index.html` |
| Detalhes | `site/detalhes.html` |
| Login | `site/login.html` |
| Cadastro | `site/cadastro.html` |
| Feed da rede | `rede-connect-pet/tela-inicial.html` |
| Match Pet | `match-pet/match-inicio.html` |

No login, qualquer usuário e senha preenchidos levam à rede, porque a autenticação ainda é de interface.

## Status atual

Esta versão entrega a interface do site e da rede. Ainda estão em evolução:

- Integração com back-end e API (`api/api.js` está vazio)
- Autenticação real e login com Google
- Publicação, curtidas, comentários e feed dinâmicos
- Páginas `visualizar-post.html`, `criar-grupo-conversa.html`, `ajuda.html`, `politica-de-privacidade.html` e `termos-de-uso.html`
- Conversa do Match Pet

## Versionamento com Gitflow

O repositório segue o [Gitflow](https://nvie.com/posts/a-successful-git-branching-model/) e o [Versionamento Semântico](https://semver.org/lang/pt-BR/).

### Branches permanentes

| Branch | Função |
| --- | --- |
| `main` | Código estável, pronto para publicação. Cada versão em `main` recebe uma tag `vX.Y.Z`. |
| `develop` | Integração do trabalho em andamento. É a base das novas features. |

### Branches temporárias

| Prefixo | Origem | Destino | Uso |
| --- | --- | --- | --- |
| `feature/` | `develop` | `develop` | Nova funcionalidade ou documentação |
| `release/` | `develop` | `main` e `develop` | Preparar uma versão |
| `hotfix/` | `main` | `main` e `develop` | Correção urgente em produção |
| `fix/` | `develop` | `develop` | Correção de bug fora de hotfix |

### Fluxo de trabalho

1. Atualize `develop`.
2. Crie a branch a partir de `develop`, por exemplo `feature/nome-da-feature`.
3. Faça commits objetivos na branch de trabalho.
4. Abra o merge de volta para `develop`.
5. Quando `develop` estiver estável, crie `release/X.Y.Z`.
6. Finalize a release em `main` e `develop` e crie a tag `vX.Y.Z`.
7. Use `hotfix/X.Y.Z` quando `main` precisar de correção imediata.

### Versão semântica

O número `MAJOR.MINOR.PATCH` em `package.json` e nas tags segue esta regra:

- **MAJOR**: mudança incompatível
- **MINOR**: funcionalidade nova compatível
- **PATCH**: correção compatível

A versão documentada neste README é `1.0.0`, marcada pela tag `v1.0.0`.

## Licença

Distribuído sob a licença MIT. Consulte o arquivo [LICENSE](./LICENSE).

## Contato

- Suporte: [connectpet.suporte@gmail.com](mailto:connectpet.suporte@gmail.com)
- Organização: [futura-programadora](https://github.com/futura-programadora)
