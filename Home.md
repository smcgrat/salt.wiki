Welcome to my salt wiki! This will just be a short list of references

Find and replace in a file

    fixed messed up replacement option:
     file:
       - replace
       - name: /etc/fstab
       - pattern: "boole01.ib:/home /home nfs rw,rsize=8192,wsize=8192,soft,intr,defaults,rdma,port=2050 0 0 /home nfs rw,rsize=8192,wsize=8192,soft,intr,defaults 0 0"
       - repl: "boole01.ib:/home /home nfs rw,rsize=8192,wsize=8192,soft,intr,defaults,rdma,port=2050 0 0"