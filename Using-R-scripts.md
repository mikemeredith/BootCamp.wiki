During the Boot Camp and specialist workshops, we need to work through R code. What is the best way to do this?


##Possible methods

1.	"Blank slate": One extreme – nothing provided in advance. Instructor starts a new script on the screen and participants do their own version. Pro: maximum flexibility and brain-work. Con: time wasted with numerous typos, missing commands, etc.

2.	"Model answer": The other extreme – participants get a full working script with copious comments; no further explanations required. Pro: it all works. Con: brains not required, just click-along; preordained - no encouragement to try different ideas.

3.	"PDF": All the code is in the PDF (or Word or…) handout, participants just need to copy-paste into the script. Pro: mostly works. Con: lines of code can still be missed out; curly-quotes and dashes don't work in R; big focus on mechanics of copy-paste; preordained.

4.	"Skeleton script": participants get a  script which works, but with no (or minimal) comments; participants asked to add comments to explain what's happening; instructor works thro script on screen adding comments. Pro: it works (and can be checked by  source'ing it); focus on what it does. Con: depends on quality of participants comments; still somewhat preordained.


##Our current solution

After much experimentation, we've settled on the "skeleton script" method for most topics. The script includes headings so people know which bit we are working on. (Exception: oRientation – use "blank slate" to avoid preordained issue here.) 

On the screen, the instructor adds comments. They also add code to check items and "to see what it is", eg, `head` or `str` or `summary`, which counters the impression it's all preordained.

Important to have examples which require participants to modify the code. This can often be done by providing commands for a few models and asking folks to try additional models.

##What should be in the PDF handout?

1. Don't use a PDF handout at all. Put all necessary background into comments at the start of the script. Pro: everything in one place. Con: limit to the amount of info you can give, eg, no pictures. Ok if this is a continuation of an example, eg, simulations for squirrels.

2. Introduce the scenario and then say "Now work through the script"? Pro: minimal repetition. Con: ??

3.  Embed all the code in the text, and the results too, as in a vignette. Pro: everything there, don't even need to have R installed! Con: No incentive to do anything; problem of keeping PDF and script consistent.
  
Currently we tend go with (1) or (2), but include more code in the PDFs at the beginning of the Boot Camp.

