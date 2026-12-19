## Desafio DIO

O desafio será realizar, testes de invasão em maquinas virtuais.

##################### AMBIENTE DE MAQUINAS VIRTUAIS #####################

As VMs utilizadas no desafio estão, rodando no PROXMOX

- verificar imagem 0.

#########################################################################

############################## ENUMERAÇÃO ###############################

1 - Realizado o ping, da maquina atacante para a maquina alvo, com o objetivo de testar a conexão.

ping 192.168.10.11

- verificar imagem 1.

2 -  Em seguida foi utilizado, a ferramenta nmap para verficar as portas que estão abertas.

nmap -sV -P 21,22,80,445,139 192.168.10.11

- verificar imagem 2.

3 - Foi verificado que a porta 21, da maquina alvo esta aberta e rodando o serviço

ftp e por ele que será, realizado o ataque.

4 - Realizada uma tentativa de acesso pelo ftp, como não se sabe as credenciais, a tentativa falha

- verificar imagem 3.

#########################################################################

########################### ATAQUE BRUTE FORCE ##########################

5 - Para realizar o ataque brute force, e descobrir as credenciais de acesso, será utilizado a ferramenta 
medusa

Para isso é necessário criar, dois arquivos o de usuarios e outro de senhas.

- verificar imagem 4.

Utilizando a ferramenta medusa para obter as credenciais

- verificar imagem 5.

Após obter as credenciais, foi realizado o acesso.

- verificar imagem 6

##########################################################################

######################### ATAQUE A FORMULARIO WEB ########################

Ao acessar a página do formulario da maquina alvo, e verificar o tipo de requisição
pelo modo desenvolvedor do navegador.

Foi criado os arquivos de usuarios e senhas para utilizar na ferramenta medusa,
para descrobrir as credencias



