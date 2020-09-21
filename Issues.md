- Move from Makefile to Ant
- ~Create basic graphs for Walrus~
- ~Fix "unchecked or unsafe operations" warning when compiling~
    - Caused by use of raw types in H3Transformer.java, H3GraphLoader.java, and H3Main.java
    - Resolved by using parameterized types instead
    - Updated README.md as well, because Generics were introduced in JDK 1.5.0
- ~GitHub showing commits that were already merged in pull request~
- Write asGraphGenerator.py to create a graph for Walrus from the autonomous system relationships and customer 
  cones files