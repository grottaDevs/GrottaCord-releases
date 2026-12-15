# Grottacord: release

Qui ci sono solo le versioni pronte di Grottacord, l'app di chat, voce, video
e condivisione dello schermo da ospitare in proprio. Il codice sta in
un'altra repository.

## Scaricare

Dall'[ultima release](https://github.com/grottaDevs/GrottaCord-releases/releases/latest):

- **Windows**: `Grottacord-windows-x64-setup.exe` installa Grottacord per il
  tuo utente, senza permessi di amministratore, con il collegamento nel menu
  Start; si disinstalla dalle app installate di Windows. Se preferisci la
  versione portable, scompatta `Grottacord-windows-x64.zip` in una cartella
  tua (non in Programmi) e apri `Grottacord\grottacord.exe`. I file non sono
  firmati: la prima volta SmartScreen può avvisare, scegli *Ulteriori
  informazioni* > *Esegui comunque*.
- **macOS**: `Grottacord-macos.zip`. Sposta l'app in Applicazioni. È firmata
  ma non notarizzata: la prima volta aprila da *Impostazioni di sistema >
  Privacy e sicurezza > Apri comunque*.
- **Android**: scarica `Grottacord-android-arm64.apk` sul telefono e aprilo.
  La prima volta Android chiede di consentire al browser di installare app.
  Serve Android 7 o successivo, su un telefono a 64 bit (arm64).

Per collegarti serve l'indirizzo di un server Grottacord, che ti dà chi lo
ospita.

## Aggiornamenti

Dalla 0.4.0 l'app si aggiorna da sola: legge l'ultima release di questa
repository e, prima di installarla, controlla che l'impronta SHA-256 del file
sia quella che GitHub ha calcolato quando è stato caricato. Su Windows la
copia installata scarica e lancia il setup nuovo; quella portable si
sostituisce da sola, quindi deve stare in una cartella dove può scrivere (non
in Programmi). Su macOS deve stare in Applicazioni, non aperta direttamente
dai Download. Su Android, al primo aggiornamento il telefono chiede di
consentire a Grottacord di installare app; da sola non scarica niente con i
dati mobili.
