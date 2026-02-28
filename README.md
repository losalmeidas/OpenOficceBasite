# OpenOficceBasite
Instalação do Basite em sistema Basite

Sobre:
O Bazzite (uma variante do Bazzite baseada em bootc), o sistema é imutável. Isso significa que você não "instala" atualizações no sistema que está rodando agora; você baixa uma nova imagem e reinicia nela. 

Por que o erro de "somente leitura" aparece?
Sistemas imutáveis como o Bazzite protegem os arquivos do sistema contra alterações acidentais ou vírus.
Não tente usar dnf ou rpm diretamente.
Se precisar de um app novo, prefira a Flathub ou use distrobox para criar um ambiente de desenvolvimento.
Se for estritamente necessário instalar um pacote .rpm no sistema base, use rpm-ostree install <pacote>, mas lembre-se que isso exige reinicialização. Saiba mais na documentação do Bazzite. (https://docs.bazzite.gg/Installing_and_Managing_Software/Updates_Rollbacks_and_Rebasing/)

Instalação do Open Oficce no Bazzite:

Para instalar o Apache OpenOffice em sistemas Linux baseados em RPM (como Fedora, CentOS, RHEL ou openSUSE), siga estes passos:
1. Preparação e Download
Antes de começar, remova qualquer versão antiga do OpenOffice ou o LibreOffice para evitar conflitos de dependências: 
Comando: sudo dnf remove libreoffice* ou sudo yum remove libreoffice*
Em seguida, acesse o site oficial do Apache OpenOffice e baixe a versão Linux 64-bit (x86-64) (RPM) no seu idioma de preferência. 
2. Extração dos Arquivos 
Abra o terminal na pasta onde o arquivo foi baixado e extraia o conteúdo: 
OpenOffice
bash

tar -xvf Apache_OpenOffice_4.x.x_Linux_x86-64_install-rpm_pt-BR.tar.gz

(Substitua o nome pelo arquivo exato que você baixou).

3. Instalação dos Pacotes RPM

Navegue até a pasta de instalação extraída, entre no diretório RPMS e execute o comando de instalação: 
bash
cd pt-BR/RPMS/
rpm-ostree install *.rpm

Isso instalará todos os componentes principais do pacote no diretório /opt por padrão. 

4. Integração com o Desktop
Para que os ícones apareçam no menu do seu sistema, você deve instalar o pacote de integração:

bash
cd desktop-integration/



rpm-ostree install  *.rpm
systemclt reboot

(Nota: Escolha o arquivo que melhor se adapta à sua distro, como redhat-menus ou freedesktop-menus)

https://share.google/aimode/oC4my6n3rYLfw9fbA
