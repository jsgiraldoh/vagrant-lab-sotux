# 🧰 VAGRANT-LAB-SOTUX

Repositorio académico para la creación y gestión de **máquinas virtuales BSD y GNU/Linux** mediante **Vagrant + VMware Workstation**.

Este laboratorio forma parte de las prácticas del **grupo de investigación SOtUX**  
de la **Universidad del Quindío**, durante el **segundo semestre del año 2025**,  
dirigido por **Luis Eduardo Sepúlveda Rodríguez**.

---

## 📘 Descripción general

El objetivo de este proyecto es proveer un entorno reproducible para el estudio y comparación de sistemas operativos tipo Unix, incluyendo:

- 🐚 **FreeBSD 14.3**
- 🔒 **OpenBSD 7.7**
- 🐉 **DragonFly BSD 6.4**
- 🐧 **Ubuntu Bionic 18.04**

Cada sistema se encuentra definido dentro del directorio `machines/` con su propio `Vagrantfile`, permitiendo levantar entornos independientes o simultáneos según la necesidad académica o experimental.

---

## ⚙️ Requisitos del entorno

| Componente | Versión utilizada | Descripción |
|-------------|------------------|--------------|
| **Sistema operativo host** | Windows 11 Pro 24H2 (Build 26100.4202) | Entorno base para ejecución de Vagrant y VMware |
| **Vagrant** | 2.4.9 (Windows AMD64) | Herramienta de automatización de entornos virtuales |
| **Vagrant VMware Utility** | 1.0.24 | Servicio complementario para conexión con VMware |
| **VMware Workstation Pro** | 17.0.0 (Build 20800274) | Proveedor de virtualización principal |
| **PowerShell** | ≥ 5.1 | Requerido por Vagrant para ejecución en Windows |

---

## 📂 Estructura del repositorio

```
VAGRANT-LAB-SOTUX/
│
├── LICENSE
├── README.md
├── .gitignore
│
└── machines/
    ├── freebsd/
    │   └── Vagrantfile
    ├── openbsd/
    │   └── Vagrantfile
    ├── dragonflybsd/
    │   └── Vagrantfile
    └── ubuntu/
        └── bionic64/
            └── Vagrantfile
```

---

## 🚀 Comandos principales de Vagrant

| Comando | Descripción |
|----------|--------------|
| `vagrant up` | Crea y levanta la máquina virtual según el `Vagrantfile`. |
| `vagrant ssh` | Accede a la máquina por SSH (si tiene el servicio activo). |
| `vagrant halt` | Apaga la máquina virtual. |
| `vagrant reload` | Reinicia la máquina aplicando cambios de red o configuración. |
| `vagrant reload --provision` | Reinicia y vuelve a ejecutar los scripts de provisionamiento. |
| `vagrant destroy` | Elimina completamente la máquina creada (requiere confirmación). |
| `vagrant status` | Muestra el estado actual de la máquina virtual. |

> 💡 **Tip:** Cada `Vagrantfile` se ejecuta desde su respectiva carpeta dentro de `machines/`.

Ejemplo:

```bash
cd machines/freebsd
vagrant up
```

---

## 🧱 Ejemplo de flujo de trabajo

```bash
# 1️⃣ Entrar al directorio del sistema operativo
cd machines/openbsd

# 2️⃣ Levantar la máquina virtual
vagrant up

# 3️⃣ Conectarse a la máquina
vagrant ssh

# 4️⃣ Reiniciar aplicando cambios del Vagrantfile
vagrant reload --provision

# 5️⃣ Detener o eliminar la VM
vagrant halt
vagrant destroy
```

---

## 🧠 Propósito académico

Este entorno permite a los estudiantes y colaboradores del grupo **SOtUX**:
- Explorar diferencias entre las familias BSD y Linux.
- Configurar servicios básicos (SSH, red, sudo, herramientas del sistema).
- Probar entornos de desarrollo o configuración automatizada.
- Simular entornos de red o servidores educativos reproducibles.

---

## 👨‍🏫 Créditos

