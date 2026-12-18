# buggem

Ferramenta de linha de comando (CLI) voltada para reconhecimento de rede, varredura de portas TCP, descoberta de hosts ativos, inspeção de interfaces/IPs locais, resolução DNS e comunicação via socket.

## Como executar

1. Baixe o binário **`buggem`** na seção de *Releases* (ou diretamente no repositório).
2. No Linux/macOS, dê permissão de execução:
   ```
   chmod +x buggem
   ```
   *(No Windows, utilize `buggem.exe` no Prompt de Comando ou PowerShell.)*

## Funcionalidades e Exemplos Práticos

### 1. Listar comandos disponíveis
Exibe a arte/lista inicial e as funções suportadas pela ferramenta:
```
./buggem
```

### 2. Interfaces e IPs locais (`ips`)
Mostra as placas de rede da máquina (como `eth0` ou `wlan0`), endereço MAC, flags, IPs associados e o IP local identificado na conexão UDP de saída:
```
./buggem ips
```

### 3. Resolução DNS (`dns`)
Resolve um domínio para os endereços IP correspondentes:
```
./buggem dns scanme.nmap.org
```
> `scanme.nmap.org` é um host de teste público mantido pelo projeto Nmap para verificações básicas de rede.

### 4. Varredura de portas TCP (`scan`)
Realiza um scan concorrente de portas TCP em um host alvo:
```
./buggem scan <host> <porta_inicial> <porta_final> <delay_ms>
```
Exemplo testando localmente (`127.0.0.1`), da porta `20` até a `100`, com atraso de `5ms` por checagem (use `-1` na porta final para ir até `65535`):
```
./buggem scan 127.0.0.1 20 100 5
```

### 5. Descoberta de hosts ativos (`hosts`)
Envia requisições ICMP ping de forma concorrente para identificar hosts que respondem na rede:
```
./buggem hosts <ip_base> <nivel>
```
Exemplo varrendo o último octeto (`.0` a `.255`) com `nivel 1`:
```
sudo ./buggem hosts 192.168.0.0 1
```
> No Linux, a varredura ICMP pode exigir execução com `sudo`.

### 6. Conexão de chat via socket (`chat`)
Conecta a um endereço e porta usando o protocolo escolhido (`tcp` ou `udp`) para troca de mensagens no terminal:
```
./buggem chat <host> <porta> <protocolo>
```
Exemplo de teste local abrindo um listener com Netcat (`nc`) em um terminal:
```bash
nc -lvnp 4444
```
E conectando com o `buggem` em outro terminal:
```
./buggem chat 127.0.0.1 4444 tcp
```
