# Aula 05 — Acesso Remoto SSH via Redirecionamento de Portas no VirtualBox e Diagnóstico de Rede

## 1. Identificação

- **Aluno:** Elioenai Adalberto Silva Santos
- **Instituição:** Instituto Federal de Alagoas (IFAL) — Campus Maceió
- **Curso:** Técnico em Desenvolvimento de Sistemas
- **Turma:** 912-A
- **Data:** 07/12/2026
- **Disciplina:** Laboratório de Sistemas Operacionais e Redes
- **Prática:** Acesso Remoto SSH e Diagnóstico de Rede

## 2. Objetivo

O objetivo desta atividade foi compreender o funcionamento do acesso remoto por meio do protocolo SSH (Secure Shell), utilizando o redirecionamento de portas do VirtualBox no modo NAT.

Também foram realizados procedimentos de diagnóstico de rede no Ubuntu Server e no Windows, incluindo a identificação de interfaces de rede, endereços IP, gateways, rastreamento de rotas, monitoramento de portas TCP e verificação de sessões remotas ativas.

## 3. Ambiente utilizado

### 3.1. Máquina virtual

- **Virtualizador:** Oracle VM VirtualBox
- **Sistema operacional:** Ubuntu Server 22.04.5 LTS
- **Nome da máquina virtual:** ubuntu-avaliacao2
- **Usuário administrativo:** administrador
- **Interface de rede:** enp0s3
- **Endereço IPv4 em NAT:** 10.0.2.15
- **Máscara de rede:** 255.255.255.0
- **Gateway padrão:** 10.0.2.2
- **Endereço MAC:** 08:00:27:51:02:bc

### 3.2. Configuração de hardware de referência do laboratório

- **Memória RAM:** 512 MB
- **Processadores virtuais:** 1 CPU
- **Armazenamento:** 32 GB de disco virtual VDI com alocação dinâmica.

Esses são os parâmetros padrão de referência indicados no material da disciplina.

### 3.3. Máquina hospedeira

- **Sistema operacional:** Windows
- **Terminal utilizado:** Windows PowerShell
- **Endereço de conexão SSH:** 127.0.0.1
- **Porta do hospedeiro:** 5222
- **Porta do servidor SSH:** 22

## 4. Procedimentos realizados

### 4.1. Diagnóstico inicial da rede no Ubuntu Server

Inicialmente, foi acessado o Ubuntu Server pelo VirtualBox utilizando o usuário administrador.

Foi utilizado o comando:

```bash
netplan status
```

Esse comando permite consultar o estado das interfaces de rede e verificar suas configurações.

Em seguida, foi verificada a instalação do servidor SSH:

```bash
dpkg -l | grep openssh-server
```

Para instalar as ferramentas necessárias ao diagnóstico de rede, foram utilizados:

```bash
sudo apt update
sudo apt install -y net-tools traceroute
```

Caso o servidor SSH não estivesse instalado, foi utilizado:

```bash
sudo apt install -y openssh-server
```

### 4.2. Inspeção das interfaces de rede com ifconfig

Foi utilizado o comando:

```bash
ifconfig
```

Esse comando permite visualizar as interfaces de rede, os endereços IPv4, as máscaras de sub-rede e os endereços MAC.

A interface principal identificada foi `enp0s3`, configurada no modo NAT.

O endereço IPv4 registrado anteriormente foi `10.0.2.15`, com máscara `255.255.255.0`.

**Evidência:**

![Diagnóstico das interfaces com ifconfig](imagens/aula5_ifconfig.png)

### 4.3. Verificação do gateway com route -n

Foi utilizado o comando:

```bash
route -n
```

Esse comando apresenta a tabela de roteamento do Linux.

A rota padrão é identificada pelo destino `0.0.0.0`, indicando o gateway utilizado para encaminhar o tráfego destinado a outras redes.

No modo NAT, o gateway de referência identificado foi `10.0.2.2`, através da interface `enp0s3`.

**Evidência:**

![Tabela de rotas com route -n](imagens/aula5_route.png)

### 4.4. Rastreamento de rotas com traceroute

Foi utilizado o comando:

```bash
traceroute 8.8.8.8
```

O utilitário traceroute permite observar os saltos percorridos pelos pacotes até um destino externo.

O primeiro salto esperado no modo NAT é o gateway virtual do VirtualBox, `10.0.2.2`.

Os demais saltos representam os roteadores intermediários encontrados no caminho até o destino.

**Evidência:**

![Rastreamento de rotas com traceroute](imagens/aula5_traceroute.png)

### 4.5. Inspeção de usuários conectados com w

Foi utilizado o comando:

```bash
w
```

Esse comando apresenta os usuários conectados ao servidor, os terminais utilizados, o tempo de atividade e os processos em execução.

Na conexão local, o terminal esperado é identificado como `tty1`.

**Evidência:**

![Usuários e terminais conectados](imagens/aula5_w_local.png)

## 5. Diagnóstico no Windows e configuração do redirecionamento

### 5.1. Inspeção das interfaces do Windows

No Windows, foi aberto o PowerShell e executado o comando:

```powershell
ipconfig /all
```

