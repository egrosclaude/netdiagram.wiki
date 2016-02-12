## Some examples


* Links from a router to a switch, and from the switch to one host. Then, the router is above the switch, the switch is above the host.

`./netdiagram.pl "R1-S1;S1-H1;R1/S1/H1" > test1.png`

![Test1](https://raw.githubusercontent.com/egrosclaude/netdiagram/master/test1.png)

* Same as before but add a second host to S1:

`./netdiagram.pl "R1-S1;S1-H1;S1-H2;R1/S1/(H1,H2)" > test1b.png`

![Test1b] (https://raw.githubusercontent.com/egrosclaude/netdiagram/master/test1b.png)


* Add some more hosts, just decide where to lay them in the layout spec.

`./netdiagram.pl "R1-S1;S1-H1;S1-H5..H8;S1-H2;R1/(S1,(H5..H8))/(H1,H2)" > test5.png; eom test5.png`

![Test5] (https://raw.githubusercontent.com/egrosclaude/netdiagram/master/test5.png)



`./netdiagram.pl "R1-S1;S1-H1;S1-H5..H8;S1-H2;R1/(S1/(H1,H2),(H5..H8))" > test6.png; eom test6.png`

![Test6] (https://raw.githubusercontent.com/egrosclaude/netdiagram/master/test6.png)



`./netdiagram.pl "R1-S1;S1-H1;S1-H5..H8;S1-H2;R1/(S1/(H1,H2),(H5//H8))" > test7.png; eom test7.png`

![Test7] (https://raw.githubusercontent.com/egrosclaude/netdiagram/master/test7.png)

`./netdiagram.pl "R1-S1;S1-H1;S1-H5..H8;S1-H2;(R1/S1/(H1,H2)),(H5//H8)" > test8.png; eom test8.png`

![Test8] (https://raw.githubusercontent.com/egrosclaude/netdiagram/master/test8.png)




* Exercise multiple stacked hosts:

`./netdiagram.pl "S1-H1..H7; S1-R1; R1-S2; S2-H8..H15; ((H1//H7),S1),R1,(S2,(H8//H15))" > test4.png`

![Test4] (https://raw.githubusercontent.com/egrosclaude/netdiagram/master/test4.png)


* A somewhat more complicated example:

`./netdiagram.pl "S1-R1;S1-H1..H3;R1-S3;S3-R2;R2-S2;S2-H4..H5;S3-H6..H8;(H1/H2/H3),S1,R1,(S3/(H6..H8)),R2,S2,(H4/H5)" > test2.png`

![Test2] (https://raw.githubusercontent.com/egrosclaude/netdiagram/master/test2.png)

* Easily transpose the diagram! Just replace "," for "/" and viceversa in the layout spec:

`./netdiagram.pl "S1-R1;S1-H1..H3;R1-S3;S3-R2;R2-S2;S2-H4..H5;S3-H6..H8;(H1,H2,H3)/S1/R1/(S3,(H6..H8))/R2/S2/(H4,H5)" > test3.png`

![Test3] (https://raw.githubusercontent.com/egrosclaude/netdiagram/master/test3.png)

* Not everything has to be connected:

`./netdiagram.pl "R1-S1;S1-H1..H3; R2-S2;R2-S3;S2-H4..H6;S2-S3;S3-H6; (R1/S1/(H1..H3)),(R2/(S2,S3)/(H4..H6))" > test11.png`

![Test11] (https://raw.githubusercontent.com/egrosclaude/netdiagram/master/test11.png)

