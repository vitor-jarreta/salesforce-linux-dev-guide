Esse guia está disponível nas seguintes línguas | This guide are available on ensuing languages

[pt-BR](#guia-de-configuracao-do-linux-para-desenvolver-em-salesforce) |
[en-US](#linux-setup-guide-for-salesforce-development)

# Guia de Configuração do Linux para Desenvolver em Salesforce

<img src="https://images.icon-icons.com/2087/PNG/512/brazil_icon_127818.png" width="28">
<p align="center">
  <img src="https://images.icon-icons.com/2699/PNG/512/salesforce_logo_icon_168852.png" width="350">
</p>

Esse guia trará todos os passos necessários para configurar o seu SO em Linux para começar a codar em Salesforce. Por mais que as documentações da Salesforce sejam, em sua maioria, completas, nem sempre aborda todos os problemas que podem ser enfrentados ao começar configurar a máquina e o sistema. Logo, com esse guia pretendo abordar da forma mais simples e eficiênte como não enfrentrar problemas e/ou solucionar os que estão aparentes a você.

*OBS: Importante ressaltar que esse guia é recomendado para as pessoas que vão utilizar o VS Code como editor padrão. Para demais editores pode haver diferença em alguns passos.*

**1. Atualizar o Linux**

Primeiramente, é necessário atualizar o linux garantindo que não tenha nem um depedência no SO.
```
sudo apt update && sudo apt upgrade
```
**2. Instalar o Java SDK**

Para utilizar o APEX, o VS Code pede para que tenha o Java SDK instalado, visto que o APEX é baseado.
```
sudo apt install openjdk-21-jdk
```
O APEX possui suporte para o Java 21, mas caso haja preferência ou enfrente problemas, recomendo que seja feito a instalação da versão 17 que é mais estável. Para isso utilize o comando abaixo.
```
sudo apt install openjdk-17-jdk
```

**3. Instalar o Node**
O node será necessário tanto para instalar as dependências do projeto e da Org da Salesforce quanto para a instalação do Salesforce CLI. Recomendo que seja feito a instalação da versão 24 LST.
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash

\. "$HOME/.nvm/nvm.sh"

nvm install 24
```

Em seguida verifique se foi feito a isntalação correta.

```
# Verifique a versão do Node.js:
node -v # Deve exibir "v24.13.0".

# Verificar a versão do npm:
npm -v # Deve imprimir "11.6.2".
```

**4. Instalar o Salesforce CLI**

Agora com o Node e npm instalado podemos fazer a instalação do Salesforce CLI de forma mais fácil e eficiente do que baixando o arquivo .TAR.
```
npm install @salesforce/cli@2.0.1 --global
```
Após feito a instalação, verifique se a instalação foi feita de maneira correta.
```
sf version
```
Em sequênica confirme se não ha atualizaçãoes para serem feitas.
```
sf update
```

**5. Instalar a Extensão do Salesforce**

Dentro do VS Code é necessário fazer a instalação dos pacotes necessários para desenvolvimento e interação entre a org e o projeto. Para isso, acessse o VS Code vá até a aba de extensões e busque por `Salesforce Extension Pack (Expanded)` e instale o pacote. Caso esteja usando o WSL certifique-se de que foi feito a instalação nele.

OBS: Na teorio a versão Expandida (Expanded) já faz a instalação do pacote `Salesforce Extension Pack`. No entanto, verifique se foi feito a devida instalação do pacote, caso não busque por ele e force a instalação do mesmo.

**6. Informar a pasta do Java para Salesforcedx-vscode-apex**

Dentro do VS Code é necessário informar o caminho do diretório que foi feito o donwloado do SDK do Java. Para isso siga o seguinte caminho para fazer a devida alteração:
`File -> Preference -> Settings`. Será aberto uma nova janela dentor do VS Code, nela possui uma barra de pesquisa que devemos pesquisar a palavra APEX. Com isso, será feito o filtro de todas as configurações que envolve a linguagem de Apex.

Busque entre os campos filtrados por `Salesforcedx-vscode-apex › Java: Home`, nele terá um campo para informar o caminho que esta o SDK do java. Para o Linux o caminho padrão tende a ser: `/usr/lib/jvm/java-21-openjdk-amd64`. No entanto, confirme em sua máquina qual caminho foi instalado. Para facilitar essa busca, pode utilizar o comando `which java`, porém nem sempre trará o caminho completo, as vezes somente te dando uma ídeia de onde se encontra.

*OBS: Para a aba aberta terá como colocar as mesmas configurações para as seguintes variáveis: User | Remote (Caso esteja usando o WSL) | Workspace. Recomendo que seja feita a aplicação no User e Remote.*

**7. Reiniciar o VS Code**

Após feita a instalação dos pacotes e as devidas configurações do VS Code, reinicie o editor para que seja feita toda as aplicações corretamente.

**8. Instalar o Code Analyzer**

Por fim, deve ser feito a instalação do Code Analyzer com o CLI do Salesforce.
```
sf plugins install code-analyzer
```

---
# Linux Setup Guide for Salesforce Development

<img src="https://images.icon-icons.com/2088/PNG/512/us_icon_127983.png" width="28" style="border-radius: 20px">
<p align="center">
  <img src="https://images.icon-icons.com/2699/PNG/512/salesforce_logo_icon_168852.png" width="350">
</p>

This guide will walk you through all the necessary steps to configure your Linux operating system so you can start coding with Salesforce. Although Salesforce documentation is, for the most part, comprehensive, it does not always cover all the issues that may be encountered when starting to set up your machine and system. Therefore, with this guide I intend to present, in the simplest and most efficient way, how to avoid problems and/or solve the ones that may already be apparent to you.

*NOTE: It is important to emphasize that this guide is recommended for people who will use VS Code as their default editor. For other editors, some steps may differ.*

**1. Update Linux**

First, it is necessary to update Linux, ensuring that there are no missing dependencies in the operating system.
```
sudo apt update && sudo apt upgrade
```

**2. Install the Java SDK**

To use APEX, VS Code requires the Java SDK to be installed, since APEX is Java-based.
```
sudo apt install openjdk-21-jdk
```

APEX supports Java 21, but if you prefer or encounter issues, I recommend installing version 17, which is more stable. To do so, use the command below:
```
sudo apt install openjdk-17-jdk
```

**3. Install Node**

Node will be required both to install project and Salesforce Org dependencies and to install the Salesforce CLI. I recommend installing version 24 LTS.

```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash

. "$HOME/.nvm/nvm.sh"

nvm install 24
```

Then, verify that the installation was successful.
```
# Check the Node.js version:
node -v # Should display "v24.13.0".

# Check the npm version:
npm -v # Should print "11.6.2".
```

**4. Install the Salesforce CLI**

Now that Node and npm are installed, we can install the Salesforce CLI more easily and efficiently than by downloading the .TAR file.
```
npm install @salesforce/cli@2.0.1 --global
```

After the installation, verify that it was completed correctly.
```
sf version
```

Then, confirm that there are no updates available.
```
sf update
```

**5. Install the Salesforce Extension**

Within VS Code, it is necessary to install the required packages for development and interaction between the org and the project. To do this, open VS Code, go to the Extensions tab, search for `Salesforce Extension Pack (Expanded)`, and install the package. If you are using WSL, make sure it is installed there as well.

*NOTE: In theory, the Expanded version already installs the `Salesforce Extension Pack`. However, verify that the package was properly installed; if not, search for it and force the installation.*

**6. Set the Java Folder for salesforcedx-vscode-apex**

Within VS Code, you need to specify the directory path where the Java SDK was installed. To do this, follow this path: `File → Preferences → Settings`. A new window will open in VS Code, where there is a search bar. Search for the word APEX to filter all settings related to the Apex language.

Among the filtered fields, look for `salesforcedx-vscode-apex › Java: Home`. There will be a field where you must enter the path to the Java SDK. On Linux, the default path is usually: `/usr/lib/jvm/java-21-openjdk-amd64`. However, confirm on your machine which path was used. To make this easier, you can use the `which java` command, although it may not always return the full path—sometimes it only gives an idea of where it is located.

*NOTE: In the settings panel, you can apply the same configuration to the following scopes: User | Remote (if you are using WSL) | Workspace. I recommend applying it to User and Remote.*

**7. Restart VS Code**

After installing the packages and applying the necessary VS Code settings, restart the editor so that all changes are properly applied.

**8. Install the Code Analyzer**

Finally, install the Code Analyzer using the Salesforce CLI.
```
sf plugins install code-analyzer
```

---

*Entre em contato comigo | Contact me*

  <a href = "mailto:vitorjarreta@gmail.com?subject=Gostaria de Entrar em contato">
    <img src = "https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
  <a href = "https://www.linkedin.com/in/vitor-jarreta-a5ba2a207" >
    <img src = "https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>

  ⭐ Favorite, isso me motiva! | ⭐ Give a Star, thats motivates me! 

<div align="center">
  <br>
  <p><strong>Compartilhe | Share</strong></p>
  <a href="https://x.com/intent/tweet?text=Check%20out%20this%20project%20on%20GitHub:%20https://github.com/vitor-jarreta/salesforce-linux-dev-guide"><img src= "https://img.shields.io/badge/compartilhe-000000?logo=x&logoColor=white"></a>
  <a href="https://www.facebook.com/sharer/sharer.php?u=https://github.com/vitor-jarreta/salesforce-linux-dev-guide"><img src="https://img.shields.io/badge/Compartilhe-1877F2?logo=facebook&logoColor=white"></a>
  <a href="https://www.linkedin.com/sharing/share-offsite/?url=https://github.com/vitor-jarreta/salesforce-linux-dev-guide"><img src="https://img.shields.io/badge/Compartilhe-0A66C2?logo=linkedin&logoColor=white"></a>
  <a href="https://www.instagram.com/vitorjarreta"><img src="https://img.shields.io/badge/Compartilhe-DD2A7B?logo=instagram&logoColor=white"></a>
  <a href="https://www.reddit.com/submit?url=https://github.com/vitor-jarreta/salesforce-linux-dev-guide"><img src="https://img.shields.io/badge/Compartilhe-FF4500?logo=reddit&logoColor=white"></a>
  <a href="https://api.whatsapp.com/send?text=https://github.com/vitor-jarreta/salesforce-linux-dev-guide"><img src="https://img.shields.io/badge/Compartilhe-25D366?logo=whatsapp&logoColor=white"</a>
</div>
