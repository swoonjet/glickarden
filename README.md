# Glickarden

A top-down glyph garden game, live at https://glickarden.jontoews.com.
The whole game is one file, `index.html`. GitHub Pages serves this repo's `main` branch, so every push to `main` goes live in about a minute.

## Working from more than one machine

GitHub (`swoonjet/glickarden`) is the shared copy. Each machine keeps its own clone.

First time on a machine:

    gh repo clone swoonjet/glickarden ~/Projects/glickarden-site

Every session:

    cd ~/Projects/glickarden-site
    git pull            # get the other machine's changes first
    # ...edit index.html, open it in a browser to check...
    git commit -am "What changed"
    git push            # ships live

Keep `CNAME` (it holds the glickarden.jontoews.com domain) and `.nojekyll`.
