# Déploiement sur VPS Contabo (`185.202.239.199`)

Domaine cible : **https://monecole.afrobridges-partners.com**

---

## 1. Configurer le DNS (chez votre registraire de domaine)

Ajoutez un enregistrement DNS de type **A** :
- **Nom / Hôte** : `monecole`
- **Valeur / IPv4** : `185.202.239.199`
- **TTL** : Auto / 300

Vérifiez depuis votre PC que le sous-domaine pointe bien vers le VPS :
```bash
ping monecole.afrobridges-partners.com
```

---

## 2. Se connecter au VPS et préparer les paquets

```bash
ssh root@185.202.239.199
```

Si Python venv, MariaDB client dev, Node.js, Nginx ou Certbot ne sont pas encore installés :
```bash
apt update
apt install -y git python3-venv python3-dev default-libmysqlclient-dev build-essential pkg-config mariadb-server nginx certbot python3-certbot-nginx
```
*(Pour Node.js 20+ si absent : `curl -fsSL https://deb.nodesource.com/setup_20.x | bash - && apt install -y nodejs`)*

---

## 3. Créer la base de données MariaDB

```bash
mariadb -u root
```
Puis exécutez dans MariaDB (remplacez `MOT_DE_PASSE_FORT` par un vrai mot de passe) :
```sql
CREATE DATABASE gestion_ecole CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'gestion_ecole_user'@'127.0.0.1' IDENTIFIED BY 'MOT_DE_PASSE_FORT';
GRANT ALL PRIVILEGES ON gestion_ecole.* TO 'gestion_ecole_user'@'127.0.0.1';
FLUSH PRIVILEGES;
EXIT;
```

---

## 4. Cloner le projet et installer les dépendances

```bash
mkdir -p /var/www
cd /var/www
git clone https://github.com/Abdoul5631/gestion_ecole.git
cd /var/www/gestion_ecole

python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

---

## 5. Configurer le fichier `.env` backend

Générez une clé secrète :
```bash
python -c "from django.core.management.utils import get_random_secret_key as g; print(g())"
```

Créez `/var/www/gestion_ecole/.env` :
```ini
DEBUG=False
SECRET_KEY=<COLLEZ_LA_CLE_GENEREE_ICI>
ALLOWED_HOSTS=monecole.afrobridges-partners.com
SITE_ORIGINS=https://monecole.afrobridges-partners.com

DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=gestion_ecole
DB_USER=gestion_ecole_user
DB_PASSWORD=MOT_DE_PASSE_FORT

SMS_API_URL=
SMS_API_KEY=
SMS_SENDER=WendPanga
SMS_PROVIDER=generic
```

Appliquez les migrations, collectez les statiques et créez le super admin :
```bash
python manage.py check --deploy
python manage.py migrate
python manage.py collectstatic --noinput
python manage.py createsuperuser
```

---

## 6. Compiler le frontend React/Vite

```bash
cd /var/www/gestion_ecole/frontend/materially-free-react-admin-template
cat > .env << 'EOF'
VITE_API_URL=/api
VITE_APP_BASE_URL=/
EOF

npm ci
npm run build
```

---

## 7. Droits, service Gunicorn et Nginx + HTTPS

```bash
chown -R www-data:www-data /var/www/gestion_ecole/media /var/www/gestion_ecole/staticfiles

cp /var/www/gestion_ecole/deploy/gunicorn-monecole.service /etc/systemd/system/
systemctl daemon-reload
systemctl enable --now gunicorn-monecole
systemctl status gunicorn-monecole

cp /var/www/gestion_ecole/deploy/nginx-monecole.conf /etc/nginx/sites-available/monecole
ln -s /etc/nginx/sites-available/monecole /etc/nginx/sites-enabled/monecole
nginx -t
systemctl reload nginx

certbot --nginx -d monecole.afrobridges-partners.com
```

---

## 8. Vérifications finales

1. Ouvrir `https://monecole.afrobridges-partners.com`
2. Vérifier la sonde de santé : `https://monecole.afrobridges-partners.com/api/sante/`
3. Changer le mot de passe du super admin et supprimer/sécuriser les comptes de démo (`COMPTES.md`).