Esse comando permite consultar os adaptadores de rede, os endereços IPv4, as máscaras de sub-rede, os gateways e os endereços MAC do computador hospedeiro.

A comparação entre o endereço MAC do Windows e o endereço MAC da máquina virtual permite identificar as interfaces físicas e virtuais utilizadas.

### 5.2. Verificação da porta antes do redirecionamento

Antes de configurar o redirecionamento de portas, foi executado no PowerShell:

```powershell
netstat -an | findstr 5222
```

A finalidade foi verificar se a porta TCP 5222 estava sendo utilizada ou permanecia sem uma conexão em escuta.

Antes da criação da regra, não deveria aparecer nenhuma linha correspondente à porta 5222.

**Evidência:**

![Verificação da porta antes do redirecionamento](imagens/aula5_netstat_antes.png)

### 5.3. Configuração do redirecionamento de portas no VirtualBox

Com a máquina virtual desligada, foi acessada a configuração de rede do VirtualBox.

O procedimento realizado foi:

1. Selecionar a máquina virtual Ubuntu Server.
2. Abrir Configurações.
3. Entrar na opção Rede.
4. Selecionar Adaptador 1.
5. Manter o modo de conexão NAT.
6. Abrir a opção Avançado.
7. Entrar em Redirecionamento de Portas.
8. Criar uma nova regra de redirecionamento.

A regra configurada possui os seguintes parâmetros:

| Campo | Configuração |
|---|---|
| Nome | SSH |
| Protocolo | TCP |
| IP do hospedeiro | 127.0.0.1 |
| Porta do hospedeiro | 5222 |
| IP do convidado | 10.0.2.15 |
| Porta do convidado | 22 |

Essa configuração permite encaminhar as conexões recebidas na porta 5222 do Windows para a porta 22 do Ubuntu Server.

**Evidência:**

![Regra de redirecionamento SSH no VirtualBox](imagens/aula5_regra_ssh.png)

### 5.4. Verificação da porta após o redirecionamento

Após salvar a regra, foi aberto novamente o PowerShell do Windows.

O comando utilizado foi:

```powershell
netstat -an | findstr 5222
```

A porta 5222 deveria aparecer no estado `LISTENING`, indicando que o VirtualBox está aguardando conexões nessa porta.

**Evidência:**

![Porta 5222 em estado LISTENING](imagens/aula5_netstat_listening.png)

## 6. Teste de conexão SSH remota

### 6.1. Conexão pelo PowerShell

Para estabelecer a conexão remota, foi utilizado o comando:

```powershell
ssh -p 5222 administrador@127.0.0.1
```

Na primeira conexão, foi necessário confirmar a autenticidade da chave do servidor digitando:

```text
yes
```

Em seguida, foi informada a senha do usuário administrador.

O acesso permite utilizar o terminal do Ubuntu Server remotamente através do Windows.

**Evidência:**

![Conexão remota SSH pelo PowerShell](imagens/aula5_ssh_conexao.png)

### 6.2. Verificação da conexão ativa com netstat

Com a sessão SSH aberta, foi utilizada uma segunda janela do PowerShell.

O comando executado foi:

```powershell
netstat -an | findstr 5222
```

Durante uma conexão ativa, o estado `ESTABLISHED` indica que existe uma comunicação TCP estabelecida entre o cliente SSH e a porta de redirecionamento do VirtualBox.

**Evidência:**

![Conexão TCP em estado ESTABLISHED](imagens/aula5_netstat_established.png)

### 6.3. Verificação da sessão SSH com w

Dentro do terminal remoto conectado ao Ubuntu Server, foi executado:

```bash
w
```

A saída permite observar a sessão local `tty1` e a sessão remota identificada como `pts/0`.

O terminal `pts/0` representa uma sessão aberta remotamente por meio do SSH.

**Evidência:**

![Verificação da sessão remota com w](imagens/aula5_w_ssh.png)

Para encerrar a conexão remota, foi utilizado:

```bash
exit
```

## 7. Problemas, soluções e conclusão

### 7.1. Problemas e soluções

Durante a execução da prática, foram analisadas possíveis dificuldades relacionadas à instalação dos utilitários de diagnóstico, ao funcionamento do serviço SSH e à configuração do redirecionamento de portas.

A configuração correta da regra NAT é essencial para permitir que o Windows alcance o servidor Ubuntu por meio da porta 5222, encaminhando a conexão para a porta 22 da máquina virtual.

O uso dos comandos `netstat -an`, `ssh` e `w` permite verificar diferentes etapas da comunicação remota.

### 7.2. Conclusão

A atividade permitiu compreender o funcionamento do protocolo SSH e sua utilização para administrar servidores Linux remotamente.

Também foi possível estudar o funcionamento do modo NAT do VirtualBox, a importância do redirecionamento de portas e os procedimentos de diagnóstico de rede nos sistemas Windows e Linux.

A utilização dos comandos `ifconfig`, `route -n`, `traceroute`, `netstat -an` e `w` demonstrou como é possível identificar interfaces, gateways, caminhos de rede, portas TCP e sessões de usuários conectados.

Dessa forma, a prática contribuiu para o desenvolvimento de conhecimentos sobre administração de servidores, conectividade e acesso remoto seguro.
