Pois bem, hoje irei como criar um servidor de arquivos com o Samba que é uma tarefa muito mais simples.
1 – Instalar o Samba
Primeiramente vamos instalar os seguintes pacotes:
sudo apt-get install samba samba-common python-glade2 system-config-samba
2 – Checar status do serviço
Depois de instalado podemos checar o status do serviço com o seguinte comando
sudo /etc/init.d/smbd status
samba6
Ok, Samba no ar!
3 – Configurando – Criando os Compartilhamentos
Agora podemos começar compartilhando uma pasta
3.1 – Criar pastas para compartilhar

Irei criar duas pastas dentro do meu diretório Home.
Uma delas será usada para mostrar o compartilhamento com autenticação e a outra para compartilhamento sem autenticação (guest – convidado)
E para isso usarei os seguintes comandos:
sudo mkdir arquivos-lab
sudo mkdir arquivos-temporarios
3.2 – Alterar as permissões das pastas

sudo chmod -R 755 ~/arquivos-lab
sudo chmod -R 777 ~/arquivos-temporarios
3.3 – Criando grupo

Criaremos agora um grupo para autenticação quando for acessar a pasta arquivos-lab
sudo addgroup arquivos-lab
3.4 – Criando usuários.

Criaremos agora um usuário do Linux para autenticação quando for acessar a pasta arquivos-lab
sudo adduser arquivos-lab
sudo passwd arquivos-lab
Agora vamos adicionar o usuário arquivos-lab ao grupo arquivos-lab
sudo usermod -a -G arquivos-lab arquivos-lab
Agora vamos criar um usuário do samba e definir uma senha para ele:
sudo smbpasswd -a arquivos-lab
3.5 – Alterando Proprietário da pasta

Agora vamos configurar a pasta arquivos-lab para que o dono dela seja o usuário arquivos-lab e grupo arquivos-lab
sudo chown -R arquivos-lab:arquivos-lab ~/arquivos-lab
3.6 – Criando os compartilhamentos na configuração do Samba

Vamos fazer isso fazendo backup do arquivo de configuração do Samba para a minha pasta home,  e depois o editando o arquivo “/etc/samba/smb.conf”.
sudo cp /etc/samba/smb.conf ~/
sudo gedit /etc/samba/smb.conf
Agora na edição vamos criar os dois compartilhamentos, um com autenticação e o outro sem.
Adicione as seguintes linhas conforme imagem abaixo (você poderá copiar as linhas colar e editá-las).
[Share_lab]
comment = Share para salvar arquivos do Lab
path = /home/lab/arquivos-lab
browseable = yes
read only = no
guest ok = no
valid users = @arquivos-lab
[Temporarios]
comment = Share para salvar arquivos temporários
path = /home/lab/arquivos-temporarios
browseable = yes
writable = yes
guest ok = yes
read only = no
samba19b
3.7 – Reinicie o Serviço do Samba

sudo /etc/init.d/smbd restart
4 – Teste os acessos aos compartilhamentos criados.
Em uma máquina com Windows acesse o IP de seu servidor de arquivos
samba22
4.1 – Observe que o acesso sem autenticação é direto e te dá permissão de gravação, ou seja, de colar documentos, criar, apagar e etc.

samba24
4.2 – Observe que o acesso com autenticação solicita usuário e senha que definimos e que também te dá as permissões para gravar.

samba16
samba17
Obs. Ainda é possível configurar o seu servidor de arquivos samba usando a console do Webmin e em breve publicarei um artigo de como fazer isso.
Conclusão:
Esta é uma implementação simples de um servidor de arquivos.
É totalmente funcional e útil em qualquer empresa, basta definir o local de seus arquivos, que podem estar em um storage por exemplo, ou em uma partição de dados do servidor, definir os grupos de sua empresa e os usuário que os acessarão, passar os dados de acesso aos departamentos, e então o pessoal começará a salvar seus documentos lá.

Retirado da Web
Bom é isso aí pessoal.
Abraços,
Cleuber