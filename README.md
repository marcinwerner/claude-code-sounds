# 🔊 Claude Code Sounds

**Konfigurator dźwięków dla zdarzeń [Claude Code](https://www.claude.com/product/claude-code).** Ustaw własne dźwięki - usłysz gdy Claude skończył odpowiedź, czeka na Twój OK, albo gdy coś się wywaliło. Zero instalacji, działa w przeglądarce.

👉 **Live:** https://marcinwerner.github.io/claude-code-sounds/

> 🇬🇧 *Pick custom sounds for Claude Code events (macOS + Windows). Click to preview, map to events, generate the `settings.json` hooks config, paste it to your Claude Code. No install, runs in the browser, nothing leaves your machine.*

---

## Po co to

Claude Code potrafi odpalać komendy przy różnych zdarzeniach (hooks). Możesz np. zagrać dźwięk gdy:

- **Stop** - Claude skończył odpowiedź → "gotowe, wróć do mnie"
- **Notification** - Claude czeka na Twoją zgodę / input
- **PostToolUseFailure** - jakieś narzędzie się wywaliło
- **PermissionRequest**, **PostCompact**, **SessionStart** i inne

Zamiast ślęczeć nad ekranem czekając aż Claude skończy - słyszysz sygnał i wracasz. Ten tool pozwala **posłuchać dźwięków, przypisać je do zdarzeń i wygenerować gotowy config** bez grzebania ręcznie w JSON-ie.

## Jak użyć

1. Wejdź na [live](https://marcinwerner.github.io/claude-code-sounds/) (albo otwórz `index.html` lokalnie)
2. Wybierz swój system: **🍎 macOS** lub **🪟 Windows**
3. Kliknij dźwięki żeby posłuchać, przypisz je do zdarzeń
4. Kliknij **"Generuj config"**
5. Skopiuj polecenie i **wklej swojemu Claude Code** - on doda hooki do `settings.json` (albo wklej blok JSON ręcznie)
6. Otwórz `/hooks` raz lub zrestartuj Claude Code, żeby dźwięki się aktywowały

## macOS vs Windows

| | macOS | Windows |
|---|-------|---------|
| Dźwięki | 14 systemowych (`/System/Library/Sounds/`) | 13 systemowych (`C:\Windows\Media\`) |
| Odtwarzanie hooka | `afplay` | PowerShell `Media.SoundPlayer` |
| Podgląd w przeglądarce | prawdziwe dźwięki wbudowane (base64) | prawdziwy plik + fallback syntezator |
| Plik config | `~/.claude/settings.json` | `C:\Users\<nazwa>\.claude\settings.json` |

## Prywatność

- **Nic nie opuszcza Twojej przeglądarki.** Tool tylko generuje tekst configu do skopiowania - zero serwera, zero analytics, zero wysyłania danych.
- Self-contained: jeden plik HTML na system, działa **offline**.
- Tool nie zapisuje sam niczego - to Ty (lub Twój Claude Code) wklejasz config do `settings.json`. Zawsze rób backup pliku przed zmianą.

## Dla kogo

Dla każdego kto używa Claude Code i chce słyszalnych sygnałów zamiast wpatrywania się w terminal. Działa z Claude Code Desktop i CLI.

## Licencja

[MIT](LICENSE) - rób co chcesz, zachowaj notkę o autorze.

---

made by **[Marcin Werner](https://marcinwerner.com)** · [github.com/marcinwerner/claude-code-sounds](https://github.com/marcinwerner/claude-code-sounds)
