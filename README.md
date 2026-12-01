# Simulando um Ataque de Brute Force

Antes de fazer qualquer etapa de enumeração rodei um scan com o nmap para conferir as redes abertas, como tinha mais de uma, primeiro descobri o ipv4 do meu alvo, que no caso é o Metasploitable que instalei na minha maquina virtual, depois de acessar o sistema rodei o comando **"ip a"** resultando no endereço de IP 192.168.56.103, que será o foco dos ataques aqui nesse simulador.


1. Primeira Etapa - NMAP

    Na primeira etapa da enumeração rodei o nmap para descobrir quais serviços estão disponiveis no sistema alvo.
    
    Comando utilzado: 
    
        nmap -sV -p 21,22,80,445,139 192.168.56.103;

    Resultado obtido:

        Todas as portas apontam como abertas, mostrando o tipo de serviço e as versões utilizadas.


2. Segunda etapa - FTP

    Foi criado algumas wordlists para começar a executar um ataque de força bruta utilizando o medusa no Kali Linux.

    Comando utilizado:

        medusa -h 192.168.56.103 -U users.txt -P pass.txt -M ftp -t 6

    Resultado obtido:

        Obtido sucesso na tentativa com o login e senha msfadmin

    Depois fazer a validação de acesso com o comando "ftp [IP]", usando o login e senha encontrado com o medusa foi possivel realizar login com sucesso 


3. Terceira etapa - DVWA, HTTP

    Um ataque agora direcionado a um formulario web o DVWA, por algum motivo o comando apresentado em aula não rodou como esperado, segundo instruções depois de rodar o comando do medusa, a primeira tentativa de sucesso seria a que vale, mas não estava sendo o caso, depois de algumas tentativas e ajustes de parametros eu troquei a ferramenta, pesquisei comando para esse mesmo ataque usando a hydra.

    Comando utilizado:

        hydra -L users.txt -P pass.txt 192.168.56.103 http-post-form\
        "/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:Login failed"

    Resultado obtido:
        
        Sucesso no Login: admin | password: password
        exatamente a validação necessaria para acessar a pagina do dvwa.

4. Quarta etapa - SMB | Password Spraying

    Na quarta etapa foi feita em um dia diferente então o IP alvo mudou, mas começamos com uma enumeração dos usuarios encontrados no nosso alvo com o comando **"enum4linux -a 192.168.56.102 | tee enum4_output.txt"**, dentre as informações que saem como resultado fica uma lista de usuarios. Como a técnica do password praying consiste em testar poucas senhas para varios usuários, para dificultar que o sistema de algum alerta, criei uma wordlist com todos os usuarios encontrados "smb_users.txt" e testei com nossa worlist de senhas já criada "pass.txt".

    Comando utilizado:

        medusa -h 192.168.56.103 -U smb_users.txt -P pass.txt -M smbnt -t 2 -T 50

    Resultado obtido:

        ACCOUNT FOUND: User: msfadmin Password: msfadmin


    Encontrado o login e senha, foi testado a autenticação no sistema usando o comando **"smbclient -L //192.168.56.102 -U msfadmin"** depois de pedir a senha foi possivel acessar o sistema com sucesso.


## **CONCLUSÂO**

        As técnicas aplicadas só foram possiveis pois os sistemas alvos foram propositalmente autenticados com senhas fracas, em um sistema real mesmo sendo possivel visualizar as portas abertas com uma senha forte e muito improvavel que alguma ferramenta comum consiga ter acesso ao sistema assim.

        Talvez uma exploração usando diferentes parametros e ferramentas, para obter algumas informações extras facilitariam o trabalho de um atacante.

        Ao rodar a medusa contra a dvwa, também percebi que nem toda ferramenta e certeira já que meu resultado saiu diferente do esperado e foi necessario usar outra ferramenta a hydra para confirmar manualmente a autenticação no formulario http.

        Depois de aprender mais sobre as técnicas de como são criadas algumas wordlists, dobrei minha atenção na criação de senhas, e é sempre bom não sair clicando em qualquer link que receber, nos dias de hoje com o acesso a tecnologia muito facil até mesmo as redes sociais são alvos, por exemplo um instagram aberto qualquer um pode baixar sua foto e criar um novo perfil se passando por você.

        
