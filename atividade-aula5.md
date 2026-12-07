# Aula 05 — Estrutura de Diretórios do Linux (FHS) e Pastas Departamentais com Permissões

## 1. Identificação

- **Aluno:** Elioenai Adalberto Silva Santos
- **Instituição:** Instituto Federal de Alagoas (IFAL) — Campus Maceió
- **Curso:** Técnico em Desenvolvimento de Sistemas
- **Turma:** 912-A
- **Data:** 07/12/2026
- **Disciplina:** Laboratório de Sistemas Operacionais e Redes

## 2. Objetivo

O objetivo desta atividade foi conhecer a estrutura de diretórios padrão do Linux (FHS), compreender a função das principais pastas do sistema e criar uma estrutura de diretórios para simular departamentos de uma empresa.

Também foram praticados comandos para criação de diretórios, gerenciamento de usuários e grupos, alteração de proprietários e configuração de permissões de acesso.

## 3. Ambiente utilizado

- **Virtualizador:** Oracle VM VirtualBox
- **Sistema operacional:** Ubuntu Server
- **Terminal:** Terminal do Linux
- **Usuário administrativo:** administrador
- **Usuários utilizados:** fulano, cicrano, beltrano e novato.

## 4. Procedimentos realizados

### 4.1. Passo 1 — Explorando as pastas do sistema

Inicialmente, foi acessada a raiz do sistema Linux utilizando o comando `cd /`. Em seguida, foi utilizado `ls` para visualizar os diretórios principais.

```bash
cd /
ls
```

Depois, foram consultados os diretórios `/bin` e `/sbin` para verificar se são links simbólicos.

```bash
ls -ld /bin /sbin
```

Também foi acessado o diretório `/etc`, utilizando os comandos `pwd` e `ls -F | head -n 15` para identificar a localização atual e listar os primeiros itens.

```bash
cd /etc
pwd
ls -F | head -n 15
```

Por último, foram consultados os registros de autenticação do sistema.

```bash
sudo tail -n 10 /var/log/auth.log
```

**Evidências:**

![Listagem da raiz](aula5_ls_raiz.png)

![Diretórios bin e sbin](aula5_bin_sbin.png)

![Consulta do diretório etc](aula5_etc_pwd.png)

![Registros de autenticação](aula5_auth_log.png)

Os comandos permitiram conhecer a organização dos diretórios do Linux. Também foi possível observar a função dos diretórios principais e consultar informações relacionadas à autenticação do sistema.

### 4.2. Passo 2 — Criando as pastas dos departamentos

Nesta etapa, foi criada uma estrutura de diretórios para representar dois departamentos de uma empresa: Tecnologia da Informação e Vendas.

O departamento de TI recebeu a pasta `ti-dept`, com a subpasta `projetos`. O departamento de Vendas recebeu a pasta `vendas-dept`, com a subpasta `relatorios`.

Para criar os diretórios de uma só vez, foi utilizado o comando `mkdir -p`.

```bash
cd /srv
sudo mkdir -p ti-dept/projetos vendas-dept/relatorios
ls -R
```

O comando `ls -R` foi utilizado para visualizar a estrutura criada, incluindo as subpastas.

**Evidência:**

![Criação e listagem dos diretórios](aula5_mkdir_ls_r.png)

A listagem permite verificar a criação das pastas dos dois departamentos e suas respectivas subpastas.

### 4.3. Passo 3 — Criando os grupos e adicionando os usuários

Foram criados dois grupos para separar os usuários de acordo com seus departamentos.

```bash
sudo groupadd ti-group
sudo groupadd vendas-group
```

Em seguida, os usuários foram adicionados aos respectivos grupos utilizando o comando `usermod -aG`.

```bash
sudo usermod -aG ti-group fulano
sudo usermod -aG vendas-group cicrano
```

Depois, foram consultadas as informações dos usuários com o comando `id`.

```bash
id fulano
id cicrano
```

O usuário Fulano foi associado ao grupo `ti-group`, enquanto Cicrano foi associado ao grupo `vendas-group`. O usuário Novato permaneceu sem esses grupos departamentais.

**Evidência:**

![Identificação de usuários e grupos](aula5_grupos_id.png)

A consulta permite verificar os grupos aos quais cada usuário pertence, demonstrando como o Linux organiza os acessos por meio de grupos.

### 4.4. Passo 4 — Definindo donos e permissões das pastas

Inicialmente, foram verificadas as permissões e os proprietários das pastas criadas.

