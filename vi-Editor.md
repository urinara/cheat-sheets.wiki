## Input commands
|input|description|
|-|-|
|a|Append after cursor|
|i|Insert before cursor|
|o|Open line below|
|O|Open line above|

## Change commands
|key|description|
|-|-|
|cw|Change word|
|cc|Change line|
|c$|Change to end of line|
|r*c*|Replace character with _c_|

##
:w name
:wq
:q!
ZZ

|key|description|
|-|-| 
|<ctrl>d|-|
|<ctrl>u|-|

/string Search forward
?string Search backword
<ctrl>l Redraw screen
<ctrl>g Display current line number and file info
n Repeat search
N Repeat search reverse
G Go to last line
nG Go to line n
:n Go to line n
z<CR> Reposition window: cursor at top
z. Reposition window: cursor at middle
z- Reposition window: cursor at bottom

H Upper left corner
M Middle line
L Lower left corner
h Back a character
j Down a line
k Up a line
^ Beginning of line
$ End of line
l Forward a character
w One word forward
b Back one word
fc Find c
; Repeat find (find next c)

dd or ndd Delete n lines to general buffer
dw Delete word to general buffer
dnw Delete n words
d) Delete to end of sentence
db Delete previous word
D Delete to end of line
x Delete character

p Put general buffer after cursor
P Put general buffer before cursor
u Undo last change
U Undo all changes on line
yy or Y Yank(copy) line to general buffer
"z6yy Yank 6 lines to buffer z
yw Yank word to general buffer
"a9dd Delete 9 lines to buffer a
"A9dd Delete 9 lines; Append to buffer a
"ap Put text from buffer a after cursor
p Put general buffer after cursor
P Put general buffer before cursor
J Join lines

:set list Show invisible characters
:set nolist Don't show invisible characters
:set number Show line numbers
:set nonumber Don't show line numbers
:set autoindent
:set noautoindent
:set showmatch
:set noshowmatch
:set showmode
:set noshowmode
:set all




