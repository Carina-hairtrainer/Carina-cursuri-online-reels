# Reels din cursurile online ale Carinei

Clipurile de aici sunt doar pentru programarea postărilor în Metricool (Instagram, TikTok, YouTube Shorts, Facebook).
Fiecare lot stă într-o ramură temporară `lot-…`. Metricool își face propria copie a clipului când e programat,
așa că ramura nu mai e necesară după programare: curățenia de noapte a workflow-ului „Voci din ElevenLabs” o șterge.

## Voci din ElevenLabs

Workflow-ul „Voci din ElevenLabs” (`.github/workflows/voci.yml`) aduce vocile pentru animații fără descărcări manuale.
Fișierul trece pe aici numai criptat, într-o ramură temporară `voci-…`, care se șterge singură după 3 minute.

Cum se folosește:

1. Se pornește manual (API REST, `actions/workflows/voci.yml/dispatches`, `ref=main`), cu `url` (linkul fișierului de la ElevenLabs), `nume` (numele fișierului) și `cheie` (cheia publică RSA, PEM codat base64).
2. Workflow-ul pune în ramura `voci-<nume>-<run_id>` fișierele `<nume>.enc` (AES-256-CBC, pbkdf2) și `<nume>.key` (cheia AES, criptată RSA-OAEP). Ramura trebuie preluată în cele 3 minute.
3. La final, workflow-ul șterge toate ramurile `voci-…`; rularea se șterge apoi prin API.
4. Pornit fără `url`, workflow-ul doar șterge ramurile `voci-…` și `lot-…` rămase. O curățenie la fel rulează și în fiecare noapte.

Decriptare:

```
openssl pkeyutl -decrypt -inkey cheie_privata.pem -pkeyopt rsa_padding_mode:oaep -in <nume>.key -out k.txt
openssl enc -d -aes-256-cbc -pbkdf2 -in <nume>.enc -out <nume>.mp3 -pass file:k.txt
```
