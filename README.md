# Reels din cursurile online ale Carinei

Clipurile de aici sunt doar pentru programarea postărilor în Metricool (Instagram, TikTok, YouTube Shorts).
Fiecare lot stă într-un release și se șterge după ce clipurile sunt publicate.

## Voci din ElevenLabs

Workflow-ul „Voci din ElevenLabs” (`.github/workflows/voci.yml`) aduce vocile pentru animații fără descărcări manuale.
Fișierul trece pe aici numai criptat, într-o ramură temporară `voci-…`, care se șterge imediat după preluare.

Cum se folosește:

1. Se pornește manual, cu `url` (linkul fișierului de la ElevenLabs), `nume` (numele fișierului) și `cheie` (cheia publică RSA, PEM codat base64).
2. Workflow-ul pune în ramura `voci-<nume>-<run_id>` fișierele `<nume>.enc` (AES-256-CBC, pbkdf2) și `<nume>.key` (cheia AES, criptată RSA-OAEP).
3. După preluare se șterg ramura și rularea.

Decriptare:

```
openssl pkeyutl -decrypt -inkey cheie_privata.pem -pkeyopt rsa_padding_mode:oaep -in <nume>.key -out k.txt
openssl enc -d -aes-256-cbc -pbkdf2 -in <nume>.enc -out <nume>.mp3 -pass file:k.txt
```
