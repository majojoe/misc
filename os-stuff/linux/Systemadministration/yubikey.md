# yubikey programmieren

Zuerst das den manager installieren:

    sudo apt install yubikey-manager

Den Key ansehen:

    ykman otp info

Den 1. Hardware Key programmieren (mit einem erzeugten Key) - Berührung des Buttons inst notwendig:

    ykman otp chalresp --generate -t 2

Es wird der key auf der Kommandozeile ausgegeben. Dieser muss auf Papier aufbewahrt werden.

Nun auch den Backup Key programmieren (mit dem genau gleichen Key - wird interaktiv abgefragt):

    ykman otp chalresp -t 2

# YubiKey mit KeePassXC verknüpfen

**1.Datenbank in KeePassXC öffnen:**

Bestehende .kdbx-Datei laden.

KeePassXC starten bestehende `.kdbx`-Datenbank wie gewohnt mit Ihrem Master-Passwort entsperren.

**2.Datenbank-Sicherheit öffnen:**

Menü: Datenbank → Datenbank-Sicherheit.

In der oberen Menüleiste auf **Datenbank → Datenbank-Sicherheit…** klicken.

**3.Challenge-Response aktivieren:**

YubiKey-Slot auswählen.

Im Bereich **Zusätzlicher Schutz** (bzw. *Challenge-Response*) auf den Button **Challenge-Response hinzufügen** klicken und in der Auswahlliste **YubiKey (Slot 2)** auswählen. Falls der YubiKey nicht sofort erscheint, auf das kleine **Aktualisieren-Symbol** neben dem Dropdown-Menü klicken.

YubiKey wird mit Seriennummer und `Slot 2` im Feld angezeigt.

**4.Änderungen bestätigen und Datenbank speichern:**

Den Dialog mit **OK** bestätigen (falls das Berühren aktiviert ist, blinkt der YubiKey jetzt – kurz antippen). Anschließend die Datenbank explizit über **Datenbank → Datenbank speichern** (`Strg + S`) speichern.

**5.Anmeldung testen:**

Die Datenbank über **Datenbank → Datenbank sperren** (`Strg + L`) sperren. Master-Passwort neu eingeben und prüfen, ob im Entsperr-Dialog automatisch der **YubiKey (Slot 2)** ausgewählt ist. Auf **Entsperren** klicken (und ggf. den YubiKey berühren).
