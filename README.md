<div align="center">

# 🎥 Screen & Audio Recording Lab: Registrare Android e iOS dal PC

**Scrcpy • UxPlay • OBS Studio • FFmpeg • Linux, Windows & macOS**

Guida pratica per registrare lo schermo e l'audio di smartphone Android e iPhone direttamente sul disco del computer in alta qualità, senza limiti di tempo né filigrane.

</div>

---

## 🏗️ Schema del Flusso di Registrazione

```mermaid
flowchart LR
    subgraph DEV["📱 Smartphone (Android / iOS)"]
        AND["🤖 Android (Scrcpy)"]
        IOS["🍏 iPhone (AirPlay / USB)"]
    end

    subgraph CAPTURE["⚙️ Motore di Cattura su PC"]
        REC_S["💾 Registrazione Diretta<br/>(scrcpy --record)"]
        REC_O["🎬 Cattura Finestra<br/>(OBS Studio / FFmpeg)"]
    end

    subgraph OUT["📂 File Finale su Disco"]
        MP4["🎞️ Video .MP4 / .MKV<br/>(Video H.264 + Audio AAC)"]
    end

    AND -->|"Flusso nativo"| REC_S
    AND -.->|"Cattura schermo"| REC_O
    IOS -->|"Finestra UxPlay / QuickTime"| REC_O
    REC_S --> MP4
    REC_O --> MP4

    style DEV fill:#eef6fc,stroke:#0078D6,stroke-width:2px,color:#000
    style CAPTURE fill:#fff8e6,stroke:#f5a623,stroke-width:2px,color:#000
    style OUT fill:#e8f8f0,stroke:#3DDC84,stroke-width:2px,color:#000
```

---

## 🤖 Parte 1: Registrare Android con Scrcpy (Nativo)

Il grande vantaggio di **Scrcpy** è che intercetta il flusso video direttamente dal telefono prima che venga compresso per lo schermo del PC, salvando un file perfetto senza app aggiuntive.

### 1. Registrazione Standard (Video + Audio)
*(Nota: la registrazione dell'audio interno richiede **Android 11 o superiore**).*

```bash
# Registra video e audio in formato MP4
scrcpy --record=video_android.mp4
```

### 2. Registrare a Schermo Spento (Risparmio Batteria)
Ideale per lunghe sessioni di registrazione (tutorial, gameplay o call):

```bash
# Registra con il display del telefono spento (-S)
scrcpy -S --record=registrazione.mp4
```

### 3. Registrare in Background (Senza aprire la finestra sul PC)
Se vuoi solo salvare il file video senza mostrare lo schermo del telefono sul monitor:

```bash
scrcpy --no-playback --record=solo_file.mkv
```
*(Per interrompere la registrazione e salvare correttamente il file, premi **`Ctrl + C`** nel terminale).*

### 4. Ottimizzare Qualità e Fluidità (Bitrate e FPS)
```bash
# Alta qualità (16 Mbps a 60 fps)
scrcpy -b 16M --max-fps=60 --record=alta_qualita.mp4

# Modalità compatibile per PC senza accelerazione hardware (Ubuntu)
scrcpy -d --render-driver=software --record=video_stabile.mp4
```
---

## 🍏 Parte 2: Registrare iPhone / iPad (iOS)

### 🍎 Su macOS (Metodo Nativo con QuickTime Player)
1. Collega l'iPhone al Mac con il **cavo USB / Lightning**.
2. Apri l'app **QuickTime Player**.
3. Nel menu in alto seleziona **File** > **Nuova registrazione filmato**.
4. Clicca sulla piccola freccia accanto al pulsante rosso di registrazione e seleziona il tuo **iPhone** sia come *Fotocamera* che come *Microfono* (per catturare anche l'audio interno).
5. Premi il pulsante rosso per iniziare e interrompere, poi salva il file `.mov`.

### 🐧 Su Linux e 🪟 Windows (UxPlay + OBS Studio)
Poiché iOS non permette la registrazione diretta da riga di comando come Scrcpy, la soluzione migliore è catturare la finestra del ricevitore AirPlay (**UxPlay**):

1. Avvia il mirroring dell'iPhone sul PC tramite terminal:
   ```bash
   uxplay -n "PC-Rec" -avdec
   ```
2. Apri **OBS Studio** (gratuito e open-source su Linux, Windows e macOS).
3. Nel pannello **Fonti**, clicca su **+** e scegli **Cattura Finestra** (*Window Capture*), selezionando la finestra di `uxplay`.
4. Per catturare anche l'audio dell'iPhone, aggiungi una fonte **Cattura Uscita Audio** (*Audio Output Capture*) impostata sulle casse/cuffie del PC.
5. Clicca su **Avvia registrazione** in OBS Studio.

---

## 🛠️ Soluzione Problemi Comuni di Registrazione

* **Il file video registrato con Scrcpy risulta corrotto o non si apre:**
  * *Causa:* Hai chiuso la finestra cliccando sulla **X** mentre era ancora in fase di scrittura, oppure hai scollegato il cavo di colpo.
  * *Soluzione:* Per salvare correttamente l'intestazione del file MP4/MKV, ferma sempre la registrazione premendo **`Ctrl + C`** nel terminale (oppure usa il formato `.mkv`, che resiste meglio alle interruzioni improvvise rispetto a `.mp4`).
* **L'audio non viene registrato su Android:**
  * *Causa:* La versione di Android sul telefono è precedente ad Android 11, oppure l'app che stai registrando blocca la cattura audio per DRM (es. Netflix, app bancarie).
  * *Soluzione:* Per le app con audio normale, assicurati di avere Android 11+. Se vuoi registrare *solo* l'audio senza video, usa: `scrcpy --no-video --record=solo_audio.opus`.
* **Video a scatti durante la registrazione in Wi-Fi:**
  * *Causa:* La banda Wi-Fi dell'hotspot non regge contemporaneamente il mirroring ad alta risoluzione e il trasferimento dati.
  * *Soluzione:* Per le registrazioni lunghe o ad alti FPS, usa sempre il **cavo USB** (`scrcpy -d`).

---

## ⚡ Bonus: Scorciatoie Rapide per Registrare su Linux (`~/.bashrc`)

Aggiungi questi comandi al tuo file `~/.bashrc` per avviare subito una registrazione salvandola con data e ora automatiche nel nome del file:

```bash
# 1. Registra schermo + audio Android via USB con data/ora nel nome file
echo "alias recandroid='scrcpy -d --render-driver=software --record=rec_\$(date +%Y%m%d_%H%M%S).mp4'" >> ~/.bashrc

# 2. Registra Android a schermo spento (-S)
echo "alias recbuio='scrcpy -d -S --render-driver=software --record=rec_\$(date +%Y%m%d_%H%M%S).mp4'" >> ~/.bashrc

# Ricarica la configurazione
source ~/.bashrc
```

D'ora in poi ti basterà aprire il terminale, digitare **`recandroid`** (o **`recbuio`**) e premere **`Ctrl + C`** quando hai finito per trovare il video pronto nella tua cartella Home.