**Autor:**  
👤 *Johan Sebastian Giraldo Hurtado*  
Ingeniero de Sistemas y Computación  
[GitHub: jsgiraldoh](https://github.com/jsgiraldoh)

**Proyecto académico:**  
📚 *Grupo de Investigación SOtUX – Universidad del Quindío*  
🧭 *Periodo:* Segundo semestre 2025  
👨‍🏫 *Docente:* Luis Eduardo Sepúlveda Rodríguez

---

## 📄 Licencia

Este proyecto se distribuye bajo la licencia **MIT**, permitiendo su uso y adaptación con fines académicos, de investigación y desarrollo educativo.

---

### 🧩 Notas finales

- Asegúrese de tener activado **VMware NAT Service** y **VMware DHCP Service** antes de iniciar los entornos.  
- En caso de errores de red, puede reiniciar los servicios desde `services.msc` o usar el **Virtual Network Editor** de VMware.  
- Se recomienda ejecutar Vagrant desde **PowerShell (versión 5.1 o superior)** con permisos de administrador.

---

# 🌍 English Version

## 🧰 VAGRANT-LAB-SOTUX

Academic repository for creating and managing **BSD and GNU/Linux virtual machines** using **Vagrant + VMware Workstation**.

This laboratory is part of the practices of the **SOtUX Research Group**  
at the **University of Quindío**, during the **second semester of 2025**,  
directed by **Luis Eduardo Sepúlveda Rodríguez**.

---

## 📘 Overview

The goal of this project is to provide a reproducible environment for studying and comparing Unix-like operating systems, including:

- 🐚 **FreeBSD 14.3**
- 🔒 **OpenBSD 7.7**
- 🐉 **DragonFly BSD 6.4**
- 🐧 **Ubuntu Bionic 18.04**

Each system is defined within the `machines/` directory with its own `Vagrantfile`, allowing independent or simultaneous environments depending on academic or experimental needs.

---

## ⚙️ Environment Requirements

| Component | Version used | Description |
|------------|---------------|-------------|
| **Host Operating System** | Windows 11 Pro 24H2 (Build 26100.4202) | Base environment for running Vagrant and VMware |
| **Vagrant** | 2.4.9 (Windows AMD64) | Virtual environment automation tool |
| **Vagrant VMware Utility** | 1.0.24 | Complementary service for VMware integration |
| **VMware Workstation Pro** | 17.0.0 (Build 20800274) | Main virtualization provider |
| **PowerShell** | ≥ 5.1 | Required by Vagrant to run on Windows |

---

## 📂 Repository Structure

```
VAGRANT-LAB-SOTUX/
│
├── LICENSE
├── README.md
├── .gitignore
│
└── machines/
    ├── freebsd/
    │   └── Vagrantfile
    ├── openbsd/
    │   └── Vagrantfile
    ├── dragonflybsd/
    │   └── Vagrantfile
    └── ubuntu/
        └── bionic64/
            └── Vagrantfile
```

---

## 🚀 Main Vagrant Commands

| Command | Description |
|----------|--------------|
| `vagrant up` | Creates and starts the virtual machine based on the `Vagrantfile`. |
| `vagrant ssh` | Connects to the machine via SSH (if active). |
| `vagrant halt` | Shuts down the virtual machine. |
| `vagrant reload` | Restarts the machine applying network or config changes. |
| `vagrant reload --provision` | Restarts and re-runs the provisioning scripts. |
| `vagrant destroy` | Completely removes the machine (requires confirmation). |
| `vagrant status` | Displays the current state of the virtual machine. |

> 💡 **Tip:** Each `Vagrantfile` must be executed from its respective folder inside `machines/`.

Example:

```bash
cd machines/freebsd
vagrant up
```

---

## 🧱 Workflow Example

```bash
# 1️⃣ Enter the target OS directory
cd machines/openbsd

# 2️⃣ Start the virtual machine
vagrant up

# 3️⃣ Connect to it
vagrant ssh

# 4️⃣ Restart and re-provision
vagrant reload --provision

# 5️⃣ Stop or remove the VM
vagrant halt
vagrant destroy
```

---

## 🧠 Academic Purpose

This setup allows students and collaborators of the **SOtUX Group** to:
- Explore differences among BSD and Linux families.
- Configure basic services (SSH, networking, sudo, system tools).
- Test development or automation environments.
- Simulate reproducible educational or lab server setups.

---

## 👨‍🏫 Credits

**Author:**  
👤 *Johan Sebastian Giraldo Hurtado*  
Systems and Computing Engineer  
[GitHub: jsgiraldoh](https://github.com/jsgiraldoh)

**Academic Project:**  
📚 *SOtUX Research Group – University of Quindío*  
🧭 *Term:* Second Semester 2025  
👨‍🏫 *Professor:* Luis Eduardo Sepúlveda Rodríguez

---

## 📄 License

This project is distributed under the **MIT License**, allowing its use and adaptation for academic, research, and educational development purposes.

---

### 🧩 Final Notes

- Make sure **VMware NAT Service** and **VMware DHCP Service** are running before starting environments.  
- If network errors occur, restart services via `services.msc` or use VMware’s **Virtual Network Editor**.  
- It is recommended to run Vagrant from **PowerShell (version 5.1 or higher)** with administrative privileges.
