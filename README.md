# Simulando um Ataque de Brute Force

Antes de fazer qualquer etapa de enumeração rodei um scan com o nmap para conferir as redes abertas, como tinha mais de uma, primeiro descobri o ipv4 do meu alvo, que no caso é o Metasploitable que instalei na minha maquina virtual, depois de acessar o sistema rodei o comando "ip a" resultando no endereço de IP 192.168.56.103, que será o foco dos ataques aqui nesse simulador.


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