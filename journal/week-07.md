# Week 07 Journal

## Inspection of the csv
one letter for which the original text survives: L0001
one record with an uncertain date: L0017 (month-only); L0029 (approximate)
one letter involving the unidentified correspondent: L0300
a pair of people for whom letters are recorded in both directions: Anna Keller (P001) and Elisabeth Reuchlin (P003)-

## Checkpoint 1: 
One row represents one letter. There are 304 letters recorded, but there could be many more that were not preserved, and drafts are also not included. Not accounted for is the fact that letters were often passed around to read, so network analysis based only on recipient and sender may not represent a network truthfully.

## Checkpoint 2:
See jupyter notebook.

## Checkpoint 3: 
The notebook has inspected the unmodified source table and found 304 unique letter records involving 41 distinct person identifiers.

### 4/1
LLM woes. Had to revise the code so that the headings were named correctly.

## Checkpoint 4:

correspondence_nodes.csv contains 41 unique people, including the unidentified correspondent (U001).

## Checkpoint 5:

I have verified U001, P001->P002 with a weight of 8, and P002->P001.

## Checkpoint 6:

All files are downloaded. Jupyter Notebook automatically converts .csv to .xsl when downloading, but changing the suffix back to .csv appears to revert it. Let's see if that breaks anything later...

## Checkpoint 7:

All appears to be the same, checked via weights, checked U001 as well.

### GephiLite Starting Settings

Gravity: 0.05
Scaling ratio: 10
Slow down: 4.713...
Strong gravity mode: **un**selected

## Checkpoint 8: 
Node position shows in which *Umfeld* which person was, while size shows how many contacts a person had as seen in the letters in the sample.

### Colouring and edges

I chose 'gender'. one can see that some women cluster around another. Some people who never wrote to each other are one degree of separation away via gender. I did not need to change edges to appear thicker by weight, GephiLite used that setting from the get-go.

### Display Displeasures

As with RawGraphs, Labels cannot be positioned manually. This leads to some overlap when naming nodes, which can be partially remediated by hiding the labels of smaller nodes. Edge weight labels, however, *always* overlap when there is a reciprocal relationship, with no way to fix it. Picture included.

### Depth

At a depth of 3, one can see about 3/4 of the network, and at a depth of 4 it is basically similar, except for one-way nodes at the periphery of the image. Inbound for P017 appears to be P015.

### Evaluation of LLM Translation

Sabina Lorenz has five connections, the highest degree centrality and the highest eigenvector centrality -> direct position.
Magdalena Frisch ranks highest in betweenness centrality and closeness (however not among highest degree) -> intermediary position.
Analysis ignores direction, so we cannot say how proactive these two actually were in their networks.
To see if Magdalena Frisch actually served as a connection between actors, one would have to check letters for mentions of people in the network.

### Second Evaluation

which correspondents have the broadest recorded incoming and outgoing reach: Paul Winter, Sabina Lorenz and Lucia Brandt rank highest in incoming connections; Anna Keller, Matthias Vogler, Johannes Hartmann, Nikolaus Eber and Sebastian Walther have the highest outgoing reach.
whether the recorded correspondence is strongly reciprocal: 27 reciprocal pairs and 28 one-direction-only pairs, a reciprocity value of .6585.
what direction revealed that the undirected projection concealed: Whether a person receives or sends letters makes a difference. Just because someone receives many letters does not mean that they were participating a lot; also, direction helps us see if people were corresponding in the true sense of the word.
which apparent asymmetries might result from preservation or cataloguing: One-direction-only relationships may reflect missing or unpreserved letters or incomplete archival collections/catalogues

## Part 13

Choose one visible edge and note its sender, recipient, and displayed weight: P017 to P019 (Frisch to Blum) contains 5 letters, and the weight for the resulting edge is also 5.

### Interpretation

The analyzed network appears to have two women as central actors, as shown in "Evaluation of LLM Translation", but the network analysis needs to be supported by the actual contents of some letters that may shed light on the social status and the peer group of the two. Also, men and women appear to cluster around one another - only for P040 (male) there are only connections to the other gender. For those with high edge counts, it appears to be true that their preferred correspondence partners were of the same gender. This could be supported by examining the tone in the letters sent: Distancing, formal language vs. informal language can indicate closeness of people, especially when viewed on a larger scale.
