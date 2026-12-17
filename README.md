```text
● milkoutsideabagofmilk.service — Sysadmin & Low-Level Developer
     Loaded: loaded (/etc/nixos/configuration.nix; enabled)
     Active: active (learning) since 2024

     Main PID: 1337 (sway / kitty / nvim)
        Tasks: C11, POSIX, Linux, NixOS, Proxmox VE, ESP32
       Memory: 0B bloat (pure minimalism)
          CPU: ThinkPad X270 (i5-7200U)
```

---

### `systemctl status milkoutsideabagofmilk`

Привет! Я системный и сетевой администратор, изучаю низкоуровневое программирование и Linux internals.

Люблю минимализм, UNIX-философию, терминал и понимание того, как всё работает под капотом.

Сейчас мой основной фокус — C, Linux и системное программирование.

---

### `ExecStart=~/projects`

**Current projects**

- `sysmon` — минималистичный консольный системный монитор на C11. Получает системные метрики напрямую из `/proc`.
- `mnotes` — минималистичный CLI-менеджер заметок на C без сторонних зависимостей.

**Environment**

- OS: NixOS
- WM: Sway
- Terminal: Kitty
- Shell: Fish
- Editor: Neovim
- Infrastructure: Proxmox VE
- Hardware: ThinkPad X270, ESP32

---

### `After=network-online.target` — Roadmap

```text
[  OK  ] Освоить базовый C11 и написать первые CLI-утилиты
[  OK  ] Построить собственное окружение на NixOS
[  WIP ] Углубиться в указатели, память и системное программирование
[  WIP ] Изучить POSIX API и Linux system calls
[  WIP ] Разобраться с Linux internals
[  TODO ] Написать собственные UNIX-утилиты
[  TODO ] Освоить кросс-компиляцию и Embedded Linux
[  TODO ] Разобраться с загрузкой Linux: U-Boot → Kernel → Init
[  TODO ] Собрать собственный Linux-дистрибутив
[  TODO ] Написать учебное микроядро на C и Assembly
```

---

### `systemctl cat milkoutsideabagofmilk.service`

```ini
[Service]
Type=simple
Environment="OS=NixOS"
Environment="WM=sway"
Environment="TERM=kitty"
Environment="SHELL=fish"
Environment="EDITOR=nvim"
Environment="LANG=C.UTF-8"

Restart=always

[Install]
WantedBy=multi-user.target
```

---

```text
[ OK ] System initialized.
[ OK ] Learning never stops.
[ OK ] Keep it minimal.
```

`/* built with curiosity, caffeine and C */`
