# adaptadorvariants

Adaptador a la variant dialectal valenciana (`ca` → `ca@valencia`).

El repositori conté el mateix conjunt de regles d'adaptació (formes verbals, lèxic, accentuació, possessius, etc.) en diversos formats i les eines per a aplicar-les a cada cas d'ús.

## Casos d'ús

| Cas d'ús | Eina | Entrada → eixida |
|---|---|---|
| Adaptar un fitxer PO | `tools/src2valencia.sed` | `.po` → `.po` |
| Adaptar fitxers de tipus ini | `tools/src2valencia-ini.sed` | `.ini`/`.po` → igual |
| Adaptar un arbre de directoris | `tools/adapta_recursivament.sh`, `tools/adapta_arbre` | directori amb `.po` |
| Adaptar els paquets de Firefox/Thunderbird | `tools/mozilla/` | directori amb `.po` |
| Adaptar el projecte KDE (SVN, Pology) | `tools/kde_project/` | branques `l10n-kf5`/`l10n-kf6` |
| Adaptar LibreOffice (Weblate) | `programs/libreoffice/` | API de Weblate |
| Adaptar VirtualBox (Qt `.ts`) | `programs/virtualbox/` | `.ts` → `.ts` |
| Adaptar FileZilla | `programs/filezilla/` | `.po` |
| Adaptar text solt amb LanguageTool | `adaptador-languagetool/` | stdin → stdout |
| Adaptar text solt amb regles XML | `adaptador.py` + `replacements.xml` | text → text |
| Adaptar text via web | `Adaptador/` (web2py) | formulari web |
| Comparar adaptacions sense acceleradors | `tools/RemoveAccelators.sed` | `.po` → `.po` |

## Eines (`tools/`)

### Ús bàsic

```
./tools/src2valencia.sed < fitxer_ca.po > fitxer_ca@valencia.po
```

Les regles només s'apliquen a les línies `msgstr` (no als `msgid` ni als comentaris `#`). La capçalera `Language: ca` es canvia a `Language: ca-valencia`.

* `src2valencia.sed` -- script sed amb totes les adaptacions.
* `src2valencia-ini.sed` -- variant del mateix script per a fitxers ini.
* `adapta_recursivament.sh <dir_ca> <script_sed>` -- aplica un script sed a tots els `.po` d'un directori i escriu el resultat a `ca-valencia`.
* `adapta_arbre` -- aplica `src2valencia-moz.sed` in situ a tots els `.po` d'un directori.
* `RemoveAccelators.sed` -- elimina els caràcters d'accelerador (`&`, `_`, `~`) per a poder comparar adaptacions i millorar `src2valencia.sed`.

### Mozilla (`tools/mozilla/`)

Scripts per als paquets de Firefox i Thunderbird: `src2valencia-moz.sed` (regles) i `recorre_les_fonts-moz` (aplica les regles recursivament als `.po`).

### KDE (`tools/kde_project/`)

Flux de treball per a la traducció de KDE a partir del SVN (`l10n-kf5`/`l10n-kf6`, `stable` i `trunk`). Vegeu-ne el [README](tools/kde_project/README.md).

* `c_crea_val-po.sh` -- script auxiliar que gestiona el flux (requereix `gawk`, `cpulimit`, `gettext`, `posieve`/Pology, `sed`, `svn` i `lconvert` de Qt6).
* `adapta-kde_recursivament.sh` -- concatena els fitxers sed i els aplica als `.po`.
* `kde-src2valencia_a.sed`, `kde-src2valencia_b.sed`, `kde-src2valencia-esmena.sed` -- esmenes i millores del text català.
* `all-src2valencia-adapta.sed`, `all-src2valencia.sed`, `all-src2valencia-esmena.sed` -- adaptació a la variant valenciana.
* `append-a_en.in` -- llista auxiliar per a la regla *a → en*.
* `rules/*.rules` -- regles de Pology (`posieve`) per al control de qualitat.

