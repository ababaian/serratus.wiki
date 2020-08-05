# Scientific Names

Follow the [Wikipedia Manual of Style](https://en.wikipedia.org/wiki/Wikipedia:Manual_of_Style/Organisms#Scientific_names) unless there is a more authoritative source that overrides their guidelines.

# LaTeX styling

The point of LaTeX is that you should be encoding the parts of your document based on the semantics. You can fiddle with the formatting later. 

To this end, at the top of `0_main.tex`, there is a section called `Local Definitions` that has a set of commands that allow you to mark-up terms and phrases based on what they mean, not based on what you want them to look like. This is important, as it makes it easier to change styles depending on the journals that we need to submit to. It also helps in making sure that we are styling things consistently throughout the document.

## A few common LaTeX style errors noticed

* Want to make a variable name (x) look "mathy"? Use `$x$`.
* Want to put in a tilde to avoid writing the word "approximately"? Use `\textapprox`, not a literal `~`.
* Please put a literal `~` preceding references and citations, so that they don't break across from the word that they are associated with: `Figure~\ref{eight}`, or `amazing results~\cite{BozoTheClown}`.
