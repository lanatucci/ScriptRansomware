
<h1 align="center" style="font-weight: bold;">Script Ransomware👩‍💻</h1>


<p align="center">
    <b>É um software criado com o propósito educativo para a compreensão de um ataque de Ransomware</b>
</p>

<h2 id="technologies">💻 Tecnologias</h2>

- Python 3.14
- Visual Studio Code
  
<h2 id="routes">👩‍💻 Pré-Requisitos</h2>

- Instalar biblioteca cryptography (py -m pip install cryptography)
- Desativar Antivírus 

<h2 id="routes">📍 Código </h2>
<h3> ransomware.py</h3>
Ele gera e armazena uma chave, encontra arquivos dentro de uma pasta de trabalho, e para cada arquivo aplica criptografia (substituindo o conteúdo original). Também cria um arquivo de texto com uma mensagem ao usuário pedindo dinehiro.

<h3> descriptografar.py</h3>
Restaura arquivos criptografados usando a chave simétrica do Fernet (biblioteca cryptography). Ele carrega a chave de um ficheiro (chave.key), procura recursivamente arquivos numa pasta (test_files), e para cada arquivo aplica a descriptografia e regrava o conteúdo descriptografado no mesmo caminho.