## Programes (`programs/`)

Utilitats per a adaptar programes concrets. Cal executar-les **des de l'arrel del repositori**.

* **VirtualBox** -- `bash programs/virtualbox/virtualbox-valencia.sh` (necessita Docker). Baixa `VirtualBox_ca.ts` i `qt_ca.ts`, les adapta dins un contenidor i deixa `virtualbox_valencia.ts` i `qt_valencia.ts` a `programs/virtualbox/`.
* **LibreOffice** -- `./programs/libreoffice/libreoffice-valencia.sh`. Fa servir `pipenv` i la API de [Weblate de TDF](https://translations.documentfoundation.org/api/) per a descarregar, adaptar i pujar les traduccions. També s'executa a GitLab CI amb la variable `PROGRAM=LIBREOFFICE` (`.gitlab-ci.yml`).
* **FileZilla** -- `bash programs/filezilla/filezilla-valencia.sh`. Descarrega `ca.po` d'upstream i genera `ca-valencia.po` a `programs/filezilla/translations/`. L'enviament és manual, per correu (vegeu <https://filezilla-project.org/translations.php>).

Els scripts de LibreOffice i FileZilla copien `tools/` i hi afegeixen `Last-Translator` i `Language-Team` amb les dades de l'equip d'adaptacions.

## Altres adaptadors

* **Mòdul web2py** (`Adaptador/`) -- controladors (`default.py`), vistes i recursos estàtics de l'adaptador web.
* **LanguageTool** (`adaptador-languagetool/`) -- `./adapta.sh < test.txt`; cal que `lt_dir` (per defecte `~/target-lt`) apunte al directori de LanguageTool. Aplica les regles de `ca-ES-valencia`.
* **Regles XML** (`replacements.xml` + `adaptador.py`) -- les mateixes regles en format regex amb `<input>`/`<output>`; `python3 adaptador.py` les aplica a una frase d'exemple.

## Mantenir les regles

Un canvi de regla s'ha de reflectir en cada format (`tools/src2valencia.sed`, `replacements.xml` i, per a KDE, els `all-src2valencia*.sed`). Prova ràpida:

```
printf 'msgid "x"\nmsgstr "Desant i desant, desa"\n' | sed -f tools/src2valencia.sed
```

## Adaptació directa amb LanguageTool

Ara també és possible fer l'adaptació **directament amb LanguageTool**, sense passar per les regles sed d'aquest repositori: les regles `ADAPTADOR_VALENCIA` de LanguageTool (llengua `ca-ES-valencia`) apliquen l'adaptació, amb una petita capa determinista per a protegir variables i acceleradors.

Com amb qualsevol altre ús de [LanguageTool](https://github.com/languagetool-org/languagetool), es pot fer servir de dues maneres:

* **Línia d'ordres** -- aplica les correccions al text d'entrada (`-a`) amb les regles d'adaptació habilitades (`-e`) i només aquestes (`-eo`). Vegeu `adaptador-languagetool/adapta.sh`:

  ```sh
  java -jar languagetool-commandline.jar -l ca-ES-valencia -eo -a \
    -e ADAPTADOR_VALENCIA_LEXIC,EXIGEIX_VERBS_VALENCIANS < text_ca.txt > text_val.txt
  ```

* **Servidor HTTP** -- s'arrenca el servidor ([documentació](https://dev.languagetool.org/http-server)) i es crida l'API `/v2/check`. Retorna les correccions suggerides (no el text ja adaptat), que el client ha d'aplicar:

  ```sh
  java -cp languagetool-server.jar org.languagetool.server.HTTPServer --port 8081
  curl --data-urlencode language=ca-ES-valencia --data-urlencode enabledOnly=true \
    --data-urlencode enabledRules=ADAPTADOR_VALENCIA_LEXIC \
    --data-urlencode 'text=Desant els fitxers' http://localhost:8081/v2/check
  ```
