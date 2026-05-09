# LAB5 - Konkurentno mrežno programiranje (selectors)

## Pokretanje programa

### Echo server
Pokreni server:
```bash
python3 echo_server.py
```

### Echo klijent
U drugom terminalu pokreni klijenta:
```bash
python3 echo_client.py
```

### Chat server
Pokreni server:
```bash
python3 chat_server.py
```

### Chat klijent
U novom terminalu pokreni klijenta:
```bash
python3 chat_client.py
```
Nakon pokretanja klijenta unosi se korisničko ime i zatim poruke.

---

## Primjeri izlaza

### Echo server
```
[SERVER] Listening on localhost:65432
[RECV from ('127.0.0.1', 12345)] Hello
```

### Echo klijent
```
Unesite poruku: Hello
Odgovor servera: Hello
```

### Chat server
```
[CHAT SERVER] Listening on localhost:65433
[LOGIN] kor1 from ('127.0.0.1', 12345)
kor1: Pozdrav
kor2: Bok
```

### Chat klijent
```
Unesite korisničko ime: kor1
> Pozdrav
kor2: Bok
```