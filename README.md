LAB-14 - Bypass Root Detection sur Android : Techniques Dynamiques avec Frida, Objection et Hooks Natifs
Réalisé par : zouhairelghouate
Environnement : Windows (Local) | Android Emulator 5554
Application cible : com.example.riskradar

Environnement utilisé
ÉlémentDétailSystème HôteWindows (Local) — PowerShellÉmulateurAndroid Emulator (emulator-5554)FridaVersion 17.9.10Script Fridahello.js (hook natif)ADBAndroid Debug Bridge

Outils utilisés

Frida : Instrumentation dynamique pour hooker les fonctions de détection de root.
Objection : Bypass automatisé basé sur Frida.
frida-ps : Lister les processus actifs sur l'émulateur.
ADB : Communication avec l'émulateur.
Script JS personnalisé : $HOME/hello.js — hook natif pour bypass root.


Étapes du Lab
Étape 1 — Navigation vers les platform-tools
powershellPS C:\Users\zouhairelghouate>
>> cd "C:\Program Files (x86)\Android\android-sdk\platform-tools"
PS C:\Program Files (x86)\Android\android-sdk\platform-tools>

Étape 2 — Déploiement du frida-server
powershell>> .\adb shell chmod 755 /data/local/tmp/frida-server
>> .\adb shell "/data/local/tmp/frida-server &"
PS C:\...\platform-tools>

Le frida-server est lancé en arrière-plan (&).


Étape 3 — Vérification de l'émulateur
powershell>> .\adb devices
List of devices attached
emulator-5554    device

Étape 4 — Vérification du processus frida-server
powershellPS C:\...\platform-tools>
>> .\adb shell ps | findstr frida

Étape 5 — Listage des processus avec frida-ps
powershellPS C:\...\platform-tools> frida-ps -Uai
Processus actifs :
PIDNomIdentifiant7039Chromecom.android.chrome1481Googlecom.google.android.googlequicksearchbox5546Messagescom.google.android.apps.messaging6823Risk Radarcom.example.riskradar
Applications installées (non actives) :
NomIdentifiantCalendarcom.google.android.calendarCameracom.android.camera2Clockcom.google.android.deskclockContactscom.android.contactsDrivecom.google.android.apps.docsFilescom.google.android.documentsuiGmailcom.google.android.gmGoogle Play Movies & TVcom.google.android.videosMapscom.google.android.apps.mapsPhonecom.android.dialerPhotoscom.google.android.apps.photosSettingscom.android.settingsSievecom.withsecure.example.sieveUncrackable1owasp.mstg.uncrackable1YouTubecom.google.android.youtubeYouTube Musiccom.google.android.apps.youtube.musicdrozer Agentcom.withsecure.dz

Étape 6 — Hook natif avec Frida + script hello.js
powershellPS C:\...\platform-tools> frida -U -f com.example.riskradar -l "$HOME\hello.js"
    _   _
   / _  |   Frida 17.9.10 - A world-class dynamic instrumentation toolkit
  | (_| |
   > _  |   Commands:
  /_/ |_|       help      -> Displays the help system
  . . . .       object?   -> Display information about 'object'
  . . . .       exit/quit -> Exit
  . . . .
  . . . .   More info at https://frida.re/docs/home/
  . . . .
  . . . .   Connected to Android Emulator 5554 (id=emulator-5554)

Frida est connecté à l'émulateur et le script hello.js est injecté au démarrage de l'application.


Techniques de Bypass Root Detection
1. Frida + Script JS (utilisé dans ce lab)
javascript// hello.js — Hook natif exemple
Java.perform(function() {
    // Hooker la méthode de détection de root
    var RootDetection = Java.use("com.example.riskradar.RootDetection");
    RootDetection.isRooted.implementation = function() {
        console.log("[*] isRooted() hooked — returning false");
        return false;
    };
});
2. Objection (bypass automatique)
powershellobjection -n com.example.riskradar start
# Dans le shell Objection :
android root disable
3. Hook Natif (bibliothèques .so)
javascript// Hook d'une fonction native via Frida
Interceptor.attach(Module.findExportByName("libapp.so", "isDeviceRooted"), {
    onEnter: function(args) {
        console.log("[*] Native isDeviceRooted called");
    },
    onLeave: function(retval) {
        retval.replace(0); // Retourner false
        console.log("[*] Return value replaced with: " + retval);
    }
});

Comparaison des Techniques
TechniqueOutilAvantagesInconvénientsScript Frida JSfrida -l script.jsFlexible, personnalisableNécessite d'écrire le scriptObjectionandroid root disableRapide, automatiqueMoins flexibleHook NatifInterceptor.attachBypass les protections .soNécessite l'analyse du binairePatch SmaliApktool + modificationPersistantPlus complexe, resign requis

Workflow complet
1. Démarrer le frida-server
   └── adb shell chmod 755 /data/local/tmp/frida-server
   └── adb shell "/data/local/tmp/frida-server &"

2. Identifier les processus cibles
   └── frida-ps -Uai | findstr riskradar

3. Analyser les méthodes de détection de root (JADX-GUI)
   └── Identifier les classes/méthodes : isRooted(), checkRoot(), etc.

4. Écrire le script de hook (hello.js)
   └── Java.use() pour les méthodes Java
   └── Interceptor.attach() pour les fonctions natives

5. Injecter le script avec Frida
   └── frida -U -f com.example.riskradar -l hello.js

6. Vérifier le bypass
   └── L'application ne doit plus détecter le root

Conclusion
Ce lab a couvert les techniques dynamiques de bypass de détection de root sur Android en utilisant Frida, Objection, et les hooks natifs. L'application com.example.riskradar (Risk Radar) a été instrumentée via un script JS personnalisé hello.js injecté au démarrage. Trois approches complémentaires ont été documentées : hook Java, commande Objection, et hook de fonctions natives via Interceptor.attach.
