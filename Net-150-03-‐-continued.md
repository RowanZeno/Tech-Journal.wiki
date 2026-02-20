2/20/26: lab 6.1
In packet tracer I can't figure out how to properly connect the two Mumbai switches to the Mumbai router. I looked up tutorials but the commands don't work because 172.16.0.0 overlaps with seria10/1/0 which is how the router was originally. I didn't make this router from scratch it was given to me and set up by my teacher. 
Turns out they had to redo the packet tracer. 
I learned that in order to know/calculate the subnet mask all you have to do is look at the CIDR. The CIDR tells you how many 1's you have. 8 1's =255
put the rest of the ones in a table like this:
128 64 32 16 8 4 2 1
 1   1  0  0 0 0 0 0