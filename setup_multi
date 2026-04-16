import tkinter as tk
from tkinter import messagebox, ttk
import subprocess
import threading

# Dicionário atualizado com os novos programas solicitados
PROGRAMAS = {
    "Google Chrome": "Google.Chrome",
    "Mozilla Firefox": "Mozilla.Firefox",
    "Microsoft Office": "Microsoft.Office",
    "WinRAR": "RARLab.WinRAR",
    "AnyDesk": "AnyDeskSoftwareGmbH.AnyDesk",
    "Foxit PDF Reader": "Foxit.FoxitReader"
}

def executar_comando(comando):
    """Executa comandos do sistema de forma invisível."""
    subprocess.run(comando, shell=True, check=True, capture_output=True)

def iniciar_instalacao_thread():
    lista_para_instalar = []
    
    for nome, var in vars_checkboxes.items():
        if var.get():
            lista_para_instalar.append(PROGRAMAS[nome])
    
    if not lista_para_instalar and not var_drivers.get():
        messagebox.showwarning("Aviso", "Por favor, selecione pelo menos um item.")
        return

    # Interface em modo de processamento
    btn_iniciar.config(state=tk.DISABLED, text="Instalando... Aguarde")
    barra_progresso.start(10) # Inicia animação da barra
    
    try:
        for app_id in lista_para_instalar:
            # Comando Winget Silencioso
            executar_comando(f"winget install --id {app_id} -e --silent --accept-package-agreements --accept-source-agreements")
        
        if var_drivers.get():
            executar_comando("winget upgrade --all --include-unknown --accept-package-agreements")

        messagebox.showinfo("Sucesso", "Todos os programas e drivers selecionados foram instalados!")
    except Exception as e:
        messagebox.showerror("Erro", f"Falha durante a instalação: {e}")
    finally:
        btn_iniciar.config(state=tk.NORMAL, text="INICIAR INSTALAÇÃO")
        barra_progresso.stop()

def agendar_instalacao():
    thread = threading.Thread(target=iniciar_instalacao_thread)
    thread.start()

# --- Configuração da Interface Visual (Tkinter) ---
root = tk.Tk()
root.title("Auto-Setup Multimarcas v1.0")
root.geometry("450x550")
root.configure(padx=20, pady=20)

# Título Principal
tk.Label(root, text="Automação Pós-Formatação", font=("Segoe UI", 14, "bold")).pack(pady=10)
tk.Label(root, text="Selecione o que deseja configurar na máquina:", font=("Segoe UI", 10)).pack(pady=5)

# Container para as Checkboxes (Organização)
frame_apps = tk.LabelFrame(root, text=" Softwares Essenciais ", padx=15, pady=10)
frame_apps.pack(fill="both", expand="yes", pady=10)

vars_checkboxes = {}

for nome_app in PROGRAMAS.keys():
    var = tk.BooleanVar(value=True)
    vars_checkboxes[nome_app] = var
    chk = tk.Checkbutton(frame_apps, text=nome_app, variable=var, font=("Segoe UI", 10))
    chk.pack(anchor="w")

# Seção de Drivers
var_drivers = tk.BooleanVar(value=True)
chk_drivers = tk.Checkbutton(root, text="Atualizar Drivers (Todas as Marcas)", 
                             variable=var_drivers, font=("Segoe UI", 10, "bold"), fg="#0056b3")
chk_drivers.pack(pady=10)

# Barra de Progresso (Visual para o usuário)
barra_progresso = ttk.Progressbar(root, orient="horizontal", length=300, mode="indeterminate")
barra_progresso.pack(pady=10)

# Botão de Ação
btn_iniciar = tk.Button(root, text="INICIAR INSTALAÇÃO", command=agendar_instalacao, 
                        bg="#28a745", fg="white", font=("Segoe UI", 11, "bold"), height=2)
btn_iniciar.pack(fill="x", pady=20)

root.mainloop()
