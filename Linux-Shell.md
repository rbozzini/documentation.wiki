`tar -xzf log.tar.gz -O | grep "input_userauth_request" | awk '{print $9}' | sort -u`

- Estrae su standard output
- Ricerca una specifica stringa
- Estrae il nono item
- Ordina in modo univoco
