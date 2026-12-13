---
title: 'Mortal Coil Revisited'
layout: post
---

Unter https://hack.arrrg.de/mortal-coil (z.B. über Demo-Account) findet sich das Rätsel "Mortal Coil", das mich schon mein halbes Leben begleitet. Es geht darum, einen Weg durch das Labyrinth zu finden und dabei alle Felder zu besuchen. Jeder Zug läuft bis zur nächsten Wand, letztlich entscheidet man nur links oder rechts.

Ohne Übertreibung, das Rätsel hat einen quasi perfekten Schwierigkeitsgrad. Es ist eine harte Nuss, selbst mit KI bin ich nicht direkt auf die gute Lösung gekommen, sondern es hat einige Überlegungen gebraucht.

Ein paar Gedanken, für mein zukünftiges Ich, oder jemand, der nach einen Hinweis sucht für das Rätsel. Ich gehe davon aus, dass du dich mit den Regeln auskennst.

Also, als ich so auf Level 200 oder so festgesteckt bin, habe ich mal untersucht, an welcher Stelle mein Solver eigentlich die meiste Zeit verbringt. Und dabei habe ich festgestellt, dass die Hauptarbeit eigentlich darin besteht, für einen Start zu beweisen, dass er unmöglich ist. Diese Erkenntnis war wichtig.

Let me explain: Davor hatte ich immer diesen Gedanken, dass es darum geht, die Lösung so schnell wie möglich zu finden, denn sobald man sie hat, ist man ja fertig. Ich habe an Sachen gedacht wie Heuristiken, Pfade kombinieren, vorwärts/rückwärts arbeiten ... aber dieser Mindset hat mich auch blockiert. Ich habe immer auf die Lösung geschaut, weil ja die Lösung was konkretes ist.

Doch mein neuer Solver löst diesen Blockade auf. Es geht weniger um die "Suche nach einer Lösung", sondern ich muss letztlich "Beweise der Unmöglichkeit" führen. Wie kann ich für eine gegebene Situation so schnell wie möglich beweisen, dass sie unmöglich ist? Das hat meinen Kopf befreit. Jetzt machen die Elemente Sinn. Ich suche nach einen Beweis - und kann all die Techniken verwenden, die ich ja aus dem Studium und so gelernt habe.

Insbesondere konnte ich das Prinzip der "Relaxation" anwenden. Für einen Pfad ist ja die Reihenfolge wichtig, doch diese zu modellieren ist ziemlich schwer. Aber wenn ich Strukturen analysiere, dabei die Reihenfolge offen lasse, und wenn ich zu einem Widerspruch komme - dann habe ich gewonnen. Dieser Gedanke erlaubt es mir, ungenaue Algorithmen anzuwenden, also ganz viele unterschiedliche Heuristiken. Sobald ich einmal einen Widerspruch gefunden habe, kann ich oft einen ganzen Startpunkt eliminieren.

Mittlerweile arbeite ich mich gerade die 800er Level durch. Bei Level 591 kommt mein Solver irgendwie gar nicht klar, hat 5 Stunden gedauert, trotz mehrerer Optimierungen. Das wäre die eine Ausnahme, wo ich einen anderen Ansatz in Betracht ziehen könnte. Aber bisher die anderen Level laufen alle gut. Ich bin gespannt, wie weit ich damit komme.

Ich finde halt die Verbindung spannend mit der formalen Mathematik, also dieser UNSAT-Gedanke oder Refutation, was ja auch da eine große Idee ist. Deshalb nutze ich auch eine relativ einfache SAT-Übersetzung mit einem SAT-Solver, um Teile des Problems systematischer zu lösen.
