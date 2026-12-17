```text
● milkoutsideabagofmilk.service - Sysadmin & Low-Level Developer
     Loaded: loaded (/etc/nixos/configuration.nix; enabled; preset: enabled)
     Active: active (coding) since 2024
       Docs: http://2.27.14
             https://habr.com
   Main PID: 1337 (swayfx / kitty / lazyvim)
      Tasks: C11, POSIX, NixOS, Proxmox VE, ESP32
     Memory: 0B bloat (pure minimalism)
        CPU: ThinkPad X270 (i5-7200U) / Home Server

Dec 17 19:25:00 nixos systemd: Started Sysadmin & Low-Level Developer.
Dec 17 19:25:01 nixos c11: Loaded modules: sysmon, mnotes
```

---

### `ExecStart=/usr/bin/ls -la ~/pinned`

* **[`sysmon`](https://github.com/milkoutsideabagofmilk/sysmon)** — минималистичный консольный системный монитор на чистом **C11**, читающий метрики напрямую из `/proc`.
* **[`mnotes`](https://github.com/milkoutsideabagofmilk/mnotes)** — быстрый CLI-менеджер заметок на **C** без сторонних зависимостей.

---

### `After=network-online.target` — Дорожная карта

```text
[  OK  ] Написать базовые системные утилиты на чистом C11 без зависимостей (sysmon, mnotes)
[  OK  ] Построить воспроизводимую среду NixOS + Wayland под свои привычки
[ FAIL ] Заменить тяжёлый GUI-софт на самописный минималистичный браузер (C + WebKit2GTK)
[ FAIL ] Пройти путь от пайки и прошивки ESP32 до полностью автономной домашней инфраструктуры
[ FAIL ] Собрать монолитное ядро Linux и дистрибутив (SysVinit) с нуля и упаковать в ISO
[ FAIL ] Написать собственное учебное микроядро (C + Assembly) и запустить его в QEMU
```

---

### `systemctl cat milkoutsideabagofmilk.service`

```ini
[Service]
Type=simple
Environment="WM=swayfx"
Environment="TERM=kitty"
Environment="EDITOR=nvim"
Environment="LANG=C11"
Restart=always

[Install]
WantedBy=multi-user.target
```
