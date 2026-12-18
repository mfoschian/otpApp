# OTP Manager

OTP Manager è un'applicazione desktop per Windows scritta in Rust che importa token OTP da backup Aegis e da immagini QR, quindi li mostra in un'interfaccia grafica con aggiornamento automatico.

Il programma è pensato per l'uso locale su una singola installazione Windows.

## Funzionalità

- interfaccia grafica desktop basata su `egui`/`eframe`
- importazione di un backup JSON cifrato Aegis tramite una finestra di selezione file
- importazione di un codice OTP da un'immagine QR contenente una URI `otpauth://`
- importazione diretta dalla clipboard di sistema tramite il pulsante con icona QR nella schermata `Services`
- pulsanti `Import` e `Password` nella parte inferiore della schermata `Services`
- eliminazione del file temporaneo utilizzato per un QR letto dalla clipboard, riuscita o fallita che sia l'importazione
- decifratura della master key Aegis mediante `scrypt`
- decifratura del database Aegis mediante `AES-256-GCM`
- supporto alle entry:
  - TOTP
  - HOTP
  - SHA1, SHA256 e SHA512
- visualizzazione di nome, issuer e codice OTP
- aggiornamento dei codici TOTP ogni secondo
- indicatore circolare con il tempo residuo prima dell'avvicendamento del codice
- cambio colore dell'indicatore in base al tempo residuo
- salvataggio locale del vault cifrato
- memorizzazione della password dell'applicazione nel gestore credenziali Windows

## Come funziona

1. All'avvio l'applicazione recupera la password dal gestore credenziali Windows.
2. Se la password non è ancora disponibile, richiede all'utente di configurarla.
3. Cerca il vault locale in `~/.otp-vault`.
4. Decifra i segreti del vault e genera i codici OTP.
5. Dal pannello `Services` è possibile importare un backup Aegis, scegliere un'immagine QR OTP oppure leggere direttamente un QR dalla clipboard tramite il pulsante con icona QR.

## Vault locale

Il vault locale viene salvato nella cartella home dell'utente:

```text
<home>\.otp-vault
```

Il file contiene le entry del vault con i segreti cifrati individualmente. La cifratura dei segreti usa `Argon2` per derivare la chiave e `AES-256-GCM` per proteggere il token. La password usata dall'applicazione viene salvata nel Windows Credential Manager tramite `keyring`.

Il pulsante `Password` nella schermata `Services` permette di cambiare la password dell'applicazione.

## Importazione

- Una volta avviata l'applicazione, il tasto "Import" permette di scegliere tra un backup Aegis e un'immagine QR OTP.
- Nella schermata `Services`, il primo pulsante in fondo usa l'icona QR per importare direttamente un'immagine QR dalla clipboard di sistema.
- I pulsanti sono mostrati in orizzontale sul fondo della schermata, nell'ordine `QR`, `Import`, `Password`.
- Per Aegis, selezionare il file JSON e inserire la password del backup.
- Per un QR, selezionare un'immagine PNG, JPEG o BMP contenente una URI OTP standard (`otpauth://totp/...` oppure `otpauth://hotp/...`).
- Per importare dalla clipboard, copiare un'immagine QR e usare il pulsante con l'icona QR; l'immagine viene salvata temporaneamente e rimossa al termine dell'importazione o in caso di errore.
- I QR proprietari di trasferimento account Microsoft Authenticator che non contengono una URI `otpauth://` non sono supportati.
- Le informazioni importate vengono aggiunte ai servizi OTP attualmente caricati
- Il vault dell'applicazione viene aggiornato


## Requisiti

- Windows
- Rust toolchain con Cargo
- Una versione recente di Rust compatibile con le dipendenze del progetto
- Un backup Aegis in formato JSON cifrato, oppure un'immagine QR OTP standard


## Utilizzo

1. Avviare OTP Manager.
2. Inserire la password dell'applicazione al primo avvio.
3. Dalla schermata `Services`, usare il pulsante QR per importare direttamente dalla clipboard, oppure usare `Import` per scegliere `Backup Aegis` o `Immagine QR OTP`.
4. Se si importa Aegis, inserire la password e selezionare il file JSON; per un QR da file, selezionare l'immagine.
5. Consultare i codici nella lista dei servizi.
6. Usare `Password` per modificare la password dell'applicazione.

## Sicurezza

- Le chiavi non vengono trasmesse di rete dal progetto.
- Il vault locale contiene segreti OTP cifrati, ma la password dell'applicazione è salvata nel Windows Credential Manager.
- Proteggere il sistema Windows con account utente, password/PIN e cifratura del disco.
- Non condividere il backup Aegis originale né il file `.otp-vault`.
- Il progetto è destinato a uso locale e personale; non costituisce un audit di sicurezza indipendente.
