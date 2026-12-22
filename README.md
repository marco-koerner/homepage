# homepage

Seite unter marcokoerner.com, ausgeliefert über GitHub Pages (Jekyll, ohne eigenen Build).

- `index.html`: die Startseite, mit den drei neuesten Texten.
- `_posts/JJJJ-MM-TT-kurztitel.md`: je Text eine Datei mit `title`, `teaser` (steht auf der Karte, im Feed und in der Linkvorschau) und den Links zu den Posts: `linkedin`, `bluesky`, `mastodon`. Was fehlt, wird nicht angezeigt. Auf Bluesky und Mastodon zählt ein Post zum selben Anlass, auch mit eigenem Wortlaut.
- `feed.xml`: der RSS-Feed zu den Texten. Eine Übersichtsseite gibt es bewusst nicht; vollständig sind nur die Profile.
- `stil.css`, `_layouts/`, `_includes/`: Gestaltung, für alle Seiten gemeinsam.

Neuer Text: Datei in `_posts/` anlegen, Pull Request, Merge. Startseite und Feed ergänzen sich dabei selbst. Es gilt der auf LinkedIn erschienene Wortlaut (in Buffer nachsehen), nicht der Entwurf im Repo `redaktion`.
