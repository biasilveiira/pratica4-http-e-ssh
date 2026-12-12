# Prática 03: Processos, Recursos e Portas de Rede

## Atividade 1: Execução em background e encerramento gracioso

```bash
cd ~/app-producao
mkdir -p pids
echo 'pids/' >> .gitignore
python3 -m http.server 8080 --directory backend --bind 127.0.0.1 > logs/api.log 2>&1 &
echo $! > pids/api.pid
cat pids/api.pid
ps aux | grep "http.server 8080" | grep -v grep
kill -15 $(cat pids/api.pid)
```

Fiz dois ajustes de segurança: `--bind 127.0.0.1`, porque o `http.server` serve todos os arquivos de `backend/`, inclusive o `.env`; e `pids/` no `.gitignore`, porque o arquivo de PID é temporário.

### `&` e `> logs/api.log 2>&1`

- `&` executa o processo em segundo plano e libera o terminal.
- `> logs/api.log` grava a saída padrão no arquivo, substituindo o conteúdo anterior.
- `2>&1` envia a saída de erros para o mesmo destino da saída padrão.

### `$!`

Guarda o PID (identificador) do último processo iniciado em segundo plano, neste caso o servidor Python. Salvo em `pids/api.pid`, permite encerrar exatamente esse processo depois.

### SIGTERM (15) x SIGKILL (9)

O `SIGTERM` é um pedido de encerramento: o programa pode tratá-lo, concluir requisições, fechar conexões e salvar dados. O `SIGKILL` não pode ser capturado nem ignorado: o kernel encerra o processo imediatamente.

Começar por `kill -9` é má prática porque interrompe requisições e transações no meio e pode deixar arquivos incompletos ou de trava para trás. Ele deve ser o último recurso. Vale notar que o `http.server` não trata o `SIGTERM`, então apenas termina; o encerramento gracioso depende de a aplicação implementar esse tratamento.

## Atividade 2: Diagnóstico de hardware e portas

### Memória RAM

```bash
free -h
```

| Métrica | Valor |
|---|---|
| Total | 3,0 GiB |
| Em uso (`used`) | 1,8 GiB |
| Buffers/cache (`buff/cache`) | 705 MiB |
| Disponível (`available`) | 1,2 GiB |

Havia ainda 260 MiB livres (`free`) e, na swap, 816 MiB usados de 3,0 GiB. Swap em uso indica que a memória já esteve apertada em algum momento, o que vale acompanhar antes de ir para produção.

**Como interpretar:** o Linux usa a memória ociosa como cache de disco para ganhar desempenho e a libera quando as aplicações precisam. Por isso um valor baixo em `free` não indica falta de memória; o número a observar é o `available`.

### Armazenamento

```bash
df -h /
```

Partição raiz (`/dev/sda2`): 30 GB no total, 11 GB usados, 18 GB disponíveis, **37% de uso**.

### Porta 8080

```bash
python3 -m http.server 8080 --directory backend --bind 127.0.0.1 > logs/api.log 2>&1 &
echo $! > pids/api.pid
ss -ltnp 'sport = :8080'
kill -15 $(cat pids/api.pid)
ss -ltnp 'sport = :8080'
```

Processo escutando na porta: **`python3`, PID 32202**, em `127.0.0.1:8080`.

```
LISTEN 0 5 127.0.0.1:8080 0.0.0.0:* users:(("python3",pid=32202,fd=3))
```

No `ss`, `-l` mostra sockets em escuta, `-t` somente TCP, `-n` portas em números e `-p` o processo. Depois do `kill`, a porta deixa de aparecer, o que confirma o encerramento.

## Atividade 3: VIRT, RES e SHR

- **VIRT:** todo o espaço de endereçamento virtual do processo, incluindo bibliotecas, arquivos mapeados e memória reservada ainda não usada.
- **RES:** a parte que está de fato na RAM.
- **SHR:** a parte da memória residente que pode ser compartilhada com outros processos, como bibliotecas.

Para um processo Node.js ou Python, a **RES** é a que melhor reflete a memória física ocupada. Como ela inclui páginas compartilhadas, somar a RES de vários processos pode contar a mesma memória mais de uma vez.

## Atividade 4: Experimentação com IA

Principais pontos sobre `kill -9` e graceful shutdown:

- A pergunta do prompt merece uma ressalva: `TIME_WAIT` é um estado **normal** do TCP, que aparece no lado que fecha a conexão primeiro, mesmo em encerramentos corretos. Com `kill -9`, o kernel ainda fecha os sockets do processo.
- O problema real é a aplicação não conseguir terminar o que estava fazendo: requisições são cortadas e transações ficam incompletas (o banco tende a desfazê-las ao perceber a desconexão). Sessões órfãs são mais prováveis quando a rede ou a máquina caem.
- No graceful shutdown, a aplicação captura o `SIGTERM`, para de aceitar novas conexões, termina as requisições em andamento, fecha o banco e sai, com um tempo limite.
- Em Node.js usa-se `process.on('SIGTERM', ...)` com `server.close()`; em Python, `signal.signal(signal.SIGTERM, handler)`.

```js
process.on('SIGTERM', () => {
  server.close(() => process.exit(0));
  setTimeout(() => process.exit(1), 10000).unref();
});
```
