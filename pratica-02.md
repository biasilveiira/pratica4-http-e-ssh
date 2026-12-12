# Prática 02: Permissões, Edição no Terminal e Análise Forense de Logs

## Atividade 1: Hardening de permissões

```bash
cd ~/app-producao
chmod 755 config logs backend frontend
chmod 644 backend/api/server.js config/env.template
chmod 600 backend/.env
ls -ld backend
ls -l backend/.env
```

Resultado: `backend` ficou como `drwxr-xr-x` e `backend/.env` como `-rw-------`.

### O que significa 600

Cada dígito soma leitura (4), escrita (2) e execução (1), na ordem dono, grupo e outros.

| Quem | Valor | Permissão |
|---|---|---|
| Dono | 6 (4+2) | lê e escreve, não executa |
| Grupo | 0 | nenhuma |
| Outros | 0 | nenhuma |

### Por que o `.env` exige 600

Ele guarda credenciais, como a `DATABASE_URL` com usuário e senha do banco. Em um servidor real, se outros usuários ou processos pudessem lê-lo, uma conta comprometida bastaria para chegar ao banco de dados. Com 600, só o dono (e o root) tem acesso, o que aplica o princípio do menor privilégio. Por isso o dono do arquivo deve ser o usuário que executa a aplicação.

### Por que 777 é uma falha crítica

O `777` dá leitura, escrita e execução a qualquer usuário ou processo da máquina. Em um diretório da aplicação, quem conseguir um acesso limitado pode criar, apagar ou substituir arquivos, por exemplo trocando o código executado ou plantando um script malicioso.

## Atividade 2: Edição de configurações no terminal

```bash
nano backend/.env
cat backend/.env
```

Dentro do `nano`:

1. Com as setas, fui até a linha `PORT=3000` e alterei para `PORT=8080`.
2. Fui até o final do arquivo e adicionei a linha `MAX_REQUEST_LIMIT=100`.
3. Salvei com `Ctrl + O` e confirmei o nome com `Enter`.
4. Saí com `Ctrl + X`.

O `cat` confirmou as duas alterações.

## Atividade 3: Mineração forense de logs

No formato deste log, o `awk` separa os campos por espaços: `$1` é o IP, `$6` é o caminho requisitado e `$8` é o código HTTP.

### 3.1 Força bruta no login

```bash
awk '$6=="/api/v1/login" && $8==401 {print $1}' logs/access.log | sort | uniq -c | sort -nr | head -n 1
```

**Resposta: o IP `192.168.1.15`, com 10 tentativas com erro 401.**

- `awk`: filtra as requisições ao `/api/v1/login` com status 401 e extrai o IP.
- `sort`: agrupa IPs iguais em linhas vizinhas, o que o `uniq` exige.
- `uniq -c`: conta as repetições de cada IP.
- `sort -nr`: ordena pela contagem, da maior para a menor.
- `head -n 1`: mostra só o primeiro colocado.

**Alerta:** a última linha do log mostra um `POST /api/v1/login` com status **200** vindo do mesmo IP (14:11:00). Isso indica que o ataque provavelmente teve sucesso. Em um caso real, eu bloquearia o IP, encerraria as sessões, trocaria a senha da conta afetada e limitaria as tentativas de login.

### 3.2 Total de erros 500

```bash
awk '$8==500' logs/access.log | wc -l
```

**Resposta: 4 requisições.**

- `awk`: seleciona as linhas com status 500.
- `wc -l`: conta as linhas.

Todas são do IP `172.16.0.8` em `/api/v1/checkout`, e os horários coincidem com as falhas de conexão com o banco registradas em `logs/error.log`.

### 3.3 Relatório de IPs com erros 4xx ou 5xx

```bash
awk '$8 ~ /^[45]/ {print $1}' logs/access.log | sort | uniq -c | sort -nr > logs/relatorio-incidentes.txt
cat logs/relatorio-incidentes.txt
```

Resultado:

```
     10 192.168.1.15
      4 172.16.0.8
      4 10.0.0.45
      3 10.0.0.99
```

- `awk`: a expressão `^[45]` seleciona status iniciados em 4 ou 5 e extrai o IP.
- `sort | uniq -c`: agrupa e conta os erros por IP.
- `sort -nr`: ordena do maior para o menor.
- `>`: grava o resultado no arquivo, substituindo o conteúdo anterior.

Interpretação: nem todo IP da lista é um atacante. O `172.16.0.8` recebeu erros 500, que são falhas do servidor. Já o `10.0.0.45` procurou caminhos sensíveis (`/admin/config`, `/admin/db_dump`, `/wp-admin`, `/.env`), o que indica varredura, e o `10.0.0.99` repetiu falhas de login.

## Atividade 4: Edição em lote com `sed`

```bash
sed -i 's/^PORT=8080$/PORT=3000/' backend/.env
```

- `-i`: altera o próprio arquivo.
- `s/antigo/novo/`: substitui um texto por outro.
- `^` e `$`: marcam início e fim da linha, para alterar apenas a linha exata.

(Comando apresentado como resposta à pesquisa. O arquivo foi mantido com `PORT=8080`, conforme a Atividade 2.)

Em pipelines de CI/CD não há uma pessoa para operar um editor. O `sed` não é interativo, produz o mesmo resultado em todas as execuções, pode ser versionado e revisado junto com o script e reduz erros de digitação. Um cuidado: se o padrão não for encontrado, o `sed` não acusa erro, então vale conferir depois com `grep -q '^PORT=3000$' backend/.env`.

## Atividade 5: Experimentação com IA

Síntese sobre `chmod 777` em diretórios de upload:

- **Risco:** o 777 permite que qualquer usuário ou processo grave na pasta. A execução remota de código acontece quando um arquivo malicioso enviado para lá (por exemplo, um `.php`) pode ser **interpretado pelo servidor web**. A permissão facilita plantar o arquivo, e a configuração do servidor permite executá-lo.
- **Usuário e grupo:** o código pertence a um usuário de deploy, e o servidor web (`www-data`) acessa pelo grupo, sem permissão de escrita no código.
- **Permissões:** diretórios de código `755` (ou `750`) e arquivos `644` (ou `640`). O diretório de upload, o único gravável pela aplicação, com dono `www-data` e permissão `750`; os arquivos enviados com `640`.
- **Defesas complementares:** não executar scripts na pasta de upload, guardá-la fora da raiz pública, validar tipo e tamanho e renomear os arquivos recebidos.

**Conclusão:** permissões corretas reduzem o risco, mas não bastam sozinhas. É preciso também impedir a execução e validar os uploads.
