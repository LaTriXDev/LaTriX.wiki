Die Klassenreferenz des LaTriX-Projekts ist auf die GitHubPages-Seite ausgelagert: https://supergecki.github.io/LaTriX/

Hier befinden sich daher Antworten auf einige häufig gestellte Fragen.

# FAQ
- _Mein LaTeX-Dokument kompiliert mit den generierten Codes nicht, zeigt womöglich Fehler wie "Missing `$` inserted" an. Was ist los?_
- - Die von `LaTriXLib` erzeugten LaTeX-Codes leiten von allein **keinen** Mathematikmodus ein. Dieser muss im LaTeX-Dokument explizit über die Dollar-Schreibweise oder etwas Vergleichbares aktiviert werden.
- _Wieso erzeugt `LaTeXConverter` Codes, bei denen der Punkt als Dezimaltrennzeichen verwendet wird? Wie aktiviere ich ein Komma?_
- - Aus Kompatibilitätsgründen für integrierte Tests haben wir uns vorerst entschieden, den Punkt als standardmäßiges Dezimaltrennzeichen zu verwenden. Eine mögliche Unterscheidung durch übergebene Argumente ist mit Issue #18 geplant, allerdings momentan kein dringendes Feature.
- _Warum enthalten die generierten Codes diese seltsamen `\left(` und `\begin{array}`-Kontrollsequenzen, statt einfach mit `\begin{pmatrix}` zu arbeiten?_
- - `pmatrix` gehört zum `amsmath`-Modul. Dieses ist zwar standardmäßig in den meisten LaTeX-Installationen enthalten, der von uns generierte Code ergibt aber das gleiche Ergebnis ohne das Modul und erweist sich damit als unabhängiger von der tatsächlichen Installation.
