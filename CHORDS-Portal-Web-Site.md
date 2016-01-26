* Is the main web site for CHORDS Portal description and help materials.
* Is hosted on github.io: http://ncar.github.io/chords_portal/.
* Uses the static site builder Jekyll.
* The document materials are in the _gh-pages_ branch (disconnected) of chords_portal. By virtue
of being in this branch, github will render and serve the material on github.io. Github.io is Jekyll
aware.

You can run a test server on a local host (browse to http://localhost:5000). Any saved changes
on your local copy of the _gh-pages_ branch will be immediately recognized and served:

    cd chords_pages
    bundle exec jekyll server --port 5000


