Alternative: Verwendung von Visual Studio Code als Diff-Tool
Falls weiterhin Probleme auftreten, kannst du auch Visual Studio Code (VS Code) als Diff-Tool verwenden, da es eine weit verbreitete und leistungsfähige Alternative ist.

Installiere Visual Studio Code:

Lade VS Code von der [offiziellen Website](https://code.visualstudio.com/) herunter und installiere es.
Konfiguriere Git, um VS Code als Diff-Tool zu verwenden:

Öffne ein Terminal und gib folgende Befehle ein:

```
git config --global diff.tool vscode
git config --global difftool.vscode.cmd "code --wait --diff $LOCAL $REMOTE"
```
Vergleiche Branches mit VS Code:

Verwende den folgenden Befehl, um die Unterschiede zwischen den Branches main und feature/welcome-page zu vergleichen:

```
git difftool main..feature/welcome-page
```