### Java CLASSPATH

This is very annoying.

A best practice for me during development time:

Just create a lib directory and dump everything there.

This is the window environment variable

    Name: CLASSPATH
    Value: .;C:\\Java\\lib\\*

I just put all the jar file there to 

    "C:\\Java\\lib\\."

Otherwise, I need to specify 

    "javac -cp <classpath>" 

during compilation time.






