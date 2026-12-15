# Cofre do Tempo — protótipo de criptografia

Este repositório contém um protótipo estático em HTML, CSS e JavaScript.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub.
2. Envie o arquivo `index.html` para a raiz do repositório.
3. Abra **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/ (root)`.
6. Salve e aguarde a publicação. O GitHub mostrará o endereço do site.

O GitHub Pages entrega o site por HTTPS, necessário para a Web Crypto API nos navegadores modernos.

## O que o protótipo faz

- Criptografa mensagens no navegador com AES-256-GCM.
- Deriva a chave a partir de uma senha usando PBKDF2-SHA-256.
- Gera salt e vetor de inicialização aleatórios por operação.
- Permite descriptografar o pacote JSON com a senha correta.
- Não envia nem persiste automaticamente o conteúdo.

## Limitações

Este é um protótipo educacional, não um cofre pronto para produção. O conteúdo criptografado precisa ser guardado pelo próprio usuário. Se a senha for perdida, não há recuperação. Não use ainda para senhas bancárias, e-mail principal ou informações críticas.

O projeto ainda não implementa bloqueio por tempo, contas de usuário, armazenamento remoto ou proteção contra acesso por outros caminhos à conta original.
