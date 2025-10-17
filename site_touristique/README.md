# Site Touristique - Maroua (minimal)

Ce projet Django contient une application minimale pour lister des sites touristiques de la région de Maroua.

Prerequis
- Python 3.11+ (venv exists in `env/`)

Étapes pour lancer en local (PowerShell sous Windows):

```powershell
# Activer l'environnement virtuel
.\env\Scripts\Activate.ps1

# Installer Pillow pour le support ImageField (si besoin)
pip install Pillow

# Créer les migrations et appliquer
python manage.py makemigrations
python manage.py migrate

# Charger les fixtures d'exemple
python manage.py loaddata website/fixtures/sample_sites.json

# Lancer le serveur
python manage.py runserver
```

Notes
- Les images uploadées iront dans le dossier `media/`.
- L'admin est accessible via `/admin/`.

