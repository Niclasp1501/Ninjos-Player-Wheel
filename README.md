# Ninjo's Player Wheel

![Foundry Version](https://img.shields.io/badge/Foundry-v13--v14-informational)
![License](https://img.shields.io/badge/License-MIT-green)

A wheel of fortune for Foundry VTT that everyone watches at the same time, and that makes sure
everybody gets a turn before anyone gets a second one.

*(Scroll down for the German version / Weiter unten auf Deutsch)*

---

## 🇬🇧 English

"Who goes first?" "Who hasn't had a turn yet?" "Who opens the door that's ticking so strangely?"
Instead of arguing about it, you just spin the wheel. Ninjo's Player Wheel shows everyone in the
game the same wheel of fortune, lets it spin for eight seconds and slowly roll to a stop, and at
the end a name sits in the middle, with a shower of confetti.

It works for anything that should be shared out fairly: who takes the spotlight in the next scene,
who gets first pick of the loot, or who has to pull the lever nobody is quite sure about.

![The wheel spinning for everyone at the table](docs/images/spin.png)

### Fair, even across several nights

Whoever gets picked counts as done and stays off the wheel until everyone else has had their turn
too. Then the round starts over by itself. The list is saved in your world, so at the next game
night you carry on exactly where you left off.

If someone can't make it, you simply switch them off instead of deleting them. They won't appear
on the wheel, but they stay on the list until they are back. When only one name is left, the wheel
skips the long spin and shows the result straight away.

### Everyone watches

The wheel doesn't just appear on your screen. It shows up at the same time for everyone connected
to the world, and everyone sees the same spin. The result is also posted to the chat, so it can be
looked up later. A few seconds after the reveal, the wheel closes by itself for everyone.

![The reveal: the chosen name in the middle, with confetti](docs/images/winner.png)

### Getting started

Open the wheel with `Shift + W` or with the wheel icon in the token controls. Both are only
available to you as the GM. Use **New** to add names, each one gets a colour on the wheel,
and a click on **Spin the wheel!** starts the spin. **Reset** marks everyone as available again.

**Characters** fills the list for you: every player who has a character assigned in their user
configuration is added under the character's name. Click it again after a character was renamed
or a new player joined; nobody is added twice. The sliders button in the red banner opens the
wheel's settings.

If you like, your control window closes by itself on every spin. You set that in the module
settings under **Auto-Close Control Window**.

![The control window: who has had a turn, who is switched off, and the button that spins the wheel](docs/images/control.png)

![The player settings: name, colour, active and done for every player](docs/images/config.png)

### Your own text

Above the chosen name the wheel says *Chosen:* (or *Auswahl:* in German). In the module settings,
**Text above the winner** replaces it with anything you like, and everyone at the table sees your
text. Leave it empty to go back to the default in each player's language.

For a single spin, a macro can set the text as well:

```js
game.modules.get("ninjos-player-wheel").api.spinWheel({ label: "Who keeps watch?" });
```

This is a real spin for everyone, the same as the button: the chosen player is marked done and
the result goes to the chat. Only the GM can run it.

### Installation

The Player Wheel is in the official Foundry package catalogue. In Foundry, open the **Add-on
Modules** tab, click **Install Module** and search for *Ninjo's Player Wheel*. Then enable it in
your world's module settings.

You can also use this manifest URL:
`https://github.com/Niclasp1501/Ninjos-Player-Wheel/releases/latest/download/module.json`

You need Foundry VTT v13 or v14. The wheel isn't tied to any game system and works with whatever
you play in Foundry. It speaks English and German.

### Other languages

Until version 14.2611.1 the wheel also came in French, Spanish, Brazilian Portuguese, Italian,
Polish, Russian, Czech and Dutch. These translations were made with the help of AI. Under
[Foundry's AI policy](https://foundryvtt.com/article/ai-policy) (section 4.1), a translation has to be reviewed by
someone who speaks the language fluently before it is shipped. I can only do that for English and
German, so the other eight languages now live on the branch
[`translations-unreviewed`](https://github.com/Niclasp1501/Ninjos-Player-Wheel/tree/translations-unreviewed).

If one of them is your language and you would like to help, check its file on that branch and get
in touch through an [issue](https://github.com/Niclasp1501/Ninjos-Player-Wheel/issues) or a pull request, or on
Discord with n1nj0. After that, your language comes back.

---

## 🇩🇪 Deutsch

„Wer fängt an?" „Wer war noch nicht dran?" „Wer öffnet die Tür, hinter der es so merkwürdig
tickt?" Statt darüber zu diskutieren, drehst du einfach am Rad. Ninjo's Player Wheel zeigt allen
in der Runde dasselbe Glücksrad, lässt es acht Sekunden lang kreisen und langsam ausrollen, und am
Ende steht ein Name in der Mitte, begleitet von einem Konfettiregen.

Das eignet sich für alles, was fair verteilt werden soll: wer in der nächsten Szene im Mittelpunkt
steht, wer sich zuerst etwas aus der Beute nehmen darf, oder wer den Hebel ziehen muss, bei dem
niemand so recht weiß, was er bewirkt.

![Das Rad dreht sich bei allen am Tisch zugleich](docs/images/spin.png)

### Fair, auch über mehrere Abende

Wer ausgewählt wurde, gilt als erledigt und landet so lange nicht wieder auf dem Rad, bis alle
anderen auch einmal dran waren. Danach beginnt die Runde von selbst von vorn. Die Liste bleibt in
deiner Welt gespeichert, deshalb geht es beim nächsten Spielabend genau dort weiter, wo ihr
aufgehört habt.

Fehlt jemand, schaltest du ihn einfach ab, statt ihn zu löschen. Er taucht dann nicht auf dem Rad
auf, bleibt aber in der Liste, bis er wieder dabei ist. Ist nur noch ein Name übrig, spart sich das
Rad die lange Drehung und zeigt das Ergebnis sofort.

### Alle sehen mit

Das Rad erscheint nicht nur auf deinem Bildschirm, sondern gleichzeitig bei jedem, der mit der
Welt verbunden ist, und alle sehen dieselbe Drehung. Das Ergebnis landet zusätzlich im Chat, damit
es auch später noch nachzulesen ist. Ein paar Sekunden nach der Auflösung schließt sich das Rad bei
allen von selbst.

![Die Auflösung: der gezogene Name in der Mitte, mit Konfetti](docs/images/winner.png)

### So legst du los

Öffne das Rad mit `Shift + W` oder über das Radsymbol in der Token-Leiste. Beides steht nur dir als
Spielleiter zur Verfügung. Mit **Neu** fügst du Namen hinzu, jeder bekommt eine Farbe auf
dem Rad, und ein Klick auf **Am Rad drehen!** startet die Drehung. Mit **Reset** setzt du fest, dass
wieder alle dran sein dürfen.

**Figuren** füllt die Liste für dich: Jeder Spieler, dem in der Benutzerkonfiguration eine Figur
zugewiesen ist, landet unter dem Namen seiner Figur auf dem Rad. Klick ruhig noch einmal, wenn eine
Figur umbenannt wurde oder jemand Neues dabei ist; doppelt kommt niemand hinein. Der Regler-Knopf
im roten Kopf öffnet die Einstellungen des Rads.

Wenn du möchtest, schließt sich dein Steuerfenster bei jedem Dreh von selbst. Das stellst du in den
Moduleinstellungen unter **Steuerung automatisch schließen** ein.

![Das Steuerfenster: wer schon dran war, wer abgeschaltet ist, und der Knopf, der das Rad dreht](docs/images/control.png)

![Die Spielereinstellungen: Name, Farbe, aktiv und erledigt für jeden Spieler](docs/images/config.png)

### Eigener Text

Über dem gezogenen Namen steht *Auswahl:* (auf Englisch *Chosen:*). In den Moduleinstellungen
ersetzt **Text über dem Gewinner** das durch einen Text deiner Wahl, und alle am Tisch sehen
deinen Text. Bleibt das Feld leer, sieht jeder den Standard in seiner eigenen Sprache.

Für einen einzelnen Dreh kann auch ein Makro den Text setzen:

```js
game.modules.get("ninjos-player-wheel").api.spinWheel({ label: "Wer hält Wache?" });
```

Das ist ein echter Dreh für alle, genau wie über den Knopf: Der Gezogene gilt als erledigt, und das
Ergebnis landet im Chat. Nur die Spielleitung kann das Makro ausführen.

### Installation

Das Player Wheel steht im offiziellen Foundry-Paketkatalog. Öffne in Foundry den Reiter
**Add-on-Module**, klicke auf **Modul installieren** und suche nach *Ninjo's Player Wheel*. Danach
aktivierst du es in den Moduleinstellungen deiner Welt.

Du kannst auch diese Manifest-Adresse verwenden:
`https://github.com/Niclasp1501/Ninjos-Player-Wheel/releases/latest/download/module.json`

Du brauchst Foundry VTT v13 oder v14. Das Rad hängt an keinem Spielsystem und läuft mit jedem,
das du in Foundry spielst. Es spricht Deutsch und Englisch.

### Weitere Sprachen

Bis zur Version 14.2611.1 gab es das Rad auch auf Französisch, Spanisch, brasilianischem
Portugiesisch, Italienisch, Polnisch, Russisch, Tschechisch und Niederländisch. Diese Übersetzungen
sind mit Hilfe von KI entstanden. Nach [Foundrys KI-Richtlinie](https://foundryvtt.com/article/ai-policy)
(Abschnitt 4.1) muss eine Übersetzung vor der Auslieferung von jemandem geprüft sein, der die
Sprache fließend spricht. Das kann ich nur für Deutsch und Englisch, deshalb liegen die anderen
acht Sprachen jetzt auf dem Zweig
[`translations-unreviewed`](https://github.com/Niclasp1501/Ninjos-Player-Wheel/tree/translations-unreviewed).

Wenn eine davon deine Sprache ist und du helfen möchtest, prüf ihre Datei auf diesem Zweig und
melde dich per [Issue](https://github.com/Niclasp1501/Ninjos-Player-Wheel/issues) oder Pull Request, oder auf
Discord bei n1nj0. Danach kommt deine Sprache zurück.

---

## Support / Unterstützen

The core modules are free and stay free. On [Patreon](https://www.patreon.com/ninjosforge) you support my work and get the premium modules with great extras on top. What you get there is on the [premium page of Ninjo's Forge](https://ninjos-forge.web.app/en/premium).

Die Grundmodule sind kostenlos und bleiben es. Auf [Patreon](https://www.patreon.com/ninjosforge) unterstützt du meine Arbeit und bekommst die Premium-Module mit tollen Erweiterungen dazu. Was es dort gibt, steht auf der [Premium-Seite der Forge](https://ninjos-forge.web.app/premium).

Thank you to the [Legends](https://ninjos-forge.web.app/en/legends) who support these modules on Patreon at the highest tier: **AaronShep**.

Danke an die [Legends](https://ninjos-forge.web.app/legends), die diese Module auf Patreon in der höchsten Stufe unterstützen: **AaronShep**.

---

## Technical notes

### Beta channel

Besides the stable manifest there is a beta manifest that follows the `beta` branch:
`https://github.com/Niclasp1501/Ninjos-Player-Wheel/releases/download/beta-latest/module-beta.json`

The beta workflow runs on pushes to `beta` or by manual dispatch. It checks the version prefix
(`14.x.x`), the manifest structure, every JSON file in the module and the syntax of
`scripts/*.js`, and then publishes a prerelease under `beta-latest` with notes taken from the
latest changelog section.

### Troubleshooting

If the wheel icon does not appear, make sure you are logged in as a GM and open the token controls
once, since some interface modules add their buttons late. If it still does not show, disable
other toolbar modules and try again. If `Shift + W` does nothing, look for a conflicting shortcut
in Foundry's keybinding settings. If players do not see the spin, every client has to have the
module enabled and loaded, because the spin is sent to them over the module socket. A beta install
that does not update is fixed by installing again from the beta manifest and reloading the browser.

---

## License / Lizenz

The Player Wheel is released under the [MIT License](LICENSE). The Ninjo logo (`assets/ninjo.png`)
is not covered by it.

Das Player Wheel steht unter der [MIT-Lizenz](LICENSE). Das Ninjo-Logo (`assets/ninjo.png`) fällt
nicht darunter.
