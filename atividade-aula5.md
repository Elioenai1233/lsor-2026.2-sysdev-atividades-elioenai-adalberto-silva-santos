# Aula 05 — Estrutura de Diretórios do Linux (FHS) e Pastas Departamentais com Permissões

## 1. Identificação

- Aluno: Elioenai Adalberto Silva Santos
- Instituição: IFAL — Campus Maceió
- Curso: Técnico em Desenvolvimento de Sistemas
- Turma: 912-A
- Matrícula: 2024333642
- Data: 07/12/2026
- Disciplina: Laboratório de Sistemas Operacionais e Redes

## 2. Objetivo

Conhecer a estrutura de diretórios do Linux por meio do padrão FHS, compreender a função das principais pastas do sistema e praticar a criação de diretórios departamentais.

Também foram trabalhados o gerenciamento de grupos, a configuração de donos e permissões de arquivos e diretórios, além de testes de controle de acesso entre diferentes usuários.

## 3. Ambiente utilizado

- Virtualizador: Oracle VM VirtualBox
- Sistema operacional: Ubuntu Server 
- Memória RAM: [1]
- Usuário administrador: administrador
- Usuários utilizados: fulano, cicrano, beltrano e novato.

## 4. Procedimentos realizados

### Passo 1 — Explorando as pastas do sistema

Inicialmente, acessei a raiz do sistema Linux e listei seus principais diretórios. Depois, verifiquei os links simbólicos de `/bin` e `/sbin` e explorei a pasta `/etc`.

Comandos utilizados:

```bash
cd /
ls
ls -ld /bin /sbin
cd /etc
pwd
ls -F | head -n 15
sudo tail -n 10 /var/log/auth.log
```

[Se utilizou journalctl, registrar aqui o comando executado.]

![Pastas da raiz](imagens/aula5_ls_raiz.png)

![Links simbólicos](imagens/aula5_bin_sbin.png)

![Exploração da pasta etc](imagens/aula5_etc_pwd.png)

![Registro de autenticação](imagens/aula5_auth_log.png)

Os comandos permitiram identificar a organização dos diretórios do Linux, verificar os links simbólicos e consultar informações de autenticação do sistema.

### Passo 2 — Criando as pastas dos departamentos

Foi criada uma estrutura de diretórios para representar os departamentos de Tecnologia da Informação e Vendas.

Comandos utilizados:

```bash
cd /srv
sudo mkdir -p ti-dept/projetos vendas-dept/relatorios
ls -R
```

![Criação das pastas](imagens/aula5_mkdir_ls_r.png)

A estrutura foi criada corretamente, com as pastas `projetos` e `relatorios` dentro de seus respectivos departamentos.

### Passo 3 — Criando grupos e adicionando usuários

Foram criados dois grupos para separar os departamentos. O usuário fulano foi adicionado ao grupo de TI e o usuário cicrano ao grupo de Vendas.

Comandos utilizados:

```bash
sudo groupadd ti-group
sudo groupadd vendas-group
sudo usermod -aG ti-group fulano
sudo usermod -aG vendas-group cicrano
id fulano
id cicrano
```

![Grupos e usuários](imagens/aula5_grupos_id.png)

A verificação dos usuários permitiu confirmar a associação aos grupos correspondentes.

### Passo 4 — Definindo donos e permissões das pastas

Inicialmente, as pastas pertenciam ao usuário root. Em seguida, foram alterados os donos e grupos para o usuário administrador e os respectivos grupos departamentais.

Foram aplicadas permissões 770, permitindo acesso completo ao dono e aos membros do grupo, bloqueando os demais usuários.

Comandos utilizados:

```bash
ls -ld ti-dept vendas-dept
sudo chown -R administrador:ti-group ti-dept
sudo chown -R administrador:vendas-group vendas-dept
sudo chmod -R 770 ti-dept
sudo chmod -R 770 vendas-dept
ls -ld ti-dept vendas-dept
```

![Donos e permissões](imagens/aula5_chown_chmod.png)

A verificação mostrou que as pastas passaram a pertencer ao administrador e aos grupos correspondentes, com permissões restritas aos demais usuários.

### Passo 5 — Criando um arquivo confidencial

Foi criado o arquivo `arquitetura_rede.txt` dentro da pasta de projetos da equipe de TI.

Foram definidos o proprietário, o grupo e a permissão 660.

Comandos utilizados:

```bash
sudo touch ti-dept/projetos/arquitetura_rede.txt
sudo chown administrador:ti-group ti-dept/projetos/arquitetura_rede.txt
sudo chmod 660 ti-dept/projetos/arquitetura_rede.txt
ls -l ti-dept/projetos/
```

![Arquivo confidencial](imagens/aula5_arquivo_660.png)

