# Aula 05 — Estrutura de Diretórios do Linux (FHS) e Pastas Departamentais com Permissões

## 1. Identificação

- **Aluno:** Elioenai Adalberto Silva Santos
- **Instituição:** Instituto Federal de Alagoas (IFAL) — Campus Maceió
- **Curso:** Técnico em Desenvolvimento de Sistemas
- **Turma:** 912-A
- **Data:** 07/12/2026
- **Disciplina:** Laboratório de Sistemas Operacionais e Redes
- **Prática:** Estrutura de Diretórios do Linux (FHS) e Pastas Departamentais com Permissões

## 2. Objetivo

O objetivo desta atividade foi conhecer a estrutura de diretórios do Linux, compreender a função das principais pastas do sistema e aprender a organizar diretórios utilizando comandos do terminal.

Também foram realizados procedimentos de criação de grupos de usuários, definição de proprietários e aplicação de permissões com os comandos `chown` e `chmod`.

Por fim, foram realizados testes de acesso para verificar como as permissões impedem que usuários de outros departamentos acessem arquivos e pastas restritos.

## 3. Ambiente utilizado

- **Virtualizador:** Oracle VM VirtualBox
- **Sistema operacional:** Ubuntu Server
- **Máquina virtual:** ubuntu-server
- **Usuário administrativo:** administrador
- **Usuários utilizados:** fulano, cicrano, beltrano e novato
- **Terminal:** Terminal do Ubuntu Server

## 4. Procedimentos realizados

### 4.1. Passo 1 — Explorando as pastas do sistema

Inicialmente, acessei o diretório raiz do Linux utilizando o comando `cd /`. Em seguida, utilizei o comando `ls` para visualizar os principais diretórios existentes no sistema.

```bash
cd /
ls
```

![Listagem dos diretórios da raiz](imagens/aula5_ls_raiz.png)

A listagem permitiu visualizar a organização dos diretórios principais do Linux, mostrando que todos estão organizados a partir da raiz `/`.

Em seguida, utilizei o comando `ls -ld` para verificar os diretórios `/bin` e `/sbin`.

```bash
ls -ld /bin /sbin
```

![Verificação dos diretórios bin e sbin](imagens/aula5_bin_sbin.png)

Foi possível observar que esses diretórios são links simbólicos que apontam para diretórios dentro de `/usr`, facilitando a organização dos comandos do sistema.

Depois, acessei o diretório `/etc` e utilizei `pwd` para confirmar minha localização. Também utilizei `ls -F | head -n 15` para visualizar os primeiros 15 itens.

```bash
cd /etc
pwd
ls -F | head -n 15
```

![Verificação do diretório etc](imagens/aula5_etc_pwd.png)

O comando `pwd` mostrou o caminho atual, enquanto o `ls -F` permitiu identificar os diretórios e arquivos existentes em `/etc`.

Por último, consultei o log de autenticação do sistema.

```bash
sudo tail -n 10 /var/log/auth.log
```

![Consulta ao log de autenticação](imagens/aula5_auth_log.png)

Esse procedimento permitiu visualizar registros relacionados à autenticação, aos acessos e à utilização de comandos administrativos no sistema.

### 4.2. Passo 2 — Criando as pastas dos departamentos

Nesta etapa, foi criada uma estrutura de diretórios para representar dois departamentos de uma empresa: Tecnologia da Informação e Vendas.

O departamento de TI possui a pasta `ti-dept` e uma subpasta chamada `projetos`. Já o departamento de Vendas possui a pasta `vendas-dept` e uma subpasta chamada `relatorios`.

Para criar os diretórios de uma só vez, utilizei:

```bash
cd /srv
sudo mkdir -p ti-dept/projetos vendas-dept/relatorios
```

Em seguida, utilizei `ls -R` para visualizar toda a estrutura criada.

```bash
ls -R
```

![Criação e listagem das pastas departamentais](imagens/aula5_mkdir_ls_r.png)

O resultado mostrou que as pastas e suas respectivas subpastas foram criadas corretamente dentro de `/srv`.

### 4.3. Passo 3 — Criando grupos e adicionando usuários

Nesta etapa, foram criados dois grupos para separar os usuários de acordo com seus departamentos.

O grupo `ti-group` foi destinado ao departamento de Tecnologia, enquanto `vendas-group` foi destinado ao departamento de Vendas.

Os comandos utilizados foram:

```bash
sudo groupadd ti-group
sudo groupadd vendas-group

sudo usermod -aG ti-group fulano
sudo usermod -aG vendas-group cicrano
```

Depois, utilizei o comando `id` para verificar os grupos dos usuários.

```bash
id fulano
id cicrano
```

