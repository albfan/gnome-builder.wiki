1. Create two fifos: 

        mkfifo fifo_stdin
        mkfifo fifo_stdout

2. In other terminal, open stdout on background, and write to stdin: 

        cat fifo_stdout &
        rlwrap cat > fifo_stdin

3. In your python code add: 

        import pdb
        mypdb=pdb.Pdb(stdin=open('fifo_stdin','r'), stdout=open('fifo_stdout','w'))
        mypdb.set_trace()

This will provide you basic readline features
 