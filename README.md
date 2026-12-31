# Bind
# Stty
stty makes a tcsetattr() syscall

With `stty -echo` set: 
The "terminal driver" swallows the newline/linefeed from pressing Enter
without advancing the cursor
