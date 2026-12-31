# Bind
# Stty
stty makes a tcsetattr() syscall modifying the kernel's termios structure

With `stty -echo` set: 
The "terminal driver" swallows the newline/linefeed from pressing Enter
without advancing the cursor