![Verificação dos grupos dos usuários](imagens/aula5_grupos_id.png)

A verificação permitiu confirmar a associação dos usuários aos grupos correspondentes. O usuário `fulano` foi associado ao grupo de TI e o usuário `cicrano` ao grupo de Vendas.

O parâmetro `-aG` foi utilizado para adicionar os usuários aos novos grupos sem remover suas associações anteriores.

### 4.4. Passo 4 — Definindo donos e permissões das pastas

Inicialmente, verifiquei os proprietários e as permissões das pastas utilizando:

```bash
ls -ld ti-dept vendas-dept
```

Em seguida, utilizei `chown` para definir o usuário administrador como proprietário e associar cada pasta ao grupo correspondente.

```bash
sudo chown -R administrador:ti-group ti-dept
sudo chown -R administrador:vendas-group vendas-dept
```

Depois, utilizei `chmod` para aplicar a permissão 770 às pastas.

```bash
sudo chmod -R 770 ti-dept
sudo chmod -R 770 vendas-dept
```

Por último, conferi as alterações:

```bash
ls -ld ti-dept vendas-dept
```

![Alteração dos proprietários e permissões](imagens/aula5_chown_chmod.png)

A permissão 770 permite que o proprietário e os integrantes do grupo tenham acesso completo às pastas. Os demais usuários ficam sem permissão de acesso.

### 4.5. Passo 5 — Criando um arquivo confidencial

Nesta etapa, foi criado um arquivo chamado `arquitetura_rede.txt` dentro da pasta de projetos do departamento de TI.

Para isso, utilizei o comando `touch`:

```bash
sudo touch ti-dept/projetos/arquitetura_rede.txt
```

Em seguida, defini o proprietário, o grupo e as permissões do arquivo.

```bash
sudo chown administrador:ti-group ti-dept/projetos/arquitetura_rede.txt

sudo chmod 660 ti-dept/projetos/arquitetura_rede.txt
```

Para verificar o resultado, utilizei:

```bash
ls -l ti-dept/projetos/
```

![Arquivo com permissão 660](imagens/aula5_arquivo_660.png)

O resultado apresenta a permissão `-rw-rw----`, indicando que o proprietário e os integrantes do grupo podem ler e modificar o arquivo, enquanto os outros usuários não possuem acesso.

## 5. Testes de isolamento

Após configurar os grupos e as permissões, foram realizados testes utilizando diferentes usuários para verificar se o isolamento dos departamentos estava funcionando corretamente.

### 5.1. Teste A — Usuário fulano (acesso permitido)

Primeiramente, entrei no sistema utilizando o usuário `fulano`.

```bash
su - fulano
whoami
pwd
```

Depois, acessei a pasta do departamento de TI e verifiquei o arquivo criado.

```bash
cd /srv/ti-dept
ls -l projetos/
```

Para testar a permissão de escrita, utilizei:

```bash
echo "Rede do lab: 172.20.20.0/22" >> projetos/arquitetura_rede.txt

cat projetos/arquitetura_rede.txt
```

![Teste de acesso do usuário fulano](imagens/aula5_teste_a_fulano.png)

O teste demonstrou que o usuário `fulano`, pertencente ao grupo `ti-group`, conseguiu acessar a pasta e ler e escrever no arquivo, conforme as permissões configuradas.

### 5.2. Teste B — Usuário cicrano (acesso negado)

Em seguida, realizei o teste com o usuário `cicrano`, pertencente ao grupo de Vendas.

```bash
su - cicrano
cd /srv/ti-dept
```

Também verifiquei o acesso à pasta do próprio departamento:

```bash
cd /srv/vendas-dept
ls
```

![Teste de acesso do usuário cicrano](imagens/aula5_teste_b_cicrano.png)

O resultado demonstrou que o usuário `cicrano` não conseguiu acessar a pasta do departamento de TI, recebendo a mensagem `Permission denied`. Entretanto, conseguiu acessar normalmente a pasta de Vendas, pois pertence ao grupo correspondente.

### 5.3. Teste C — Usuário novato (acesso negado)

Por último, realizei os testes com o usuário `novato`, que não pertence aos grupos de TI ou Vendas.

```bash
su - novato
cd /srv/ti-dept
```

Depois, também tentei acessar a pasta de Vendas:

```bash
cd /srv/vendas-dept
```

![Teste de acesso do usuário novato](imagens/aula5_teste_c_novato.png)

O resultado demonstrou que o usuário `novato` não conseguiu acessar nenhuma das duas pastas, recebendo a mensagem `Permission denied`. Isso confirma que usuários que não pertencem aos grupos autorizados não conseguem acessar os diretórios departamentais.

