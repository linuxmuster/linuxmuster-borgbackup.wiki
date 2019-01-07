# Inbetriebnahme

## Repo-Key erzeugen

```pwgen -n 26 1```

Das erzeugte Passwort in der Datei `/etc/linuxmuster-borgbackup/common.conf` als `BORG_PASSPHRASE` eintragen.

## Repo für den zu sichernden Server initialisieren
```
borg init --encryption=repokey-blake2 ssh://borguser@10.17.100.42:22/~/borguser/servername/
Enter new passphrase: 
Enter same passphrase again: 
Do you want your passphrase to be displayed for verification? [yN]: y
Your passphrase (between double-quotes): "top2xohMe1oop0viesi9voo0Ye"
Make sure the passphrase displayed above is exactly what you wanted.

By default repositories initialized with this version will produce security
errors if written to with an older version (up to and including Borg 1.0.8).

If you want to use these older versions, you can disable the check by running:
borg upgrade --disable-tam 'ssh://borguser@10.17.100.42:22/~/borguser/servername/'

See https://borgbackup.readthedocs.io/en/stable/changes.html#pre-1-0-9-manifest-spoofing-vulnerability for details about the security implications.

IMPORTANT: you will need both KEY AND PASSPHRASE to access this repo!
Use "borg key export" to export the key, optionally in printable format.
Write down the passphrase. Store both at safe place(s).
```

Anschließend den Repo-Key exportieren:
```
borg key export ssh://borguser@10.17.100.42:22/~/borguser/servername/ servername.key
```

Die Datei mit dem Key und das Passwort für das Repo müssen nun an sicherer Stelle (nicht auf den zu sichernden Server)  verwahrt werden. Im Alltagsbetrieb sind diese zwar nicht nötig, aber bei entsrechenden Szenarien ist es nicht ausgeschlossen, dass man die mal braucht.

Repo in die Konfiguration eintragen

Das Repo (`ssh://borguser@10.17.100.42:22/~/borguser/servername/`) muss jetzt noch in der Datei `/etc/linuxmuster-borgbackup/common.conf` als `REPOSITORY` eingetragen werden.

## Backupsets definieren

Jedes Unterverzeichnis von `/etc/linuxmuster-borgbackup` kann ein Backupset definieren. Angelegt sind die Sets `system` und `home`. 

Für jedes Set muss die darin enthaltende Datei backup.conf angepasst werden, indem mindestens der Wert der Variblen `DISABLED` auf den Wert `no` geändert wird. Außerdem sollte man einen Blick auf die `excludes.conf` Datei werfen, ob diese den eigenen Vorstellungen entspricht.

## Das erste Backup

Nun kann man -- am besten in einer screen oder tmux Session -- mal das erste Backup laufen lassen:

```linuxmuster-borgbackup -a backup``?

Auf der Konsole kann man den Fortgang des Prozesses mitverfolgen, Dateien, die zu Beginn der Zeile ein `A` haben werden neu hinzugefügt, solche die ein `M` haben wurden seit dem letzten Backup geändert (das sollte beim ersten Backup nicht vorkommen...)