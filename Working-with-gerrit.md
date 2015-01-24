Im Grunde folgt man [diesem](https://www.mediawiki.org/wiki/Gerrit/Tutorial) Tutorial, aber hier zusammengefasst die wichtigsten Schritte:

[Git herunterladen und installieren](http://git-scm.com/downloads)

Account bei Gerrit besitzen (das ist der Wikitech-Account)

Sofern nicht bereits geschehen, [dort](https://gerrit.wikimedia.org/r/#/settings/ssh-keys) einen ssh-Key hinterlegen
(wenn ihr eine Passphrase benutzt, könnte [das hier](https://www.mediawiki.org/wiki/Gerrit/Tutorial#Add_ssh_key_to_use_with_git) verhindern, dass ihr sie jedes mal eintippen müsst)

`$ git clone ssh://<USERNAME>@gerrit.wikimedia.org:29418/mediawiki/extensions/WikidataQuality`

Jetzt brauchen wir git-review. Das müssen wir uns installiern. Dazu brauchen wir Python. Wenn ihr das habt, müsste theoretisch 
`$ pip install git-review`
funktionieren. Kennt er pip nicht, fügt C:\[pythondir]\scipts zu eurem PATH hinzu.

Jetzt sollter ihr git-review haben und müsst es noch fertig für den Einsatz machen mit
`$ git review -s`

Jetzt könnt ihr erstmal ganz normal am Code arbeiten und mit git add alles hinzufügen, was ihr commiten wollt.

Bei einem Commit ist jetzt aber wichtig, dass er eine Change-ID hat. Generell sollte der Commit folgende Form haben: 

`Your commit summary

Your commit message

Bug: Txxxxx
Change-Id: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`

Bug: Txxxxx referenziert dabei ein Phabricator-Ticket. 
Es wird wahrscheinlich wichtig sein, dieser Form zu folgen, wenn wir live gehen wollen. Wirklich notwendig für den Commit ist, soweit ich das sehe, nur die Change-Id, und die wird automatisch generiert (wenn ihr nicht über SSH, sondern über https pushen wollt, könnte das Probleme geben, auch wenn selbst dort mittels Hook sie mindestens ab dem zweiten Versuch automatisch hinzukommen soll.
Und auch wenn Commit-Message nicht zwingend erforderlich ist: Bitte trotzdem unbedingt aussagekräftige messages schreiben. Das hilft sehr.

Jetzt sollte alles fertig sein und ihr könnt mit
`git review -R`
"pushen". Hier meint Gerrit: Bitte nur ein Commit auf einmal.

Nach dem Pushen kommt es zu dem "echten" Review-Teil (tbc).