# 🚀 Tutorial: De Portátil a ordenador de IA (Setup Híbrido)

> **El problema:** Mi portátil (i7, 16GB RAM) es genial, pero cuando tengo que entrenar Deep Learning o levantar contenedores de Big Data, parece que va a despegar 🚁.
>
> **La solución:** Usar mi PC Gaming de casa (Ryzen 5800X3D + RTX 3060 12GB) como servidor de cálculo remoto, pero programando cómodamente desde el portátil en la universidad.

Aquí explico **paso a paso** cómo he montado esta arquitectura.

---

## 🛠️ PARTE 1: Preparar el PC de Casa ("La Bestia") 🏠

El objetivo es instalar un Linux dentro de Windows (WSL2) y hacerlo accesible desde cualquier lugar.

### 1. Instalar Tailscale en ambos ordenadores (Nuestra VPN Privada)

Esto crea un cable invisible entre los ordenadores.

1. Descargar e instalar [Tailscale](https://tailscale.com/download)
2. Loguearse con Google/Microsoft
3. **Importante:** Cambiar el nombre de la máquina en el panel de admin para no liarse (ej: `pc-casa-windows`)

### 2. Activar WSL2 (Linux dentro de Windows)

Abrí PowerShell como Administrador y ejecuté:

```powershell
wsl --install
```

Si esto falla o no arranca:

- Entrar en BIOS y activar la Virtualización (SVM Mode)
- Buscar en Windows "Activar características" y marcar "Plataforma de máquina virtual"
- Reinicié y se abrió una ventana negra. Elegí Ubuntu 24.04
  - Usuario: `master`
  - Contraseña: (la que sea)

### 3. Instalar Tailscale DENTRO de Linux

Para poder conectar directo al Linux sin pasar por Windows. En la terminal de Ubuntu:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

Fui al panel de Tailscale y le cambié el nombre a esta nueva máquina: `pc-casa-linux`.

### 4. Configurar la GPU (NVIDIA Passthrough) ⚡

La magia de WSL es que NO hay que instalar drivers de NVIDIA en Linux. Usa los de Windows. Para comprobar que funciona:

```bash
nvidia-smi
```

(Si sale el cuadro de la RTX 3060, victoria).

### 5. Instalar el Entorno Python (Miniconda)

Para no romper el sistema, usamos Conda.

```bash
mkdir -p ~/miniconda3
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda3/miniconda.sh
bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3
~/miniconda3/bin/conda init bash
source ~/.bashrc
```

Luego creé el entorno para el máster:

```bash
conda create -n master_ia python=3.10 -y
```

### 6. Automatizar el Arranque (El truco PRO) 🤖

Para no tener que escribir comandos cada vez que enciendo el PC.

#### A. Configurar Linux para arrancar SSH solo

Edité el archivo de configuración:

```bash
sudo nano /etc/wsl.conf
```

Pegué esto dentro:

```ini
[boot]
command="service ssh start"
```

#### B. Crear un botón de encendido manual

En Windows, creé un acceso directo llamado **Arrancar Linux** que ejecuta `wsl.exe`.

**Mi rutina:** Entro con Parsec, hago doble clic en ese icono, minimizo la ventana negra y listo. El servidor está online.

---

## 💻 PARTE 2: Preparar el Portátil ("El Cliente")

### 1. Conexión

- Instalar Tailscale y loguearse con la misma cuenta
- Comprobar que hay conexión abriendo terminal y haciendo: `ping pc-casa-linux`

### 2. VS Code

1. Instalar la extensión **"Remote - SSH"**
2. Clic en el botón verde `><` (abajo izquierda) → **Connect to Host...**
3. Escribir: `master@pc-casa-linux`
4. Meter contraseña

¡Si abajo pone `SSH: pc-casa-linux`, estamos dentro! 🎉

---

## 🔄 PARTE 3: Flujo de Trabajo (Día a Día)

¿Cómo me llevo mis proyectos del portátil al servidor sin copiar archivos a mano? Usando Git.

### 1. Clonar el Repo en el Servidor

En la terminal integrada de VS Code (conectado al Linux):

1. **Instalar GitHub CLI:**
   ```bash
   curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
   sudo chmod go+r /usr/share/keyrings/githubcli-archive-keyring.gpg
   echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
   sudo apt update
   sudo apt install gh -y
   ```

2. **Loguearse:** `gh auth login`

3. **Clonar:** `gh repo clone mi-usuario/mi-proyecto`

### 2. Instalar Librerías (requirements.txt)

1. Exporté las librerías de mi portátil:
   ```bash
   pip freeze > requirements.txt
   ```

2. **LIMPIEZA:** Abrí el archivo en Linux y borré las líneas de Windows (`pywin32`, rutas `C:\Users...`)

3. Instalé drivers de sistema necesarios:
   ```bash
   sudo apt install build-essential python3-dev default-libmysqlclient-dev libpq-dev unixodbc-dev -y
   ```

4. Instalé las librerías en Conda:
   ```bash
   conda activate master_ia
   pip install -r requirements.txt
   ```

---

## 🆘 Solución de Problemas (SOS)

### Error: "Connection Refused"

- **Causa:** El Linux de casa está apagado
- **Solución:** Entra por Parsec, abre la ventana de Ubuntu (o dale al acceso directo) y minimízala

### Error: "Pip not found"

- **Causa:** No has activado Conda
- **Solución:** `source ~/.bashrc` y `conda activate master_ia`

### Error compilando mysqlclient/psycopg2

- **Solución:** Faltan los drivers de C. Ejecuta el comando `sudo apt install...` del paso 3.2

---

## ✅ Resultado Final

- **Código:** Se escribe en el portátil
- **Ejecución:** Se procesa en la Torre (GPU)
- **Calor/Ruido:** 0 en el portátil

¡A disfrutar de la potencia! 🚀

---

## 📋 Resumen de Comandos Útiles

```bash
# Activar entorno Conda
conda activate master_ia

# Ver estado de Tailscale
tailscale status

# Comprobar GPU
nvidia-smi

# Conectar por SSH (desde portátil)
ssh master@pc-casa-linux

# Actualizar librerías
pip install -r requirements.txt --upgrade
```

![foto](foto3.png)
![foto](foto2.png)
![foto](foto1.png)
