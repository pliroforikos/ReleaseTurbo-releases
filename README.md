# Release Turbo

**Γρήγορη λήψη αρχείων από τα GitHub Releases, με κατάλογο των δωρεάν εφαρμογών του [plarg.gr](https://plarg.gr).**
Windows 10/11 και Linux · Δωρεάν (CC BY-NC 4.0)

**Δημιουργός:** Λέων Προκόπης, καθηγητής Πληροφορικής ΠΕ86 · [plarg.gr](https://plarg.gr)

📖 **[Αναλυτικός οδηγός χρήσης (docs/USAGE.md)](docs/USAGE.md)**

Αυτό το αποθετήριο περιέχει τις **εκδόσεις** (εκτελέσιμα), τις **οδηγίες εγκατάστασης** και τον **οδηγό χρήσης** του Release Turbo.

![Ο κατάλογος «Εφαρμογές plarg.gr»](screenshots/02-katalogos-plarg.png)

## ⬇ Λήψη

Από τη σελίδα **[Releases](https://github.com/pliroforikos/ReleaseTurbo-releases/releases/latest)** διάλεξε το αρχείο για τον υπολογιστή σου:

| Αρχείο | Για | Εγκατάσταση |
|---|---|---|
| `ReleaseTurbo-<έκδοση>-win-setup.exe` | Windows 10 / 11 | Άνοιξέ το και πάτα **Εγκατάσταση** (**προτείνεται**). Μπαίνει για τον τρέχοντα χρήστη, χωρίς δικαιώματα διαχειριστή, με συντόμευση στο μενού Έναρξη. Απεγκατάσταση από τις Ρυθμίσεις → Εφαρμογές. |
| `ReleaseTurbo-<έκδοση>-win-portable.zip` | Windows 10 / 11 | Χωρίς εγκατάσταση: αποσυμπίεσε και άνοιξε το `ReleaseTurbo.exe` (π.χ. από USB). |
| [`ReleaseTurbo.exe`](https://github.com/pliroforikos/ReleaseTurbo-releases/releases/latest/download/ReleaseTurbo.exe) | Windows 10 / 11 | Το ίδιο φορητό πρόγραμμα, σκέτο. |
| `ReleaseTurbo-<έκδοση>-linux.tar.gz` | Linux (Mono) | `tar xzf ReleaseTurbo-<έκδοση>-linux.tar.gz`, μετά `cd ReleaseTurbo-<έκδοση>-linux` και `./install.sh` |

Στα Windows χρειάζεται το .NET Framework 4.8, που υπάρχει ήδη στα Windows 10 και 11.

Αν εμφανιστεί το μήνυμα **«Τα Windows προστάτευσαν τον υπολογιστή σας»**, πάτα **Περισσότερες πληροφορίες → Εκτέλεση οπωσδήποτε**. Το μήνυμα εμφανίζεται επειδή το πρόγραμμα δεν έχει εμπορική ψηφιακή υπογραφή.

### Linux

Χρειάζεται το Mono. Σε Ubuntu, Linux Mint και Debian:

```sh
sudo apt install mono-runtime libmono-system-windows-forms4.0-cil libmono-system-web-extensions4.0-cil libmono-system-security4.0-cil
tar xzf ReleaseTurbo-<έκδοση>-linux.tar.gz
cd ReleaseTurbo-<έκδοση>-linux
./install.sh
```

Το `install.sh` εγκαθιστά για τον τρέχοντα χρήστη (`~/.local`) ή, με `sudo`, για όλους (`/usr/local`), με εικονίδιο στο μενού εφαρμογών. Απεγκατάσταση με `./uninstall.sh`.

## Τι προσφέρει

- **Παράλληλη λήψη** με 4 έως 32 συνδέσεις ανά αρχείο. Όταν μια σύνδεση τελειώσει, παίρνει το μισό από το κομμάτι που έχει μείνει πιο πίσω, ώστε μια αργή σύνδεση να μην καθυστερεί το τέλος.
- **Εφαρμογές plarg.gr**: οι δωρεάν εφαρμογές για υπολογιστή του plarg.gr (Labaki, EduHTML Studio, myWhiteboard, EduPython3, myGlossa, Python 2.7 ΕΠΑΛ, PhotoAlbum Creator Pro, myView), διαβασμένες ζωντανά από το site, με περιγραφή, άδεια και στιγμιότυπα. Με ένα κλικ τσεκάρεται το πρόγραμμα εγκατάστασης.
- **Ενημερώσεις** (Windows): στο άνοιγμα βρίσκει ποιες από τις εγκατεστημένες εφαρμογές σου (του plarg.gr και των «Άλλων repos») έχουν νέα έκδοση και τις ενημερώνει με ένα κλικ: λήψη, έλεγχος SHA-256, αθόρυβη εγκατάσταση.
- **Άλλα repos**: η δική σου λίστα με εφαρμογές άλλων δημιουργών από το GitHub, με περιγραφή, άδεια, αστέρια και εικόνες από το README.
- **Έλεγχος SHA-256** όταν το GitHub δίνει το αποτύπωμα του αρχείου. Αν δεν ταιριάζει, το αρχείο διαγράφεται.
- **Αυτόματη επανάληψη** σε σφάλματα δικτύου.
- **Ιδιωτικά repositories** με token του GitHub, αποθηκευμένο κρυπτογραφημένο για τον λογαριασμό σου στα Windows.
- Δέχεται κάθε μορφή link: `https://github.com/χρήστης/repo`, `χρήστης/repo`, `git@github.com:χρήστης/repo.git`.
- Ένδειξη ταχύτητας και χρόνου που απομένει, προαιρετικός υποφάκελος για κάθε έκδοση, ιστορικό των τελευταίων repositories.

## Στιγμιότυπα

| | |
|---|---|
| ![Κεντρικό παράθυρο](screenshots/03-ekdoseis-kai-arxeia.png) | ![Λήψη](screenshots/04-lipsi.png) |
| Εκδόσεις και αρχεία, με τσεκαρισμένο το πρόγραμμα εγκατάστασης | Λήψη με 16 παράλληλες συνδέσεις |
| ![Άλλα repos](screenshots/07-alla-repos.png) | ![Άλλο repo φορτωμένο](screenshots/08-allo-repo-fortomeno.png) |
| «Άλλα repos»: εφαρμογές άλλων δημιουργών | Ένα repo από τα «Άλλα repos» στο κεντρικό παράθυρο |
| ![Προσθήκη repo](screenshots/06-prosthiki-repo.png) | ![Ιδιωτικό repo](screenshots/09-token.png) |
| Προσθήκη repo στη λίστα | Token για ιδιωτικά repositories |
| ![Κεντρικό παράθυρο, πρώτη εκκίνηση](screenshots/01-kentriko.png) | ![Εγκατάσταση](screenshots/10-egkatastasi.png) |
| Το κεντρικό παράθυρο στην πρώτη εκκίνηση | Το πρόγραμμα εγκατάστασης |

## Γρήγορη χρήση

1. Άνοιξε το Release Turbo.
2. Πάτα **Εφαρμογές plarg.gr** ή **Άλλα repos** και διάλεξε εφαρμογή, ή γράψε το link οποιουδήποτε repository στο «Link GitHub» και πάτα **Εμφάνιση**.
3. Διάλεξε έκδοση αριστερά και τσέκαρε τα αρχεία δεξιά.
4. Πάτα **Λήψη**.

Αν το κουμπί **Ενημερώσεις** δείχνει αριθμό, π.χ. «Ενημερώσεις (2)», κάποιες από τις εγκατεστημένες εφαρμογές σου έχουν νεότερη έκδοση: πάτα το και μετά **Ενημέρωση**.

Αναλυτικά: [docs/USAGE.md](docs/USAGE.md). Τι άλλαξε σε κάθε έκδοση: [CHANGELOG.md](CHANGELOG.md).

## Άδεια χρήσης

[CC BY-NC 4.0](LICENSE): δωρεάν χρήση και διανομή, με αναφορά στον δημιουργό (Λέων Προκόπης, plarg.gr) και χωρίς εμπορική χρήση.
