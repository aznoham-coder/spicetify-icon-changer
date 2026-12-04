# Spicetify Icon Changer (Windows)

Petit utilitaire Windows qui renomme les raccourcis **Spotify** en **spicetify** et applique une icône personnalisée.

## Télécharger / Utiliser

1. Télécharge `SpicetifyIconChanger.exe` (onglet **Releases** ou le fichier dans le repo).
2. Double-clique dessus.
3. C’est tout : les raccourcis Spotify (Bureau, Menu Démarrer, barre des tâches épinglée si trouvée) seront renommés en `spicetify` et auront la nouvelle icône.

> L’EXE est autonome (l’icône est intégrée). Il fonctionne sur n’importe quel PC Windows sans installer autre chose.

## Ce que ça fait

- Cherche les raccourcis `Spotify.lnk` (Bureau / Menu Démarrer / barre des tâches).
- Les renomme en `spicetify.lnk`.
- Change leur icône avec l’icône spicetify.
- Copie l’icône dans `%LOCALAPPDATA%\SpicetifyIcon\spicetify.ico` pour que l’icône reste valide même si tu supprimes l’EXE.

## Si l’icône de la barre des tâches reste blanche / ancienne

La barre des tâches Windows garde parfois un cache ou une épingle séparée. Fais ceci :

1. Clic droit sur l’icône Spotify/spicetify dans la barre des tâches → **Détacher de la barre des tâches**.
2. Ouvre le Menu Démarrer ou le Bureau, puis épingle le raccourci **spicetify**.
3. Si besoin : redémarre l’Explorateur Windows (Gestionnaire des tâches → *Explorateur Windows* → *Redémarrer*).

## Notes

- L’outil modifie les **raccourcis**, pas `Spotify.exe`. Ça évite de casser Spotify ou ses mises à jour.
- Il ne nécessite pas de droits administrateur (sauf cas particuliers où les raccourcis sont dans le menu Démarrer commun).

## Build (optionnel)

Compilé avec le compilateur C# intégré à Windows (`csc.exe`) :

```powershell
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe /nologo /target:winexe /win32icon:spicetify.ico /optimize+ /out:SpicetifyIconChanger.exe ChangeSpotifyIcon.cs
```
