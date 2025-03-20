Tato stránka obsahuje návody na spuštění různých aplikací. Než začnete přečtěte si info na [domovské stránce](https://github.com/gyarab/2022svs/wiki).

## Django

Návod na spuštění django aplikace na SVS.

### Registrace domény

Pro registraci domény referujte na [avava-web příkaz](https://github.com/gyarab/2022svs/wiki/Dokumentace-p%C5%99%C3%ADkaz%C5%AF#avava-web).

Port na kterém vaše aplikace bude běžet je důležitý pro další kroky, proto si ho pro referenci zapište. Lze ho také znovu najít pomocí příkazu [avav-web list](https://github.com/gyarab/2022svs/wiki/Dokumentace-p%C5%99%C3%ADkaz%C5%AF#list).

Pro ověření ještě můžete zkusit adresu otevřít v prohlížeči, ukáže se vám výchozí stránka.

### Odstranění výchozí stránky

Vaše aplikace momentálně hostuje statické HTML stránky v adresáři `/var/caddy.root.d/<domena>`. Pokud nechcete hostovat statické stránky, je potřeba odstranit výchozí stránku.

```bash
$ rm /var/caddy.root.d/<domena>/index.html
```

### Importování python kódu

Kód můžete importovat pomocí gitu nebo nahráním souborů přes SCP - toto jsou nástroje pro pokročilé. Pro začátečníky doporučuji použít SFTP klienta, například [FileZilla](https://filezilla-project.org/). Přístupové údaje pro SFTP jsou stejné jako pro SSH.

Kdekoliv v domovském adresáři (např. `/home/<uzivatel>`) vytvořte adresář pro váš projekt a do něj nahrajte kód drag-and-drop metodou ze svého počítače.

Pro správu pip balíčků využijte [Python virtual environment (venv)](https://docs.python.org/3/library/venv.html)

### Testovací spuštění python serveru

Po instalaci můžete otestovat spuštění serveru. V případě Djanga spustíte webserver pomocí

```bash
$ python manage.py runserver 0.0.0.0:<port>
```

Kde `<port>` je port, který vám byl přidělen při registraci domény.

Poté můžete otevřete adresu v prohlížeči a měli byste vidět výstup vaší aplikace.

Pokud vše funguje, zastavte server stistknutím `Ctrl+C`.


### Vytvoření systemd user service

Systemd se stará o spouštění a správu procesů na serveru. User service je proces, který běží pod vaším uživatelem a je spuštěn automaticky při startu serveru.

Konfigurace vašeho service žije v  `~/.config/systemd/user/<domena>.service`. Tento adresář bude potřeba vytvořit.

```bash
$ mkdir -p ~/.config/systemd/user
```

### .env soubor
Do .env souboru lze úkládat klíče a hesla potřebné pro vaší aplikaci.

Vytvořte jej v  `~/.config/systemd/user/<nazev-pojektu>.service.env` a cestu k souboru si uložte.

pomocí příkazu `nano <soubor>` je možné ho přímo upravit.

### Systemd
Podle následující šablony si vytvořte vlastní konfiguraci.

```ini

[Unit]
Description=<nazev-aplikace>

[Service]
Type=simple
ExecStart=</cesta-k-projektu>.venv/bin/gunicorn \
        --workers 3 \
        --bind :<port-webserveru> \
        --access-logfile <cesta-k-projektu>/logs/access.log \
        --error-logfile <cesta-k-projektu>/logs/error.log \
        --capture-output \
        cms.wsgi:application
WorkingDirectory=<cesta-k-projektu>
EnvironmentFile=<cesta-k-dotenv-souboru>
Restart=always

[Install]
WantedBy=default.target
```

Upravte všechny proměnné v závorkách a soubor uložte.


### Spuštění service
Pro spuštění služeb na pozadí je třeba (pouze jednou) spustit příkaz který to povoluje, jinak se proces vypne po odhlášení.
```bash
loginctl enable-linger
```

Po změně konfigurace je potřeba restartovat daemon systemd, aktivovat a spustit service.

```bash
$ systemctl --user daemon-reload
$ systemctl --user enable <domena>
$ systemctl --user start <domena>
```

V této chvíli by měl být váš server dostupný na vaší doméně.

### Logy

Logy vašeho serveru můžete číst v souborech

`<cesta-k-projektu>/logs/access||error.log`