# 🚀 Getting Started with ANITA CMS  

```text
   ╭───────────────────────────────────────────╮
   │  Quick Start Cheat Sheet                  │
   │  1. Install → 2. Run → 3. Be awesome ✨   │
   ╰───────────────────────────────────────────╯
```

## 📦 Installation  

### **Option 1: Manual Setup (Recommended for Devs)**  
```bash
# Clone with the magic spell
git clone https://github.com/Iteranya/anita-cms.git
cd anita-cms

# Brew a fresh virtual environment  
python -m uv venv venv  

# Activate the magic (Unix/Mac)  
source venv/bin/activate  

# Windows wizards use this incantation:  
.\venv\Scripts\activate  

# Install the potion ingredients  
uv pip install -r requirements.txt  
```

### **Option 2: Windows Fairy Godmother Mode**  
1. Download [`anita_installer.bat`](https://github.com/Iteranya/anita-cms/releases)  
2. Double-click → Sip coffee while it:  
   - Creates a virtualenv  
   - Installs dependencies  
   - Adds a desktop shortcut  
3. Click the shiny new **ANITA** icon!  

---

## ⚡ First Launch  

```bash
# Start the enchanted server  
python main.py
# Use the Desktop Shortcut
double click the new cute icon
```

**Expected Output:**  
```text
Starting Anita-CMS...
INFO:     Will watch for changes in these directories: ['C:\\Users\\ASUS\\Documents\\anita-cms']
INFO:     Uvicorn running on http://localhost:5451 (Press CTRL+C to quit)
```

Go ahead and go to http://localhost:5451/admin/ to access the admin page! 

See you there~