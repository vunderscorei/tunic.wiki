Are you on Linux or macOS and at all familiar with the command line? Then congratulations, because you can replicate everything TUNIC does with a couple of terminal commands!

TUNIC essentially boils down to two parts: downloading an MBOX file from the Internet Archive, and fixing the dates within it with some regex magic.

- First, assemble your download URL. it will take the form, of `https://archive.org/download/usenet-{ROOT}/{NEWSGROUP}.mbox.zip/{NEWSGROUP}.mbox`, where {ROOT} is the root newsgroup, and {NEWSGROUP} is the full newsgroup name.
    - As an example, `rec.arts.anime.misc` would be found at `https://archive.org/download/usenet-rec/rec.arts.anime.misc.mbox.zip/rec.arts.anime.misc.mbox`.

- Download the MBOX by either copy/pasting the URL into your web browser, or running `xdg-open {URL}` (Linux) or `open "{URL}"` (macOS) at the command line
  - Unfortunately, the Internet Archive blocks `curl`, so you either need to download the MBOX via your browser or their python library.

- Run `echo "{INPUT_MBOX}" | sed -r 's~^Date: ([0-9]{4})/([0-9]{2})/([0-9]{2})$~Date: \2-\3-\1~g' > "{OUTPUT_MBOX}"`, where {INPUT_MBOX} is the file you downloaded, and {OUTPUT_MBOX} is the desired output path to fix the dates in the MBOX.

- You should now have a fixed MBOX file ready to be imported into Thunderbird!

