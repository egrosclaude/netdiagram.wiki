# netdiagram

A CLI tool for QUICKLY preparing simple network diagrams

## Abstract

You write this:

`S1-H1..H3;   S1-R1;   R1-S2;   S2-H1..H3;  R1/(S1,S2)/(H1..H3)`

You get this:

![Test0] (https://raw.githubusercontent.com/egrosclaude/netdiagram/master/test0.png)

## Rationale

WYSIWYG programs are fine; but sometimes you can **say** what you want faster than you can **draw** it. 

I'm a lazy Computer Networks teacher with OCD. I'm sick of preparing hundreds of topology diagrams for examples, exams, etc. and then spending hours aligning and distributing my icons. No diagramming tool has ever shortened this task. I was looking for a quick way to **declare** the general structure of my diagram, and then let the tool figure about centering, etc. 
 
You have decided on a topology and you have the mental image of how your network diagram should look. How would you **write down**, in the most concise possible way, **the visual structure or layout** of your diagram? Or, more generally, of any [bidimensional] document? 


## Algorithm

I thought of two composition operations: stack and array. You stack things that go one above the other, other things go side by side. That's it. You use stack and array as operators. With these two primitives you should be able to linearize the document structure. Just assign a couple of symbols and associate by parentheses. I chose `/` for stack and `,` for array (plus their short forms for many indexed operands, i.e. `A1/A2/A3 = A1//A3` and `A1,A2,A3 = A1..A3`). The example diagram above can be viewed as a three-layered stack, where I have one element at the top, an array of two at the middle, and an array of three at the bottom. So I can write `R1/(S1,S2)/(H1..H3)` to unambiguously describe my layout. 

The tricky part is, you still need to treat this structure as a tree. My script knows the grammar to the linear expressions. The script analyzes your expression, then works out the [abstract syntax] tree. For instance, the above example `R1/(S1,S2)/(H1..H3)` means this:

![AST](https://raw.githubusercontent.com/egrosclaude/netdiagram/master/ast.png)

The leaves of the abstract syntax tree (AST) are the blocks to be rendered; the inner nodes are the (stack or array) operations. **Note that this tree has nothing to do with how the nodes in the topology are connected, but rather with how the layout blocks are to be visually organized.** I could be diagramming just anything involving blocks of arbitrary content. So, the above AST describes a whole class of documents that structurally "look alike".


Every leaf block has an associated graphic shape which has its own, known, width and height. The algorithm to compute the bounding box for every other subtree proceeds bottom-up from the leaves. If I am a stack operation, my height is equal to the sum of my childrens' heights, and my width is equal to the max of my childrens' widths. If I am an array operation, my width is equal to the sum of my childrens' widths, and my height is equal to the max of my childrens' heights. So the example yields the treemap-like structure:

![ditaa](https://raw.githubusercontent.com/egrosclaude/netdiagram/master/ditaa.png)


Once the bounding boxes are computed, the tree is drawn in a top-down fashion.

## Language

* The script takes an argument string declaring the links between the nodes and their desired location in your diagram.
* Node names are Letter+Numbers. R for router, S for switch, H for host.
* Links are declared with a dash. R1-S1 means router 1 is connected to switch 1.
* Links from a node to several hosts can be shortened by ellipsis like S1-H1..H4.
* Topology is a sequence of links separated by semicolon.
* Last component in argument is the diagram layout.
 * Nodes A above B are written A/B.
 * Nodes A and B, side to side, are written A,B.
 * Nodes A to D located side to side are written A,B,C,D or A..D.
 * Nodes A to D located on a stack are written A/B/C/D or A//D.

## Examples

See some eye-candiful examples [here](https://github.com/egrosclaude/netdiagram/wiki/Examples).



## Status and TODO

Experimental and untidier than The Rancho Of The Cambicha. Lotsa TODOs envisioned. Among them:

* Streamline crazy code
* Implement other rendering strategies (SVG, Libre Office Draw, TikZ)
* Ability to name and reference blocks e.g. "R1-S1, S1-H1..H3; B1:(R1,S1); B2:(H1..H3); B1/B2"
* Enhance input style (options, or a text file, are possibly more comfortable)
* More icons. Moar!
* Choose between several iconsets
* GUI module
* Parameterize font, size, colors, etc.
* Perhaps include a VOID block for extra layout control
* Take layout module apart, thus being able to declare bidimensional diagram templates for anything, namely text documents, web pages... 

## Try it

* Perl needed
* `sudo apt-get install libgd-perl`
* `sudo cpan Marpa::R2 GD::Simple Tree::Simple`
* `git clone https://github.com/egrosclaude/netdiagram; cd netdiagram; ./netdiagram.pl "R1-S1; R1/S1" > a.png` then visualize a.png
* Or, download https://github.com/egrosclaude/netdiagram/archive/master.zip 

## Credits
* The stack/array approach may have been loosely inspired by Glade's interface (https://glade.gnome.org) 
* Network equipment icons come from VRT's extension for Libre Office (http://extensions.libreoffice.org/extension-center/vrt-network-equipment/releases/1.2.0)
* I am deeply indebted to Jeffrey Kegler for his Marpa Perl module for parsing and AST generation (http://search.cpan.org/~jkegl/Marpa-R2-3.000000/pod/Marpa_R2.pod)
* I was made aware of Marpa by the fine folks at Perl Monks (http://www.perlmonks.org/?node_id=1151415)
