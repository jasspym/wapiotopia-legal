# Politique de confidentialité — Wapiotopia

Cette page est publiée par GitHub Pages et sert de **politique de confidentialité
officielle** de l'application Wapiotopia (Jasspym Studio LLC, `com.jasspym.wapiotopiagame`).

**Adresse : https://jasspym.github.io/wapiotopia-legal/**

Son adresse est déclarée à l'App Store d'Apple et à Google Play. **Elle ne doit
pas changer** : les deux magasins la vérifient, et un lien mort est un motif de
rejet. Elle a été déplacée le 2026-09-10 depuis un autre compte, avant toute
déclaration aux magasins, pour rejoindre l'organisation `jasspym` — celle du
compte de publication (`contact@jasspymstudio.com`) et du `app-ads.txt` d'AdMob.

Le contenu décrit ce que le code fait réellement — il a été écrit en relisant
`scripts/autoload/progression.gd` (ce qui est enregistré) et
`scripts/autoload/economie.gd` (ce qui est prévu pour la publicité et l'achat).
**Toute évolution de l'un ou de l'autre demande de relire cette page.**

## Ce qui a changé le 2026-09-10

Le SDK Google AdMob est désormais **embarqué** dans l'application, alors qu'il en
était absent quand cette page a été écrite. La section « Publicité » le dit
maintenant explicitement, et précise ce qui reste vrai : **le SDK n'est pas
initialisé** tant que `Economie.active` vaut faux — aucun identifiant d'appareil
n'est lu, aucune publicité n'est demandée, aucune donnée n'est transmise.

C'est `Principal._brancher_publicite()` qui le garantit, et il faut le savoir
avant d'y toucher : la première version appelait `demarrer()` sans condition, ce
qui rendait cette page fausse au premier lancement.

## Changement d'identifiant, 2026-09-10

L'identifiant de l'application est passé de `com.jasspym.wapiotopia` à
**`com.jasspym.wapiotopiagame`**. Le premier avait été réservé implicitement par
Xcode dans l'équipe de développement *personnelle* lors du premier build sur
appareil ; chez Apple un identifiant est unique **globalement**, ce qui
empêchait de l'enregistrer sous l'organisation qui publie. Rien n'était publié :
le changement ne coûte qu'une réinstallation propre.
