<h1 align="center" style="font-weight: bold;">Ransomware Script👩‍💻</h1>

<p align="center">
    <b>It is software created for educational purposes to understand how a Ransomware attack works.</b>
</p>

<h2 id="technologies">💻 Technologies</h2>

- Python 3.14
- Visual Studio Code
  
<h2 id="routes">👩‍💻 Prerequisites</h2>

- Install cryptography library (py -m pip install cryptography)
- Disable Antivirus 

<h2 id="routes">📍 Code </h2>

<h3> ransomware.py</h3>

It generates and stores a key, finds files inside a working directory, and for each file applies encryption (replacing the original content). It also creates a text file with a message to the user requesting money.

<h3> descriptografar.py</h3>

Restores encrypted files using the Fernet symmetric key (cryptography library). It loads the key from a file (chave.key), recursively searches for files in a folder (test_files), and for each file applies decryption and rewrites the decrypted content in the same path.
