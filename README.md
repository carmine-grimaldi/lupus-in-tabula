# 🌙 Lupus in Tabula

**Sui vostri telefoni, senza narratore.** In un palazzo del vicolo si nascondono dei lupi: di notte colpiscono, di giorno si discute e si vota chi cacciare. Uno crea la stanza, gli altri inquadrano il QR e si gioca.

### ▶️ [Gioca ora](https://carmine-grimaldi.github.io/lupus-in-tabula/)

![I volti dei giocatori, i fantasmi e le quattro carte dei ruoli](personaggi.png)

- **Da 5 a 16 giocatori**, meglio da 6 in su
- **Niente da installare**: basta il browser del telefono
- **In italiano o in inglese**: ognuno sceglie la lingua sul proprio telefono, anche nella stessa partita
- **Giocano tutti**: a fare il narratore ci pensano i telefoni

## Come si inizia

1. Collegatevi alla stessa rete, Wi-Fi o hotspot, con internet attivo.
2. Una persona apre il gioco e tocca **Crea la stanza**.
3. Gli altri inquadrano il QR, oppure aprono la pagina e scrivono il codice di 4 lettere.
4. Ognuno sceglie il proprio volto. Quando ci siete tutti, l'host tocca **Fai scendere la notte**.

Avete un telefono solo, o la rete non collabora? Scegliete **Un solo telefono che gira**: stesse regole, e il telefono passa di mano.

## Come si gioca

| Fase | Cosa succede |
| --- | --- |
| 🌙 **Notte** | I lupi scelgono la vittima, gli altri usano il loro potere. Tutti toccano qualcosa, così nessuno si tradisce. |
| 🌅 **Alba** | Si scopre chi è stato preso e che ruolo aveva. |
| ☀️ **Giorno** | Si discute a voce, con il timer. |
| 🗳️ **Voto** | Si vota in segreto e i voti si rivelano insieme. In caso di parità non esce nessuno. |

**Il vicolo vince** se caccia tutti i lupi. **I lupi vincono** quando sono almeno quanti gli altri.

### I ruoli

| Ruolo | Potere |
| --- | --- |
| 🐺 **Lupo** | Ogni notte sceglie con gli altri lupi chi sbranare. |
| 🔮 **Veggente** | Ogni notte scopre se una persona è un lupo. |
| 🏮 **Guardia** | Ogni notte protegge una persona, anche sé stessa, ma mai la stessa per due notti di fila. |
| ☕ **Abitante** | Nessun potere: solo occhio, intuito e parlantina. |

In ogni partita ci sono un veggente e una guardia. I lupi dipendono da quanti siete:

| Giocatori | Lupi |
| --- | --- |
| 5-7 | 1 |
| 8-11 | 2 |
| 12-16 | 3 |

### 👻 I fantasmi

Chi viene eliminato non parla più, ma non smette di giocare: dalla notte dopo sceglie un indizio da sussurrare ai vivi. Gli indizi sono sempre veri, per esempio «Un lupo si affaccia nella colonna centrale del palazzo».

## Se qualcosa va storto

- **Lo schermo dell'host si è spento:** riaccendetelo, gli altri si ricollegano da soli.
- **L'host ha chiuso la pagina:** la riapra con lo stesso browser e tocchi **Riprendi la partita**.
- **Un giocatore è sparito:** da **Qualcuno è bloccato?** l'host può proseguire o farlo uscire.
- **Non riuscite a collegarvi:** alcuni Wi-Fi pubblici impediscono ai telefoni di vedersi. Provate con un hotspot.

## Come funziona

Tutto il gioco sta in un solo file, `index.html`, senza server da gestire. Il telefono dell'host tiene la partita e manda a ogni giocatore solo ciò che può sapere.

I telefoni comunicano tra loro con WebRTC. Il servizio pubblico di [PeerJS](https://peerjs.com) serve a farli incontrare, per questo occorre internet. La partita viene salvata nel browser dell'host.

**Realizzato con** [PeerJS](https://github.com/peers/peerjs), [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) e i caratteri [Young Serif](https://fonts.google.com/specimen/Young+Serif) e [Figtree](https://fonts.google.com/specimen/Figtree).
