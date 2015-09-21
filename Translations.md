Steps to create a new language file:

1. Add .ts file in ts/CMakeFiles.txt (de.ts)
2. Run `cmake -DUPDATE_TRANSLATIONS=ON . ; make;`
3. Translate strings with [QtLinguist](http://doc.qt.io/qt-5/linguist-translators.html) `linguist ts/de.ts`
4. Install new translations `sudo make install`
4. Check if new traslations are working `LANG=de.UTF-8 papyros-files`
5. Create a pull request with changed files

[Qt Linguist Manual](http://doc.qt.io/qt-5/qtlinguist-index.html)