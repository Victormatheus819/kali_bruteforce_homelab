# Desafio : Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Documentação do desafio de Simulação de ataque de Brute Force de Senhas com Medusa e Kali Linux


## Maquinas virtuais :

| OS | Virtualizador | Papel |
|------|---------------------|-----------|
| Kali Linux | VMBOX 7.22 | Atacante
| Metasploitable 2 | VMBOX 7.22  | Alvo

## Ferramentas Utilizadas : Medusa ,Nmap 



## Teste realizados :

### Teste 1 : Enumeração dos serviços da maquina alvo
Utlizando a ferramenta Nmap,foi feita a varredura  dos ser viços abertos na maquina alvo, onde se constatou que  está em aberto as portas : 21/ftp ,  22/ssh , 80/tcp, 139/netbios-ssn , 445/netbios-ssn. 

Uma falha constatada nesse teste é a divulgação da versão do protocolo utilizado pelo alvo,facilitando a descoberta de possiveis vulnerabilidades presentes nele 

### Teste 2 : Ataque de força bruta contra o FTP

Primeira mente foi testado se o servidor de FTP  de sistema alvo estava aceitando conexões através do comando:```ftp <ip  da maquina alvo > ``` .

Retornando o resultado :
 Connected to < ip do alvo > 
 220 (vsFTP2.3.4)

Após isso foi utiizado a ferramenta Medusa para tentativa de ataque de força bruta ao serviço utilizando de duas wordlists : users.txt e pass.txt

o sequinte Comando foi utilizado : ```medusa -h <ip do alvo> -U users.txt -P  pass.txt - M ftp - t 6```

A ferramenta foi executada fez as tentativas combinando os  usuarios e as senhas  até obter o exito com :
 ![alt text](print1.png "resultado da tentativa do medusa")

Uma recomendação de segurança para esse teste seria a criação de senhas mais fortes para o serviço e a troca de da utilização de ftp por sftp

### Teste 3 : Ataque de Força bruta por Login WEB

Esse teste teve o intuito de executar um ataque de força bruta em uma pagina web.

O alvo será o DVWA utilizando o seguinte comando :
```medusa -h <ip do alvo> -U users.txt -P pass.txt - M http \  -m PAGE '/dvwa/login.php'\ -m FORM : 'username=^USER^&password=^PASS^&Login=Login \ -m 'FAIL=Login Failed ' - t 6```

Obtendo sucesso : 
![alt text](print2.png "resultado da tentativa do medusa")
 
 Acessando a pagina < ip do alvo>/dvwa/login e colocando as credenciais corretas se obtem :

![alt text](print3.png "resultado da tentativa do medusa")

Indicando que conseguimos encontrar credenciais validas e ter acesso ao painel administrativo

Nesse Caso é recomendado  que se implemente um bloqueio por tentativas de acesso

### Teste 4 : Enumeração SMB e Password Spraying

Esse teste teve um intuito de realizar a enumeração de serviçs smb e um ataque de password spraying

Utilizando o comando : ```enum$linux -a <ip do alvo >``` conseguimos enummerar muitas informações do serviço smb , por exemplo o nome dos usuarios.

Então criamos os arquivos smb_users.txt com o nome de usuarios e o arquivo senhas_spray.txt  com aos senhas , depois utilizamos o comando : ```medusa <ip do alvo> -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50``` teremos esse resultado:

![alt text](print4.png "resultado da tentativa do medusa")

Após isso para comprovar a validade das credenciais utilizamos o smbclient obtendo esse resultado :
![alt text](print5.png "resultado da tentativa do medusa")
O que indica que nossa credenciais são validas 

A recomendação para esse caso seria o fortalecimento da segurança nesse serviço.




 



