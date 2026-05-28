# TP Android - Challenge Snake
*Auteur: EZBIRI Amira*
## Objectif
Exploiter une application Android protégée par des contrôles anti-root, anti-émulateur et anti-Frida, puis déclencher la classe cachée `BigBoss` via une désérialisation YAML dangereuse pour récupérer le flag dans `logcat`.

## Livrables
- `snake_challenge_report.pdf`
- `snake_challenge_report.tex`
- `README.md`
- `figures/`

## Outils nécessaires
- Jadx-GUI
- apktool
- apksigner ou uber-apk-signer
- adb
- un émulateur Android propre

## Flux du TP
1. Installer l'APK original sur l'émulateur.
2. L'analyser avec Jadx pour repérer les contrôles anti-root et la logique `SNAKE`.
3. Décompiler avec apktool et patcher les méthodes de blocage en Smali.
4. Recompiler et signer l'APK modifié.
5. Créer le payload YAML :
   ```yaml
   !!com.pwnsec.snake.BigBoss ["Snaaaaaaaaaaaaaake"]
   ```
6. Déposer `Skull_Face.yml` sur le stockage externe.
7. Lancer l'activité :
   ```bash
   adb shell am start -n com.pwnsec.snake/.MainActivity -e SNAKE BigBoss
   ```
8. Lire le flag dans `logcat`.

## Commandes utiles
### Décompilation
```bash
apktool d snake.apk -o snake_smali
```

### Recompilation
```bash
apktool b snake_smali -o snake_patched.apk
```

### Signature
```bash
java -jar uber-apk-signer.jar -a snake_patched.apk
```

### Installation
```bash
adb install -r snake_patched-aligned-debugsigned.apk
```

### Dépôt du payload
```bash
adb shell mkdir -p /sdcard/Snake
adb push Skull_Face.yml /sdcard/Snake/Skull_Face.yml
```

### Démarrage de l'application
```bash
adb shell am start -n com.pwnsec.snake/.MainActivity -e SNAKE BigBoss
```

### Lecture des logs
```bash
adb logcat | grep -i "pwnsec"
```

## Remarque de débogage
Si `logcat` indique un `File not found`, vérifier :
- le chemin exact attendu par l'application ;
- la casse du nom de fichier ;
- le dossier de destination sur le stockage externe ;
- la cohérence entre le nom utilisé dans `adb push` et celui lu par l'application.

## Flag attendu
`PWNSEC{W3'r3_N0t_T00l5_0f_The_g0v3rnm3n7_0R_4ny0n3_3ls3}`
