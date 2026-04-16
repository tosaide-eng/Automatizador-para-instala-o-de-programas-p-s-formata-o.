# 🛠️ Auto-Setup Multimarcas (Windows Post-Install)

![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![OS](https://img.shields.io/badge/OS-Windows%2010%2F11-informational.svg)

Uma ferramenta de automação com interface gráfica desenvolvida para otimizar o processo de pós-formatação de computadores. O sistema permite a instalação em massa de softwares essenciais e a atualização global de drivers de forma silenciosa e eficiente.

## 🚀 Funcionalidades

- **Interface Gráfica (GUI):** Seleção intuitiva de softwares via checkboxes.
- **Instalação Silenciosa:** Utiliza o gerenciador de pacotes nativo do Windows (`Winget`).
- **Compatibilidade Multimarcas:** Atualização global de drivers (Intel, AMD, NVIDIA, Realtek, etc) sem depender do fabricante.
- **Modo Administrador:** Elevação automática de privilégios para garantir a instalação correta.
- **Multi-threading:** A interface não "congela" durante o download e instalação.

## 📦 Softwares Incluídos

Atualmente, o script está configurado para instalar:
- **Navegadores:** Google Chrome e Mozilla Firefox.
- **Produtividade:** Microsoft Office 365 e Foxit PDF Reader.
- **Utilitários:** WinRAR e AnyDesk (Suporte Remoto).
- **Diagnóstico:** CPU-Z (Identificação de Hardware).

## 🛠️ Como Usar

### Opção 1: Executável (Recomendado para Técnicos)
1. Vá até a aba [Releases](link-da-sua-release) e baixe o arquivo `.exe`.
2. Execute como Administrador.
3. Selecione os itens desejados e clique em **"INICIAR INSTALAÇÃO"**.

### Opção 2: Código Fonte (Python)
Se desejar rodar o código diretamente ou modificá-lo:

1. Clone o repositório:
   ```bash
   https://github.com/tosaide-eng/Automatizador-para-instala-o-de-programas-p-s-formata-o..git
