# Ubuntu Linux – Resumo Rápido

Ubuntu é uma distribuição Linux baseada no Debian, conhecida por ser fácil de usar, estável e focada em acessibilidade para usuários iniciantes e avançados.

Principais características

Gratuito e open source

Interface amigável (GNOME por padrão)

Grande comunidade e farto suporte online

Atualizações regulares: versões LTS (Long Term Support) com 5 anos de suporte

Ótimo para estudo, desenvolvimento, servidores e desktop

Vantagens

Instalação simples

Grande compatibilidade de hardware

Repositórios com milhares de softwares

Seguro por padrão (permissões e atualizações constantes)

Onde é usado

Desktops pessoais

Servidores (muito popular em cloud: AWS, Azure, Google Cloud)

Ambientes de desenvolvimento

<img width="1440" height="792" alt="Captura de tela ubuntu028" src="https://github.com/user-attachments/assets/a9731deb-3423-473a-8533-856b351585c7" />

## Manjaro Linux – Resumo Rápido

Manjaro é uma distribuição Linux baseada no Arch Linux, porém muito mais fácil de usar, com foco em praticidade, estabilidade e desempenho.

Principais características

Gratuito e open source

Usa o modelo rolling release (sempre atualizado, sem reinstalar)

Mantém estabilidade, pois os pacotes passam por testes antes de chegar ao usuário

Várias interfaces: XFCE (mais leve), KDE Plasma, GNOME

Vantagens

Mais fácil que Arch, mas com grande poder e flexibilidade

Ótimo desempenho e pacotes sempre atualizados

Possui o Pamac, gerenciador de software gráfico simples

Suporte ao AUR (repositório enorme de softwares do Arch)

Onde é usado

Desktops pessoais

Usuários que querem performance e atualizações rápidas

Pessoas que gostam da filosofia Arch, mas sem instalar tudo manualmente

<img width="1279" height="806" alt="Captura de tela manjaro" src="https://github.com/user-attachments/assets/4dc8c7fa-922b-4a6d-823e-8a865013d802" />


## O que é o DistroSea.com

É um site que permite testar distribuições Linux (e alguns BSD) diretamente no navegador, sem precisar baixar ISO ou instalar nada. 
DistroSea
+2
linux-os.net
+2

Usa máquinas virtuais na nuvem para rodar os sistemas operacionais, com interface via navegador (provavelmente via noVNC). 
Computer Hoy
+1

Suporta mais de 60 distribuições, e já conta com mais de 400 versões diferentes para teste. 
[linux-os.net](https://linux-os.net/distrosea-ya-ofrece-mas-de-400-versiones-de-distribuciones-para-probar-online/?utm_source=chatgpt.com)

Vantagens

Permite “experimentar” distros sem comprometer seu computador. 
Computer Hoy
+1

Interface visual limpa e bem organizada. 
[linux-os.net](https://linux-os.net/distrosea-ya-ofrece-mas-de-400-versiones-de-distribuciones-para-probar-online/?utm_source=chatgpt.com)

Pode ajudar quem está indeciso sobre qual distro usar, testando antes de instalar.

Limitações

Nem sempre há conexão com a internet para todos os usuários: segundo relatos, o acesso à rede pode estar restrito para usuários não logados. 
Linux Adictos
+2
Reddit
+2

Não é indicado para uso produtivo intenso: serve mais para explorar a interface ou testar “a sensação” de uma distro. 
[Reddit](https://www.reddit.com/r/linux4noobs/comments/1k1lpe7?utm_source=chatgpt.com)

As máquinas virtuais são “live”: geralmente sem disco persistente para instalar coisas ou salvar alterações. 
[Reddit](https://www.reddit.com/r/freebsd/comments/1daq0a9?utm_source=chatgpt.com)

Segurança / Confiança

O site aparece em análises de segurança com score médio segundo o Scam Detector. 
[Scam Detector](https://www.scam-detector.com/validator/distrosea-com-review/?utm_source=chatgpt.com)

Já no ScamAdviser, seu score é “médio a bom”, indicando que não há sinais claros de golpe.


## ✅ Como baixar o Linux (procedimento básico)
1. Escolha a distribuição

As mais comuns para iniciantes:

Ubuntu

Linux Mint

Fedora

Manjaro

(Se quiser, digo qual é melhor para você.)

2. Acesse o site oficial

Muito importante baixar sempre do site oficial.

Exemplos:

Ubuntu: ubuntu.com/download

Mint: linuxmint.com/download

Fedora: getfedora.org

Manjaro: manjaro.org/download

3. Baixe a ISO

No site, procure por:

Download

ISO

Edition / Desktop / Version

Clique para baixar o arquivo .iso — ele é a imagem do sistema.

4. Crie um pendrive bootável

Você precisa de um pendrive de 8GB ou mais.

Use um desses programas:

Rufus (Windows)

Balena Etcher (Windows/Linux/Mac)

Ventoy (Windows/Linux)

Procedimento:

Abra o Rufus/Etcher

Escolha o pendrive

Selecione o arquivo .iso

Clique em Start / Flash / Gravar

5. Reinicie o PC e entre no Boot Menu

Geralmente ao ligar o computador, pressionando:

F12, F2, ESC, DEL (depende do modelo)

Selecione o pendrive na lista.

6. Escolha entre "Testar" ou "Instalar"

A maioria das distros oferece:

Try / Testar sem instalar

Install / Instalar no HD

7. Siga o instalador

O processo geralmente pede:

Idioma

Layout do teclado

Tipo de instalação

Partição

Nome de usuário e senha

Depois clique em Instalar.

8. Reinicie e pronto

Remova o pendrive quando o sistema pedir e reinicie o computador.

## telas importante
como ver os discos de armazenamento
<img width="1440" height="801" alt="Captura de tela discos " src="https://github.com/user-attachments/assets/a9360dad-a4b2-4b5d-baf5-f1c5035d5fd4" />

## comandos git 
git clone link do seu repositorio
git pull

git add .
git commit -m "SENAC Tatuapé"
git push

git config --global user.name "seu nme "

git config --global user.email "email"

git config --list

git add .
git commit -m "Windows 10"
git push

##  Teclas de Atalho do Terminal
a) Ctrl + Alt + T: Terminal
b) Ctrl + D: Comando exit
c) Ctrl + Alt + Backspace: Finalizar ambiente gráfico
d) Ctrl + Alt + F? (F1 até F7): Bash/Shell (puro)
F1 até F6: Terminal
F7: Ambiente Gráfico 
e) Ctrl + L: clear
f) TAB (tabulador): Auto-Complemento
g) Ctrl + Alt + L: Bloquear a Tela