```bash
ls -ld ti-dept vendas-dept
```

Depois, foi utilizado o comando `chown` para definir o usuário administrador como proprietário e atribuir o grupo correspondente a cada departamento.

```bash
sudo chown -R administrador:ti-group ti-dept
sudo chown -R administrador:vendas-group vendas-dept
```

Em seguida, foi aplicada a permissão `770` nas duas estruturas.

```bash
sudo chmod -R 770 ti-dept
sudo chmod -R 770 vendas-dept
```

Por fim, foi realizada uma nova consulta para verificar as alterações.

```bash
ls -ld ti-dept vendas-dept
```

A permissão `770` significa que o proprietário e os integrantes do grupo possuem permissão de leitura, escrita e execução. Os demais usuários não possuem acesso.

**Evidência:**

![Alteração de proprietários e permissões](aula5_chown_chmod.png)

O resultado permite verificar a configuração dos proprietários, grupos e permissões das pastas departamentais.

### 4.5. Passo 5 — Criando um arquivo confidencial

Foi criado um arquivo chamado `arquitetura_rede.txt` dentro da pasta de projetos do departamento de TI.

```bash
sudo touch ti-dept/projetos/arquitetura_rede.txt
```

Depois, foram definidos o proprietário, o grupo e as permissões do arquivo.

```bash
sudo chown administrador:ti-group ti-dept/projetos/arquitetura_rede.txt
sudo chmod 660 ti-dept/projetos/arquitetura_rede.txt
```

Para verificar as configurações, foi utilizado:

```bash
ls -l ti-dept/projetos/
```

A permissão `660` permite que o proprietário e os integrantes do grupo leiam e modifiquem o arquivo, enquanto os demais usuários não possuem acesso.

**Evidência:**

![Arquivo com permissão 660](aula5_arquivo_660.png)

A configuração demonstra como proteger arquivos confidenciais, restringindo o acesso somente ao proprietário e aos integrantes do grupo autorizado.

## 5. Testes de isolamento

Após configurar os grupos e as permissões, foram realizados testes com diferentes usuários para verificar se cada um conseguia acessar somente os diretórios permitidos.

### 5.1. Teste A — Usuário Fulano

O primeiro teste foi realizado com o usuário Fulano, que pertence ao grupo `ti-group`.

```bash
su - fulano
whoami
pwd
cd /srv/ti-dept
ls -l projetos/
echo "Rede do lab: 172.20.20.0/22" >> projetos/arquitetura_rede.txt
cat projetos/arquitetura_rede.txt
exit
```

Como Fulano pertence ao grupo de TI, ele possui autorização para acessar a pasta, visualizar o arquivo e realizar alterações.

**Evidência:**

![Teste A com Fulano](aula5_teste_a_fulano.png)

O teste demonstra o acesso permitido ao departamento de TI, conforme as permissões configuradas.

### 5.2. Teste B — Usuário Cicrano

O segundo teste foi realizado com o usuário Cicrano, que pertence ao grupo `vendas-group`.

```bash
su - cicrano
cd /srv/ti-dept
cd /srv/vendas-dept
ls
exit
```

Ao tentar acessar a pasta do departamento de TI, o usuário recebe a mensagem `Permission denied`, pois não pertence ao grupo autorizado.

Entretanto, consegue acessar normalmente a pasta do departamento de Vendas.

**Evidência:**

![Teste B com Cicrano](aula5_teste_b_cicrano.png)

O resultado demonstra que o isolamento entre departamentos está funcionando corretamente.

### 5.3. Teste C — Usuário Novato

O terceiro teste foi realizado com o usuário Novato, que não pertence aos grupos departamentais.

```bash
su - novato
cd /srv/ti-dept
cd /srv/vendas-dept
exit
```

O usuário Novato não possui autorização para acessar nenhuma das duas pastas, recebendo a mensagem `Permission denied` nas tentativas.

**Evidência:**

![Teste C com Novato](aula5_teste_c_novato.png)

O teste demonstra que usuários externos aos grupos departamentais não conseguem acessar os diretórios protegidos.

## 6. Desafio de laboratório

### 6.1. Criando o departamento de Diretoria

No desafio, foi proposta a criação de um terceiro departamento chamado Diretoria, utilizando o usuário Beltrano e o grupo `diretoria-group`.

A pasta principal utilizada foi `/srv/diretoria-dept`.

Foram necessários os seguintes procedimentos:

