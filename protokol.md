Jelenleg websocketet haszálunk.  
A szerver (az autó) portja: 81
A cliens küldi a szervernek az utasitásokat a következő formátumban:
| kormány szög | elválasztó | irány            | lezárás |
| ------------ | ---------- | ---------------- | ------- |
| szög (0-180) | ;          | f ↑  b ↓  s stop | \r\n    |

- [x] cliens 
- [ ] szerver (csak a szöget tudja)