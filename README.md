# ⚡ FaceID - Cyberpunk Edition

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![OpenCV](https://img.shields.io/badge/opencv-%23white.svg?style=for-the-badge&logo=opencv&logoColor=5C3EE8)
![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=TensorFlow&logoColor=white)
![Tkinter](https://img.shields.io/badge/Tkinter-GUI-blue?style=for-the-badge)

> *"High Tech, Low Life. Welcome to the System."* — Neon OS

## 📖 Sobre o Projeto

Este é um sistema de **Autenticação Biométrica Facial** com interface gráfica inspirada na estética **Cyberpunk / Synthwave**.

O projeto vai além do reconhecimento facial: ele atua como um **Launcher Inteligente**. Após validar a identidade do usuário via webcam, o sistema libera o acesso e permite abrir aplicativos instalados no Windows ou sites específicos através de comandos de texto rápidos.

O diferencial técnico é a **independência de arquivos de mídia**: todos os efeitos sonoros (bips, scan, boot) são sintetizados matematicamente em tempo real usando ondas senoidais, sem a necessidade de baixar arquivos `.wav` ou `.mp3`.

---

## ⚙️ Funcionalidades

* **Reconhecimento Facial (IA):** Utiliza a biblioteca `DeepFace` com o modelo *FaceNet* para validar a identidade do usuário com alta precisão.
* **Varredura de Sistema:** Algoritmo que varre o Registro do Windows e pastas de instalação em *background* (Multithreading) para mapear todos os softwares instalados.
* **Sintetizador de Áudio:** Geração de efeitos sonoros futuristas via código (`math.sin` + `wave`), criando uma experiência imersiva sem arquivos externos.
* **Interface Reativa:** GUI construída com `Tkinter` customizado, com cores neon, fontes monoespaçadas e animações de "boot" do sistema.
* **Comandos Rápidos:** Digite "Spotify", "Chrome" ou "Calc" para abrir programas instantaneamente após o login.

---

## 🚀 Tecnologias Utilizadas

| Tech | Função |
| :--- | :--- |
| **Python 3.10+** | Linguagem base do projeto. |
| **DeepFace & TensorFlow** | Inteligência Artificial para verificação biométrica. |
| **OpenCV** | Captura de vídeo e processamento de imagem em tempo real. |
| **Tkinter** | Criação da interface gráfica (GUI) nativa. |
| **Threading** | Execução de tarefas pesadas em segundo plano para não travar a interface. |

---

## 🔧 Como Rodar Localmente

Certifique-se de ter o **Python** instalado.

1.  **Clone o repositório:**
    ```bash
    git clone [https://github.com/rogeriocabral25/FaceID---Tem-tica-CyberPunk.git](https://github.com/rogeriocabral25/FaceID---Tem-tica-CyberPunk.git)
    ```

2.  **Instale as dependências:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Execute o projeto:**
    ```bash
    python main.py
    ```

4.  **Primeiro Uso:**
    * Clique em **"Tirar Foto de Referência"** para salvar seu rosto.
    * Clique em **"Iniciar Reconhecimento"** para testar o sistema.

---

## 👨‍💻 Autor

Desenvolvido por **Rogério Cabral**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rogério-cabral-609072397/)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rogeriocabral25)