O arquivo ficou disponível para leitura e escrita pelo dono e pelo grupo, sem permissões para outros usuários.

## 5. Testes de isolamento

### Teste A — Fulano

O usuário fulano foi utilizado para verificar o acesso à pasta de TI. Como pertence ao grupo ti-group, conseguiu entrar na pasta, visualizar os arquivos e escrever no arquivo confidencial.

Comandos utilizados:

```bash
su - fulano
whoami
pwd
cd /srv/ti-dept
ls -l projetos/
echo Rede\ do\ lab:\ 172.20.20.0/22 >> projetos/arquitetura_rede.txt
cat projetos/arquitetura_rede.txt
exit
```

![Teste A — Fulano](imagens/aula5_teste_a_fulano.png)

O acesso foi permitido, conforme esperado.

### Teste B — Cicrano

O usuário cicrano foi utilizado para testar o isolamento entre os departamentos.

Comandos utilizados:

```bash
su - cicrano
cd /srv/ti-dept
cd /srv/vendas-dept
ls
exit
```

![Teste B — Cicrano](imagens/aula5_teste_b_cicrano.png)

O acesso à pasta de TI foi negado, enquanto o acesso à pasta de Vendas foi permitido.

### Teste C — Novato

O usuário novato foi utilizado para verificar se usuários que não pertencem aos grupos departamentais conseguem acessar as pastas.

Comandos utilizados:

```bash
su - novato
cd /srv/ti-dept
cd /srv/vendas-dept
exit
```

![Teste C — Novato](imagens/aula5_teste_c_novato.png)

O acesso às duas pastas foi negado, demonstrando o isolamento dos departamentos.

## 6. Desafio de laboratório — Diretoria

Foi criado um terceiro departamento, chamado Diretoria, com o grupo diretoria-group e o usuário beltrano.

Comandos utilizados:

```bash
cd /srv
sudo mkdir -p diretoria-dept
sudo groupadd diretoria-group
sudo usermod -aG diretoria-group beltrano
sudo chown administrador:diretoria-group diretoria-dept
sudo chmod 770 diretoria-dept
sudo touch diretoria-dept/orcamento.txt
sudo chown administrador:diretoria-group diretoria-dept/orcamento.txt
sudo chmod 660 diretoria-dept/orcamento.txt
ls -l diretoria-dept/
```

### Teste com Beltrano

```bash
su - beltrano
whoami
cd /srv/diretoria-dept
echo Orcamento\ da\ diretoria >> orcamento.txt
cat orcamento.txt
exit
```

![Desafio — Beltrano](imagens/aula5_desafio_beltrano.png)

O usuário beltrano conseguiu acessar e modificar o arquivo do departamento da Diretoria.

### Teste com Fulano

```bash
su - fulano
cd /srv/diretoria-dept
exit
```

![Desafio — Fulano](imagens/aula5_desafio_fulano.png)

O acesso foi negado, pois o usuário fulano não pertence ao grupo diretoria-group.

## 7. Explicação dos comandos utilizados

| Comando | Função |
|---|---|
| `cd /etc` | Entra na pasta /etc. |
| `pwd` | Mostra o diretório atual. |
| `ls -F` | Lista arquivos e identifica diretórios. |
| `ls -R` | Lista diretórios e seus conteúdos recursivamente. |
| `ls -ld` | Mostra informações de um diretório. |
| `tail -n 10` | Mostra as últimas dez linhas de um arquivo. |
| `mkdir -p` | Cria diretórios e subdiretórios. |
| `groupadd` | Cria um grupo no sistema. |
| `usermod -aG` | Adiciona um usuário a um grupo. |
| `id` | Mostra os grupos e identificadores do usuário. |
| `chown -R` | Altera proprietário e grupo de forma recursiva. |
| `chmod 770` | Permite acesso completo ao dono e ao grupo. |
| `chmod 660` | Permite leitura e escrita ao dono e ao grupo. |
| `touch` | Cria um arquivo vazio. |
| `su` | Troca de usuário sem iniciar um ambiente completo de login. |
| `su -` | Troca de usuário iniciando um ambiente completo de login. |
| `whoami` | Mostra o usuário atual. |

## 8. Problemas e soluções

[Descrever um problema que realmente aconteceu durante a prática e como foi resolvido. Caso não tenha ocorrido nenhum problema, informar isso.]

## 9. Conclusão

A atividade permitiu compreender melhor a estrutura de diretórios do Linux e a importância do gerenciamento de usuários, grupos e permissões.

A criação das pastas departamentais demonstrou como é possível separar os arquivos de diferentes equipes, garantindo que cada usuário tenha acesso somente aos recursos autorizados.

Os testes realizados comprovaram a importância das permissões 770 e 660 para a segurança e organização de um servidor Linux.
