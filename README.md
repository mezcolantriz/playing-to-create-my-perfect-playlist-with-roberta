
## Configuración del entorno virtual

### 1. Crear el entorno virtual
```bash
python -m venv venv
```

### 2. Activar el entorno virtual

**Windows (PowerShell):**
```powershell
.\venv\Scripts\Activate.ps1
```

**Windows (CMD):**
```cmd
.\venv\Scripts\activate.bat
```

**Linux/Mac:**
```bash
source venv/bin/activate
```

### 3. Instalar dependencias
```bash
pip install -r requirements.txt
```

### 4. (Opcional) Actualizar pip
```bash
python -m pip install --upgrade pip
```

---

### requirements.txt
```
pandas>=2.0.0
numpy>=1.24.0
torch>=2.0.0
sentence-transformers>=2.2.0
faiss-cpu>=1.7.4
deep-translator>=1.11.0
langdetect>=1.0.9
```

---

### Nota sobre permisos en PowerShell
Si aparece un error de permisos al activar el venv, ejecutar primero:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```