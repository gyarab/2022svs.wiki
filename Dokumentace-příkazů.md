Na serveru se nachází pár nestandartních příkazů pro správu různých služeb. Návody k nim lze nalézt na této stránce.

## avava-web

Vyžaduje `sudo`: ✅

Skript pro automatickou registraci domény a HTTP(S) serveru.
<domena> může být jakákoliv domena nasměrovaná na tento server.
Na server jsou nasměrované domény, které můžete využít zdarma:
  - *.svs.gyarab.cz

### `register`

 - Popis: Registrace nové domény
 - Syntax: `avava-web register <domena>`
 - Příklad: `sudo avava-web register mujweb.svs.gyarab.cz`

### `unregister`

 - Popis: Smazání existující domény
 - Syntax: `avava-web unregister <domena>`
 - Příklad: `sudo avava-web unregister mujweb.svs.gyarab.cz`

### `list`

 - Popis: Vypsání vašich registrovaných domén a jejich interních portů
 - Syntax: `avava-web list`
 - Příklad: `sudo avava-web list`

## `avava-mysql`

Vyžaduje `sudo`: ✅

Skript pro správu MySQL databází

### `new`

 - Popis: vytvoří novou databázi s popiskem `<popisek>`, popisek je jen pro referenci, protože název databáze bude vygenerován automaticky.
 - Sxntax: `avava-mysql new <popisek>`
 - Příklad: `sudo avava-mysql new test`

### `delete`

 - Popis: Smaže databázi, je nutné použít jméno databáze, ne její referenční popisek. 
 - Syntax: `avava-mysql delete <nazev>`
 - Příklad: `sudo avava-mysql delete db1234`

### `list`

 - Popis: Vypíše všechny vaše databáze.
 - Syntax: `avava-mysql list`
 - Příklad: `sudo avava-mysql list`

## avava-psql

Vyžaduje `sudo`: ✅

Skript pro správu PostreSQL databází

**Tento skript má identický syntax jako `avava-mysql`, referujte tedy k návodu výše**