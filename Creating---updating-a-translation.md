## prerequisites
* java jre (min 1.8)

## Prepare your working directory
* create a folder somewhere in your computer
* copy SuperSlicer/resources/localization/pomergeur.jar
* copy SuperSlicer/resources/localization/settings.ini
* copy the .po files from the language directory you want to work with ('fr' here for the exemple)
  * if you don't have the .po corresponding to the current .mo, you can convert the .mo to a .po (via a webapp for example)

## compile a up-to-date .pot

* Compile the project gettext_make_pot
* This will create a .pot in SuperSlicer/resources/localization/
* copy SuperSlicer/resources/localization/SuperSlicer.pot into your working directory

## edit your settings.ini

* This file began with at least one line of "data". It's a path to a .po file. These fields will serve as the dictionaries. The last file erase the lines of the others ones where they have the same key.
* the input is the path to your .pot
* the todo line is the path to the file that will contains the translations to create.
* the output line is the path to the .po with all good translations.

On the first step, you may need to have something like:
```
data = C:/mytrad/SuperSlicer_fr.po
data = C:/mytrad/PrusaSlicer.po

input = C:/mytrad/SuperSlicer.pot
todo = C:/mytrad/TODO.po
output = C:/mytrad/SuperSlicer_final.po
```

## launch the tool with this command (in your working directory): 
`java -jar pomergeur.jar`

## create the translation

Open the TODO.po and create the missing translations.

If you want to correct a wrong translation, open SuperSlicer_final.po and search the wrong string to modify it

When you're tired, you want just to see your changes or you finished to write everything, go to the next step

## compile the .po

To compile the po to a .mo, you can use a random webapp (search "po to mo converter" in your browser) or anything that can do it. 
Then copy the .mo to your language resource directory and rename it to replace the SuperSlicer.mo

If everything is perfect, you succeed and can go to the last step. If no, go to the next one.

## re-edit the settings

Now you have to takes into account your new translations and the modifications, so your file should be
```
data = C:/mytrad/SuperSlicer_fr.po
data = C:/mytrad/PrusaSlicer.po
data = C:/mytrad/TODO.po
data = C:/mytrad/SuperSlicer_final.po

input = C:/mytrad/SuperSlicer.pot
todo = C:/mytrad/TODO.po
output = C:/mytrad/SuperSlicer_final.po
```

Then go back to the step where you launch the tool.

## submit your translation (need basic git knowledge, there is many many tutorial on internet)

* fork the repo on github (if not already done)
* `git clone your github repositor`y (if not already done)
* add/replace the resources/localization/LANG/SuperSlicer_LANG.po (from the _final one)
* `git add resources/localization/LANG/SuperSlicer_LANG.po`
* `git commit`
* `git push`
* clic on "pull request" on github


# note: this is a first draft, I have to test it a bit more to ensure i didn't miss a step or forgot something.