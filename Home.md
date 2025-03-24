## Studentský vývojový server
Server je k dispozici pouze žákům Gymnázia Arabská. Studenti mohou tento server využívat ke zveřejnění svých různorodých studentských projektů a ročníkových prací. 

## Kontakt na administrátory

Kristián Kunc, 3.E
 - `kristian.kunc<at>student.gyarab.cz`
 - https://github.com/kristiankunc

Oliver Hurt, 4.E
 - `oliver.hurt<at>student.gyarab.cz`


## Co je tu nainstalované?

 - `Java 11`
 - `Node.js 12` - globálně, pokud potřebujete jinou verzi použijte [nvm](https://github.com/nvm-sh/nvm) k tomu je také globálně nainstalované npm
 - `Python 3.10`, `pip3` můžete také využívat
 - `PostgreSQL 14` každý má jeden účet a databázi, vše je zaznamenané ve standradním souboru `~/.pgpass`. V `~/.profile` je také přednastavené PGUSER, takže je možné se na DB jednoduše připojit pomocí psql. další účty lze vytvořit pomocí sudo `avava-psql`.
 - `MySQL 8` Účet si můžete vytvořit pomocí `sudo avava-mysql`
 - `Docker (Podman)`

*Pokud vaše aplikaci vyžaduje něco, co není nainstalované, doporučil bych zvážit užití Dockeru. Pokud ani to nejde, napište administrátorovi.*

## Co je tu možné hostovat?

Z intrnetu lze mít přístupné jen webové stránky. Toto není moje volba, ale ze strany GyArab. K hostování něčeho jiného, než webovky je potřeba se dohodnout s profesorem Kahounem, aby otevřel požadovaný port. Asi mu nemusíte psát sami, můžu to zařídit kdyžtak za vás :) (sám to také musím povolit ve firewall)

Není ale však všeho konec! Přes SSH si můžete služby na svůj počítač protunelovat, nebo popřípadě z počítače tunelovat na server - https://www.ssh.com/academy/ssh/tunneling-example.

## Webové stránky

Na portu 443 (HTTPS) a 80 (HTTP) běží [caddy server](https://caddyserver.com/). Konfigurační soubor lze pouze upravovat jako `root`. Normální uživatelé mohou využít příkaz `sudo avava-web`, aby si zaregistrovali doménu. Doménu buď musíte vlastnit, nebo můžete využít jakoukoliv ve tvaru `*.svs.gyarab.cz`.

Caddy si automaticky obstará TLS certifikát, takže bude web fungovat i přes HTTPS. Výchozí nastavení je zkusit nalézt soubor v `/var/caddy.root.d/<domena>/`, a pokud soubor nebyl nalezen, tak zkusit reverse proxy na zvolený port.

## Arabské CTF

Chcete si vyzkoušet svou Linuxovou zručnost? Zkuste naší CTF hru!
```bash
$ ssh ctf@svs.gyarab.cz
```
