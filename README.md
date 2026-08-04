<img width="916" height="348" alt="image" src="https://github.com/user-attachments/assets/0d3a934b-5b27-4c63-9ecc-07fab808bee4" />


# servidor-TVbox
Essa é a configuração para transformar a TV Box MXQ Pro 4K (Android) em um servidor caseiro para testes e desenvolvimento utilizando o ambiente Termux.

---

##  Requisitos
- TV Box MXQ Pro 4K em funcionamento (com navegação funcional ou Chrome instalado para baixar APKs);
- Computador (Windows, Linux ou macOS) conectado na mesma rede local (Wi-Fi/Cabo);
- Teclado/Mouse conectados à TV Box para a configuração inicial.

---

##  1. Instalação do Termux na TV Box

> **Atenção:** Evite instalar versões do Termux via Play Store ou APKs modificados/customizados de terceiros. Utilize a versão oficial mantida via F-Droid / GitHub.

1. Baixe o APK do Termux Oficial (versão Universal):
   * [Releases Oficiais do Termux no GitHub](https://github.com/termux/termux-app/releases)
2. Instale o APK baixado na sua TV Box.

---

##  2. Atualização do Sistema e Instalação do SSH

Após abrir o Termux pela primeira vez, execute os comandos de atualização de repositórios e instalação dos pacotes básicos:
pkg update && pkg upgrade -y


# Instalar utilitários essenciais e o servidor OpenSSH
pkg install openssh net-tools -y


---
# Configuração do servidor
- passwd (Para inserir a senha desejada);
- whoami (Identificar usuário no Termux);
- ifconfig (Descobrir o IP normal, procure pelo bloco wlan0 ou eth0 e localize o valor ao lado de inet);

# Iniciar servidor 
- sshd (Para startar o serviço);
- netstat -tlpn (Para verificar se a porta ouve as requisições);

# Conectar pelo PC
- No terminal, execute: ssh USUARIO@IP -p

# Comandos úteis 

- Verificar memória RAM disponível
  free -h
- Verificar espaço de armazenamento livre
df -h
-  Verificar informações do processador (CPU)
lscpu
