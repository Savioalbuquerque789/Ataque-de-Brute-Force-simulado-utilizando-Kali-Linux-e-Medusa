# Ataque-de-Brute-Force-simulado-utilizando-Kali-Linux-e-Medusa
Este repositório é um relatório da aplicação dos conhecimentos do curso de cibersegurança da DIO - Santander realizado no dia 17 de dezembro de 2026 por Sávio Ribeiro de Albuquerque.

O que vai ser relatado aqui é a simulação de um ataque de força bruta utilizando um Metasploit Linux vulnerável pré-configurado e a ferramenta Medusa do Kali Linux feito em ambiente controlado e isolado com máquinas virtuais próprias para fins de estudo.

1º passo: O Metasploit Linux foi instalado e iniciado na máquina virtual e por último foi verificado o ip da máquina a partir do comando **ip a**. 

Imagem 1: 

![Imagem 1](imagem1.png)


2º passo:  Na máquina virtual com Kali Linux, foi realizado um **ping** no ip da máquina com Metasploit afim de verificar a conexão entre as duas máquinas.

Imagem 2:

![Imagem 2](imagem2.png)


3º passo: Em seguida, foi usado o comando **nmap -sV -p 21,22,80,445,139 192.168.18.138** para verificar as portas 21,22,80,445,139 respectivamente e saber qual a versão do sistema instalado em cada uma no **ip** solicidado. O resultado mostra que todas as portas estavam abertas e a versão de cada serviço também estava exposta.

Imagem 3:



![Image 3](image3.png)


4ª passo: A partir disso, foi definido o serviço **FTP** como alvo para o ataque de Força Bruta. Os comandos **echo -e 'user\nmsfadmin\nadmin\nroot' > users.txt** e **echo -e '123456\npassword\nqwerty\nmsfadmin' > pass.txt** tem o objetivo de gerar arquivos de texto com usuários de serviço e senhas padrões e previsíveis que funcionarão como teste para o procedimento de força bruta. Por fim, o comando **medusa -h 192.168.18.138 -U users.txt -P pass.txt -M ftp -t 6 | grep "SUCESSS"** utiliza a ferramenta Medusa para realizar o ataque no **IP** do Metasploit utilizando os usuários e senhas padrões criados anteriormente no serviço FTP enquanto utiliza 6 threads em paralelo, o resultado é filtrado apenas para o sucesso.

Imagem 4:

![Image 4](image4.png)


Dessa forma, foi possível identificar o usuário e senha da máquina virtual Metasploit.


Por último, O acesso local **/dvwa/login.php** foi utilizado como alvo de força bruta para descobrir usuário e senha utilizando listas de usuários e senhas pré configurados, os campos atacados foram os de username e password que estavam expostos no formulário de login da página. O resultado mostra várias tentativas de sucesso, sendo que o usuário e senha verdadeiro são **admin e password** respectivamente.

Imagem 5:

![Image 5](image5.png)

Essa experiência foi feita num ambiente controlado em máquinas virtuais em rede local com fins educativos, portanto não viola a privacidade ou dados de nenhuma pessoa ou entidade corporativa.