```bash
sudo mkdir -p /srv/diretoria-dept
sudo groupadd diretoria-group
sudo usermod -aG diretoria-group beltrano
sudo chown -R administrador:diretoria-group /srv/diretoria-dept
sudo chmod -R 770 /srv/diretoria-dept
```

### 6.2. Criando o arquivo confidencial da Diretoria

Dentro da pasta da Diretoria, foi criado o arquivo `orcamento.txt`.

```bash
sudo touch /srv/diretoria-dept/orcamento.txt
sudo chown administrador:diretoria-group /srv/diretoria-dept/orcamento.txt
sudo chmod 660 /srv/diretoria-dept/orcamento.txt
```

Essas configurações permitem que o proprietário e os integrantes do grupo da Diretoria tenham acesso ao arquivo, enquanto os demais usuários ficam sem permissão.

### 6.3. Testando o acesso de Beltrano e Fulano

O usuário Beltrano foi utilizado para verificar o acesso permitido ao departamento da Diretoria.

```bash
su - beltrano
whoami
cd /srv/diretoria-dept
ls -l
exit
```

Depois, foi realizado o teste com Fulano, que não pertence ao grupo `diretoria-group`.

```bash
su - fulano
cd /srv/diretoria-dept
exit
```

Beltrano deve conseguir acessar o diretório por pertencer ao grupo autorizado. Já Fulano deve receber a mensagem `Permission denied`.

**Evidências:**

![Desafio da Diretoria com Beltrano](aula5_desafio_beltrano.png)

![Desafio da Diretoria com Fulano](aula5_desafio_fulano.png)

Os testes demonstram a aplicação das permissões também no terceiro departamento, reforçando o isolamento entre os usuários.

## 7. Explicação dos comandos utilizados

| Comando | Função |
|---|---|
| `cd /etc` | Acessa o diretório `/etc`. |
| `pwd` | Mostra o caminho do diretório atual. |
| `ls -F` | Lista arquivos e identifica diretórios com uma barra no final. |
| `ls -R` | Lista diretórios e seus conteúdos de forma recursiva. |
| `ls -ld` | Mostra informações detalhadas de um diretório. |
| `tail -n 10` | Mostra as últimas dez linhas de um arquivo. |
| `mkdir -p` | Cria diretórios e subdiretórios necessários. |
| `groupadd` | Cria um novo grupo no Linux. |
| `usermod -aG` | Adiciona um usuário a um grupo complementar. |
| `id` | Mostra informações de identificação e grupos do usuário. |
| `chown -R` | Altera proprietário e grupo de arquivos e diretórios recursivamente. |
| `chmod 770` | Concede controle total ao proprietário e ao grupo, bloqueando os demais. |
| `chmod 660` | Concede leitura e escrita ao proprietário e ao grupo. |
| `touch` | Cria um arquivo vazio quando ele ainda não existe. |
| `su` | Troca para outro usuário sem iniciar um ambiente de login completo. |
| `su -` | Troca de usuário iniciando um ambiente de login completo. |
| `whoami` | Mostra o nome do usuário atual. |
| `cat` | Exibe o conteúdo de um arquivo. |
| `exit` | Encerra a sessão do usuário atual. |

## 8. Problemas e soluções

Durante a atividade, foi necessário observar cuidadosamente as permissões e os grupos associados a cada diretório.

Um dos pontos importantes foi compreender que a ausência de permissão de execução em um diretório impede que o usuário entre nele.

Também foi importante utilizar o parâmetro `-aG` ao adicionar usuários aos grupos, pois ele permite acrescentar um grupo sem remover os demais grupos complementares.

Outro cuidado foi utilizar `su -` nos testes, garantindo que o usuário entrasse com seu próprio ambiente de login e suas associações de grupos atualizadas.

## 9. Conclusão

A atividade permitiu compreender melhor a estrutura de diretórios do Linux e a importância do padrão FHS para a organização do sistema operacional.

Por meio dos comandos utilizados, foi possível criar diretórios, organizar departamentos, cadastrar grupos, adicionar usuários e configurar permissões específicas para arquivos e pastas.

Os testes realizados com Fulano, Cicrano e Novato demonstraram como o Linux controla o acesso aos recursos de acordo com os grupos e as permissões estabelecidas.

O desafio da Diretoria reforçou os conhecimentos adquiridos, mostrando como criar uma estrutura protegida para um novo departamento.

Conclui-se que o gerenciamento adequado de usuários, grupos e permissões é fundamental para a segurança, organização e administração de servidores Linux.
