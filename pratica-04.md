# Prática 04: Testes HTTP, Shell e Autenticação SSH

## Atividade 1: Execução e diagnóstico HTTP

```bash
cd ~/app-producao
python3 -m http.server 8080 --directory backend --bind 127.0.0.1 > logs/api.log 2>&1 &
ss -tuln | grep 8080
curl -I http://localhost:8080/api/server.js
echo 'export APP_API_URL="http://localhost:8080"' >> ~/.bashrc
echo "alias check-api='curl -s -I \$APP_API_URL | head -n 1'" >> ~/.bashrc
source ~/.bashrc
check-api
pkill -f "http.server 8080" 2>/dev/null || true
```

Usei `--bind 127.0.0.1` para que o `backend/`, que contém o `.env`, não fique acessível pela rede.

### Cabeçalho do `curl -I`

- `HTTP/1.0 200 OK`: a requisição deu certo e o recurso existe.
- `Content-type: text/javascript`: tipo MIME, informa que o conteúdo é JavaScript.
- `Server: SimpleHTTP/... Python/...`: software que respondeu. Em produção, convém ocultar versões.
- `Content-Length`: tamanho do conteúdo em bytes.

O `http.server` apenas **entrega** o arquivo `server.js` como texto; ele não executa a API.

### `~/.bashrc` e `source`

O `~/.bashrc` é lido quando um terminal Bash interativo é aberto e guarda aliases, variáveis e personalizações. A sessão atual já o leu, então o `source ~/.bashrc` relê o arquivo no próprio shell e aplica as mudanças sem abrir outro terminal.

## Atividade 2: Chaves SSH

```bash
mkdir -p ~/.ssh
ssh-keygen -t ed25519 -C "deploy@app-producao.local" -f ~/.ssh/id_ed25519_app -N ""
cat ~/.ssh/id_ed25519_app.pub >> ~/.ssh/authorized_keys
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519_app
chmod 644 ~/.ssh/id_ed25519_app.pub
chmod 600 ~/.ssh/authorized_keys
ls -la ~/.ssh
```

| Item | Octal | Fundamento |
|---|---|---|
| `~/.ssh` | 700 | Só o dono lista, entra e altera a pasta. |
| `id_ed25519_app` | 600 | A chave privada é secreta: só o dono lê e grava. |
| `id_ed25519_app.pub` | 644 | A chave pública pode ser lida, mas só o dono altera. |
| `authorized_keys` | 600 | Impede que outros incluam chaves e ganhem acesso. |

A chave sem senha permite automação em CI/CD. Em compensação, quem copiar o arquivo consegue usá-lo, por isso a chave deve ser exclusiva para deploy, ter acesso limitado e ser substituída se houver suspeita de vazamento. A chave privada nunca entra no Git.

## Atividade 3: Hardening do `sshd_config`

- `PasswordAuthentication no`: desativa o login por senha.
- `PermitRootLogin no`: impede o login direto como root; usa-se um usuário comum com `sudo`.
- `PubkeyAuthentication yes`: permite a autenticação por chave pública.

Antes de desativar senhas, é preciso confirmar que o login por chave funciona, para não perder o acesso. Depois, valida-se com `sudo sshd -t` e recarrega-se o serviço.

Com senha na porta 22, robôs que varrem a internet podem testar sem parar listas de senhas comuns (dicionário) ou combinações (força bruta). Basta uma senha fraca ou reutilizada para o acesso ser obtido. A chave Ed25519 é inviável de adivinhar dessa forma.

## Atividade 4: Experimentação com IA

O cliente OpenSSH recusa uma chave privada que pertença ao usuário e tenha qualquer permissão para grupo ou outros, como 644 ou 777. Se outra pessoa pode ler a chave, ela já não é um segredo confiável e pode ser copiada para se passar pelo dono. Com 777, ainda pode ser substituída. O cliente falha de propósito, em vez de apenas avisar, para forçar a correção.

Isso aplica o **princípio do menor privilégio**: cada usuário ou processo recebe somente o acesso necessário. Apenas o dono precisa usar a chave, então 600 (ou 400) é suficiente.
