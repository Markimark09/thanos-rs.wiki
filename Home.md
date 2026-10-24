<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Thanos-RS</h1>
<p><strong>Verkleinert Minecraft-Welten, indem Chunks entfernt werden, in denen kaum jemand war.</strong>
Schnell, in Rust geschrieben, mit futuristischer GUI (Drag and Drop, Fortschrittsbalken) und optionaler ZIP-Ausgabe.</p>
<blockquote>
<p>Die Original-Welt bleibt unverändert. Thanos-RS schreibt immer in einen neuen Ausgabe-Ordner.</p>
</blockquote>
<hr>
<h2>Features</h2>
<ul>
<li>GUI mit Ordnerauswahl und Drag and Drop</li>
<li>Fortschrittsbalken für Verkleinerung und ZIP-Erstellung</li>
<li>Unterstützt Overworld, Nether und End</li>
<li>Unterstützt Paper 26.1.x (Dimensions-Ordner <code>dimensions/minecraft/...</code>)</li>
<li>Unterstützt LZ4-komprimierte Regionsdateien</li>
<li>Mehrere Threads für hohe Geschwindigkeit</li>
<li>Einstellbarer Schwellenwert (<code>InhabitedTime</code>)</li>
<li>Optionale ZIP-Datei zum direkten Teilen</li>
<li>Eine einzelne <code>.exe</code>, keine Installation von Zusatzprogrammen nötig</li>
</ul>
<hr>
<h2>Download</h2>
<p>Fertige Version unter <strong>Releases</strong> im Repository herunterladen und <code>thanos-rs.exe</code> starten.</p>
<hr>
<h2>Benutzung (GUI)</h2>
<ol>
<li><code>thanos-rs.exe</code> starten.</li>
<li><strong>Welt-Ordner</strong> auswählen oder per Drag and Drop in das Fenster ziehen.
Der Ordner muss eine <code>level.dat</code> enthalten.</li>
<li><strong>Ausgabe-Ordner</strong> wählen. Er darf noch nicht existieren.</li>
<li>Schwellenwert und Threads einstellen (Standardwerte passen meistens).</li>
<li>Optional <strong>ZIP erstellen</strong> aktivieren.</li>
<li><strong>Start</strong> klicken und den Fortschrittsbalken abwarten.</li>
</ol>
<hr>
<h2>Benutzung (Kommandozeile)</h2>
<pre><code class="language-bash">thanos-rs --input "C:\Pfad\zur\welt" --output "C:\Pfad\neue_welt" --threshold 600 --threads 8
</code></pre>

Option | Beschreibung
-- | --
--input | Quell-Weltordner (mit level.dat)
--output | Neuer Ausgabe-Ordner (darf nicht existieren)
--threshold | Mindest-InhabitedTime in Ticks, darunter wird der Chunk entfernt
--threads | Anzahl der Worker-Threads


<hr>
<h2>Wie funktioniert es?</h2>
<p>Jeder Chunk speichert in <code>InhabitedTime</code>, wie lange Spieler dort waren. Chunks unter dem Schwellenwert werden nicht in die neue Welt übernommen und vom Spiel bei Bedarf neu generiert. Bauwerke und besuchte Gebiete bleiben erhalten.</p>
<p>Zeitangaben: 20 Ticks = 1 Sekunde, also 1200 Ticks = 1 Minute.</p>
<hr>
<h2>Welt nutzen</h2>
<h3>Auf einem Paper-Server</h3>
<p>Ordner einfach als Weltordner verwenden.</p>
<h3>Im Vanilla-Singleplayer (Version 26.1.2)</h3>
<p>Paper-Welten brauchen eine Anpassung, sonst erscheint der Fehler <code>Unable to read or access the world gen settings file</code>:</p>
<ol>
<li>In Minecraft 26.1.2 eine neue Welt mit <strong>demselben Seed</strong> erstellen und beenden.</li>
<li>Aus dieser Welt <code>data/minecraft/world_gen_settings.dat</code> kopieren.</li>
<li>In die verkleinerte Welt nach <code>data/minecraft/</code> einfügen.</li>
<li>Die Welt in <code>.minecraft/saves</code> legen und starten.</li>
</ol>
<p>Die Warnung <code>Missing data pack paper</code> kann ignoriert werden.</p>
<hr>
<h2>Welt weitergeben</h2>
<ol>
<li>Kopie der Welt anlegen.</li>
<li><code>session.lock</code> und <code>level.dat_old</code> löschen, bei Bedarf auch <code>playerdata</code>, <code>stats</code>, <code>advancements</code>.</li>
<li>Den Weltordner als ZIP packen, sodass <code>level.dat</code> direkt im Ordner in der ZIP liegt.</li>
<li>ZIP über Google Drive, MEGA oder OneDrive teilen.</li>
<li>Empfänger entpacken die ZIP nach <code>.minecraft/saves</code> und starten mit <strong>Minecraft 26.1.2</strong>.</li>
</ol>
<hr>
<h2>Selbst bauen</h2>
<p>Voraussetzung: aktuelles Rust (<code>rustup update</code>).</p>
<pre><code class="language-bash">git clone https://github.com/DEIN-NAME/thanos-rs.git
cd thanos-rs
cargo build --release
</code></pre>
<p>Die fertige Datei liegt unter <code>target/release/thanos-rs.exe</code>.</p>
<p>Tests ausführen:</p>
<pre><code class="language-bash">cargo test
</code></pre>
<hr>
<h2>Hinweise</h2>
<ul>
<li>Vor dem Verkleinern immer ein Backup anlegen.</li>
<li>Server vorher stoppen, damit keine Dateien gesperrt oder halb geschrieben sind.</li>
<li>Je höher der Schwellenwert, desto kleiner wird die Welt.</li>
<li>Die ZIP-Größe hängt vom Inhalt ab. Regionsdateien lassen sich kaum weiter komprimieren.</li>
</ul>
<hr>
<h2>Lizenz</h2>
<p>MIT, siehe <code>LICENSE</code>.</p>
</body></html><!--EndFragment-->
</body>
</html>
