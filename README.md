# LAB18-SEC
# FireStorm CTF — Exploitation complète (Frida + Firebase)

## 🎯 Objectif
Ce challenge consiste à analyser une application Android, extraire un mot de passe dynamique généré en mémoire, puis l’utiliser pour s’authentifier à Firebase afin de récupérer un flag stocké dans la base de données.

---

## 📦 1. Installation et préparation

### Installer l’APK
```bash
adb install FireStorm.apk
Vérifier Frida
frida-ps -U

Assure-toi que :

L’APK est installé sur l’émulateur ou le téléphone
frida-server est actif sur l’appareil
L’app est visible dans la liste des processus
🔍 2. Analyse statique avec Jadx

## Ouvre l’APK dans Jadx-GUI et inspecte :

Package principal
com.pwnsec.firestorm
Classe principale
MainActivity
🔑 Fonction critique : Password()

Dans MainActivity, on trouve :

public String Password() {
    String s1 = getString(R.string.s1);
    String s2 = getString(R.string.s2);

    String randomPart = generateRandomStrings(...);

    String finalPassword = s1 + s2 + randomPart + ...;

    return finalPassword;
}
🧠 Analyse
Le mot de passe est construit dynamiquement
Il combine :
chaînes statiques (strings.xml)
une partie générée par code natif (libfirestorm.so)
La fonction Password() n’est jamais appelée dans le flux normal de l’application
Elle est donc exploitable uniquement via instrumentation (Frida)
📁 Données sensibles dans strings.xml

## On y trouve notamment :

Firebase API Key
Email de connexion
URL Realtime Database

Exemple :

<string name="firebase_api_key">AIzaSyAXsK0qsx4RuLSA9C8IPSWd0eQ67HVHuJY</string>
<string name="firebase_email">TK757567@pwnsec.xyz</string>
<string name="firebase_database_url">https://firestorm-9d3db-default-rtdb.firebaseio.com</string>
🧩 3. Extraction du mot de passe avec Frida
Script : frida_firestorm.js
Java.perform(function() {

    function getPassword() {
        console.log("[*] Recherche MainActivity...");

        Java.choose('com.pwnsec.firestorm.MainActivity', {
            onMatch: function(instance) {
                console.log("[+] Instance trouvée : " + instance);

                try {
                    var pass = instance.Password();
                    console.log("[+] Mot de passe Firebase : " + pass);
                } catch (e) {
                    console.log("[-] Erreur : " + e);
                }
            },

            onComplete: function() {
                console.log("[*] Terminé.");
            }
        });
    }

    console.log("[*] Script chargé...");
    setTimeout(getPassword, 3000);
});
🚀 Lancement Frida
frida -U -f com.pwnsec.firestorm -l frida_firestorm.js --no-pause

➡️ Résultat : récupération du mot de passe dynamique

🔥 4. Authentification Firebase
Installation dépendance
pip install pyrebase
Script Python : get_flag.py
import pyrebase

config = {
    "apiKey": "AIzaSyAXsK0qsx4RuLSA9C8IPSWd0eQ67HVHuJY",
    "authDomain": "firestorm-9d3db.firebaseapp.com",
    "databaseURL": "https://firestorm-9d3db-default-rtdb.firebaseio.com",
    "storageBucket": "firestorm-9d3db.appspot.com",
    "projectId": "firestorm-9d3db"
}

firebase = pyrebase.initialize_app(config)
auth = firebase.auth()

email = "TK757567@pwnsec.xyz"
password = "MOT_DE_PASSE_FRIDA"

user = auth.sign_in_with_email_and_password(email, password)
print("[+] Auth réussie")

db = firebase.database()

flag = db.get(user['idToken'])
print("[+] FLAG :")
print(flag.val())
🧠 5. Logique globale
Analyse statique avec Jadx
Identification de la fonction Password()
Extraction dynamique avec Frida
Authentification Firebase
Lecture de la base de données
Récupération du flag
🏁 6. Chaîne d’exploitation complète
APK
 ↓
Jadx (analyse statique)
 ↓
Frida (hook / exécution Password)
 ↓
Mot de passe dynamique
 ↓
Firebase Auth
 ↓
Realtime Database
 ↓
FLAG 🎉
📌 Conclusion

Ce challenge combine :

Reverse engineering Android
Analyse statique et dynamique
Instrumentation avec Frida
Exploitation Firebase

Il met en évidence une mauvaise conception de sécurité :

Une fonction critique existe mais n’est jamais appelée, ce qui permet son abus via instrumentation runtime.
