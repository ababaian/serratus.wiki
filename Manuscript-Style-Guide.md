# Scientific Names

Follow the [Wikipedia Manual of Style](https://en.wikipedia.org/wiki/Wikipedia:Manual_of_Style/Organisms#Scientific_names) unless there is a more authoritative source that overrides their guidelines.

# LaTeX styling

The point of LaTeX is that you should be encoding the parts of your document based on the semantics. You can fiddle with the formatting later. 

To this end, at the top of `0_main.tex`, there is a section called `Local Definitions` that has a set of commands that allow you to mark-up terms and phrases based on what they mean, not based on what you want them to look like. This is important, as it makes it easier to change styles depending on the journals that we need to submit to. It also helps in making sure that we are styling things consistently throughout the document.

## A few common LaTeX style issues to look out for:

* If you find yourself wanting to put in a command to make something bold, underlined, italicized, smaller, larger, etc., you should make a command instead, mark up the text with your new command, and only put formatting in the command definition.
* Want to make a variable name (x) look "mathy"? Use `$x$`.
* Want to put in a tilde to avoid writing the word "approximately"? Use `\textapprox`, not a literal `~`.
* Want to put in an underscore? Escape it: `\_`
* Putting in a raw URL? Put it inside of a `\url` command.
* Please put a literal `~` preceding references and citations instead of a single whitespace, so that they don't break across from the word that they are associated with: `Figure~\ref{eight}`, or `amazing results~\cite{BozoTheClown}`.
