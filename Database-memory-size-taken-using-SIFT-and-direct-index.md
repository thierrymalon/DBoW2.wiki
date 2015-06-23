To compare the size of db.yml.gz (and its content db.yml) with and without direct index, the following tests have been performed.
di_levels is defined as follow:
- if di_levels = 0, a feature is associated to a node by going down the tree.
- if di_levels = l (0 < l < L), a feature is associated to a node at level l starting from the leaves by going down the tree.
The higher l, the slower the geometrical checking, but higher recall as well.
```
Example : vocabulary tree with k=2 and L=3

di_levels = 3                      ___________________O___________________
                                  /                                       \
di_levels = 2            ________M________                         ________N________
                        /                 \                       /                 \
di_levels = 1      ____I____           ____J____             ____K____           ____L____
                  /         \         /         \           /         \         /         \
di_levels = 0    A           B       C           D         E           F       G           H

Let's imagine a feature f corresponds to the visual word D and f' corresponds to the visual word A.

With di_levels = 0, the database would contain:

nodeId: A
features: [f']

nodeId: D
features: [f]

With di_levels = 1, the database would contain:

nodeId: I
features: [f']

nodeId: J
features: [f]

With di_levels = 2, the database would contain:

nodeId: M
features: [f', f]
```

On the default example (4 images): **k=9, L=3**

**using SIFT features**

di_levels      | without direct index | 0 | 1 | 2 | 3
---------------|----|---|---|---|---
db.yml.gz size | 182.2 ko | 196.8 ko | 188.7 ko | 187.4 ko | 187.7 ko
db.yml size    | 593.0 ko | 705.5 ko | 627.2 ko | 607.1 ko | 605.3 ko

**using RootSIFT features**

di_levels      | without direct index | 0 | 1 | 2 | 3
---------------|----|---|---|---|---
db.yml.gz size | 361.0 ko | 368.0 ko | 365.1 ko | 364.0 ko | 366.7 ko
db.yml size    | 1.1 Mo   | 1.2 Mo   | 1.1 Mo   | 1.2 Mo   | 1.2 Mo

This first test shows that RootSIFT features are about twice more memory-consuming than SIFT features. 
As for di_levels, the only significant difference is between the use of direct index with di_levels = 0 and the non-use of it.
In the following, only RootSIFT features are used, and the only comparison performed is between the size without direct index and the size with direct index and di_levels = 0.

On 200 images from Flickr: **k=10, L=5**
**using RootSIFT features**

di_levels      | without direct index | 0
---------------|----|---
db.yml.gz size | 70.6 Mo  | 79.5 Mo 
db.yml size    | 211.5 Mo | 304.0 Mo 


On the Capitole dataset (56 images): **k=10, L=5**
**using RootSIFT features**

di_levels      | without direct index | 0
---------------|----|---
db.yml.gz size | 58.1 Mo  | 62.5 Mo 
db.yml size    | 172.9 Mo | 216.7 Mo