## 6. Desafio de laboratório

No desafio, foi criada uma terceira estrutura de departamento, representando a Diretoria.

Primeiramente, criei a pasta e o grupo correspondente.

```bash
sudo mkdir -p /srv/diretoria-dept

sudo groupadd diretoria-group
```

Depois, adicionei o usuário `beltrano` ao grupo da Diretoria.

```bash
sudo usermod -aG diretoria-group beltrano
```

Em seguida, defini o proprietário, o grupo e as permissões da pasta.

```bash
sudo chown -R administrador:diretoria-group /srv/diretoria-dept

sudo chmod 770 /srv/diretoria-dept
```

Criei o arquivo `orcamento.txt` dentro da pasta e configurei suas permissões.

```bash
sudo touch /srv/diretoria-dept/orcamento.txt

sudo chown administrador:diretoria-group /srv/diretoria-dept/orcamento.txt

sudo chmod 660 /srv/diretoria-dept/orcamento.txt
```

Por fim, realizei os testes com os usuários `beltrano` e `fulano`.

![Desafio de acesso do usuário beltrano](imagens/aula5_desafio_beltrano.png)

O usuário `beltrano`, integrante do grupo `diretoria-group`, deve conseguir acessar a pasta da Diretoria e utilizar o arquivo `orcamento.txt`.

![Desafio de acesso do usuário fulano](imagens/aula5_desafio_fulano.png)

Já o usuário `fulano`, que pertence ao grupo de TI e não ao grupo da Diretoria, deve receber a mensagem `Permission denied` ao tentar acessar a pasta.

Os testes demonstram a importância da separação dos departamentos por grupos e permissões específicas.

## 7. Explicação dos comandos utilizados

| Comando | O que significa / o que faz |
|---|---|
| `cd /etc` | Entra no diretório `/etc`. |
| `pwd` | Mostra o caminho do diretório atual. |
| `ls` | Lista arquivos e diretórios. |
| `ls -F` | Identifica os tipos de itens na listagem. |
| `ls -R` | Lista os diretórios e seus conteúdos recursivamente. |
| `ls -ld` | Mostra informações e permissões de um diretório. |
| `sudo tail -n 10` | Mostra as últimas 10 linhas de um arquivo. |
| `mkdir -p` | Cria diretórios e suas subpastas. |
| `groupadd` | Cria um novo grupo de usuários. |
| `usermod -aG` | Adiciona um usuário a um grupo sem remover os grupos anteriores. |
| `id` | Mostra informações de identificação e grupos de um usuário. |
| `chown -R` | Altera o proprietário e o grupo de arquivos e diretórios recursivamente. |
| `chmod 770` | Permite acesso completo ao dono e ao grupo, bloqueando os demais. |
| `chmod 660` | Permite leitura e escrita ao dono e ao grupo, bloqueando os demais. |
| `touch` | Cria um arquivo vazio caso ele ainda não exista. |
| `su` | Troca para outro usuário sem iniciar um ambiente de login completo. |
| `su -` | Troca de usuário iniciando um ambiente de login completo. |
| `whoami` | Mostra o nome do usuário atual. |
| `cat` | Exibe o conteúdo de um arquivo. |
| `echo` | Exibe ou envia um texto para a saída padrão ou para um arquivo. |

## 8. Problemas e soluções

Durante a realização de atividades que envolvem usuários e grupos no Linux, é importante observar que as alterações de associação aos grupos são aplicadas em uma nova sessão de login.

Caso um usuário não consiga acessar uma pasta mesmo depois de ter sido adicionado ao grupo correto, uma solução é encerrar a sessão atual utilizando `exit` e entrar novamente com `su - usuário`.

Também é importante utilizar `sudo` nos comandos que modificam arquivos, diretórios, grupos e permissões do sistema, pois essas operações exigem privilégios administrativos.

Esses cuidados ajudam a evitar erros durante a configuração das permissões e dos acessos.

## 9. Conclusão

A realização desta atividade permitiu compreender melhor a organização do sistema de arquivos Linux e a importância dos diretórios definidos pelo padrão FHS.

Também foi possível aprender a criar estruturas de pastas, organizar usuários em grupos e controlar permissões utilizando os comandos `mkdir`, `groupadd`, `usermod`, `chown` e `chmod`.

Os testes realizados demonstraram que é possível permitir o acesso apenas aos usuários autorizados, impedindo que pessoas de outros departamentos visualizem ou modifiquem arquivos restritos.

Concluo que a utilização correta de grupos e permissões é fundamental para a segurança, organização e administração de servidores Linux, principalmente em ambientes que possuem diferentes usuários e departamentos.
