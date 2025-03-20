## Úvod

Na server se lze připojit pomocí [SSH](https://en.wikipedia.org/wiki/Secure_Shell).

Je možné použít jakýkoliv SSH klient, např [PUTTY](https://www.putty.org/). Osobně bych hlavně pro zkušenější uživatele doporučil nativní SSH klient dostupný na všech opračních systémech, na Windows je potřeba nejprve zapnou pomocí [návodu](https://learn.microsoft.com/en-us/windows/terminal/tutorials/ssh#access-windows-ssh-client-and-ssh-server). Všechny další instrukce budou použivat tyto konzolové klienty.

## První přihlášení

Pro registraci na server potřebujete školní emailový účet končící na `@gyarab.cz`.

Pro registraci je potřeba se přihlásit pomocí `hello` uživatele příkazem

```bash
$ ssh hello@svs.gyarab.cz
```
Následně budete vyzváni pro přihlášení pomocí google účtu v prohlížeči.
